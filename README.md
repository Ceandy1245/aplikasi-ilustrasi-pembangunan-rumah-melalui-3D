<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dea Nur Ramadani - 3D House Builder</title>
    <style>
        :root {
            --bg: #1a1a2e;
            --panel-bg: #16213e;
            --card-bg: #0f3460;
            --accent: #e94560;
            --accent2: #f39c12;
            --text: #eee;
            --text2: #ccc;
            --border: #2a3050;
            --shadow: 0 8px 32px rgba(0, 0, 0, 0.4);
            --radius: 14px;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', 'Poppins', system-ui, sans-serif;
            background: var(--bg);
            overflow: hidden;
            height: 100vh;
            width: 100vw;
            display: flex;
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        #canvas-container {
            flex: 1;
            position: relative;
            cursor: grab;
            min-width: 0;
            background: radial-gradient(ellipse at center, #1e3a5f 0%, #0d1b2a 70%, #0a0f1a 100%);
        }
        #canvas-container:active {
            cursor: grabbing;
        }
        #canvas-container canvas {
            display: block;
        }

        #panel {
            width: 380px;
            min-width: 380px;
            background: var(--panel-bg);
            display: flex;
            flex-direction: column;
            overflow-y: auto;
            overflow-x: hidden;
            z-index: 10;
            box-shadow: var(--shadow);
            border-left: 2px solid var(--border);
            scroll-behavior: smooth;
        }
        #panel::-webkit-scrollbar {
            width: 6px;
        }
        #panel::-webkit-scrollbar-track {
            background: transparent;
        }
        #panel::-webkit-scrollbar-thumb {
            background: #3a4060;
            border-radius: 10px;
        }

        .panel-header {
            background: linear-gradient(135deg, #e94560, #c0392b);
            padding: 18px 20px;
            text-align: center;
            position: sticky;
            top: 0;
            z-index: 5;
            box-shadow: 0 4px 20px rgba(233, 68, 96, 0.35);
        }
        .panel-header h1 {
            font-size: 1.3em;
            color: #fff;
            font-weight: 700;
            letter-spacing: 0.5px;
            margin: 0;
            text-shadow: 0 2px 4px rgba(0, 0, 0, 0.3);
        }
        .panel-header .subtitle {
            font-size: 0.7em;
            color: rgba(255, 255, 255, 0.85);
            font-weight: 400;
            letter-spacing: 1.5px;
            text-transform: uppercase;
            margin-top: 2px;
        }

        .section {
            padding: 16px 18px;
            border-bottom: 1px solid var(--border);
        }
        .section-title {
            font-size: 0.8em;
            text-transform: uppercase;
            letter-spacing: 2px;
            color: var(--accent2);
            font-weight: 700;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 8px;
        }
        .section-title::before {
            content: '';
            display: inline-block;
            width: 4px;
            height: 16px;
            background: var(--accent2);
            border-radius: 2px;
        }

        .btn-grid {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 8px;
        }
        .btn-grid.col3 {
            grid-template-columns: 1fr 1fr 1fr;
        }
        .btn-option {
            padding: 10px 8px;
            border-radius: 10px;
            border: 2px solid var(--border);
            background: var(--card-bg);
            color: var(--text);
            cursor: pointer;
            font-size: 0.78em;
            font-weight: 600;
            transition: all 0.2s;
            text-align: center;
            letter-spacing: 0.3px;
            position: relative;
            overflow: hidden;
        }
        .btn-option:hover {
            border-color: var(--accent);
            background: #1a3a6a;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
        }
        .btn-option.active {
            border-color: var(--accent);
            background: var(--accent);
            color: #fff;
            box-shadow: 0 4px 16px rgba(233, 68, 96, 0.4);
            animation: pulse-active 2s infinite;
        }
        @keyframes pulse-active {
            0%,
            100% {
                box-shadow: 0 4px 16px rgba(233, 68, 96, 0.4);
            }
            50% {
                box-shadow: 0 4px 28px rgba(233, 68, 96, 0.7);
            }
        }
        .btn-option .icon {
            display: block;
            font-size: 1.5em;
            margin-bottom: 3px;
        }

        .color-row {
            display: flex;
            gap: 10px;
            align-items: center;
            flex-wrap: wrap;
            margin-bottom: 8px;
        }
        .color-label {
            font-size: 0.75em;
            color: var(--text2);
            font-weight: 600;
            width: 55px;
            flex-shrink: 0;
            letter-spacing: 0.3px;
        }
        .color-presets {
            display: flex;
            gap: 6px;
            flex-wrap: wrap;
        }
        .color-dot {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            cursor: pointer;
            border: 2px solid transparent;
            transition: all 0.2s;
            flex-shrink: 0;
            box-shadow: 0 2px 6px rgba(0, 0, 0, 0.3);
        }
        .color-dot:hover {
            transform: scale(1.2);
            border-color: #fff;
            box-shadow: 0 4px 14px rgba(0, 0, 0, 0.5);
        }
        .color-dot.active-dot {
            border-color: #fff;
            box-shadow: 0 0 0 4px rgba(255, 255, 255, 0.3);
            transform: scale(1.1);
        }
        input[type="color"] {
            width: 34px;
            height: 28px;
            border: 2px solid var(--border);
            border-radius: 6px;
            cursor: pointer;
            background: transparent;
            padding: 2px;
            flex-shrink: 0;
        }

        .toggle-row {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 8px 0;
            border-bottom: 1px solid rgba(255, 255, 255, 0.05);
        }
        .toggle-label {
            font-size: 0.8em;
            color: var(--text);
            font-weight: 500;
        }
        .toggle-switch {
            position: relative;
            width: 48px;
            height: 26px;
            flex-shrink: 0;
        }
        .toggle-switch input {
            opacity: 0;
            width: 0;
            height: 0;
        }
        .toggle-slider {
            position: absolute;
            cursor: pointer;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: #3a4060;
            border-radius: 26px;
            transition: 0.3s;
        }
        .toggle-slider::before {
            content: '';
            position: absolute;
            height: 20px;
            width: 20px;
            left: 3px;
            bottom: 3px;
            background: #fff;
            border-radius: 50%;
            transition: 0.3s;
        }
        .toggle-switch input:checked+.toggle-slider {
            background: var(--accent);
        }
        .toggle-switch input:checked+.toggle-slider::before {
            transform: translateX(22px);
        }

        .btn-reset {
            width: 100%;
            padding: 12px;
            border-radius: 10px;
            border: none;
            background: linear-gradient(135deg, #e94560, #c0392b);
            color: #fff;
            font-weight: 700;
            font-size: 0.85em;
            cursor: pointer;
            letter-spacing: 1px;
            transition: all 0.3s;
            text-transform: uppercase;
        }
        .btn-reset:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(233, 68, 96, 0.5);
        }

        .info-badge {
            display: inline-block;
            background: var(--card-bg);
            color: var(--text2);
            padding: 4px 10px;
            border-radius: 20px;
            font-size: 0.7em;
            letter-spacing: 0.5px;
            margin: 2px;
        }

        @media (max-width: 768px) {
            body {
                flex-direction: column;
            }
            #canvas-container {
                height: 55vh;
                flex: none;
            }
            #panel {
                width: 100%;
                min-width: 100%;
                height: 45vh;
                flex: none;
                border-left: none;
                border-top: 2px solid var(--border);
            }
            .btn-grid {
                grid-template-columns: 1fr 1fr;
            }
        }
    </style>
