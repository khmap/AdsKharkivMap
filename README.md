<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Карта Харькова ADS — Мониторинг</title>

  <!-- Leaflet -->
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.9.4/dist/leaflet.css" />
  <script src="https://unpkg.com/leaflet@1.9.4/dist/leaflet.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/leaflet-rotatedmarker@0.2.0/leaflet.rotatedMarker.min.js"></script>

  <!-- Firebase Compat SDK (Realtime Database) -->
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
  <script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>

  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    html, body, #map { width: 100%; height: 100%; background: #1a1a1a; font-family: system-ui, -apple-system, sans-serif; }

    .uav-marker img {
      width: 100%;
      height: 100%;
      object-fit: contain;
      mix-blend-mode: multiply;
      pointer-events: none;
    }

    #topBar {
      position: fixed;
      top: 10px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 1000;
      background: rgba(15, 18, 22, 0.9);
      color: #fff;
      padding: 7px 14px;
      border-radius: 12px;
      font-size: 13px;
      font-weight: 600;
      display: flex;
      gap: 12px;
      align-items: center;
      border: 1px solid rgba(255,255,255,0.16);
      backdrop-filter: blur(6px);
      white-space: nowrap;
      box-shadow: 0 4px 16px rgba(0,0,0,0.4);
    }

    #regionSwitcher {
      position: fixed;
      top: 52px;
      left: 10px;
      z-index: 1000;
      display: flex;
      gap: 6px;
    }
    .reg-btn {
      background: rgba(15, 18, 22, 0.9);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.2);
      padding: 7px 10px;
      border-radius: 10px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
    }
    .reg-btn.active-view {
      border-color: #4caf50;
      color: #a5d6a7;
    }

    #adminToggleBtn {
      position: fixed;
      top: 52px;
      right: 10px;
      z-index: 1000;
      background: rgba(15, 18, 22, 0.9);
      color: #fff;
      border: 1px solid rgba(255,255,255,0.2);
      padding: 7px 12px;
      border-radius: 10px;
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
    }

    #adminPanel {
      display: none;
      position: fixed;
      top: 94px;
      right: 10px;
      width: 274px;
      z-index: 1001;
      background: rgba(18, 21, 26, 0.96);
      color: #fff;
      padding: 12px;
      border-radius: 14px;
      border: 1px solid rgba(255,255,255,0.22);
      box-shadow: 0 8px 24px rgba(0,0,0,0.55);
    }
    #adminPanel h4 { font-size: 14px; margin-bottom: 8px; color: #ff5252; }
    .btn-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 6px; margin-bottom: 8px; }
    .adm-btn {
      background: #2a303c;
      color: #fff;
      border: 1px solid rgba(255,255,255,0.15);
      padding: 8px 6px;
      border-radius: 8px;
      font-size: 12px;
      font-weight: 600;
      cursor: pointer;
      text-align: center;
    }
    .adm-btn.active { background: #d32f2f; border-color: #ff8a80; }
    .adm-btn.course-active { background: #1565c0; border-color: #82b1ff; }
    .adm-btn.preview-on { background: #1b5e20; border-color: #81c784; }
    .adm-btn.danger { background: #6e1414; }
    .rotate-row { display: flex; gap: 6px; margin-bottom: 8px; }
    .rotate-row button { flex: 1; }
    .hint { font-size: 11px; color: #aaa; line-height: 1.35; }

    #onlineBar {
      position: fixed;
      bottom: 14px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 1000;
      background: rgba(15, 18, 22, 0.92);
      color: #e0f7fa;
      padding: 7px 16px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
      display: flex;
      align-items: center;
      gap: 8px;
      border: 1px solid rgba(76, 175, 80, 0.45);
      box-shadow: 0 4px 16px rgba(0,0,0,0.45);
      white-space: nowrap;
    }
    .dot {
      width: 9px;
      height: 9px;
      border-radius: 50%;
      background: #00e676;
      box-shadow: 0 0 8px #00e676;
    }
  </style>
</head>
<body>

  <div id="topBar">
    <span>🎯 Целей: <b id="totalCount">0</b></span>
    <span>🕒 <b id="clock">--:--:--</b></span>
  </div>

  <div id="regionSwitcher">
    <button class="reg-btn" id="focusIzyum">📍 Изюм</button>
    <button class="reg-btn" id="focusRegion">🗺 Область</button>
    <button class="reg-btn" id="viewerPreviewBtn">👁 Вид зрителя</button>
  </div>

  <button id="adminToggleBtn">🔐 Админ</button>

  <div id="adminPanel">
    <h4>Панель администратора</h4>
    <div class="btn-grid">
      <button class="adm-btn" data-type="shahed">+ Шахед</button>
      <button class="adm-btn" data-type="jet_shahed">+ Реакт. Шахед</button>
      <button class="adm-btn" data-type="geran5">+ Герань-5</button>
      <button class="adm-btn danger" id="deleteSelectedBtn">🗑 Удалить цель</button>
    </div>
    <button class="adm-btn" id="setCourseBtn" style="width:100%; margin-bottom:8px;">🧭 Задать курс</button>
    <div class="rotate-row">
      <button class="adm-btn" id="rotLeftBtn">↺ -2°</button>
      <button class="adm-btn" id="rotRightBtn">↻ +2°</button>
      <button class="adm-btn" id="rotLeft15Btn">↺ -15°</button>
      <button class="adm-btn" id="rotRight15Btn">↻ +15°</button>
    </div>
    <button class="adm-btn danger" id="clearAllBtn" style="width:100%; margin-bottom:6px;">Очистить всю карту</button>
    <div class="hint" id="adminStatus">Выбери тип цели и нажми на карту, чтобы поставить её. Нажми на цель на карте, чтобы задать курс, крутить или удалить.</div>
  </div>

  <div id="map"></div>

  <div id="onlineBar">
    <span class="dot"></span>
    <span>Сейчас на карте: <b id="onlineCount">1</b> чел.</span>
  </div>

  <script>
    const firebaseConfig = {
      apiKey: "AIzaSyA_1FJ9SmLi1ldjgXJlV-Dfz-f6EfzkT4s",
      authDomain: "ads-kharkiv-map.firebaseapp.com",
      databaseURL: "https://ads-kharkiv-map-default-rtdb.europe-west1.firebasedatabase.app",
      projectId: "ads-kharkiv-map",
      storageBucket: "ads-kharkiv-map.firebasestorage.app",
      messagingSenderId: "704733405609",
      appId: "1:704733405609:web:b49e64e29597bc7974e4b8"
    };

    firebase.initializeApp(firebaseConfig);
    const db = firebase.database();

    const DEFAULT_SPEED_KMH = 140;

    const map = L.map('map', { zoomControl: false }).setView([49.21, 37.26], 10);

    L.tileLayer('https://{s}.google.com/vt/lyrs=p&x={x}&y={y}&z={z}', {
      maxZoom: 20,
      subdomains: ['mt0', 'mt1', 'mt2', 'mt3'],
      attribution: 'Google Terrain'
    }).addTo(map);

    document.getElementById('focusIzyum').addEventListener('click', () => {
      map.setView([49.21, 37.26], 10);
    });
    document.getElementById('focusRegion').addEventListener('click', () => {
      map.setView([49.85, 36.45], 8);
    });

    const ICONS = {
      shahed: {
        label: 'Шахед',
        url: 'https://res.cloudinary.com/hkaavwyt/image/upload/f_auto,q_auto/1000018220',
        size: 46
      },
      jet_shahed: {
        label: 'Реактивный Шахед',
        url: 'https://res.cloudinary.com/hkaavwyt/image/upload/f_auto,q_auto/1000018363',
        size: 50
      },
      geran5: {
        label: 'Герань-5',
        url: 'https://res.cloudinary.com/hkaavwyt/image/upload/f_auto,q_auto/1000018266',
        size: 52
      }
    };

    function createDivIcon(type) {
      const cfg = ICONS[type] || ICONS.shahed;
      return L.divIcon({
        className: 'uav-marker',
        html: `<img src="${cfg.url}" alt="${cfg.label}">`,
        iconSize: [cfg.size, cfg.size],
        iconAnchor: [cfg.size / 2, cfg.size / 2]
      });
    }

    function distanceKm(lat1, lng1, lat2, lng2) {
      const R = 6371;
      const toRad = d => (d * Math.PI) / 180;
      const dLat = toRad(lat2 - lat1);
      const dLng = toRad(lng2 - lng1);
      const a =
        Math.sin(dLat / 2) * Math.sin(dLat / 2) +
        Math.cos(toRad(lat1)) * Math.cos(toRad(lat2)) *
        Math.sin(dLng / 2) * Math.sin(dLng / 2);
      return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
    }

    function calcBearingDeg(lat1, lng1, lat2, lng2) {
      const toRad = d => (d * Math.PI) / 180;
      const y = Math.sin(toRad(lng2 - lng1)) * Math.cos(toRad(lat2));
      const x =
        Math.cos(toRad(lat1)) * Math.sin(toRad(lat2)) -
        Math.sin(toRad(lat1)) * Math.cos(toRad(lat2)) * Math.cos(toRad(lng2 - lng1));
      const deg = (Math.atan2(y, x) * 180) / Math.PI;
      return (deg + 360) % 360;
    }

    function computeCurrentState(data, now = Date.now()) {
      const route = data.route;
      if (!route || !route.speedKmh) {
        return {
          lat: data.lat,
          lng: data.lng,
          angle: data.angle || 0,
          moving: false
        };
      }

      const dist = distanceKm(route.fromLat, route.fromLng, route.toLat, route.toLng);
      if (dist < 0.02) {
        return {
          lat: route.toLat,
          lng: route.toLng,
          angle: data.angle || 0,
          moving: false
        };
      }

      const durationMs = (dist / route.speedKmh) * 3600 * 1000;
      const elapsed = Math.max(0, now - route.startedAt);
      const t = Math.min(1, elapsed / durationMs);

      const lat = route.fromLat + (route.toLat - route.fromLat) * t;
      const lng = route.fromLng + (route.toLng - route.fromLng) * t;
      const angle = calcBearingDeg(route.fromLat, route.fromLng, route.toLat, route.toLng);

      return {
        lat,
        lng,
        angle,
        moving: t < 1
      };
    }

    const targetsRef = db.ref('targets');
    const targetsData = {};
    const markersMap = {};
    const routeLinesMap = {};

    let isAdmin = false;
    let viewerPreview = false;
    let pendingAddType = null;
    let settingCourseMode = false;
    let selectedTargetId = null;

    const setCourseBtn = document.getElementById('setCourseBtn');

    function resetCourseMode() {
      settingCourseMode = false;
      setCourseBtn.classList.remove('course-active');
    }

    function resetAddMode() {
      pendingAddType = null;
      document.querySelectorAll('.adm-btn[data-type]').forEach(b => b.classList.remove('active'));
    }

    function canEditMap() {
      return isAdmin && !viewerPreview;
    }

    function updateTotalCounter() {
      document.getElementById('totalCount').textContent = Object.keys(markersMap).length;
    }

    function updateRouteLine(id, data, curLat, curLng) {
      if (routeLinesMap[id]) {
        map.removeLayer(routeLinesMap[id]);
        delete routeLinesMap[id];
      }
      if (data && data.route) {
        const dist = distanceKm(curLat, curLng, data.route.toLat, data.route.toLng);
        if (dist > 0.05) {
          routeLinesMap[id] = L.polyline(
            [[curLat, curLng], [data.route.toLat, data.route.toLng]],
            { color: '#ff3b30', weight: 2.5, dashArray: '6, 5', opacity: 0.9 }
          ).addTo(map);
        }
      }
    }

    function renderTargetAtNow(id, now = Date.now()) {
      const data = targetsData[id];
      const marker = markersMap[id];
      if (!data || !marker) return;

      const st = computeCurrentState(data, now);
      marker.setLatLng([st.lat, st.lng]);
      marker.setRotationAngle(Math.round(st.angle));
      marker.setTooltipContent((ICONS[data.type]?.label || 'Цель') + ` (${Math.round(st.angle)}°)`);
      updateRouteLine(id, data, st.lat, st.lng);
    }

    targetsRef.on('child_added', (snapshot) => {
      const id = snapshot.key;
      const data = snapshot.val();
      if (!data) return;

      targetsData[id] = data;
      const st = computeCurrentState(data);

      const marker = L.marker([st.lat, st.lng], {
        icon: createDivIcon(data.type),
        rotationAngle: Math.round(st.angle),
        rotationOrigin: 'center center',
        draggable: canEditMap()
      }).addTo(map);

      marker.bindTooltip((ICONS[data.type]?.label || 'Цель') + ` (${Math.round(st.angle)}°)`, {
        direction: 'top',
        offset: [0, -20]
      });

      marker.on('click', (e) => {
        L.DomEvent.stopPropagation(e);
        if (!canEditMap()) return;
        selectedTargetId = id;
        document.getElementById('adminStatus').textContent =
          `Выбрана цель: ${ICONS[data.type]?.label || data.type} (${Math.round(st.angle)}°). Нажми «Задать курс» или крути.`;
      });

      marker.on('dragend', (e) => {
        if (!canEditMap()) return;
        const pos = e.target.getLatLng();
        targetsRef.child(id).update({
          lat: pos.lat,
          lng: pos.lng,
          route: null
        });
      });

      markersMap[id] = marker;
      updateRouteLine(id, data, st.lat, st.lng);
      updateTotalCounter();
    });

    targetsRef.on('child_changed', (snapshot) => {
      const id = snapshot.key;
      const data = snapshot.val();
      if (!data || !markersMap[id]) return;

      targetsData[id] = data;
      renderTargetAtNow(id);
    });

    targetsRef.on('child_removed', (snapshot) => {
      const id = snapshot.key;
      delete targetsData[id];
      if (routeLinesMap[id]) {
        map.removeLayer(routeLinesMap[id]);
        delete routeLinesMap[id];
      }
      if (markersMap[id]) {
        map.removeLayer(markersMap[id]);
        delete markersMap[id];
        if (selectedTargetId === id) {
          selectedTargetId = null;
          resetCourseMode();
        }
        updateTotalCounter();
      }
    });

    setInterval(() => {
      const now = Date.now();
      Object.keys(markersMap).forEach(id => {
        if (targetsData[id]?.route) {
          renderTargetAtNow(id, now);
        }
      });
    }, 500);

    const ADMIN_PASS = '1665429';
    const adminToggleBtn = document.getElementById('adminToggleBtn');
    const adminPanel = document.getElementById('adminPanel');
    const viewerPreviewBtn = document.getElementById('viewerPreviewBtn');

    function syncDraggingState() {
      Object.values(markersMap).forEach(m => {
        if (!m.dragging) return;
        if (canEditMap()) m.dragging.enable();
        else m.dragging.disable();
      });
    }

    viewerPreviewBtn.addEventListener('click', () => {
      viewerPreview = !viewerPreview;
      if (viewerPreview) {
        resetAddMode();
        resetCourseMode();
        adminPanel.style.display = 'none';
        viewerPreviewBtn.classList.add('active-view');
        viewerPreviewBtn.textContent = '👁 Просмотр (вкл)';
      } else {
        viewerPreviewBtn.classList.remove('active-view');
        viewerPreviewBtn.textContent = '👁 Вид зрителя';
        if (isAdmin) adminPanel.style.display = 'block';
      }
      syncDraggingState();
    });

    adminToggleBtn.addEventListener('click', () => {
      if (!isAdmin) {
        const entered = prompt('Введите пароль администратора:');
        if (entered !== ADMIN_PASS) {
          alert('Неверный пароль');
          return;
        }
        isAdmin = true;
        viewerPreview = false;
        viewerPreviewBtn.classList.remove('active-view');
        viewerPreviewBtn.textContent = '👁 Вид зрителя';
        adminToggleBtn.textContent = '🔓 Админ (вкл)';
        adminPanel.style.display = 'block';
        syncDraggingState();
      } else {
        if (viewerPreview) {
          viewerPreview = false;
          viewerPreviewBtn.classList.remove('active-view');
          viewerPreviewBtn.textContent = '👁 Вид зрителя';
          adminPanel.style.display = 'block';
          syncDraggingState();
        } else {
          adminPanel.style.display = adminPanel.style.display === 'none' ? 'block' : 'none';
        }
      }
    });

    document.querySelectorAll('.adm-btn[data-type]').forEach(btn => {
      btn.addEventListener('click', () => {
        if (!canEditMap()) return;
        resetCourseMode();
        if (pendingAddType === btn.dataset.type) {
          resetAddMode();
          document.getElementById('adminStatus').textContent = 'Режим добавления выключен.';
        } else {
          resetAddMode();
          pendingAddType = btn.dataset.type;
          btn.classList.add('active');
          document.getElementById('adminStatus').textContent =
            `Кликни по карте, чтобы поставить: ${ICONS[pendingAddType].label}`;
        }
      });
    });

    setCourseBtn.addEventListener('click', () => {
      if (!canEditMap()) return;
      if (!selectedTargetId || !markersMap[selectedTargetId]) {
        alert('Сначала нажми на цель на карте');
        return;
      }
      resetAddMode();
      settingCourseMode = !settingCourseMode;
      setCourseBtn.classList.toggle('course-active', settingCourseMode);
      document.getElementById('adminStatus').textContent = settingCourseMode
        ? 'Нажми на карту в точку, куда должна лететь цель.'
        : 'Режим задания курса выключен.';
    });

    map.on('click', (e) => {
      if (!canEditMap()) return;

      if (settingCourseMode && selectedTargetId && targetsData[selectedTargetId]) {
        const st = computeCurrentState(targetsData[selectedTargetId]);
        const newAngle = Math.round(calcBearingDeg(st.lat, st.lng, e.latlng.lat, e.latlng.lng));

        targetsRef.child(selectedTargetId).update({
          lat: st.lat,
          lng: st.lng,
          angle: newAngle,
          route: {
            fromLat: st.lat,
            fromLng: st.lng,
            toLat: e.latlng.lat,
            toLng: e.latlng.lng,
            speedKmh: DEFAULT_SPEED_KMH,
            startedAt: Date.now()
          }
        });

        resetCourseMode();
        document.getElementById('adminStatus').textContent = `Курс задан (${newAngle}°). Цель летит к точке.`;
        return;
      }

      if (!pendingAddType) return;
      const newRef = targetsRef.push();
      newRef.set({
        type: pendingAddType,
        lat: e.latlng.lat,
        lng: e.latlng.lng,
        angle: 0,
        route: null,
        createdAt: Date.now()
      });
      selectedTargetId = newRef.key;
    });

    function rotateSelected(delta) {
      if (!canEditMap() || !selectedTargetId || !markersMap[selectedTargetId] || !targetsData[selectedTargetId]) {
        alert('Сначала нажми на цель на карте');
        return;
      }
      const st = computeCurrentState(targetsData[selectedTargetId]);
      const next = (Math.round(st.angle) + delta + 360) % 360;
      targetsRef.child(selectedTargetId).update({
        lat: st.lat,
        lng: st.lng,
        angle: next,
        route: null
      });
    }

    document.getElementById('rotLeftBtn').addEventListener('click', () => rotateSelected(-2));
    document.getElementById('rotRightBtn').addEventListener('click', () => rotateSelected(2));
    document.getElementById('rotLeft15Btn').addEventListener('click', () => rotateSelected(-15));
    document.getElementById('rotRight15Btn').addEventListener('click', () => rotateSelected(15));

    document.getElementById('deleteSelectedBtn').addEventListener('click', () => {
      if (!canEditMap() || !selectedTargetId) {
        alert('Сначала нажми на цель на карте');
        return;
      }
      targetsRef.child(selectedTargetId).remove();
    });

    document.getElementById('clearAllBtn').addEventListener('click', () => {
      if (!canEditMap()) return;
      if (confirm('Удалить все цели с карты у всех пользователей?')) {
        targetsRef.remove();
      }
    });

    const presenceRef = db.ref('presence');
    const connectedRef = db.ref('.info/connected');

    connectedRef.on('value', (snap) => {
      if (snap.val() === true) {
        const mySession = presenceRef.push();
        mySession.onDisconnect().remove();
        mySession.set(true);
      }
    });

    presenceRef.on('value', (snap) => {
      const count = snap.numChildren();
      document.getElementById('onlineCount').textCo
