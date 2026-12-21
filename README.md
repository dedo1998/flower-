إليك كود لملف HTML + Three.js كامل، مصمم خصيصاً ليشتغل على شاشة الهاتف فوراً وبأداء سلس ومظهر متوهج رائع (باقة الورد المضيئة مع شريط فيونكة ونقاط تتلألأ وتدور عند لمس الشاشة):
كيفية تشغيله على هاتفك:
 * انسخ الكود بالكامل أدناه.
 * احفظه في ملف باسم flower.html على هاتفك:
   * على الآيفون: افتح تطبيق "الملاحظات" أو تطبيق "الملفات" وأنشئ ملفاً نصياً واحفظه باسم flower.html ثم افتحه عبر Safari أو Chrome.
   * على الأندرويد: افتح أي تطبيق مدير ملفات أو محرر نصوص (مثل Acode أو QuickEdit) واحفظ الملف باسم flower.html وافتحه بالمتصفح.
 * أو الأسهل: يمكنك رفعه مجاناً على مواقع مثل Codepen أو GitHub Pages لتفتحه كرابط مباشر في أي وقت.
<!DOCTYPE html>
<html lang="ar">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>ورد ما يذبل ✨</title>
    <style>
        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            user-select: none;
            -webkit-user-select: none;
        }
        body {
            background-color: #050508;
            overflow: hidden;
            width: 100vw;
            height: 100vh;
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Helvetica Neue", Arial, sans-serif;
        }
        #canvas-container {
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
        }
        .ui-overlay {
            position: absolute;
            bottom: 40px;
            left: 50%;
            transform: translateX(-50%);
            text-align: center;
            color: #ffffff;
            pointer-events: none;
            z-index: 10;
            text-shadow: 0 0 10px rgba(255, 105, 180, 0.8), 0 0 20px rgba(255, 192, 203, 0.4);
        }
        .title {
            font-size: 24px;
            font-weight: 700;
            letter-spacing: 1px;
            margin-bottom: 6px;
            animation: glow 2s ease-in-out infinite alternate;
        }
        .subtitle {
            font-size: 13px;
            opacity: 0.75;
            letter-spacing: 0.5px;
        }
        @keyframes glow {
            from { text-shadow: 0 0 10px #ff69b4, 0 0 20px #ff69b4, 0 0 30px #ff1493; }
            to { text-shadow: 0 0 15px #ffb6c1, 0 0 25px #ff69b4, 0 0 40px #ff1493; }
        }
    </style>
    <!-- استدعاء مكتبة Three.js من CDN -->
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
</head>
<body>

    <div id="canvas-container"></div>

    <div class="ui-overlay">
        <div class="title">وردٌ ما يذبل ✨</div>
        <div class="subtitle">المس الشاشة للتدوير والتفاعل</div>
    </div>

    <script>
        // إعداد المشهد والكاميرا والمصيّر
        const container = document.getElementById('canvas-container');
        const scene = new THREE.Scene();
        scene.fog = new THREE.FogExp2(0x050508, 0.04);

        const camera = new THREE.PerspectiveCamera(55, window.innerWidth / window.innerHeight, 0.1, 100);
        camera.position.set(0, 0.8, 4.8);

        const renderer = new THREE.WebGLRenderer({ antialias: true, alpha: false });
        renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
        renderer.setSize(window.innerWidth, window.innerHeight);
        container.appendChild(renderer.domElement);

        // مجموعة الباقة الأساسية
        const bouquetGroup = new THREE.Group();
        bouquetGroup.position.y = -0.4;
        scene.add(bouquetGroup);

        // دالة لتوليد الوردة اللولبية بـ 3500 نقطة متوهجة
        function createRose(cx, cy, cz, scale = 1.0, tiltX = 0, tiltZ = 0) {
            const count = 3500;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);
            const sizes = new Float32Array(count);

            for (let i = 0; i < count; i++) {
                const t = i / count;
                const theta = t * 15 * Math.PI; // التفاف البتلات الحلزوني
                
                // معادلة بتلات الوردة الرياضية
                const r = scale * (0.08 + 0.58 * Math.pow(t, 0.75)) * (0.85 + 0.25 * Math.sin(5 * theta));
                const x = r * Math.cos(theta);
                const z = r * Math.sin(theta);
                const y = scale * (0.35 * Math.pow(t, 1.25) + 0.08 * Math.cos(5 * theta) * t);

                // تطبيق الدوران والتدوير لكل وردة
                let rx = x;
                let ry = y;
                let rz = z;

                // تدوير حول X
                let ty = ry * Math.cos(tiltX) - rz * Math.sin(tiltX);
                let tz = ry * Math.sin(tiltX) + rz * Math.cos(tiltX);
                ry = ty; rz = tz;

                // تدوير حول Z
                let tx = rx * Math.cos(tiltZ) - ry * Math.sin(tiltZ);
                ty = rx * Math.sin(tiltZ) + ry * Math.cos(tiltZ);
                rx = tx; ry = ty;

                positions[i * 3] = cx + rx;
                positions[i * 3 + 1] = cy + ry;
                positions[i * 3 + 2] = cz + rz;

                // تدرج لوني أبيض متوهج إلى وردي ناعم
                const brightness = 0.7 + 0.3 * t;
                colors[i * 3] = brightness;
                colors[i * 3 + 1] = brightness * (0.88 - 0.12 * t);
                colors[i * 3 + 2] = brightness * (0.95 - 0.05 * t);

                sizes[i] = (1.5 + Math.random() * 1.5) * (0.8 + 0.4 * t);
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            // مادة النقاط مع دمج جمعي (Additive Blending)
            const material = new THREE.PointsMaterial({
                size: 0.038,
                vertexColors: true,
                transparent: true,
                opacity: 0.85,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            return new THREE.Points(geometry, material);
        }

        // غلاف الباقة (المخروط الورقي) والسيقان
        function createWrap() {
            const count = 4500;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);

            for (let i = 0; i < count; i++) {
                const u = Math.random();
                const v = Math.random() * 2 * Math.PI;
                const y = -1.6 + u * 2.1;
                const radius = 0.16 + Math.pow(u, 1.25) * 1.15;
                const wave = 0.07 * Math.sin(7 * v) * Math.pow(u, 1.4);
                const r = radius + wave;

                positions[i * 3] = r * Math.cos(v);
                positions[i * 3 + 1] = y;
                positions[i * 3 + 2] = r * Math.sin(v);

                // لون أبيض لؤلؤي/فضي خفيف متوهج
                colors[i * 3] = 0.85;
                colors[i * 3 + 1] = 0.85;
                colors[i * 3 + 2] = 0.92;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            const material = new THREE.PointsMaterial({
                size: 0.024,
                vertexColors: true,
                transparent: true,
                opacity: 0.45,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            return new THREE.Points(geometry, material);
        }

        // شريط الباقة (الفيونكة)
        function createRibbon() {
            const count = 2200;
            const positions = new Float32Array(count * 3);
            const colors = new Float32Array(count * 3);

            for (let i = 0; i < count; i++) {
                const t = (i / count) * 2 * Math.PI;

                if (i < count * 0.5) {
                    // حلقة الفيونكة الأساسية
                    const angle = (i / (count * 0.5)) * 2 * Math.PI;
                    positions[i * 3] = 0.52 * Math.sin(angle);
                    positions[i * 3 + 1] = -0.75 + 0.18 * Math.sin(2 * angle);
                    positions[i * 3 + 2] = 0.38 + 0.12 * Math.cos(angle);
                } else {
                    // ذيل الشريط المتدلي
                    const progress = (i - count * 0.5) / (count * 0.5);
                    const side = (i % 2 === 0) ? -1 : 1;
                    positions[i * 3] = side * (0.08 + 0.35 * progress + 0.06 * Math.sin(progress * 6));
                    positions[i * 3 + 1] = -0.82 - 0.75 * progress;
                    positions[i * 3 + 2] = 0.38 + 0.05 * Math.cos(progress * 4);
                }

                colors[i * 3] = 0.95;
                colors[i * 3 + 1] = 0.90;
                colors[i * 3 + 2] = 0.95;
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            geometry.setAttribute('color', new THREE.BufferAttribute(colors, 3));

            const material = new THREE.PointsMaterial({
                size: 0.028,
                vertexColors: true,
                transparent: true,
                opacity: 0.75,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            return new THREE.Points(geometry, material);
        }

        // نقاط تتلألأ حول الباقة (Sparkles)
        function createAmbientSparkles() {
            const count = 300;
            const positions = new Float32Array(count * 3);
            const velocities = [];

            for (let i = 0; i < count; i++) {
                const r = 1.0 + Math.random() * 1.5;
                const theta = Math.random() * 2 * Math.PI;
                const phi = Math.acos((Math.random() * 2) - 1);

                positions[i * 3] = r * Math.sin(phi) * Math.cos(theta);
                positions[i * 3 + 1] = r * Math.sin(phi) * Math.sin(theta) + 0.2;
                positions[i * 3 + 2] = r * Math.cos(phi);

                velocities.push({
                    y: 0.003 + Math.random() * 0.005,
                    phase: Math.random() * 100
                });
            }

            const geometry = new THREE.BufferGeometry();
            geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));

            const material = new THREE.PointsMaterial({
                size: 0.035,
                color: 0xffe0f0,
                transparent: true,
                opacity: 0.8,
                blending: THREE.AdditiveBlending,
                depthWrite: false
            });

            const points = new THREE.Points(geometry, material);
            points.userData = { velocities };
            return points;
        }

        // بناء الباقة وإضافتها
        const roseConfigs = [
            { cx: 0, cy: 0.55, cz: 0.05, scale: 0.8, tiltX: 0.32, tiltZ: 0 },
            { cx: -0.62, cy: 0.38, cz: 0.25, scale: 0.62, tiltX: 0.5, tiltZ: 0.4 },
            { cx: 0.62, cy: 0.38, cz: 0.25, scale: 0.62, tiltX: 0.5, tiltZ: -0.4 },
            { cx: -0.4, cy: 0.72, cz: -0.35, scale: 0.58, tiltX: 0.2, tiltZ: 0.25 },
            { cx: 0.4, cy: 0.72, cz: -0.35, scale: 0.58, tiltX: 0.2, tiltZ: -0.25 }
        ];

        roseConfigs.forEach(cfg => {
            const rose = createRose(cfg.cx, cfg.cy, cfg.cz, cfg.scale, cfg.tiltX, cfg.tiltZ);
            bouquetGroup.add(rose);
        });

        const wrap = createWrap();
        bouquetGroup.add(wrap);

        const ribbon = createRibbon();
        bouquetGroup.add(ribbon);

        const sparkles = createAmbientSparkles();
        bouquetGroup.add(sparkles);

        // التفاعل باللمس على التلفون
        let isDragging = false;
        let previousTouchX = 0;
        let targetRotationY = 0;
        let targetRotationX = 0;

        window.addEventListener('touchstart', (e) => {
            isDragging = true;
            previousTouchX = e.touches[0].clientX;
        }, { passive: true });

        window.addEventListener('touchmove', (e) => {
            if (!isDragging) return;
            const deltaX = e.touches[0].clientX - previousTouchX;
            targetRotationY += deltaX * 0.007;
            previousTouchX = e.touches[0].clientX;
        }, { passive: true });

        window.addEventListener('touchend', () => {
            isDragging = false;
        });

        // حركة الأنيميشن المستمرة
        let time = 0;
        function animate() {
            requestAnimationFrame(animate);
            time += 0.015;

            // تدوير تلقائي بطيء، وإذا لمس المستخدم يدوّر بنفسه
            if (!isDragging) {
                targetRotationY += 0.0045;
            }

            bouquetGroup.rotation.y += (targetRotationY - bouquetGroup.rotation.y) * 0.06;
            bouquetGroup.rotation.x = 0.12 * Math.sin(time * 0.4);

            // تموج خفيف للشرارة المتطايرة
            const positions = sparkles.geometry.attributes.position.array;
            const vels = sparkles.userData.velocities;
            for (let i = 0; i < vels.length; i++) {
                positions[i * 3 + 1] += vels[i].y;
                positions[i * 3] += Math.sin(time + vels[i].phase) * 0.002;
                if (positions[i * 3 + 1] > 1.5) {
                    positions[i * 3 + 1] = -1.2;
                }
            }
            sparkles.geometry.attributes.position.needsUpdate = true;

            renderer.render(scene, camera);
        }

        animate();

        // تجاوب مع تدوير الشاشة
        window.addEventListener('resize', () => {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        });
    </script>
</body>
</html>

