``` html
<!doctype html>
<html lang="ko">
<head>
    <meta charset="utf-8" />
    <title>Mapbox 기본 3D 건물 + 층 스택 PoC</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link href="https://api.mapbox.com/mapbox-gl-js/v3.6.0/mapbox-gl.css" rel="stylesheet" />
    <style>
        html,
        body,
        #map {
            height: 100%;
            margin: 0;
        }

        .ml-control {
            position: absolute;
            top: 10px;
            left: 10px;
            z-index: 10;
            background: rgba(255, 255, 255, .9);
            border-radius: 12px;
            padding: 8px 10px;
            box-shadow: 0 4px 16px rgba(0, 0, 0, .12);
            font: 14px/1.2 -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica, Arial;
            display: flex;
            gap: 6px;
            align-items: center;
        }

        .ml-btn {
            border: 0;
            padding: 6px 10px;
            border-radius: 10px;
            cursor: pointer;
        }
    </style>
</head>
<body>
    <div id="map"></div>
    <div class="ml-control">
        <button id="reset" class="ml-btn">초기화</button>
        <button id="fly-around-btn" class="ml-btn">비스듬히 보기</button>
        <button id="fly-above-btn" class="ml-btn">위에서 보기</button>
    </div>

    <script src="https://api.mapbox.com/mapbox-gl-js/v3.6.0/mapbox-gl.js"></script>
    <script>
        // 1) 필수: 본인 토큰 입력
        mapboxgl.accessToken = "pk.eyJ1IjoibGF6eWRldjEwMjQiLCJhIjoiY21mdW91NnNyMTVkZDJtcHd4dHNtNHU0ayJ9.mLzbdcCPq_-BeA8DlHu1KA";

        // 2) 설정
        const CONFIG = {
            map: {
                center: [126.95336, 37.34524],
                zoom: 16,
                style: "mapbox://styles/mapbox/streets-v12"
            },
            camera: {
                clickMode: "around", // "around" | "above"
                around: { zoom: 18, pitch: 60, bearing: 45, speed: 0.8, curve: 1.25 },
                above: { zoom: 19.5, pitch: 0, bearing: 0, speed: 0.8 }
            },
            ui: {
                floorSelectedOpacity: 0.95,
                floorOthersOpacity: 0.05
            },
            buildingDefaults: {
                floorThickness: 1,
                floorGap: 5,
                colorPalette: ["#ff0000", "#00ff00", "#0000ff", "#ff00ff", "#00ffff", "#ffaa00"]
            },
            defaultFloorCount: 3 // 클릭 시 기본 생성 층 수
        };

        // 3) 유틸
        function autoFloorsArray(count, { floorThickness, floorGap, colorPalette }) {
            const arr = [];
            for (let i = 0; i < count; i++) {
                const base = i * (floorThickness + floorGap);
                const height = base + floorThickness;
                const color = colorPalette[i % colorPalette.length];
                arr.push({ level: i, name: `${i + 1}F`, base, height, color });
            }
            return arr;
        }

        function buildFloorsGeoJSON(coords, floorsSpec) {
            const features = floorsSpec.map(f => ({
                type: "Feature",
                properties: { level: f.level, name: f.name ?? `${f.level}F`, base: f.base, height: f.height, color: f.color },
                geometry: { type: "Polygon", coordinates: [coords] }
            }));
            return { type: "FeatureCollection", features };
        }

        function centroidOf(coords) {
            let sx = 0, sy = 0, n = coords.length - 1;
            for (let i = 0; i < n; i++) { sx += coords[i][0]; sy += coords[i][1]; }
            return [sx / n, sy / n];
        }

        // 4) 지도
        const map = new mapboxgl.Map({
            container: "map",
            style: CONFIG.map.style,
            center: CONFIG.map.center,
            zoom: CONFIG.map.zoom,
            pitch: 0,
            bearing: 0
        });
        map.addControl(new mapboxgl.NavigationControl({ visualizePitch: true }), "top-right");

        // 상태
        const buildingState = {}; // bid -> { coords, floorsSpec, floorLayerIds, sourceId }
        const replacedBuildingIds = new Set(); // 개선: 숨겨진 기본 건물의 ID를 관리
        let activeBuildingId = null;
        let activeLevel = null;
        let highlightedFeature = null; // 기본 3D 건물 하이라이트 state

        // 5) 레이어 구성
        map.on("load", () => {
            // 하늘
            map.addLayer({
                id: "sky",
                type: "sky",
                paint: {
                    "sky-type": "atmosphere", "sky-atmosphere-sun": [0.0, 0.0], "sky-atmosphere-sun-intensity": 15
                }
            });

            // 기본 3D 건물
            const labelLayerId = map.getStyle().layers.find(l => l.type === "symbol" && l.layout && l.layout["text-field"])?.id;
            map.addLayer({
                id: "mb-3d-buildings",
                type: "fill-extrusion",
                source: "composite",
                "source-layer": "building",
                minzoom: 15,
                filter: ["==", ["get", "extrude"], "true"], // 개선: 초기 필터 유지
                paint: {
                    "fill-extrusion-color": [
                        "case",
                        ["boolean", ["feature-state", "highlight"], false], "#FFD000",
                        "#aaaaaa"
                    ],
                    "fill-extrusion-height": [
                        "interpolate", ["linear"], ["zoom"],
                        15, 0,
                        15.05, ["coalesce", ["get", "height"], 10]
                    ],
                    "fill-extrusion-base": ["coalesce", ["get", "min_height"], 0],
                    "fill-extrusion-opacity": 0.9
                }
            }, labelLayerId);

            // 커서
            map.on("mousemove", "mb-3d-buildings", () => { map.getCanvas().style.cursor = "pointer"; });
            map.on("mouseleave", "mb-3d-buildings", () => { map.getCanvas().style.cursor = ""; });

            // 클릭: 기본 3D 건물의 외곽을 가져와 사용자 층 스택으로 전환(중첩 표시)
            map.on("click", "mb-3d-buildings", (e) => {
                const f = e.features && e.features[0];
                if (!f) return;

                // 하이라이트 토글
                if (highlightedFeature) map.setFeatureState(highlightedFeature, { highlight: false });
                highlightedFeature = { source: "composite", sourceLayer: "building", id: f.id };
                map.setFeatureState(highlightedFeature, { highlight: true });
                
                // 개선: 클릭된 건물을 필터링하여 숨김
                replacedBuildingIds.add(f.id);
                map.setFilter("mb-3d-buildings", ["!in", ["id"], ...Array.from(replacedBuildingIds)]);

                // 외곽 좌표 추출
                let ring;
                if (f.geometry.type === "Polygon") ring = f.geometry.coordinates[0];
                else if (f.geometry.type === "MultiPolygon") ring = f.geometry.coordinates[0][0];
                else return;

                const bid = `picked-${String(f.id)}`;
                const floorsSpec = autoFloorsArray(CONFIG.defaultFloorCount, CONFIG.buildingDefaults);

                // 기존 같은 bid가 있으면 제거 후 갱신
                removeFloorsFor(bid);

                buildingState[bid] = {
                    coords: ring,
                    floorsSpec,
                    floorLayerIds: [],
                    sourceId: `${bid}-floors`
                };

                showFloorsFor(bid);

                const c = centroidOf(ring);
                (CONFIG.camera.clickMode === "above") ? flyAbove(c) : flyAround(c);
            });

            map.on("click", (e) => {
                if (!activeBuildingId) return;
                const layers = buildingState[activeBuildingId]?.floorLayerIds ?? [];
                const hit = map.queryRenderedFeatures(e.point, { layers });
                if (hit.length === 0) {
                    activeLevel = null;
                    setFloorOpacities(activeBuildingId, null);
                }
            });

            map.flyTo({ center: CONFIG.map.center, zoom: CONFIG.map.zoom, speed: 0.6 });
        });

        // 6) 동작
        function showFloorsFor(bid) {
            const st = buildingState[bid];
            if (!st) return;

            if (!map.getSource(st.sourceId)) {
                map.addSource(st.sourceId, { type: "geojson", data: buildFloorsGeoJSON(st.coords, st.floorsSpec) });
            }

            st.floorsSpec.forEach(fl => {
                const layerId = `${bid}-floor-${fl.level}`;
                st.floorLayerIds.push(layerId);
                map.addLayer({
                    id: layerId,
                    type: "fill-extrusion",
                    source: st.sourceId,
                    filter: ["==", ["get", "level"], fl.level],
                    paint: {
                        "fill-extrusion-color": ["get", "color"],
                        "fill-extrusion-base": ["get", "base"],
                        "fill-extrusion-height": ["get", "height"],
                        "fill-extrusion-opacity": CONFIG.ui.floorSelectedOpacity
                    }
                });

                map.on("mouseenter", layerId, () => map.getCanvas().style.cursor = "pointer");
                map.on("mouseleave", layerId, () => map.getCanvas().style.cursor = "");

                map.on("click", layerId, () => {
                    activeBuildingId = bid;
                    activeLevel = fl.level;
                    setFloorOpacities(bid, fl.level);
                    flyTopDown(centroidOf(st.coords));
                });
            });

            activeBuildingId = bid;
            activeLevel = null;
        }

        function setFloorOpacities(bid, selectedLevelOrNull) {
            const st = buildingState[bid];
            if (!st) return;
            st.floorsSpec.forEach(fl => {
                const layerId = `${bid}-floor-${fl.level}`;
                const op = (selectedLevelOrNull === null)
                    ? CONFIG.ui.floorSelectedOpacity
                    : (fl.level === selectedLevelOrNull ? CONFIG.ui.floorSelectedOpacity : CONFIG.ui.floorOthersOpacity);
                if (map.getLayer(layerId)) map.setPaintProperty(layerId, "fill-extrusion-opacity", op);
            });
        }

        function flyAround(centerLngLat) {
            const c = CONFIG.camera.around;
            map.flyTo({ center: centerLngLat, zoom: c.zoom, pitch: c.pitch, bearing: c.bearing, speed: c.speed, curve: c.curve, essential: true });
        }

        function flyAbove(centerLngLat) {
            const c = CONFIG.camera.above;
            map.flyTo({ center: centerLngLat, zoom: c.zoom, pitch: c.pitch, bearing: c.bearing, speed: c.speed, essential: true });
        }

        function flyTopDown(centerLngLat) {
            map.flyTo({ center: centerLngLat, zoom: Math.max(CONFIG.camera.above.zoom, 19), pitch: 0, bearing: 0, speed: 0.6 });
        }

        function removeFloorsFor(bid) {
            const st = buildingState[bid];
            if (!st) return;
            st.floorLayerIds?.forEach(id => { if (map.getLayer(id)) map.removeLayer(id); });
            if (st.sourceId && map.getSource(st.sourceId)) map.removeSource(st.sourceId);
            delete buildingState[bid];
        }

        // 7) UI 동작 및 초기화
        document.getElementById("reset").addEventListener("click", () => {
            Object.keys(buildingState).forEach(removeFloorsFor);
            if (highlightedFeature) {
                map.setFeatureState(highlightedFeature, { highlight: false });
                highlightedFeature = null;
            }
            activeBuildingId = null;
            activeLevel = null;
            
            // 개선: 건물 필터 초기화
            replacedBuildingIds.clear();
            map.setFilter("mb-3d-buildings", ["==", ["get", "extrude"], "true"]);

            map.flyTo({ center: CONFIG.map.center, zoom: CONFIG.map.zoom, pitch: 0, bearing: 0, speed: 0.6 });
        });

        // 신규: 시점 변경 버튼 이벤트 리스너
        document.getElementById("fly-around-btn").addEventListener("click", () => {
            // 현재 선택된 건물이 있으면 그 건물의 중심으로, 없으면 현재 지도의 중심으로 설정
            const center = activeBuildingId ? centroidOf(buildingState[activeBuildingId].coords) : map.getCenter();
            flyAround(center);
        });

        document.getElementById("fly-above-btn").addEventListener("click", () => {
            // 현재 선택된 건물이 있으면 그 건물의 중심으로, 없으면 현재 지도의 중심으로 설정
            const center = activeBuildingId ? centroidOf(buildingState[activeBuildingId].coords) : map.getCenter();
            flyAbove(center);
        });

    </script>
</body>
</html>
```
<img width="829" height="602" alt="image" src="https://github.com/user-attachments/assets/8880f889-af27-4a7f-893c-4df27690b4c8" />

초기화 버튼 옆에 비스듬히 보기, 위에서 보기 추가
+ 수정할 점: 건물 눌렀을 때 노락색이 보이는 현상, 건물 누르고 다른 건물 눌러도 층이 보이는 현상