</head>
<body>

    <div id="canvas-container"></div>

    <div id="panel">
        <div class="panel-header">
            <h1>🏠 Dea Nur Ramadani</h1>
            <div class="subtitle">3D House Builder</div>
        </div>

        <!-- Struktur Bangunan -->
        <div class="section">
            <div class="section-title">🏗️ Struktur Bangunan</div>
            <div class="btn-grid" id="structure-btns">
                <button class="btn-option active" data-structure="simple">
                    <span class="icon">🏠</span> Sederhana
                </button>
                <button class="btn-option" data-structure="lshape">
                    <span class="icon">🏡</span> L-Shape
                </button>
                <button class="btn-option" data-structure="garage">
                    <span class="icon">🚗</span> +Garasi
                </button>
                <button class="btn-option" data-structure="twostory">
                    <span class="icon">🏢</span> 2 Lantai
                </button>
            </div>
        </div>

        <!-- Tipe Atap -->
        <div class="section">
            <div class="section-title">🔺 Tipe Atap</div>
            <div class="btn-grid" id="roof-btns">
                <button class="btn-option active" data-roof="gable">
                    <span class="icon">🔻</span> Pelana
                </button>
                <button class="btn-option" data-roof="flat">
                    <span class="icon">⬜</span> Datar
                </button>
                <button class="btn-option" data-roof="pyramid">
                    <span class="icon">🔺</span> Limas
                </button>
                <button class="btn-option" data-roof="hip">
                    <span class="icon">📐</span> Perisai
                </button>
            </div>
        </div>

        <!-- Warna -->
        <div class="section">
            <div class="section-title">🎨 Warna Material</div>
            <div class="color-row">
                <span class="color-label">Dinding</span>
                <div class="color-presets" id="wall-presets"></div>
                <input type="color" id="wall-color" value="#f5e6d3">
            </div>
            <div class="color-row">
                <span class="color-label">Atap</span>
                <div class="color-presets" id="roof-presets"></div>
                <input type="color" id="roof-color" value="#8b3a3a">
            </div>
            <div class="color-row">
                <span class="color-label">Pintu</span>
                <div class="color-presets" id="door-presets"></div>
                <input type="color" id="door-color" value="#5d3a1a">
            </div>
            <div class="color-row">
                <span class="color-label">Jendela</span>
                <div class="color-presets" id="window-presets"></div>
                <input type="color" id="window-color" value="#e8f0f8">
            </div>
        </div>

        <!-- Opsi Tambahan -->
        <div class="section">
            <div class="section-title">✨ Opsi Tambahan</div>
            <div class="toggle-row">
                <span class="toggle-label">🔥 Cerobong Asap</span>
                <label class="toggle-switch">
                    <input type="checkbox" id="toggle-chimney" checked>
                    <span class="toggle-slider"></span>
                </label>
            </div>
            <div class="toggle-row">
                <span class="toggle-label">🌳 Pohon</span>
                <label class="toggle-switch">
                    <input type="checkbox" id="toggle-trees" checked>
                    <span class="toggle-slider"></span>
                </label>
            </div>
            <div class="toggle-row">
                <span class="toggle-label">🏡 Pagar</span>
                <label class="toggle-switch">
                    <input type="checkbox" id="toggle-fence" checked>
                    <span class="toggle-slider"></span>
                </label>
            </div>
            <div class="toggle-row">
                <span class="toggle-label">🪴 Taman Bunga</span>
                <label class="toggle-switch">
                    <input type="checkbox" id="toggle-garden" checked>
                    <span class="toggle-slider"></span>
                </label>
            </div>
            <div class="toggle-row">
                <span class="toggle-label">🛤️ Jalan Setapak</span>
                <label class="toggle-switch">
                    <input type="checkbox" id="toggle-pathway" checked>
                    <span class="toggle-slider"></span>
                </label>
            </div>
        </div>

        <!-- Tombol Reset -->
        <div class="section">
            <button class="btn-reset" id="btn-reset">🔄 Reset Default</button>
            <div style="text-align:center;margin-top:10px;">
                <span class="info-badge">🖱️ Klik & Seret untuk Putar</span>
                <span class="info-badge">🔍 Scroll untuk Zoom</span>
            </div>
        </div>
    </div>

    <script type="importmap">
        {
            "imports": {
                "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
                "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
            }
        }
    </script>

    <script type="module">
        import * as THREE from 'three';
        import { OrbitControls } from 'three/addons/controls/OrbitControls.js';

        // ============ DOM ELEMENTS ============
        const container = document.getElementById('canvas-container');
        const wallColorInput = document.getElementById('wall-color');
        const roofColorInput = document.getElementById('roof-color');
        const doorColorInput = document.getElementById('door-color');
        const windowColorInput = document.getElementById('window-color');
        const toggleChimney = document.getElementById('toggle-chimney');
        const toggleTrees = document.getElementById('toggle-trees');
        const toggleFence = document.getElementById('toggle-fence');
        const toggleGarden = document.getElementById('toggle-garden');
        const togglePathway = document.getElementById('toggle-pathway');
        const btnReset = document.getElementById('btn-reset');

        // ============ STATE ============
        let structureType = 'simple';
        let roofType = 'gable';
        let wallColor = '#f5e6d3';
        let roofColor = '#8b3a3a';
        let doorColor = '#5d3a1a';
        let windowColor = '#e8f0f8';
        let showChimney = true;
        let showTrees = true;
        let showFence = true;
        let showGarden = true;
        let showPathway = true;

        // ============ THREE.JS SETUP ============
        const scene = new THREE.Scene();
        scene.fog = new THREE.Fog(0x0d1b2a, 15, 60);
        scene.background = new THREE.Color(0x0d1b2a);

        const camera = new THREE.PerspectiveCamera(50, container.clientWidth / container.clientHeight, 0.5, 80);
        camera.position.set(9, 6.5, 10);
        camera.lookAt(0, 1.3, 0);

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
        renderer.setSize(container.clientWidth, container.clientHeight);
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.shadowMap.enabled = true;
        renderer.shadowMap.type = THREE.PCFSoftShadowMap;
        renderer.toneMapping = THREE.ACESFilmicToneMapping;
        renderer.toneMappingExposure = 1.1;
        container.appendChild(renderer.domElement);

        // ============ LIGHTING ============
        const ambientLight = new THREE.AmbientLight(0xffeedd, 1.6);
        scene.add(ambientLight);

        const sunLight = new THREE.DirectionalLight(0xfff5eb, 4.5);
        sunLight.position.set(10, 16, 6);
        sunLight.castShadow = true;
        sunLight.shadow.mapSize.width = 2048;
        sunLight.shadow.mapSize.height = 2048;
        sunLight.shadow.camera.near = 0.5;
        sunLight.shadow.camera.far = 50;
        sunLight.shadow.camera.left = -15;
        sunLight.shadow.camera.right = 15;
        sunLight.shadow.camera.top = 15;
        sunLight.shadow.camera.bottom = -15;
        sunLight.shadow.bias = -0.0004;
        sunLight.shadow.normalBias = 0.02;
        scene.add(sunLight);

        const fillLight = new THREE.DirectionalLight(0xbcd4f0, 1.2);
        fillLight.position.set(-4, 3, -4);
        scene.add(fillLight);

        const rimLight = new THREE.DirectionalLight(0xffe0c0, 1.8);
        rimLight.position.set(0, 2, 8);
        scene.add(rimLight);

        // ============ ORBIT CONTROLS ============
        const controls = new OrbitControls(camera, renderer.domElement);
        controls.target.set(0, 1.6, 0);
        controls.enableDamping = true;
        controls.dampingFactor = 0.12;
        controls.minDistance = 4;
        controls.maxDistance = 22;
        controls.maxPolarAngle = Math.PI * 0.78;
        controls.minPolarAngle = 0.2;
        controls.update();
        controls.autoRotate = true;
        controls.autoRotateSpeed = 0.4;

        // ============ GROUND ============
        const groundGeometry = new THREE.PlaneGeometry(40, 40);
        const groundMaterial = new THREE.MeshStandardMaterial({
            color: 0x4a7c3f,
            roughness: 0.9,
            metalness: 0.0,
        });
        const ground = new THREE.Mesh(groundGeometry, groundMaterial);
        ground.rotation.x = -Math.PI / 2;
        ground.position.y = -0.15;
        ground.receiveShadow = true;
        scene.add(ground);

        // Sub-ground (yard area)
        const yardGeometry = new THREE.PlaneGeometry(14, 12);
        const yardMaterial = new THREE.MeshStandardMaterial({
            color: 0x5a9a4b,
            roughness: 0.85,
            metalness: 0.0,
        });
        const yard = new THREE.Mesh(yardGeometry, yardMaterial);
        yard.rotation.x = -Math.PI / 2;
        yard.position.y = -0.1;
        yard.receiveShadow = true;
        scene.add(yard);

        // ============ HOUSE GROUP ============
        const houseGroup = new THREE.Group();
        scene.add(houseGroup);

        // ============ MATERIALS CACHE ============
        function createMat(hexColor, roughness = 0.6, metalness = 0.05) {
            return new THREE.MeshStandardMaterial({
                color: new THREE.Color(hexColor),
                roughness,
                metalness,
            });
        }

        // ============ HELPER: CREATE GABLE ROOF ============
        function createGableRoof(width, depth, roofHeight, overhang = 0.35) {
            const group = new THREE.Group();
            const halfW = width / 2 + overhang;
            const halfD = depth / 2 + overhang;

            const shape = new THREE.Shape();
            shape.moveTo(-halfD, 0);
            shape.lineTo(0, roofHeight);
            shape.lineTo(halfD, 0);
            shape.closePath();

            const extrudeSettings = { depth: width + overhang * 2, bevelEnabled: false };
            const geometry = new THREE.ExtrudeGeometry(shape, extrudeSettings);
            geometry.translate(0, 0, -(width + overhang * 2) / 2);

            const mesh = new THREE.Mesh(geometry, createMat(roofColor, 0.55, 0.08));
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            group.add(mesh);

            return group;
        }

        // ============ HELPER: CREATE FLAT ROOF ============
        function createFlatRoof(width, depth, overhang = 0.3) {
            const group = new THREE.Group();
            const geometry = new THREE.BoxGeometry(width + overhang * 2, 0.2, depth + overhang * 2);
            const mesh = new THREE.Mesh(geometry, createMat(roofColor, 0.5, 0.1));
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            mesh.position.y = 0.1;
            group.add(mesh);

            // Parapet edge
            const edgeGeo = new THREE.BoxGeometry(width + overhang * 2 + 0.15, 0.35, depth + overhang * 2 + 0.15);
            const edgeMesh = new THREE.Mesh(edgeGeo, createMat(roofColor, 0.5, 0.1));
            edgeMesh.position.y = -0.05;
            edgeMesh.castShadow = true;
            group.add(edgeMesh);

            return group;
        }

        // ============ HELPER: CREATE PYRAMID ROOF ============
        function createPyramidRoof(width, depth, roofHeight, overhang = 0.3) {
            const group = new THREE.Group();
            const baseRadius = Math.max(width, depth) / 2 + overhang;
            const geometry = new THREE.ConeGeometry(baseRadius, roofHeight, 4);
            const mesh = new THREE.Mesh(geometry, createMat(roofColor, 0.5, 0.08));
            mesh.rotation.y = Math.PI / 4;
            mesh.position.y = roofHeight / 2;
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            group.add(mesh);
            return group;
        }

        // ============ HELPER: CREATE HIP ROOF ============
        function createHipRoof(width, depth, roofHeight, overhang = 0.3) {
            const group = new THREE.Group();
            const rx = width / 2 + overhang;
            const rz = depth / 2 + overhang;
            const geometry = new THREE.ConeGeometry(Math.max(rx, rz), roofHeight, 4);
            const mesh = new THREE.Mesh(geometry, createMat(roofColor, 0.5, 0.08));
            mesh.rotation.y = Math.PI / 4;
            mesh.scale.set(width / Math.max(width, depth), 1, depth / Math.max(width, depth));
            mesh.position.y = roofHeight / 2;
            mesh.castShadow = true;
            mesh.receiveShadow = true;
            group.add(mesh);
            return group;
        }

        // ============ HELPER: CREATE WINDOW ============
        function createWindow(wWidth = 0.7, wHeight = 0.95) {
            const group = new THREE.Group();
            // Glass
            const glassGeo = new THREE.BoxGeometry(wWidth, wHeight, 0.06);
            const glassMat = new THREE.MeshStandardMaterial({
                color: new THREE.Color(windowColor),
                roughness: 0.2,
                metalness: 0.3,
                emissive: new THREE.Color(windowColor),
                emissiveIntensity: 0.2,
            });
            const glass = new THREE.Mesh(glassGeo, glassMat);
            group.add(glass);

            // Frame
            const frameThick = 0.06;
            const frameColor = 0xffffff;
            const frameMat = new THREE.MeshStandardMaterial({ color: frameColor, roughness: 0.3, metalness: 0.2 });

            const topFrame = new THREE.Mesh(new THREE.BoxGeometry(wWidth + frameThick, frameThick, 0.08), frameMat);
            topFrame.position.y = wHeight / 2;
            group.add(topFrame);
            const bottomFrame = new THREE.Mesh(new THREE.BoxGeometry(wWidth + frameThick, frameThick, 0.08),
            frameMat);
            bottomFrame.position.y = -wHeight / 2;
            group.add(bottomFrame);
            const leftFrame = new THREE.Mesh(new THREE.BoxGeometry(frameThick, wHeight, 0.08), frameMat);
            leftFrame.position.x = -wWidth / 2;
            group.add(leftFrame);
            const rightFrame = new THREE.Mesh(new THREE.BoxGeometry(frameThick, wHeight, 0.08), frameMat);
            rightFrame.position.x = wWidth / 2;
            group.add(rightFrame);

            // Crossbars
            const crossH = new THREE.Mesh(new THREE.BoxGeometry(wWidth, frameThick * 0.7, 0.07), frameMat);
            group.add(crossH);
            const crossV = new THREE.Mesh(new THREE.BoxGeometry(frameThick * 0.7, wHeight, 0.07), frameMat);
            group.add(crossV);

            return group;
        }

        // ============ HELPER: CREATE DOOR ============
        function createDoor() {
            const group = new THREE.Group();
            const doorGeo = new THREE.BoxGeometry(0.8, 2.1, 0.1);
            const doorMat = new THREE.MeshStandardMaterial({
                color: new THREE.Color(doorColor),
                roughness: 0.4,
                metalness: 0.15,
            });
            const doorMesh = new THREE.Mesh(doorGeo, doorMat);
            doorMesh.position.y = 1.05;
            doorMesh.castShadow = true;
            group.add(doorMesh);

            // Door panels (recessed look)
            const panelGeo = new THREE.BoxGeometry(0.55, 0.7, 0.02);
            const panelMat = new THREE.MeshStandardMaterial({
                color: new THREE.Color(doorColor).multiplyScalar(0.7),
                roughness: 0.35,
                metalness: 0.1,
            });
            const panel1 = new THREE.Mesh(panelGeo, panelMat);
            panel1.position.set(0, 1.45, 0.055);
            group.add(panel1);
            const panel2 = new THREE.Mesh(panelGeo.clone(), panelMat);
            panel2.position.set(0, 0.6, 0.055);
            group.add(panel2);

            // Doorknob
            const knobGeo = new THREE.SphereGeometry(0.06, 16, 16);
            const knobMat = new THREE.MeshStandardMaterial({ color: 0xffd700, roughness: 0.2, metalness: 0.9 });
            const knob = new THREE.Mesh(knobGeo, knobMat);
            knob.position.set(0.28, 1.05, 0.07);
            group.add(knob);

            // Step
            const stepGeo = new THREE.BoxGeometry(1.1, 0.2, 0.5);
            const stepMat = new THREE.MeshStandardMaterial({ color: 0x888888, roughness: 0.5, metalness: 0.2 });
            const step = new THREE.Mesh(stepGeo, stepMat);
            step.position.set(0, 0.1, 0.25);
            step.castShadow = true;
            step.receiveShadow = true;
            group.add(step);

            return group;
        }

        // ============ HELPER: CREATE CHIMNEY ============
        function createChimney(houseHeight, roofTopY) {
            const group = new THREE.Group();
            const chimneyHeight = houseHeight * 0.7;
            const chimneyGeo = new THREE.BoxGeometry(0.45, chimneyHeight, 0.45);
            const chimneyMat = new THREE.MeshStandardMaterial({
                color: 0x8b6b5e,
                roughness: 0.7,
                metalness: 0.05,
            });
            const chimney = new THREE.Mesh(chimneyGeo, chimneyMat);
            chimney.position.y = houseHeight + chimneyHeight / 2 - 0.2;
            chimney.position.x = 1.2;
            chimney.position.z = -0.7;
            chimney.castShadow = true;
            chimney.receiveShadow = true;
            group.add(chimney);

            // Chimney cap
            const capGeo = new THREE.BoxGeometry(0.6, 0.15, 0.6);
            const cap = new THREE.Mesh(capGeo, new THREE.MeshStandardMaterial({ color: 0x5c3d2e, roughness: 0.5,
                metalness: 0.1 }));
            cap.position.y = houseHeight + chimneyHeight - 0.1;
            cap.position.x = 1.2;
            cap.position.z = -0.7;
            cap.castShadow = true;
            group.add(cap);

            return group;
        }

        // ============ HELPER: CREATE TREE ============
        function createTree(x, z, scale = 1) {
            const group = new THREE.Group();
            const trunkHeight = 1.8 * scale;
            const trunkGeo = new THREE.CylinderGeometry(0.15 * scale, 0.2 * scale, trunkHeight, 8);
            const trunkMat = new THREE.MeshStandardMaterial({ color: 0x8b5a3c, roughness: 0.8, metalness: 0.0 });
            const trunk = new THREE.Mesh(trunkGeo, trunkMat);
            trunk.position.y = trunkHeight / 2;
            trunk.castShadow = true;
            trunk.receiveShadow = true;
            group.add(trunk);

            // Foliage layers
            const foliageColors = [0x3d7a28, 0x4a9030, 0x35851f];
            for (let i = 0; i < 3; i++) {
                const foliageGeo = new THREE.ConeGeometry(0.75 * scale * (1 - i * 0.25), 0.9 * scale, 10);
                const foliageMat = new THREE.MeshStandardMaterial({
                    color: foliageColors[i],
                    roughness: 0.7,
                    metalness: 0.0,
                });
                const foliage = new THREE.Mesh(foliageGeo, foliageMat);
                foliage.position.y = trunkHeight + i * 0.55 * scale;
                foliage.castShadow = true;
                foliage.receiveShadow = true;
                group.add(foliage);
            }
            group.position.set(x, 0, z);
            return group;
        }

        // ============ HELPER: CREATE FENCE ============
        function createFence(houseWidth, houseDepth, offset = 4.5) {
            const group = new THREE.Group();
            const postGeo = new THREE.CylinderGeometry(0.08, 0.1, 1.3, 8);
            const postMat = new THREE.MeshStandardMaterial({ color: 0xf5f0e8, roughness: 0.5, metalness: 0.05 });
            const railGeoH = new THREE.BoxGeometry(1, 0.08, 0.06);
            const railMat = new THREE.MeshStandardMaterial({ color: 0xf5f0e8, roughness: 0.5, metalness: 0.05 });

            const halfW = houseWidth / 2 + offset;
            const halfD = houseDepth / 2 + offset;

            // Front and back fences
            for (let side = -1; side <= 1; side += 2) {
                const z = side * halfD;
                for (let x = -halfW; x <= halfW; x += 0.9) {
                    const post = new THREE.Mesh(postGeo, postMat);
                    post.position.set(x, 0.65, z);
                    post.castShadow = true;
                    post.receiveShadow = true;
                    group.add(post);
                }
                // Rails
                for (let railY = 0.35; railY <= 1.0; railY += 0.65) {
                    const rail = new THREE.Mesh(new THREE.BoxGeometry(halfW * 2, 0.07, 0.05), railMat);
                    rail.position.set(0, railY, z);
                    rail.castShadow = true;
                    group.add(rail);
                }
            }

            // Side fences
            for (let side = -1; side <= 1; side += 2) {
                const x = side * halfW;
                for (let z = -halfD; z <= halfD; z += 0.9) {
                    const post = new THREE.Mesh(postGeo, postMat);
                    post.position.set(x, 0.65, z);
                    post.castShadow = true;
                    post.receiveShadow = true;
                    group.add(post);
                }
                for (let railY = 0.35; railY <= 1.0; railY += 0.65) {
                    const rail = new THREE.Mesh(new THREE.BoxGeometry(0.05, 0.07, halfD * 2), railMat);
                    rail.position.set(x, railY, 0);
                    rail.castShadow = true;
                    group.add(rail);
                }
            }

            // Gate posts (front entrance)
            const gatePostGeo = new THREE.CylinderGeometry(0.12, 0.14, 1.6, 8);
            const gatePostMat = new THREE.MeshStandardMaterial({ color: 0xffffff, roughness: 0.3, metalness: 0.2 });
            const gatePost1 = new THREE.Mesh(gatePostGeo, gatePostMat);
            gatePost1.position.set(-0.8, 0.8, halfD);
            gatePost1.castShadow = true;
            group.add(gatePost1);
            const gatePost2 = new THREE.Mesh(gatePostGeo, gatePostMat);
            gatePost2.position.set(0.8, 0.8, halfD);
            gatePost2.castShadow = true;
            group.add(gatePost2);

            return group;
        }

        // ============ HELPER: CREATE PATHWAY ============
        function createPathway(houseDepth) {
            const group = new THREE.Group();
            const pathLength = 5;
            const pathWidth = 1.2;
            const stoneColors = [0xc8b89a, 0xd4c5a9, 0xbfae8e, 0xccbb99, 0xd0c0a5];

            for (let i = 0; i < 8; i++) {
                const stoneGeo = new THREE.BoxGeometry(pathWidth - 0.05, 0.06, 0.55 + Math.random() * 0.3);
                const stoneMat = new THREE.MeshStandardMaterial({
                    color: stoneColors[Math.floor(Math.random() * stoneColors.length)],
                    roughness: 0.55,
                    metalness: 0.05,
                });
                const stone = new THREE.Mesh(stoneGeo, stoneMat);
                stone.position.set(0, 0.03, houseDepth / 2 + 0.4 + i * 0.6);
                stone.receiveShadow = true;
                stone.castShadow = true;
                stone.rotation.y = (Math.random() - 0.5) * 0.1;
                group.add(stone);
            }
            return group;
        }

        // ============ HELPER: CREATE FLOWER BED ============
        function createFlowerBed(x, z) {
            const group = new THREE.Group();
            const flowerColors = [0xff6b8a, 0xff4081, 0xffab40, 0xffd740, 0xe040fb, 0x40c4ff, 0xff5252,
            0xff8a80];
            const potGeo = new THREE.CylinderGeometry(0.15, 0.18, 0.5, 8);
            const potMat = new THREE.MeshStandardMaterial({ color: 0x8d6e63, roughness: 0.6, metalness: 0.1 });
            const pot = new THREE.Mesh(potGeo, potMat);
            pot.position.y = 0.25;
            pot.castShadow = true;
            pot.receiveShadow = true;
            group.add(pot);

            const flowerColor = flowerColors[Math.floor(Math.random() * flowerColors.length)];
            const flowerGeo = new THREE.SphereGeometry(0.2, 8, 6);
            const flowerMat = new THREE.MeshStandardMaterial({
                color: flowerColor,
                roughness: 0.3,
                metalness: 0.0,
                emissive: flowerColor,
                emissiveIntensity: 0.15,
            });
            const flower = new THREE.Mesh(flowerGeo, flowerMat);
            flower.position.y = 0.55;
            flower.castShadow = true;
            group.add(flower);

            // Leaves
            const leafGeo = new THREE.ConeGeometry(0.12, 0.3, 6);
            const leafMat = new THREE.MeshStandardMaterial({ color: 0x4caf50, roughness: 0.5 });
            for (let i = 0; i < 3; i++) {
                const leaf = new THREE.Mesh(leafGeo, leafMat);
                leaf.position.y = 0.35 + i * 0.1;
                leaf.position.x = (Math.random() - 0.5) * 0.25;
                leaf.position.z = (Math.random() - 0.5) * 0.25;
                leaf.rotation.z = (Math.random() - 0.5) * 1;
                group.add(leaf);
            }

            group.position.set(x, 0, z);
            return group;
        }

        // ============ MAIN BUILD FUNCTION ============
        function buildHouse() {
            // Clear house group
            while (houseGroup.children.length > 0) {
                const child = houseGroup.children[0];
                disposeObject(child);
                houseGroup.remove(child);
            }

            // Determine dimensions based on structure type
            let mainWidth = 4,
                mainDepth = 3,
                mainHeight = 2.5;
            let hasWing = false,
                wingWidth = 0,
                wingDepth = 0,
                wingX = 0,
                wingZ = 0;
            let hasGarage = false,
                garageWidth = 0,
                garageDepth = 0,
                garageHeight = 0,
                garageX = 0,
                garageZ = 0;
            let isTwoStory = false;

            if (structureType === 'lshape') {
                hasWing = true;
                wingWidth = 1.6;
                wingDepth = 2.2;
                wingX = mainWidth / 2 - 0.3;
                wingZ = mainDepth / 2 + wingDepth / 2 - 0.4;
            } else if (structureType === 'garage') {
                hasGarage = true;
                garageWidth = 2.2;
                garageDepth = 2.6;
                garageHeight = 2.0;
                garageX = mainWidth / 2 + garageWidth / 2 - 0.2;
                garageZ = mainDepth / 2 - garageDepth / 2 + 0.4;
            } else if (structureType === 'twostory') {
                isTwoStory = true;
                mainHeight = 4.6;
            }

            // ===== BUILD MAIN HOUSE WALLS =====
            const wallMat = createMat(wallColor, 0.55, 0.04);
            const mainWallGeo = new THREE.BoxGeometry(mainWidth, mainHeight, mainDepth);
            const mainWall = new THREE.Mesh(mainWallGeo, wallMat);
            mainWall.position.y = mainHeight / 2;
            mainWall.castShadow = true;
            mainWall.receiveShadow = true;
            houseGroup.add(mainWall);

            // Foundation
            const foundationGeo = new THREE.BoxGeometry(mainWidth + 0.2, 0.25, mainDepth + 0.2);
            const foundationMat = new THREE.MeshStandardMaterial({ color: 0x777777, roughness: 0.5, metalness: 0.2 });
            const foundation = new THREE.Mesh(foundationGeo, foundationMat);
            foundation.position.y = 0.125;
            foundation.receiveShadow = true;
            foundation.castShadow = true;
            houseGroup.add(foundation);

            // ===== BUILD WING (L-SHAPE) =====
            if (hasWing) {
                const wingWallGeo = new THREE.BoxGeometry(wingWidth, mainHeight, wingDepth);
                const wingWall = new THREE.Mesh(wingWallGeo, wallMat.clone());
                wingWall.position.set(wingX, mainHeight / 2, wingZ);
                wingWall.castShadow = true;
                wingWall.receiveShadow = true;
                houseGroup.add(wingWall);

                const wingFoundationGeo = new THREE.BoxGeometry(wingWidth + 0.2, 0.25, wingDepth + 0.2);
                const wingFoundation = new THREE.Mesh(wingFoundationGeo, foundationMat.clone());
                wingFoundation.position.set(wingX, 0.125, wingZ);
                wingFoundation.receiveShadow = true;
                wingFoundation.castShadow = true;
                houseGroup.add(wingFoundation);
            }

            // ===== BUILD GARAGE =====
            if (hasGarage) {
                const garageWallGeo = new THREE.BoxGeometry(garageWidth, garageHeight, garageDepth);
                const garageWall = new THREE.Mesh(garageWallGeo, wallMat.clone());
                garageWall.position.set(garageX, garageHeight / 2, garageZ);
                garageWall.castShadow = true;
                garageWall.receiveShadow = true;
                houseGroup.add(garageWall);

                const garageFoundationGeo = new THREE.BoxGeometry(garageWidth + 0.2, 0.25, garageDepth + 0.2);
                const garageFoundation = new THREE.Mesh(garageFoundationGeo, foundationMat.clone());
                garageFoundation.position.set(garageX, 0.125, garageZ);
                garageFoundation.receiveShadow = true;
                garageFoundation.castShadow = true;
                houseGroup.add(garageFoundation);

                // Garage door
                const gDoorGeo = new THREE.BoxGeometry(garageWidth - 0.5, 1.8, 0.08);
                const gDoorMat = new THREE.MeshStandardMaterial({
                    color: new THREE.Color(doorColor).multiplyScalar(0.85),
                    roughness: 0.4,
                    metalness: 0.2,
                });
                const gDoor = new THREE.Mesh(gDoorGeo, gDoorMat);
                gDoor.position.set(garageX, 0.95, garageZ + garageDepth / 2);
                gDoor.castShadow = true;
                houseGroup.add(gDoor);

                // Garage door lines
                for (let gy = 0.3; gy <= 1.5; gy += 0.6) {
                    const lineGeo = new THREE.BoxGeometry(garageWidth - 0.5, 0.04, 0.09);
                    const line = new THREE.Mesh(lineGeo, new THREE.MeshStandardMaterial({ color: 0x333333,
                        roughness: 0.3, metalness: 0.4 }));
                    line.position.set(garageX, gy, garageZ + garageDepth / 2 + 0.01);
                    houseGroup.add(line);
                }
            }

            // ===== BUILD ROOF =====
            const roofHeight = isTwoStory ? 1.6 : 1.3;
            const roofGroup = new THREE.Group();

            if (roofType === 'gable') {
                const gableRoof = createGableRoof(mainWidth, mainDepth, roofHeight);
                gableRoof.position.y = mainHeight;
                roofGroup.add(gableRoof);

                if (hasWing) {
                    const wingRoof = createGableRoof(wingDepth, wingWidth, roofHeight * 0.85);
                    wingRoof.rotation.y = Math.PI / 2;
                    wingRoof.position.set(wingX, mainHeight, wingZ);
                    roofGroup.add(wingRoof);
                }
                if (hasGarage) {
                    const garageRoof = createGableRoof(garageWidth, garageDepth, roofHeight * 0.7);
                    garageRoof.position.y = garageHeight;
                    garageRoof.position.x = garageX;
                    garageRoof.position.z = garageZ;
                    roofGroup.add(garageRoof);
                }
            } else if (roofType === 'flat') {
                const flatRoof = createFlatRoof(mainWidth, mainDepth);
                flatRoof.position.y = mainHeight;
                roofGroup.add(flatRoof);

                if (hasWing) {
                    const wingFlat = createFlatRoof(wingWidth, wingDepth);
                    wingFlat.position.set(wingX, mainHeight, wingZ);
                    roofGroup.add(wingFlat);
                }
                if (hasGarage) {
                    const garageFlat = createFlatRoof(garageWidth, garageDepth);
                    garageFlat.position.set(garageX, garageHeight, garageZ);
                    roofGroup.add(garageFlat);
                }
            } else if (roofType === 'pyramid') {
                const pyramidRoof = createPyramidRoof(mainWidth, mainDepth, roofHeight);
                pyramidRoof.position.y = mainHeight;
                roofGroup.add(pyramidRoof);

                if (hasWing) {
                    const wingPyramid = createPyramidRoof(wingWidth, wingDepth, roofHeight * 0.8);
                    wingPyramid.position.set(wingX, mainHeight, wingZ);
                    roofGroup.add(wingPyramid);
                }
                if (hasGarage) {
                    const garagePyramid = createPyramidRoof(garageWidth, garageDepth, roofHeight * 0.65);
                    garagePyramid.position.set(garageX, garageHeight, garageZ);
                    roofGroup.add(garagePyramid);
                }
            } else if (roofType === 'hip') {
                const hipRoof = createHipRoof(mainWidth, mainDepth, roofHeight);
                hipRoof.position.y = mainHeight;
                roofGroup.add(hipRoof);

                if (hasWing) {
                    const wingHip = createHipRoof(wingWidth, wingDepth, roofHeight * 0.8);
                    wingHip.position.set(wingX, mainHeight, wingZ);
                    roofGroup.add(wingHip);
                }
                if (hasGarage) {
                    const garageHip = createHipRoof(garageWidth, garageDepth, roofHeight * 0.65);
                    garageHip.position.set(garageX, garageHeight, garageZ);
                    roofGroup.add(garageHip);
                }
            }
            houseGroup.add(roofGroup);

            // ===== DOOR (on front face: +Z) =====
            const doorGroup = createDoor();
            doorGroup.position.set(0, 0, mainDepth / 2);
            houseGroup.add(doorGroup);

            // ===== WINDOWS =====
            const windowY1 = mainHeight * 0.55;
            const windowY2 = isTwoStory ? mainHeight * 0.78 : null;
            const windowPositions = [
                // Front face (+Z) - flanking door
                { x: -1.1, y: windowY1, z: mainDepth / 2 + 0.03, ry: 0 },
                { x: 1.1, y: windowY1, z: mainDepth / 2 + 0.03, ry: 0 },
                // Back face (-Z)
                { x: -1.1, y: windowY1, z: -mainDepth / 2 - 0.03, ry: Math.PI },
                { x: 1.1, y: windowY1, z: -mainDepth / 2 - 0.03, ry: Math.PI },
                // Left face (-X)
                { x: -mainWidth / 2 - 0.03, y: windowY1, z: -0.6, ry: -Math.PI / 2 },
                { x: -mainWidth / 2 - 0.03, y: windowY1, z: 0.6, ry: -Math.PI / 2 },
                // Right face (+X)
                { x: mainWidth / 2 + 0.03, y: windowY1, z: -0.6, ry: Math.PI / 2 },
                { x: mainWidth / 2 + 0.03, y: windowY1, z: 0.6, ry: Math.PI / 2 },
            ];

            if (isTwoStory && windowY2) {
                windowPositions.push(
                    { x: -1.1, y: windowY2, z: mainDepth / 2 + 0.03, ry: 0 },
                    { x: 1.1, y: windowY2, z: mainDepth / 2 + 0.03, ry: 0 },
                    { x: -1.1, y: windowY2, z: -mainDepth / 2 - 0.03, ry: Math.PI },
                    { x: 1.1, y: windowY2, z: -mainDepth / 2 - 0.03, ry: Math.PI },
                    { x: -mainWidth / 2 - 0.03, y: windowY2, z: -0.6, ry: -Math.PI / 2 },
                    { x: -mainWidth / 2 - 0.03, y: windowY2, z: 0.6, ry: -Math.PI / 2 },
                    { x: mainWidth / 2 + 0.03, y: windowY2, z: -0.6, ry: Math.PI / 2 },
                    { x: mainWidth / 2 + 0.03, y: windowY2, z: 0.6, ry: Math.PI / 2 },
                );
            }

            // Filter out windows that would overlap with wing/garage
            const filteredPositions = windowPositions.filter(pos => {
                if (hasWing && pos.x > mainWidth / 2 - 0.5 && pos.z > mainDepth / 2 - 0.3) return false;
                if (hasGarage && pos.x > mainWidth / 2 - 0.5 && pos.z < -mainDepth / 2 + 0.5) return false;
                return true;
            });

            filteredPositions.forEach(pos => {
                const win = createWindow(0.7, 0.95);
                win.position.set(pos.x, pos.y, pos.z);
                win.rotation.y = pos.ry;
                houseGroup.add(win);
            });

            // Wing windows
            if (hasWing) {
                const wingWindowPositions = [
                    { x: wingX + wingWidth / 2 + 0.03, y: windowY1, z: wingZ, ry: Math.PI / 2 },
                    { x: wingX - wingWidth / 2 - 0.03, y: windowY1, z: wingZ, ry: -Math.PI / 2 },
                    { x: wingX, y: windowY1, z: wingZ + wingDepth / 2 + 0.03, ry: 0 },
                ];
                wingWindowPositions.forEach(pos => {
                    const win = createWindow(0.6, 0.85);
                    win.position.set(pos.x, pos.y, pos.z);
                    win.rotation.y = pos.ry;
                    houseGroup.add(win);
                });
            }

            // Garage windows
            if (hasGarage) {
                const gwX = garageX + garageWidth / 2 + 0.03;
                const gwZ = garageZ;
                const gWin = createWindow(0.55, 0.75);
                gWin.position.set(gwX, garageHeight * 0.55, gwZ);
                gWin.rotation.y = Math.PI / 2;
                houseGroup.add(gWin);
            }

            // ===== CHIMNEY =====
            if (showChimney) {
                const chimney = createChimney(mainHeight, mainHeight + (roofType === 'flat' ? 0.3 : roofHeight));
                houseGroup.add(chimney);
            }

            // ===== FENCE =====
            if (showFence) {
                const fence = createFence(mainWidth, mainDepth, 4.5);
                houseGroup.add(fence);
            }

            // ===== TREES =====
            if (showTrees) {
                const treePositions = [
                    { x: -4.5, z: -3.5, s: 1.1 },
                    { x: 4.5, z: -3.5, s: 0.95 },
                    { x: -4.8, z: 3.5, s: 1.0 },
                    { x: 4.8, z: 3.5, s: 1.05 },
                    { x: -3.5, z: -4.5, s: 0.85 },
                    { x: 3.5, z: -4.5, s: 0.9 },
                ];
                treePositions.forEach(tp => {
                    const tree = createTree(tp.x, tp.z, tp.s);
                    houseGroup.add(tree);
                });
            }

            // ===== PATHWAY =====
            if (showPathway) {
                const pathway = createPathway(mainDepth);
                houseGroup.add(pathway);
            }

            // ===== FLOWER BEDS =====
            if (showGarden) {
                const flowerPositions = [
                    { x: -mainWidth / 2 - 1.2, z: -mainDepth / 2 + 0.5 },
                    { x: -mainWidth / 2 - 1.2, z: mainDepth / 2 - 0.5 },
                    { x: mainWidth / 2 + 1.2, z: -mainDepth / 2 + 0.5 },
                    { x: mainWidth / 2 + 1.2, z: mainDepth / 2 - 0.5 },
                    { x: -mainWidth / 2 + 0.8, z: -mainDepth / 2 - 1.2 },
                    { x: mainWidth / 2 - 0.8, z: -mainDepth / 2 - 1.2 },
                ];
                flowerPositions.forEach(fp => {
                    const bed = createFlowerBed(fp.x, fp.z);
                    houseGroup.add(bed);
                });
            }
        }

        // ============ DISPOSE HELPER ============
        function disposeObject(obj) {
            if (!obj) return;
            obj.traverse(child => {
                if (child.geometry) child.geometry.dispose();
                if (child.material) {
                    if (Array.isArray(child.material)) {
                        child.material.forEach(m => m.dispose());
                    } else {
                        child.material.dispose();
                    }
                }
            });
        }

        // ============ UPDATE ALL MATERIALS ============
        function updateAllMaterials() {
            houseGroup.traverse(child => {
                if (child.material && child.material.color) {
                    const hex = '#' + child.material.color.getHexString();
                    // Update based on context - we rebuild instead for accuracy
                }
            });
            buildHouse();
        }

        // ============ UI: COLOR PRESETS ============
        function createColorPresets(containerId, inputElement, colorList, onChangeCallback) {
            const container = document.getElementById(containerId);
            if (!container) return;
            container.innerHTML = '';
            colorList.forEach(colorHex => {
                const dot = document.createElement('span');
                dot.className = 'color-dot';
                dot.style.backgroundColor = colorHex;
                dot.title = colorHex;
                dot.addEventListener('click', () => {
                    inputElement.value = colorHex;
                    // Remove active from all siblings
                    container.querySelectorAll('.color-dot').forEach(d => d.classList.remove(
                        'active-dot'));
                    dot.classList.add('active-dot');
                    onChangeCallback(colorHex);
                });
                // Mark active if matches current
                if (colorHex.toLowerCase() === inputElement.value.toLowerCase()) {
                    dot.classList.add('active-dot');
                }
                container.appendChild(dot);
            });
        }

        const wallPresets = ['#f5e6d3', '#fdf5e6', '#e8dcc8', '#d4c4a8', '#ffffff', '#f0e0c0', '#e8d5b7', '#c9b99a',
            '#b8a88a', '#a89878'
        ];
        const roofPresets = ['#8b3a3a', '#6b2f2f', '#4a2020', '#a0522d', '#333333', '#555555', '#7b3f3f', '#2c2c2c',
            '#5c3a3a', '#1a1a1a'
        ];
        const doorPresets = ['#5d3a1a', '#4a2a10', '#6b4423', '#3e2010', '#8b5a2b', '#a0522d', '#ffffff', '#2c1810',
            '#7b5b3a', '#1a0a00'
        ];
        const windowPresets = ['#e8f0f8', '#d0e0f0', '#c0d8e8', '#ffffff', '#e0e8f0', '#f0f4f8', '#c8d8e8', '#dce8f0',
            '#b8c8d8', '#eaf2f8'
        ];

        createColorPresets('wall-presets', wallColorInput, wallPresets, (color) => {
            wallColor = color;
            buildHouse();
        });
        createColorPresets('roof-presets', roofColorInput, roofPresets, (color) => {
            roofColor = color;
            buildHouse();
        });
        createColorPresets('door-presets', doorColorInput, doorPresets, (color) => {
            doorColor = color;
            buildHouse();
        });
        createColorPresets('window-presets', windowColorInput, windowPresets, (color) => {
            windowColor = color;
            buildHouse();
        });

        // ============ UI: STRUCTURE BUTTONS ============
        document.getElementById('structure-btns').addEventListener('click', (e) => {
            const btn = e.target.closest('.btn-option');
            if (!btn) return;
            document.querySelectorAll('#structure-btns .btn-option').forEach(b => b.classList.remove(
                'active'));
            btn.classList.add('active');
            structureType = btn.dataset.structure;
            buildHouse();
        });

        // ============ UI: ROOF BUTTONS ============
        document.getElementById('roof-btns').addEventListener('click', (e) => {
            const btn = e.target.closest('.btn-option');
            if (!btn) return;
            document.querySelectorAll('#roof-btns .btn-option').forEach(b => b.classList.remove('active'));
            btn.classList.add('active');
            roofType = btn.dataset.roof;
            buildHouse();
        });

        // ============ UI: COLOR INPUTS ============
        wallColorInput.addEventListener('input', () => {
            wallColor = wallColorInput.value;
            buildHouse();
            updateActiveDot('wall-presets', wallColor);
        });
        roofColorInput.addEventListener('input', () => {
            roofColor = roofColorInput.value;
            buildHouse();
            updateActiveDot('roof-presets', roofColor);
        });
        doorColorInput.addEventListener('input', () => {
            doorColor = doorColorInput.value;
            buildHouse();
            updateActiveDot('door-presets', doorColor);
        });
        windowColorInput.addEventListener('input', () => {
            windowColor = windowColorInput.value;
            buildHouse();
            updateActiveDot('window-presets', windowColor);
        });

        function updateActiveDot(containerId, colorHex) {
            const container = document.getElementById(containerId);
            if (!container) return;
            container.querySelectorAll('.color-dot').forEach(d => {
                d.classList.remove('active-dot');
                if (d.style.backgroundColor.toLowerCase() === colorHex.toLowerCase() ||
                    d.style.backgroundColor.replace(/\s/g, '') === colorHex) {
                    d.classList.add('active-dot');
                }
            });
        }

        // ============ UI: TOGGLES ============
        toggleChimney.addEventListener('change', () => { showChimney = toggleChimney.checked;
            buildHouse(); });
        toggleTrees.addEventListener('change', () => { showTrees = toggleTrees.checked;
            buildHouse(); });
        toggleFence.addEventListener('change', () => { showFence = toggleFence.checked;
            buildHouse(); });
        toggleGarden.addEventListener('change', () => { showGarden = toggleGarden.checked;
            buildHouse(); });
        togglePathway.addEventListener('change', () => { showPathway = togglePathway.checked;
            buildHouse(); });

        // ============ UI: RESET ============
        btnReset.addEventListener('click', () => {
            structureType = 'simple';
            roofType = 'gable';
            wallColor = '#f5e6d3';
            roofColor = '#8b3a3a';
            doorColor = '#5d3a1a';
            windowColor = '#e8f0f8';
            showChimney = true;
            showTrees = true;
            showFence = true;
            showGarden = true;
            showPathway = true;

            wallColorInput.value = wallColor;
            roofColorInput.value = roofColor;
            doorColorInput.value = doorColor;
            windowColorInput.value = windowColor;
            toggleChimney.checked = true;
            toggleTrees.checked = true;
            toggleFence.checked = true;
            toggleGarden.checked = true;
            togglePathway.checked = true;

            document.querySelectorAll('#structure-btns .btn-option').forEach(b => b.classList.remove('active'));
            document.querySelector('#structure-btns [data-structure="simple"]')?.classList.add('active');
            document.querySelectorAll('#roof-btns .btn-option').forEach(b => b.classList.remove('active'));
            document.querySelector('#roof-btns [data-roof="gable"]')?.classList.add('active');

            createColorPresets('wall-presets', wallColorInput, wallPresets, (c) => { wallColor = c;
                buildHouse(); });
            createColorPresets('roof-presets', roofColorInput, roofPresets, (c) => { roofColor = c;
                buildHouse(); });
            createColorPresets('door-presets', doorColorInput, doorPresets, (c) => { doorColor = c;
                buildHouse(); });
            createColorPresets('window-presets', windowColorInput, windowPresets, (c) => { windowColor = c;
                buildHouse(); });

            buildHouse();
            controls.target.set(0, 1.6, 0);
            camera.position.set(9, 6.5, 10);
            controls.update();
        });

        // ============ KEYBOARD SHORTCUTS ============
        window.addEventListener('keydown', (e) => {
            switch (e.key.toLowerCase()) {
                case '1':
                    structureType = 'simple';
                    updateStructureUI();
                    buildHouse();
                    break;
                case '2':
                    structureType = 'lshape';
                    updateStructureUI();
                    buildHouse();
                    break;
                case '3':
                    structureType = 'garage';
                    updateStructureUI();
                    buildHouse();
                    break;
                case '4':
                    structureType = 'twostory';
                    updateStructureUI();
                    buildHouse();
                    break;
                case 'r':
                    controls.autoRotate = !controls.autoRotate;
                    break;
                case 'f':
                    controls.target.set(0, 1.6, 0);
                    camera.position.set(9, 6.5, 10);
                    controls.update();
                    break;
                case 't':
                    controls.target.set(0, 1.6, 0);
                    camera.position.set(0, 10, 0.5);
                    controls.update();
                    break;
            }
        });

        function updateStructureUI() {
            document.querySelectorAll('#structure-btns .btn-option').forEach(b => b.classList.remove('active'));
            const sel = document.querySelector(`#structure-btns [data-structure="${structureType}"]`);
            if (sel) sel.classList.add('active');
        }

        // ============ RESIZE HANDLER ============
        window.addEventListener('resize', () => {
            camera.aspect = container.clientWidth / container.clientHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(container.clientWidth, container.clientHeight);
        });

        // ============ INITIAL BUILD ============
        buildHouse();

        // ============ ANIMATION LOOP ============
        function animate() {
            requestAnimationFrame(animate);
            controls.update();
            renderer.render(scene, camera);
        }
        animate();

        // ============ DOUBLE CLICK TO FOCUS ============
        renderer.domElement.addEventListener('dblclick', () => {
            controls.target.set(0, 1.6, 0);
            camera.position.set(9, 6.5, 10);
            controls.update();
        });

        console.log('🏠 Dea Nur Ramadani - 3D House Builder siap!');
        console.log('🖱️  Klik & seret untuk memutar | Scroll untuk zoom | Klik kanan untuk pan');
        console.log('⌨️  Shortcut: 1-4 = struktur | R = auto-rotate | F = reset view | T = top view');
    </script>
</body>
</html>
