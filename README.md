
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>NeonFX | Professional Video Editing Orders</title>
    <style>
        /* --- GLOBAL STYLES --- */
        @import url('https://fonts.googleapis.com/css2?family=Orbitron:wght@400;700&family=Roboto:wght@300;400&display=swap');

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
        }

        body {
            background-color: #03050a;
            color: #e0e0e0;
            font-family: 'Roboto', sans-serif;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            min-height: 100vh;
        }

        /* --- DYNAMIC BACKGROUND --- */
        canvas {
            position: fixed;
            top: 0;
            left: 0;
            z-index: -1;
            background: radial-gradient(circle at center, #0b1021 0%, #03050a 100%);
        }

        /* --- GLASSMORPHISM CONTAINER --- */
        .container {
            position: relative;
            background: rgba(11, 16, 33, 0.8);
            backdrop-filter: blur(15px);
            -webkit-backdrop-filter: blur(15px);
            width: 95%;
            max-width: 450px;
            padding: 35px;
            border-radius: 20px;
            border: 1px solid rgba(0, 247, 255, 0.3);
            box-shadow: 0 0 30px rgba(0, 247, 255, 0.15), inset 0 0 15px rgba(168, 85, 247, 0.1);
            animation: fadeIn 1s ease-out;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        header {
            text-align: center;
            margin-bottom: 25px;
        }

        h1 {
            font-family: 'Orbitron', sans-serif;
            font-size: 1.8rem;
            letter-spacing: 2px;
            background: linear-gradient(90deg, #00f7ff, #a855f7);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin-bottom: 5px;
        }

        p.subtitle {
            font-size: 0.75rem;
            text-transform: uppercase;
            letter-spacing: 3px;
            color: #a855f7;
            opacity: 0.8;
        }

        /* --- FORM ELEMENTS --- */
        label {
            display: block;
            margin-top: 15px;
            margin-bottom: 8px;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.75rem;
            color: #00f7ff;
            text-shadow: 0 0 5px rgba(0, 247, 255, 0.5);
        }

        select, input[type="range"] {
            width: 100%;
            padding: 12px;
            background: rgba(15, 23, 42, 0.8);
            color: white;
            border: 1px solid rgba(168, 85, 247, 0.5);
            border-radius: 10px;
            outline: none;
            transition: 0.3s;
        }

        select:hover, select:focus {
            border-color: #00f7ff;
            box-shadow: 0 0 10px rgba(0, 247, 255, 0.3);
        }

        .duration-display {
            display: flex;
            justify-content: space-between;
            align-items: center;
            font-family: 'Orbitron', sans-serif;
            font-size: 0.85rem;
            color: #fff;
            margin-top: 5px;
        }

        /* --- PRICE SECTION --- */
        .price-container {
            text-align: center;
            margin-top: 30px;
            padding: 15px;
            border-top: 1px solid rgba(168, 85, 247, 0.2);
        }

        .price-label {
            font-size: 0.7rem;
            letter-spacing: 2px;
            margin-bottom: 5px;
            color: #e0e0e0;
        }

        .price-value {
            font-family: 'Orbitron', sans-serif;
            font-size: 2.2rem;
            color: #00f7ff;
            text-shadow: 0 0 15px #00f7ff;
        }

        /* --- BUTTON --- */
        .order-btn {
            width: 100%;
            padding: 16px;
            margin-top: 20px;
            border-radius: 12px;
            border: none;
            background: linear-gradient(45deg, #00f7ff, #a855f7);
            color: white;
            font-family: 'Orbitron', sans-serif;
            font-weight: bold;
            font-size: 1rem;
            cursor: pointer;
            transition: 0.4s;
            text-transform: uppercase;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.3);
        }

        .order-btn:hover {
            transform: scale(1.03) translateY(-2px);
            box-shadow: 0 0 25px rgba(0, 247, 255, 0.6);
        }

        /* Range Slider Custom Styling */
        input[type=range] {
            -webkit-appearance: none;
            height: 6px;
            background: #0f172a;
        }
        input[type=range]::-webkit-slider-thumb {
            -webkit-appearance: none;
            height: 18px;
            width: 18px;
            border-radius: 50%;
            background: #00f7ff;
            cursor: pointer;
            box-shadow: 0 0 10px #00f7ff;
        }
    </style>
</head>
<body>

    <canvas id="bg"></canvas>

    <div class="container">
        <header>
            <h1>🎬 NEON<span style="color:#fff;">FX</span></h1>
            <p class="subtitle">Interactive Order Interface</p>
        </header>

        <form id="orderForm">
            <label>Editing Tier</label>
            <select id="type">
                <option value="1000">Basic - ₦1,000/min</option>
                <option value="2000">Advanced - ₦2,000/min</option>
                <option value="4000">Cinematic - ₦4,000/min</option>
            </select>

            <label>Video Duration</label>
            <input type="range" id="duration" min="1" max="60" value="5">
            <div class="duration-display">
                <span>1 min</span>
                <span id="durationValue" style="color:#a855f7; font-weight:bold;">5 mins</span>
                <span>60 mins</span>
            </div>

            <label>Visual Effects (VFX)</label>
            <select id="effects">
                <option value="0">Standard Clean Cuts (₦0)</option>
                <option value="2000">Dynamic Transitions (+₦2,000)</option>
                <option value="3000">Advanced VFX (+₦3,000)</option>
                <option value="5000">Cinematic Color & FX (+₦5,000)</option>
            </select>

            <label>Preferred Engine</label>
            <select id="software">
                <option value="0">CapCut / Mobile (₦0)</option>
                <option value="1000">Adobe Premiere Pro (+₦1,000)</option>
                <option value="2000">After Effects / Resolve (+₦2,000)</option>
            </select>

            <div class="price-container">
                <p class="price-label">ESTIMATED TOTAL</p>
                <div class="price-value">₦<span id="price">0</span></div>
            </div>

            <button type="button" class="order-btn" onclick="placeOrder()">Place Order via WhatsApp</button>
        </form>
    </div>

    <script>
        /* --- PRICE LOGIC --- */
        const type = document.getElementById("type");
        const duration = document.getElementById("duration");
        const effects = document.getElementById("effects");
        const software = document.getElementById("software");
        const priceDisplay = document.getElementById("price");
        const durationValue = document.getElementById("durationValue");

        function calculatePrice() {
            let total =
                (parseInt(type.value) * parseInt(duration.value)) +
                parseInt(effects.value) +
                parseInt(software.value);

            priceDisplay.innerText = total.toLocaleString();
        }

        duration.addEventListener("input", () => {
            durationValue.innerText = duration.value + " mins";
            calculatePrice();
        });

        [type, effects, software].forEach(el => el.addEventListener("change", calculatePrice));

        function placeOrder() {
            const phoneNumber = "234XXXXXXXXXX"; // REPLACe WITH YOUR NUMBER
            let message = `*NEW EDITING ORDER*%0A%0A` +
                `*Tier:* ${type.options[type.selectedIndex].text}%0A` +
                `*Duration:* ${duration.value} mins%0A` +
                `*Effects:* ${effects.options[effects.selectedIndex].text}%0A` +
                `*Software:* ${software.options[software.selectedIndex].text}%0A%0A` +
                `*Estimated Quote:* ₦${priceDisplay.innerText}`;

            window.open(`https://wa.me/${phoneNumber}?text=${message}`);
        }

        /* --- FLOATING BACKGROUND ANIMATION --- */
        const canvas = document.getElementById("bg");
        const ctx = canvas.getContext("2d");

        let particles = [];
        const colors = ["#00f7ff", "#a855f7", "#ffffff"];

        function initCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = window.innerHeight;
        }

        class Particle {
            constructor() {
                this.init();
            }
            init() {
                this.x = Math.random() * canvas.width;
                this.y = Math.random() * canvas.height;
                this.radius = Math.random() * 2 + 0.5;
                this.dx = (Math.random() - 0.5) * 0.8;
                this.dy = (Math.random() - 0.5) * 0.8;
                this.color = colors[Math.floor(Math.random() * colors.length)];
                this.opacity = Math.random();
            }
            draw() {
                ctx.beginPath();
                ctx.arc(this.x, this.y, this.radius, 0, Math.PI * 2);
                ctx.fillStyle = this.color;
                ctx.globalAlpha = this.opacity;
                ctx.shadowBlur = 10;
                ctx.shadowColor = this.color;
                ctx.fill();
            }
            update() {
                this.x += this.dx;
                this.y += this.dy;

                if (this.x < 0 || this.x > canvas.width) this.dx *= -1;
                if (this.y < 0 || this.y > canvas.height) this.dy *= -1;
                this.draw();
            }
        }

        function createParticles() {
            particles = [];
            for (let i = 0; i < 100; i++) {
                particles.push(new Particle());
            }
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            particles.forEach(p => p.update());
            requestAnimationFrame(animate);
        }

        window.addEventListener("resize", () => {
            initCanvas();
            createParticles();
        });

        initCanvas();
        createParticles();
        animate();
        calculatePrice();
    </script>
</body>
</html>-
