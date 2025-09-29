```html
<!doctype html>
<html lang="ko">
<head>
    <meta charset="utf-8" />
    <title>Mapbox 기본 3D 건물 + 층 스택 PoC (건물 위 증축)</title>
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <link href="https://api.mapbox.com/mapbox-gl-js/v3.6.0/mapbox-gl.css" rel="stylesheet" />
    <style>
        html, body, #map { height: 100%; margin: 0; }
        .ml-control { position: absolute; top: 10px; left: 10px; z-index: 10; background: rgba(255, 255, 255, .9); border-radius: 12px; padding: 8px 10px; box-shadow: 0 4px 16px rgba(0, 0, 0, .12); font: 14px/1.2 -apple-system, BlinkMacSystemFont, Segoe UI, Roboto, Helvetica, Arial; display: flex; gap: 6px; align-items: center; }
        .ml-btn { border: 0; padding: 6px 10px; border-radius: 10px; cursor: pointer; }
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
            map: { center: [126.95336, 37.34524], zoom: 17.5, style: "mapbox://styles/mapbox/streets-v12" },
            camera: { clickMode: "around", around: { zoom: 19, pitch: 75, bearing: 45, speed: 0.8, curve: 1.25 }, above: { zoom: 19.5, pitch: 0, bearing: 0, speed: 0.8 } },
            ui: { floorSelectedOpacity: 0.95, floorOthersOpacity: 0.05 },
            buildingDefaults: { floorThickness: 1, floorGap: 5, colorPalette: ["#ff0000", "#00ff00", "#0000ff", "#ff00ff", "#00ffff", "#ffaa00", "#a354ff"] },
            defaultFloorCount: 3
        };
        const BUILDING_DATA = { '834838439': { name: "이공관", floorCount: 4 } };
        
        // --- 🔽 1. autoFloorsArray 함수를 수정하여 '시작 높이'를 받도록 합니다. ---
        function autoFloorsArray(count, { floorThickness, floorGap, colorPalette }, startHeight = 0) {
            const arr = [];
            for (let i = 0; i < count; i++) {
                // 시작 높이(startHeight) 위로 층을 쌓습니다.
                const base = startHeight + (i * (floorThickness + floorGap));
                const height = base + floorThickness;
                const color = colorPalette[i % colorPalette.length];
                arr.push({ level: i, name: `${i + 1}F`, base, height, color });
            }
            return arr;
        }
        // --- 🔼 ---

        function buildFloorsGeoJSON(coords, floorsSpec) {
            const features = floorsSpec.map(f => ({
                type: "Feature", properties: { level: f.level, name: f.name ?? `${f.level}F`, base: f.base, height: f.height, color: f.color }, geometry: { type: "Polygon", coordinates: [coords] }
            }));
            return { type: "FeatureCollection", features };
        }
        function centroidOf(coords) {
            let sx = 0, sy = 0, n = coords.length - 1;
            for (let i = 0; i < n; i++) { sx += coords[i][0]; sy += coords[i][1]; }
            return [sx / n, sy / n];
        }

        const map = new mapboxgl.Map({
            container: "map", style: CONFIG.map.style, center: CONFIG.map.center, zoom: CONFIG.map.zoom, pitch: 0, bearing: 0
        });
        map.addControl(new mapboxgl.NavigationControl({ visualizePitch: true }), "top-right");

        const buildingState = {};
        let activeBuildingId = null;
        let activeLevel = null;

        map.on("load", () => {
            map.addLayer({ id: "sky", type: "sky", paint: { "sky-type": "atmosphere", "sky-atmosphere-sun": [0.0, 0.0], "sky-atmosphere-sun-intensity": 15 } });

            const labelLayerId = map.getStyle().layers.find(l => l.type === "symbol" && l.layout && l.layout["text-field"])?.id;
            map.addLayer({
                id: "mb-3d-buildings", type: "fill-extrusion", source: "composite", "source-layer": "building", minzoom: 15, filter: ["==", ["get", "extrude"], "true"],
                paint: {
                    "fill-extrusion-color": "#aaaaaa",
                    "fill-extrusion-height": ["interpolate", ["linear"], ["zoom"], 15, 0, 15.05, ["coalesce", ["get", "height"], 10]],
                    "fill-extrusion-base": ["coalesce", ["get", "min_height"], 0],
                    "fill-extrusion-opacity": 0.9
                }
            }, labelLayerId);

            map.on("mousemove", "mb-3d-buildings", () => { map.getCanvas().style.cursor = "pointer"; });
            map.on("mouseleave", "mb-3d-buildings", () => { map.getCanvas().style.cursor = ""; });

            // --- 🔽 2. 클릭 이벤트 로직을 대폭 수정했습니다. ---
            map.on("click", "mb-3d-buildings", (e) => {
                const f = e.features && e.features[0];
                if (!f) return;
                
                // 이전에 생성된 층이 있다면 제거
                if (activeBuildingId) {
                    removeFloorsFor(activeBuildingId);
                }

                const clickedId = f.id;
                const customData = BUILDING_DATA[clickedId];
                const floorCount = customData ? customData.floorCount : CONFIG.defaultFloorCount;

                // 클릭된 건물의 높이를 가져옵니다. (없으면 기본값 10)
                const buildingHeight = f.properties.height || 10;

                // 더 이상 기존 건물을 숨기거나 투명하게 만들지 않습니다.

                let ring;
                if (f.geometry.type === "Polygon") ring = f.geometry.coordinates[0];
                else if (f.geometry.type === "MultiPolygon") ring = f.geometry.coordinates[0][0];
                else return;

                const bid = `picked-${String(clickedId)}`;
                // 층 생성 함수에 '건물 높이'를 전달합니다.
                const floorsSpec = autoFloorsArray(floorCount, CONFIG.buildingDefaults, buildingHeight);

                buildingState[bid] = { coords: ring, floorsSpec, floorLayerIds: [], sourceId: `${bid}-floors` };
                showFloorsFor(bid);
                
                const c = centroidOf(ring);
                (CONFIG.camera.clickMode === "above") ? flyAbove(c) : flyAround(c);
            });
            // --- 🔼 ---

            map.on("click", (e) => {

                console.log('클릭한 건물의 고유 ID:', f.id);   ///////////////////////////////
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

        // 6) 동작 (이하 변경 없음)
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
                    id: layerId, type: "fill-extrusion", source: st.sourceId, filter: ["==", ["get", "level"], fl.level],
                    paint: { "fill-extrusion-color": ["get", "color"], "fill-extrusion-base": ["get", "base"], "fill-extrusion-height": ["get", "height"], "fill-extrusion-opacity": CONFIG.ui.floorSelectedOpacity }
                });
                map.on("mouseenter", layerId, () => map.getCanvas().style.cursor = "pointer");
                map.on("mouseleave", layerId, () => map.getCanvas().style.cursor = "");
                map.on("click", layerId, () => {
                    activeBuildingId = bid; activeLevel = fl.level; setFloorOpacities(bid, fl.level); flyTopDown(centroidOf(st.coords));
                });
            });
            activeBuildingId = bid; activeLevel = null;
        }
        function setFloorOpacities(bid, selectedLevelOrNull) {
            const st = buildingState[bid];
            if (!st) return;
            st.floorsSpec.forEach(fl => {
                const layerId = `${bid}-floor-${fl.level}`;
                const op = (selectedLevelOrNull === null) ? CONFIG.ui.floorSelectedOpacity : (fl.level === selectedLevelOrNull ? CONFIG.ui.floorSelectedOpacity : CONFIG.ui.floorOthersOpacity);
                if (map.getLayer(layerId)) map.setPaintProperty(layerId, "fill-extrusion-opacity", op);
            });
        }
        function flyAround(centerLngLat) { const c = CONFIG.camera.around; map.flyTo({ center: centerLngLat, zoom: c.zoom, pitch: c.pitch, bearing: c.bearing, speed: c.speed, curve: c.curve, essential: true }); }
        function flyAbove(centerLngLat) { const c = CONFIG.camera.above; map.flyTo({ center: centerLngLat, zoom: c.zoom, pitch: c.pitch, bearing: c.bearing, speed: c.speed, essential: true }); }
        function flyTopDown(centerLngLat) { map.flyTo({ center: centerLngLat, zoom: Math.max(CONFIG.camera.above.zoom, 19), pitch: 0, bearing: 0, speed: 0.6 }); }
        function removeFloorsFor(bid) {
            const st = buildingState[bid];
            if (!st) return;
            st.floorLayerIds?.forEach(id => { if (map.getLayer(id)) map.removeLayer(id); });
            if (st.sourceId && map.getSource(st.sourceId)) map.removeSource(st.sourceId);
            delete buildingState[bid];
            activeBuildingId = null;
        }

        // --- 🔽 3. 초기화 버튼 로직을 단순화했습니다. ---
        document.getElementById("reset").addEventListener("click", () => {
            Object.keys(buildingState).forEach(removeFloorsFor);
            map.flyTo({ center: CONFIG.map.center, zoom: CONFIG.map.zoom, pitch: 0, bearing: 0, speed: 0.6 });
        });
        // --- 🔼 ---

        document.getElementById("fly-around-btn").addEventListener("click", () => {
            const center = activeBuildingId ? centroidOf(buildingState[activeBuildingId].coords) : map.getCenter();
            flyAround(center);
        });

        document.getElementById("fly-above-btn").addEventListener("click", () => {
            const center = activeBuildingId ? centroidOf(buildingState[activeBuildingId].coords) : map.getCenter();
            flyAbove(center);
        });
    </script>
</body>
</html>
```


1.건물 수정을 위한 고유id 번호입니다. 고유번호를 알면 지속적으로 해당 건물에 수정사항이 적용될수 있을 것 같습니다.
-> id 확인할수 있는 코드는 넣어놔서 보고 싶으시면 파일 실행시키고 도구창에 console에서 확인 할 수 있습니다.
채플관: 834838407
본관: 834838417
대학원관: 834838430
대학원관통로: 834838432
디자인관:834838431
환경친화연구동: 834838433
음악관: 834838436
학생회관:834838440
신학관: 834838442
종합관:  834838443
영상비전과: 834838438
이공관 고유식별 ID: 834838439


2. 클릭했을때 해당 건물이 지속적으로 투명화가 안되서 차라리 건물위에 layer를 배치하게 했습니다.

3. 다른건물 클릭시 이전에 클릭되어서 활성화된 건물을 비활성화 처리.

4. 임시로 이공관층에 layer 층을 추가 했습니다. 각건물의 정확학 층수를 확인하면 적용 가능할것 같습니다.

적용시키려고 했던걸 먼저들 하셔서 중복되는게 많네여 ㅠㅠ

