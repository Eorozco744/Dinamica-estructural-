# Dinamica-estructural-
ejercicio para un 1 grado de libertad
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Simulador 3D de Dinámica Estructural — 1GDL</title>
  <!-- Librerías estables vía CDN para GitHub Pages -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/three@0.128.0/examples/js/controls/OrbitControls.js"></script>
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.1/dist/chart.umd.min.js"></script>
  <style>
    :root {
      --bg-dark: #0f172a;
      --bg-panel: #1e293b;
      --bg-card: #0b1220;
      --border: #334155;
      --accent: #38bdf8;
      --accent-hover: #0284c7;
      --emerald: #10b981;
      --amber: #f59e0b;
      --rose: #f43f5e;
      --text-main: #f1f5f9;
      --text-muted: #94a3b8;
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }

    body {
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      background-color: var(--bg-dark);
      color: var(--text-main);
      line-height: 1.5;
    }

    header {
      background: linear-gradient(90deg, #0f172a 0%, #1e293b 100%);
      border-bottom: 1px solid var(--border);
      padding: 14px 24px;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      align-items: center;
      gap: 12px;
    }

    .brand h1 {
      font-size: 1.25rem;
      font-weight: 700;
      color: var(--accent);
      letter-spacing: 0.3px;
    }

    .brand p {
      font-size: 0.82rem;
      color: var(--text-muted);
    }

    .presets {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .btn-preset {
      background: #1e293b;
      color: var(--text-main);
      border: 1px solid var(--border);
      padding: 6px 11px;
      border-radius: 6px;
      font-size: 0.78rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .btn-preset:hover {
      background: var(--accent);
      color: #0f172a;
      border-color: var(--accent);
      font-weight: 600;
    }

    .main-grid {
      display: grid;
      grid-template-columns: 360px 1fr;
      gap: 16px;
      padding: 16px;
      max-width: 1650px;
      margin: 0 auto;
    }

    @media (max-width: 1050px) {
      .main-grid { grid-template-columns: 1fr; }
    }

    .panel {
      background: var(--bg-panel);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 16px;
    }

    .panel h2 {
      font-size: 0.95rem;
      text-transform: uppercase;
      letter-spacing: 0.6px;
      color: var(--accent);
      border-bottom: 1px solid var(--border);
      padding-bottom: 8px;
      margin-bottom: 14px;
    }

    .form-group {
      margin-bottom: 12px;
    }

    .form-group label {
      display: block;
      font-size: 0.8rem;
      color: var(--text-muted);
      margin-bottom: 4px;
    }

    .form-row {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 10px;
    }

    input, select {
      width: 100%;
      background: var(--bg-card);
      border: 1px solid var(--border);
      color: var(--text-main);
      padding: 8px 10px;
      border-radius: 6px;
      font-size: 0.88rem;
    }

    input:focus, select:focus {
      outline: none;
      border-color: var(--accent);
    }

    .btn-primary {
      width: 100%;
      background: var(--accent);
      color: #0f172a;
      font-weight: 700;
      border: none;
      padding: 10px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 0.92rem;
      margin-top: 6px;
      transition: background 0.2s;
    }

    .btn-primary:hover { background: var(--accent-hover); color: #fff; }

    .right-column {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .visual-grid {
      display: grid;
      grid-template-columns: 1.1fr 1fr;
      gap: 16px;
    }

    @media (max-width: 1280px) {
      .visual-grid { grid-template-columns: 1fr; }
    }

    #canvas3d-container {
      width: 100%;
      height: 360px;
      background: #060b14;
      border-radius: 8px;
      border: 1px solid var(--border);
      position: relative;
      overflow: hidden;
    }

    .controls-3d {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-top: 10px;
      align-items: center;
    }

    .btn-ctrl {
      background: var(--bg-card);
      border: 1px solid var(--border);
      color: var(--text-main);
      padding: 6px 12px;
      border-radius: 6px;
      font-size: 0.8rem;
      cursor: pointer;
    }

    .btn-ctrl.active {
      background: var(--emerald);
      color: #06281e;
      border-color: var(--emerald);
      font-weight: 600;
    }

    .time-badge {
      margin-left: auto;
      font-family: monospace;
      font-size: 0.85rem;
      background: var(--bg-card);
      padding: 5px 10px;
      border-radius: 6px;
      border: 1px solid var(--border);
      color: var(--amber);
    }

    .charts-stack {
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .chart-box {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 10px;
      height: 195px;
    }

    .steps-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(310px, 1fr));
      gap: 12px;
    }

    .step-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-left: 4px solid var(--accent);
      border-radius: 6px;
      padding: 12px;
    }

    .step-card.amort { border-left-color: var(--amber); }
    .step-card.carac { border-left-color: var(--emerald); }
    .step-card.resp { border-left-color: var(--rose); }

    .step-card h3 {
      font-size: 0.85rem;
      color: var(--text-main);
      margin-bottom: 6px;
    }

    .formula {
      font-family: 'Cambria Math', 'Times New Roman', serif;
      background: #131c31;
      padding: 6px 9px;
      border-radius: 4px;
      font-size: 0.88rem;
      color: #7dd3fc;
      margin: 6px 0;
      overflow-x: auto;
    }

    .step-detail {
      font-size: 0.82rem;
      color: #cbd5e1;
    }

    .step-detail strong { color: #fff; }
  </style>
</head>
<body>

<header>
  <div class="brand">
    <h1>Dinámica Estructural 1GDL — Simulador 3D Interactivo</h1>
    <p>Análisis paso a paso, ecuación característica, respuesta temporal y animación 3D (Traslación u y Rotación θ)</p>
  </div>
  <div class="presets">
    <button class="btn-preset" onclick="cargarEjemplo('cuaderno')">Ej. Cuaderno (T=1.2s)</button>
    <button class="btn-preset" onclick="cargarEjemplo('clase05')">Clase f=0.5 Hz</button>
    <button class="btn-preset" onclick="cargarEjemplo('clase03')">Clase f=0.3 Hz</button>
    <button class="btn-preset" onclick="cargarEjemplo('resonancia')">Resonancia Pura</button>
    <button class="btn-preset" onclick="cargarEjemplo('rotacion')">1GDL Rotación θ(t)</button>
  </div>
</header>

<div class="main-grid">
  <!-- PANEL IZQUIERDO: PARÁMETROS -->
  <aside class="panel">
    <h2>1. Parámetros del Sistema</h2>

    <div class="form-group">
      <label>Tipo de Grado de Libertad (1GDL)</label>
      <select id="modo" onchange="actualizarEtiquetas()">
        <option value="traslacion">Traslación Lateral u(t) — Pórtico</option>
        <option value="rotacion">Rotación Angular θ(t) — Oscilador Rotacional</option>
      </select>
    </div>

    <div class="form-group">
      <label>Dato Base Conocido</label>
      <select id="tipoDatoBase" onchange="actualizarCamposBase()">
        <option value="T">Período Natural T_n (s)</option>
        <option value="f">Frecuencia Cíclica f_n (Hz)</option>
        <option value="w">Frecuencia Circular ω_n (rad/s)</option>
        <option value="mk">Masa / Inercia y Rigidez (m, k)</option>
      </select>
    </div>

    <div class="form-group" id="grupoValorBase">
      <label id="lblValorBase">Período Natural T_n [s]</label>
      <input type="number" id="valorBase" step="any" value="1.2" />
    </div>

    <div class="form-row">
      <div class="form-group">
        <label id="lblInercia">Masa m [kg] (opcional)</label>
        <input type="number" id="inercia" step="any" value="1000" />
      </div>
      <div class="form-group">
        <label id="lblRigidez">Rigidez k [N/m]</label>
        <input type="number" id="rigidez" step="any" value="27415.57" />
      </div>
    </div>

    <h2>2. Amortiguamiento</h2>
    <div class="form-row">
      <div class="form-group">
        <label>Ingresar mediante:</label>
        <select id="tipoAmort" onchange="actualizarCamposAmort()">
          <option value="zeta">Razón ζ (ej. 0.05 = 5%)</option>
          <option value="c">Coeficiente c</option>
        </select>
      </div>
      <div class="form-group">
        <label id="lblAmort">Razón ζ [adim.]</label>
        <input type="number" id="valorAmort" step="any" value="0.05" />
      </div>
    </div>

    <h2>3. Condiciones Iniciales y Carga</h2>
    <div class="form-row">
      <div class="form-group">
        <label id="lblQ0">Desplaz. inicial u₀ [m]</label>
        <input type="number" id="q0" step="any" value="0.08" />
      </div>
      <div class="form-group">
        <label id="lblQd0">Velocidad inicial u'₀ [m/s]</label>
        <input type="number" id="qd0" step="any" value="0.0" />
      </div>
    </div>

    <div class="form-row">
      <div class="form-group">
        <label id="lblF0">Amplitud Fuerza F₀ [N] (0=Libre)</label>
        <input type="number" id="f0" step="any" value="0" />
      </div>
      <div class="form-group">
        <label>Frec. Excitación ω_f [rad/s]</label>
        <input type="number" id="wf" step="any" value="0" />
      </div>
    </div>

    <div class="form-group">
      <label>Tiempo Total de Simulación t_max [s]</label>
      <input type="number" id="tmax" step="any" value="10" />
    </div>

    <button class="btn-primary" onclick="calcularYSimular()">Calcular y Animar en 3D</button>
  </aside>

  <!-- COLUMNA DERECHA: 3D, GRÁFICAS Y PROCEDIMIENTO -->
  <main class="right-column">
    <div class="visual-grid">
      <!-- VISOR 3D -->
      <section class="panel">
        <h2>Modelo Estructural 3D Interactivo (Arrastra para rotar)</h2>
        <div id="canvas3d-container"></div>
        <div class="controls-3d">
          <button class="btn-ctrl active" id="btnPlay" onclick="togglePlay()">⏸ Pausar</button>
          <button class="btn-ctrl" onclick="reiniciarAnimacion()">↺ Reiniciar t=0</button>
          <button class="btn-ctrl" id="btnAutoRot" onclick="toggleAutoRotate()">🔄 Auto-Rotar 3D</button>
          <span class="time-badge" id="hudTiempo">t = 0.00 s | u = 0.000 m</span>
        </div>
      </section>

      <!-- GRÁFICAS 2D -->
      <section class="panel">
        <h2>Respuesta Dinámica y Espacio de Fase</h2>
        <div class="charts-stack">
          <div class="chart-box"><canvas id="chartTiempo"></canvas></div>
          <div class="chart-box"><canvas id="chartFase"></canvas></div>
        </div>
      </section>
    </div>

    <!-- MEMORIA DE CÁLCULO PASO A PASO -->
    <section class="panel">
      <h2>Memoria de Cálculo Paso a Paso y Ecuaciones</h2>
      <div class="steps-grid" id="contenedorPasos"></div>
    </section>
  </main>
</div>

<script>
  // =========================================================================
  // VARIABLES GLOBALES DE SIMULACIÓN Y THREE.JS
  // =========================================================================
  let simData = {
    t: [], q: [], qd: [],
    modo: 'traslacion',
    tmax: 10,
    dt: 0.01
  };
  let animTime = 0;
  let isPlaying = true;
  let lastFrameMs = performance.now();

  let scene, camera, renderer, controls;
  let estructuraGrupo, losaMesh, colIzq, colDer, masaRotMesh, resorteLine;
  let chartTiempo = null, chartFase = null;

  // =========================================================================
  // INICIALIZACIÓN DEL ESCENARIO 3D (THREE.JS)
  // =========================================================================
  function init3D() {
    const container = document.getElementById('canvas3d-container');
    scene = new THREE.Scene();
    scene.background = new THREE.Color(0x060b14);

    camera = new THREE.PerspectiveCamera(45, container.clientWidth / container.clientHeight, 0.1, 100);
    camera.position.set(5.5, 4.2, 6.8);

    renderer = new THREE.WebGLRenderer({ antialias: true });
    renderer.setSize(container.clientWidth, container.clientHeight);
    renderer.setPixelRatio(window.devicePixelRatio);
    container.appendChild(renderer.domElement);

    controls = new THREE.OrbitControls(camera, renderer.domElement);
    controls.enableDamping = true;
    controls.target.set(0, 1.5, 0);

    // Iluminación
    const ambLight = new THREE.AmbientLight(0xffffff, 0.55);
    scene.add(ambLight);
    const dirLight = new THREE.DirectionalLight(0xffffff, 0.9);
    dirLight.position.set(6, 10, 7);
    scene.add(dirLight);

    // Rejilla de base
    const grid = new THREE.GridHelper(10, 20, 0x334155, 0x1e293b);
    scene.add(grid);

    // Base de cimentación
    const baseGeo = new THREE.BoxGeometry(3.6, 0.25, 2.2);
    const baseMat = new THREE.MeshStandardMaterial({ color: 0x334155, roughness: 0.7 });
    const baseMesh = new THREE.Mesh(baseGeo, baseMat);
    baseMesh.position.y = 0.125;
    scene.add(baseMesh);

    estructuraGrupo = new THREE.Group();
    scene.add(estructuraGrupo);

    // Columnas flexibles (para modo traslación)
    const colGeo = new THREE.CylinderGeometry(0.08, 0.08, 2.8, 16);
    const colMat = new THREE.MeshStandardMaterial({ color: 0x38bdf8, metalness: 0.3, roughness: 0.4 });
    colIzq = new THREE.Mesh(colGeo, colMat);
    colDer = new THREE.Mesh(colGeo, colMat);
    colIzq.position.set(-1.2, 1.65, 0);
    colDer.position.set(1.2, 1.65, 0);
    estructuraGrupo.add(colIzq, colDer);

    // Losa superior concentrada (masa m)
    const losaGeo = new THREE.BoxGeometry(3.0, 0.35, 1.8);
    const losaMat = new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.2, roughness: 0.35 });
    losaMesh = new THREE.Mesh(losaGeo, losaMat);
    losaMesh.position.set(0, 3.1, 0);
    estructuraGrupo.add(losaMesh);

    // Volante / Barra rotacional (para modo rotación θ)
    masaRotMesh = new THREE.Group();
    const ejeGeo = new THREE.CylinderGeometry(0.1, 0.1, 2.6, 16);
    const ejeMat = new THREE.MeshStandardMaterial({ color: 0x94a3b8 });
    const eje = new THREE.Mesh(ejeGeo, ejeMat);
    eje.position.y = 1.4;

    const barraGeo = new THREE.BoxGeometry(3.2, 0.28, 0.45);
    const barraMat = new THREE.MeshStandardMaterial({ color: 0x10b981, metalness: 0.3, roughness: 0.3 });
    const barra = new THREE.Mesh(barraGeo, barraMat);
    barra.position.y = 2.7;

    const esferaGeo = new THREE.SphereGeometry(0.28, 20, 20);
    const esferaMat = new THREE.MeshStandardMaterial({ color: 0xf43f5e });
    const esf1 = new THREE.Mesh(esferaGeo, esferaMat);
    const esf2 = new THREE.Mesh(esferaGeo, esferaMat);
    esf1.position.set(-1.55, 2.7, 0);
    esf2.position.set(1.55, 2.7, 0);

    masaRotMesh.add(eje, barra, esf1, esf2);
    masaRotMesh.visible = false;
    scene.add(masaRotMesh);

    window.addEventListener('resize', () => {
      camera.aspect = container.clientWidth / container.clientHeight;
      camera.updateProjectionMatrix();
      renderer.setSize(container.clientWidth, container.clientHeight);
    });

    requestAnimationFrame(loopAnimacion);
  }

  function loopAnimacion(nowMs) {
    requestAnimationFrame(loopAnimacion);
    const elapsedSec = (nowMs - lastFrameMs) / 1000;
    lastFrameMs = nowMs;

    if (isPlaying && simData.t.length > 0) {
      animTime += elapsedSec;
      if (animTime > simData.tmax) animTime = 0;
    }

    if (simData.t.length > 0) {
      const idx = Math.min(
        simData.t.length - 1,
        Math.floor((animTime / simData.tmax) * (simData.t.length - 1))
      );
      const qVal = simData.q[idx];
      const maxAbsQ = Math.max(...simData.q.map(Math.abs), 1e-6);

      if (simData.modo === 'traslacion') {
        estructuraGrupo.visible = true;
        masaRotMesh.visible = false;
        // Escala visual normalizada para apreciar la deformación claramente
        const uVis = (qVal / maxAbsQ) * 1.1;
        losaMesh.position.x = uVis;
        colIzq.position.x = -1.2 + uVis * 0.5;
        colDer.position.x = 1.2 + uVis * 0.5;
        const incl = -Math.atan2(uVis, 2.8);
        colIzq.rotation.z = incl;
        colDer.rotation.z = incl;
        document.getElementById('hudTiempo').textContent =
          `t = ${simData.t[idx].toFixed(2)} s | u = ${qVal.toFixed(4)} m`;
      } else {
        estructuraGrupo.visible = false;
        masaRotMesh.visible = true;
        const thetaVis = (qVal / maxAbsQ) * 0.75; // rad visuales
        masaRotMesh.rotation.y = thetaVis;
        document.getElementById('hudTiempo').textContent =
          `t = ${simData.t[idx].toFixed(2)} s | θ = ${qVal.toFixed(4)} rad`;
      }
    }

    controls.update();
    renderer.render(scene, camera);
  }

  function togglePlay() {
    isPlaying = !isPlaying;
    const btn = document.getElementById('btnPlay');
    btn.textContent = isPlaying ? '⏸ Pausar' : '▶ Reproducir';
    btn.classList.toggle('active', isPlaying);
  }

  function reiniciarAnimacion() {
    animTime = 0;
  }

  function toggleAutoRotate() {
    controls.autoRotate = !controls.autoRotate;
    controls.autoRotateSpeed = 3.0;
    document.getElementById('btnAutoRot').classList.toggle('active', controls.autoRotate);
  }

  // =========================================================================
  // INTERFAZ Y EJEMPLOS PRECARGADOS
  // =========================================================================
  function actualizarEtiquetas() {
    const rot = document.getElementById('modo').value === 'rotacion';
    document.getElementById('lblInercia').textContent = rot ? 'Inercia Im [kg·m²]' : 'Masa m [kg]';
    document.getElementById('lblRigidez').textContent = rot ? 'Rigidez k_θ [N·m/rad]' : 'Rigidez k [N/m]';
    document.getElementById('lblQ0').textContent = rot ? 'Rotación inicial θ₀ [rad]' : 'Desplaz. inicial u₀ [m]';
    document.getElementById('lblQd0').textContent = rot ? "Vel. angular θ'₀ [rad/s]" : "Velocidad inicial u'₀ [m/s]";
    document.getElementById('lblF0').textContent = rot ? 'Momento M₀ [N·m] (0=Libre)' : 'Fuerza F₀ [N] (0=Libre)';
  }

  function actualizarCamposBase() {
    const tipo = document.getElementById('tipoDatoBase').value;
    const grp = document.getElementById('grupoValorBase');
    const lbl = document.getElementById('lblValorBase');
    if (tipo === 'mk') {
      grp.style.display = 'none';
    } else {
      grp.style.display = 'block';
      if (tipo === 'T') lbl.textContent = 'Período Natural T_n [s]';
      if (tipo === 'f') lbl.textContent = 'Frecuencia Cíclica f_n [Hz]';
      if (tipo === 'w') lbl.textContent = 'Frecuencia Circular ω_n [rad/s]';
    }
  }

  function actualizarCamposAmort() {
    const tipo = document.getElementById('tipoAmort').value;
    document.getElementById('lblAmort').textContent =
      tipo === 'zeta' ? 'Razón ζ [adim.]' : 'Coeficiente c [N·s/m]';
  }

  function cargarEjemplo(nombre) {
    if (nombre === 'cuaderno') {
      document.getElementById('modo').value = 'traslacion';
      document.getElementById('tipoDatoBase').value = 'T';
      document.getElementById('valorBase').value = 1.2;
      document.getElementById('inercia').value = 1000;
      document.getElementById('tipoAmort').value = 'zeta';
      document.getElementById('valorAmort').value = 0.05;
      document.getElementById('q0').value = 0.08;
      document.getElementById('qd0').value = 0.0;
      document.getElementById('f0').value = 0;
      document.getElementById('wf').value = 0;
      document.getElementById('tmax').value = 10;
    } else if (nombre === 'clase05') {
      document.getElementById('modo').value = 'traslacion';
      document.getElementById('tipoDatoBase').value = 'f';
      document.getElementById('valorBase').value = 0.5;
      document.getElementById('inercia').value = 1500;
      document.getElementById('tipoAmort').value = 'zeta';
      document.getElementById('valorAmort').value = 0.04;
      document.getElementById('q0').value = 0.10;
      document.getElementById('qd0').value = 0.0;
      document.getElementById('f0').value = 0;
      document.getElementById('tmax').value = 12;
    } else if (nombre === 'clase03') {
      document.getElementById('modo').value = 'traslacion';
      document.getElementById('tipoDatoBase').value = 'f';
      document.getElementById('valorBase').value = 0.3;
      document.getElementById('inercia').value = 1500;
      document.getElementById('tipoAmort').value = 'zeta';
      document.getElementById('valorAmort').value = 0.04;
      document.getElementById('q0').value = 0.10;
      document.getElementById('qd0').value = 0.0;
      document.getElementById('f0').value = 0;
      document.getElementById('tmax').value = 15;
    } else if (nombre === 'resonancia') {
      document.getElementById('modo').value = 'traslacion';
      document.getElementById('tipoDatoBase').value = 'mk';
      document.getElementById('inercia').value = 1000;
      document.getElementById('rigidez').value = 40000;
      document.getElementById('tipoAmort').value = 'zeta';
      document.getElementById('valorAmort').value = 0.0;
      document.getElementById('q0').value = 0.0;
      document.getElementById('qd0').value = 0.0;
      document.getElementById('f0').value = 800;
      document.getElementById('wf').value = 6.324555;
      document.getElementById('tmax').value = 8;
    } else if (nombre === 'rotacion') {
      document.getElementById('modo').value = 'rotacion';
      document.getElementById('tipoDatoBase').value = 'mk';
      document.getElementById('inercia').value = 1200;
      document.getElementById('rigidez').value = 48000;
      document.getElementById('tipoAmort').value = 'zeta';
      document.getElementById('valorAmort').value = 0.06;
      document.getElementById('q0').value = 0.05;
      document.getElementById('qd0').value = 0.0;
      document.getElementById('f0').value = 0;
      document.getElementById('tmax').value = 8;
    }
    actualizarEtiquetas();
    actualizarCamposBase();
    actualizarCamposAmort();
    calcularYSimular();
  }

  // =========================================================================
  // MOTOR DE CÁLCULO DINÁMICO PASO A PASO
  // =========================================================================
  function calcularYSimular() {
    const modo = document.getElementById('modo').value;
    const esRot = modo === 'rotacion';
    const simCoord = esRot ? 'θ' : 'u';
    const simVel = esRot ? "θ'" : "u'";
    const simIner = esRot ? 'Im' : 'm';
    const simRig = esRot ? 'k_θ' : 'k';
    const unCoord = esRot ? 'rad' : 'm';

    const tipoBase = document.getElementById('tipoDatoBase').value;
    const valBase = parseFloat(document.getElementById('valorBase').value);
    let m = parseFloat(document.getElementById('inercia').value);
    let k = parseFloat(document.getElementById('rigidez').value);

    let wn, fn, Tn;
    if (tipoBase === 'T') {
      Tn = valBase;
      fn = 1 / Tn;
      wn = 2 * Math.PI * fn;
      if (m > 0) { k = m * wn * wn; document.getElementById('rigidez').value = k.toFixed(2); }
    } else if (tipoBase === 'f') {
      fn = valBase;
      Tn = 1 / fn;
      wn = 2 * Math.PI * fn;
      if (m > 0) { k = m * wn * wn; document.getElementById('rigidez').value = k.toFixed(2); }
    } else if (tipoBase === 'w') {
      wn = valBase;
      fn = wn / (2 * Math.PI);
      Tn = 1 / fn;
      if (m > 0) { k = m * wn * wn; document.getElementById('rigidez').value = k.toFixed(2); }
    } else {
      wn = Math.sqrt(k / m);
      fn = wn / (2 * Math.PI);
      Tn = 1 / fn;
    }

    // Amortiguamiento
    const tipoAmort = document.getElementById('tipoAmort').value;
    const valAmort = parseFloat(document.getElementById('valorAmort').value);
    const c_cr = 2 * m * wn;
    let zeta, c;
    if (tipoAmort === 'zeta') {
      zeta = valAmort;
      c = zeta * c_cr;
    } else {
      c = valAmort;
      zeta = c / c_cr;
    }

    // Ecuación característica: s² + 2ζω_n s + ω_n² = 0
    const bCoef = 2 * zeta * wn;
    const cCoef = wn * wn;
    const disc = zeta * zeta - 1;
    let raicesStr = '';
    let s1 = 0, s2 = 0;
    if (disc < 0) {
      const real = (-zeta * wn).toFixed(4);
      const imag = (wn * Math.sqrt(1 - zeta * zeta)).toFixed(4);
      raicesStr = `s₁,₂ = ${real} ± ${imag}i (Complejas conjugadas)`;
    } else {
      s1 = -zeta * wn + wn * Math.sqrt(disc);
      s2 = -zeta * wn - wn * Math.sqrt(disc);
      raicesStr = `s₁ = ${s1.toFixed(4)},  s₂ = ${s2.toFixed(4)} (Reales)`;
    }

    // Condiciones iniciales y carga
    const q0 = parseFloat(document.getElementById('q0').value);
    const qd0 = parseFloat(document.getElementById('qd0').value);
    const F0 = parseFloat(document.getElementById('f0').value);
    const wf = parseFloat(document.getElementById('wf').value);
    const tmax = parseFloat(document.getElementById('tmax').value);

    const N = 800;
    const tArr = [];
    const qArr = [];
    const qdArr = [];

    let tituloEscenario = '';
    let formulaResp = '';
    let detalleResp = '';

    if (F0 === 0) {
      if (zeta === 0) {
        tituloEscenario = 'Vibración Libre NO Amortiguada (ζ = 0)';
        const amp = Math.sqrt(q0 * q0 + Math.pow(qd0 / wn, 2));
        formulaResp = `${simCoord}(t) = ${q0.toFixed(4)}·cos(${wn.toFixed(3)}t) + ${(qd0 / wn).toFixed(4)}·sin(${wn.toFixed(3)}t)`;
        detalleResp = `Amplitud constante <strong>A = ${amp.toFixed(4)} ${unCoord}</strong>. El sistema oscila indefinidamente sin pérdida de energía.`;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          tArr.push(t);
          qArr.push(q0 * Math.cos(wn * t) + (qd0 / wn) * Math.sin(wn * t));
          qdArr.push(-q0 * wn * Math.sin(wn * t) + qd0 * Math.cos(wn * t));
        }
      } else if (zeta > 0 && zeta < 1) {
        const wd = wn * Math.sqrt(1 - zeta * zeta);
        const Td = (2 * Math.PI) / wd;
        const B = (qd0 + zeta * wn * q0) / wd;
        tituloEscenario = 'Vibración Libre SUBAMORTIGUADA (0 < ζ < 1)';
        formulaResp = `${simCoord}(t) = e^(-${(zeta * wn).toFixed(3)}t) · [${q0.toFixed(4)}·cos(${wd.toFixed(3)}t) + ${B.toFixed(4)}·sin(${wd.toFixed(3)}t)]`;
        detalleResp = `Frecuencia amortiguada <strong>ω_d = ${wd.toFixed(4)} rad/s</strong>, Período amortiguado <strong>T_d = ${Td.toFixed(4)} s</strong>.`;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          const env = Math.exp(-zeta * wn * t);
          const q = env * (q0 * Math.cos(wd * t) + B * Math.sin(wd * t));
          const qd = (-zeta * wn * q) + env * (-q0 * wd * Math.sin(wd * t) + B * wd * Math.cos(wd * t));
          tArr.push(t); qArr.push(q); qdArr.push(qd);
        }
      } else if (Math.abs(zeta - 1) < 1e-6) {
        tituloEscenario = 'Vibración Libre CRÍTICAMENTE AMORTIGUADA (ζ = 1)';
        const c2 = qd0 + wn * q0;
        formulaResp = `${simCoord}(t) = [${q0.toFixed(4)} + ${c2.toFixed(4)}·t] · e^(-${wn.toFixed(3)}t)`;
        detalleResp = `Retorna al equilibrio en el menor tiempo posible sin llegar a oscilar.`;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          const env = Math.exp(-wn * t);
          tArr.push(t);
          qArr.push((q0 + c2 * t) * env);
          qdArr.push((c2 - wn * (q0 + c2 * t)) * env);
        }
      } else {
        tituloEscenario = 'Vibración Libre SOBREAMORTIGUADA (ζ > 1)';
        const C1 = (qd0 - s2 * q0) / (s1 - s2);
        const C2 = (s1 * q0 - qd0) / (s1 - s2);
        formulaResp = `${simCoord}(t) = ${C1.toFixed(4)}·e^(${s1.toFixed(3)}t) + ${C2.toFixed(4)}·e^(${s2.toFixed(3)}t)`;
        detalleResp = `Amortiguamiento excesivo: el sistema regresa lentamente sin cruzar el eje de equilibrio.`;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          tArr.push(t);
          qArr.push(C1 * Math.exp(s1 * t) + C2 * Math.exp(s2 * t));
          qdArr.push(C1 * s1 * Math.exp(s1 * t) + C2 * s2 * Math.exp(s2 * t));
        }
      }
    } else {
      // Vibración Forzada Armónica
      const beta = wf / wn;
      const q_st = F0 / k;
      if (zeta === 0 && Math.abs(beta - 1) < 1e-3) {
        tituloEscenario = 'Vibración Forzada en RESONANCIA PURA (β = 1, ζ = 0)';
        formulaResp = `${simCoord}(t) = (${q_st.toFixed(4)} / 2) · [sin(${wn.toFixed(3)}t) - ${wn.toFixed(3)}t·cos(${wn.toFixed(3)}t)]`;
        detalleResp = `Deformación estática <strong>${simCoord}_st = ${q_st.toFixed(5)} ${unCoord}</strong>. La amplitud crece linealmente con el tiempo.`;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          const qp = (q_st / 2) * (Math.sin(wn * t) - wn * t * Math.cos(wn * t));
          const qh = q0 * Math.cos(wn * t) + (qd0 / wn) * Math.sin(wn * t);
          tArr.push(t);
          qArr.push(qh + qp);
          qdArr.push((q_st / 2) * (wn * wn * t * Math.sin(wn * t)) - q0 * wn * Math.sin(wn * t) + qd0 * Math.cos(wn * t));
        }
      } else {
        const Rd = 1 / Math.sqrt(Math.pow(1 - beta * beta, 2) + Math.pow(2 * zeta * beta, 2));
        const fase = Math.atan2(2 * zeta * beta, 1 - beta * beta);
        tituloEscenario = `Vibración Forzada Armónica (β = ${beta.toFixed(3)})`;
        formulaResp = `${simCoord}_p(t) = ${(q_st * Rd).toFixed(5)} · sin(${wf.toFixed(3)}t - ${(fase * 180 / Math.PI).toFixed(1)}°)`;
        detalleResp = `<strong>${simCoord}_st = ${q_st.toFixed(5)} ${unCoord}</strong> | Factor Amplificación Dinámica <strong>R_d = ${Rd.toFixed(4)}</strong> | Desfase <strong>θ = ${(fase * 180 / Math.PI).toFixed(2)}°</strong>.`;
        const wd = zeta < 1 ? wn * Math.sqrt(1 - zeta * zeta) : wn;
        const q0h = q0 - q_st * Rd * Math.sin(-fase);
        const qd0h = qd0 - q_st * Rd * wf * Math.cos(-fase);
        const Bh = (qd0h + zeta * wn * q0h) / wd;
        for (let i = 0; i <= N; i++) {
          const t = (i / N) * tmax;
          const qp = q_st * Rd * Math.sin(wf * t - fase);
          const qh = zeta < 1 ? Math.exp(-zeta * wn * t) * (q0h * Math.cos(wd * t) + Bh * Math.sin(wd * t)) : 0;
          tArr.push(t);
          qArr.push(qh + qp);
          qdArr.push(q_st * Rd * wf * Math.cos(wf * t - fase));
        }
      }
    }

    simData = { t: tArr, q: qArr, qd: qdArr, modo, tmax };
    animTime = 0;

    // Renderizar Tarjetas de Explicación Paso a Paso
    document.getElementById('contenedorPasos').innerHTML = `
      <div class="step-card">
        <h3>Paso 1: Propiedades Dinámicas Naturales</h3>
        <div class="formula">ω_n = 2π·f_n = 2π / T_n = √(${simRig} / ${simIner})</div>
        <div class="step-detail">
          • Frecuencia circular: <strong>ω_n = ${wn.toFixed(4)} rad/s</strong><br>
          • Frecuencia cíclica: <strong>f_n = ${fn.toFixed(4)} Hz</strong><br>
          • Período natural: <strong>T_n = ${Tn.toFixed(4)} s</strong><br>
          • Parámetros físicos: <strong>${simIner} = ${m.toFixed(2)}</strong> | <strong>${simRig} = ${k.toFixed(2)}</strong>
        </div>
      </div>

      <div class="step-card amort">
        <h3>Paso 2: Amortiguamiento del Sistema</h3>
        <div class="formula">c_cr = 2·${simIner}·ω_n  |  ζ = c / c_cr  |  c / ${simIner} = 2·ζ·ω_n</div>
        <div class="step-detail">
          • Amortiguamiento crítico: <strong>c_cr = ${c_cr.toFixed(4)}</strong><br>
          • Coeficiente real: <strong>c = ${c.toFixed(4)}</strong><br>
          • Razón de amortiguamiento: <strong>ζ = ${zeta.toFixed(4)} (${(zeta * 100).toFixed(2)}%)</strong>
        </div>
      </div>

      <div class="step-card carac">
        <h3>Paso 3: Ecuación Característica y Raíces</h3>
        <div class="formula">s² + ${bCoef.toFixed(4)}s + ${cCoef.toFixed(4)} = 0</div>
        <div class="step-detail">
          • Discriminante (ζ² - 1): <strong>${disc.toFixed(4)}</strong><br>
          • Raíces: <strong>${raicesStr}</strong>
        </div>
      </div>

      <div class="step-card resp">
        <h3>Paso 4: ${tituloEscenario}</h3>
        <div class="formula">${formulaResp}</div>
        <div class="step-detail">${detalleResp}</div>
      </div>
    `;

    actualizarGraficas(tArr, qArr, qdArr, simCoord, simVel, unCoord);
  }

  // =========================================================================
  // GRÁFICAS 2D CON CHART.JS
  // =========================================================================
  function actualizarGraficas(t, q, qd, simCoord, simVel, unCoord) {
    if (chartTiempo) chartTiempo.destroy();
    if (chartFase) chartFase.destroy();

    const ctx1 = document.getElementById('chartTiempo').getContext('2d');
    chartTiempo = new Chart(ctx1, {
      type: 'line',
      data: {
        labels: t.map(v => v.toFixed(2)),
        datasets: [{
          label: `Respuesta ${simCoord}(t) [${unCoord}]`,
          data: q,
          borderColor: '#38bdf8',
          borderWidth: 2,
          pointRadius: 0,
          tension: 0.1
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        animation: false,
        plugins: { legend: { labels: { color: '#f1f5f9', font: { size: 11 } } } },
        scales: {
          x: { ticks: { color: '#94a3b8', maxTicksLimit: 8 }, grid: { color: '#1e293b' } },
          y: { ticks: { color: '#94a3b8' }, grid: { color: '#1e293b' } }
        }
      }
    });

    const puntosFase = q.map((val, idx) => ({ x: val, y: qd[idx] }));
    const ctx2 = document.getElementById('chartFase').getContext('2d');
    chartFase = new Chart(ctx2, {
      type: 'scatter',
      data: {
        datasets: [{
          label: `Espacio de Fase (${simCoord} vs ${simVel})`,
          data: puntosFase,
          borderColor: '#10b981',
          backgroundColor: 'rgba(16, 185, 129, 0.4)',
          showLine: true,
          borderWidth: 1.5,
          pointRadius: 0
        }]
      },
      options: {
        responsive: true,
        maintainAspectRatio: false,
        animation: false,
        plugins: { legend: { labels: { color: '#f1f5f9', font: { size: 11 } } } },
        scales: {
          x: { title: { display: true, text: simCoord, color: '#94a3b8' }, ticks: { color: '#94a3b8' }, grid: { color: '#1e293b' } },
          y: { title: { display: true, text: simVel, color: '#94a3b8' }, ticks: { color: '#94a3b8' }, grid: { color: '#1e293b' } }
        }
      }
    });
  }

  // Arrancar al cargar la página
  window.onload = () => {
    init3D();
    calcularYSimular();
  };
</script>
</body>
</html>
