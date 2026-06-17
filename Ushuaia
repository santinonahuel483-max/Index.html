<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ushuaia — El Fin del Mundo</title>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;1,400&family=Inter:wght@300;400;500;600&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --color-bg: #0f172a;
            --color-surface: #1e293b;
            --color-text: #f8fafc;
            --color-muted: #94a3b8;
            --color-accent: #38bdf8;
            --color-accent-warm: #f59e0b;
            --color-border: #334155;
        }

        body {
            font-family: 'Inter', sans-serif;
            background-color: var(--color-bg);
            color: var(--color-text);
            line-height: 1.7;
            overflow-x: hidden;
        }

        /* Hero Section */
        .hero {
            min-height: 100vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            padding: 2rem;
            position: relative;
            background: linear-gradient(180deg, #0f172a 0%, #1e3a5f 50%, #0f172a 100%);
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: 
                radial-gradient(circle at 20% 50%, rgba(56, 189, 248, 0.1) 0%, transparent 50%),
                radial-gradient(circle at 80% 80%, rgba(245, 158, 11, 0.05) 0%, transparent 50%);
            pointer-events: none;
        }

        .hero-content {
            position: relative;
            z-index: 1;
            max-width: 800px;
        }

        .hero-badge {
            display: inline-block;
            padding: 0.5rem 1.5rem;
            border: 1px solid var(--color-accent);
            border-radius: 50px;
            font-size: 0.875rem;
            letter-spacing: 0.1em;
            text-transform: uppercase;
            color: var(--color-accent);
            margin-bottom: 2rem;
            animation: fadeInUp 1s ease-out;
        }

        h1 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(2.5rem, 6vw, 5rem);
            font-weight: 700;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            animation: fadeInUp 1s ease-out 0.2s both;
        }

        .hero-quote {
            font-family: 'Playfair Display', serif;
            font-style: italic;
            font-size: clamp(1.1rem, 2.5vw, 1.5rem);
            color: var(--color-muted);
            max-width: 600px;
            margin: 0 auto;
            animation: fadeInUp 1s ease-out 0.4s both;
        }

        .scroll-indicator {
            position: absolute;
            bottom: 2rem;
            left: 50%;
            transform: translateX(-50%);
            animation: bounce 2s infinite;
        }

        .scroll-indicator svg {
            width: 32px;
            height: 32px;
            stroke: var(--color-accent);
        }

        /* Sections */
        section {
            padding: 6rem 2rem;
            max-width: 1100px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-icon {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            display: block;
        }

        h2 {
            font-family: 'Playfair Display', serif;
            font-size: clamp(1.8rem, 4vw, 2.5rem);
            margin-bottom: 1rem;
            color: var(--color-text);
        }

        .section-subtitle {
            color: var(--color-muted);
            font-size: 1.1rem;
            max-width: 600px;
            margin: 0 auto;
        }

        /* Unique Features */
        .features-grid {
            display: grid;
            gap: 2rem;
            margin-top: 3rem;
        }

        .feature-card {
            background: var(--color-surface);
            border: 1px solid var(--color-border);
            border-radius: 16px;
            padding: 2.5rem;
            transition: transform 0.3s ease, border-color 0.3s ease;
        }

        .feature-card:hover {
            transform: translateY(-4px);
            border-color: var(--color-accent);
        }

        .feature-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.5rem;
            margin-bottom: 1rem;
            color: var(--color-accent);
        }

        .feature-card ul {
            list-style: none;
            padding: 0;
        }

        .feature-card li {
            position: relative;
            padding-left: 1.5rem;
            margin-bottom: 0.75rem;
            color: var(--color-muted);
        }

        .feature-card li::before {
            content: '▸';
            position: absolute;
            left: 0;
            color: var(--color-accent);
        }

        /* Adventures with Images */
        .adventures-section {
            background: linear-gradient(180deg, var(--color-bg) 0%, #162032 100%);
            padding: 6rem 2rem;
        }

        .adventures-section .section-header {
            max-width: 1100px;
            margin: 0 auto 4rem;
        }

        .adventures-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            max-width: 1100px;
            margin: 0 auto;
        }

        .adventure-card {
            background: var(--color-surface);
            border: 1px solid var(--color-border);
            border-radius: 20px;
            overflow: hidden;
            transition: transform 0.4s ease, box-shadow 0.4s ease;
        }

        .adventure-card:hover {
            transform: translateY(-8px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.4);
        }

        .adventure-image {
            width: 100%;
            height: 220px;
            object-fit: cover;
            display: block;
            transition: transform 0.5s ease;
        }

        .adventure-card:hover .adventure-image {
            transform: scale(1.05);
        }

        .adventure-image-wrapper {
            overflow: hidden;
            position: relative;
        }

        .adventure-image-wrapper::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 60px;
            background: linear-gradient(to top, var(--color-surface), transparent);
        }

        .adventure-content {
            padding: 1.75rem;
        }

        .adventure-content h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            margin-bottom: 0.75rem;
            color: var(--color-accent);
        }

        .adventure-content p {
            color: var(--color-muted);
            font-size: 0.95rem;
            line-height: 1.6;
        }

        /* Gastronomy with Images */
        .food-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
            margin-top: 3rem;
        }

        .food-card {
            background: var(--color-surface);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--color-border);
            transition: transform 0.4s ease, border-color 0.3s ease;
        }

        .food-card:hover {
            transform: translateY(-6px);
            border-color: var(--color-accent-warm);
        }

        .food-image {
            width: 100%;
            height: 200px;
            object-fit: cover;
            display: block;
        }

        .food-image-wrapper {
            overflow: hidden;
            position: relative;
        }

        .food-image-wrapper::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 50px;
            background: linear-gradient(to top, var(--color-surface), transparent);
        }

        .food-content {
            padding: 1.5rem 2rem 2rem;
            position: relative;
        }

        .food-content::before {
            content: '';
            position: absolute;
            top: 0;
            left: 2rem;
            width: 40px;
            height: 3px;
            background: var(--color-accent-warm);
            border-radius: 2px;
        }

        .food-content h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.3rem;
            margin-bottom: 0.75rem;
            margin-top: 0.5rem;
            color: var(--color-text);
        }

        .food-content p {
            color: var(--color-muted);
            font-size: 0.95rem;
        }

        /* Seasons with Images */
        .seasons-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .season-card {
            background: var(--color-surface);
            border-radius: 20px;
            overflow: hidden;
            border: 1px solid var(--color-border);
            transition: all 0.4s ease;
        }

        .season-card:hover {
            border-color: var(--color-accent);
            transform: scale(1.02);
        }

        .season-image {
            width: 100%;
            height: 180px;
            object-fit: cover;
            display: block;
        }

        .season-image-wrapper {
            overflow: hidden;
            position: relative;
        }

        .season-image-wrapper::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            right: 0;
            height: 50px;
            background: linear-gradient(to top, var(--color-surface), transparent);
        }

        .season-body {
            padding: 1.5rem 2rem 2rem;
        }

        .season-tag {
            display: inline-block;
            padding: 0.35rem 1rem;
            border-radius: 50px;
            font-size: 0.75rem;
            font-weight: 600;
            text-transform: uppercase;
            letter-spacing: 0.05em;
            margin-bottom: 0.75rem;
        }

        .season-summer .season-tag { background: rgba(245, 158, 11, 0.2); color: #f59e0b; }
        .season-winter .season-tag { background: rgba(56, 189, 248, 0.2); color: #38bdf8; }
        .season-autumn .season-tag { background: rgba(239, 68, 68, 0.2); color: #ef4444; }

        .season-card h3 {
            font-family: 'Playfair Display', serif;
            font-size: 1.4rem;
            margin-bottom: 0.75rem;
        }

        .season-card p {
            color: var(--color-muted);
            font-size: 0.95rem;
        }

        /* Closing Quote */
        .closing {
            min-height: 60vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 4rem 2rem;
            background: linear-gradient(180deg, var(--color-bg) 0%, #1a2744 100%);
            position: relative;
        }

        .closing::before {
            content: '"';
            font-family: 'Playfair Display', serif;
            font-size: 15rem;
            position: absolute;
            top: -2rem;
            left: 50%;
            transform: translateX(-50%);
            color: rgba(56, 189, 248, 0.1);
            line-height: 1;
        }

        .closing-quote 
            font-family: 'Playfair Display', serif;
            font-style: italic;
            font-size: clamp(1.3rem, 3vw, 2rem);
            max-width: 800px;
            line-height: 1.6;
            color: var(--color-text);
            position: relative;
            z-index: 1;
        }

        .closing-author {
            margin-top: 2rem;
            color: var(--color-accent);
            font-size: 0.9rem;
            letter-spacing: 0.1em;
            text-transform: uppercase;
        }

        /* Divider */
        .divider {
            height: 1px;
            background: linear-gradient(90deg, transparent, var(--color-border), transparent);
            max-width: 200px;
            margin: 0 auto;
        }

        /* Animations */
        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes bounce {
            0%, 20%, 50%, 80%, 100% {
                transform: translateX(-50%) translateY(0);
            }
            40% {
                transform: translateX(-50%) translateY(-10px);
            }
            60% {
                transform: translateX(-50%) translateY(-5px);
            }
        }

        /* Scroll animations */
        .fade-in {
            opacity: 0;
            transform: translateY(30px);
            transition: opacity 0.8s ease, transform 0.8s ease;
        }

        .fade-in.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* Responsive */
        @media (max-width: 768px) {
            section {
                padding: 4rem 1.5rem;
            }
            
            .feature-card, .food-card, .season-card, .adventure-card {
                padding: 0;
            }
            
            .adventure-content, .food-content, .season-body {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>

    <!-- Hero -->
    <header class="hero">
        <div class="hero-content">
            <span class="hero-badge">Argentina • Tierra del Fuego</span>
            <h1>Bienvenidos al Fin del Mundo</h1>
            <p class="hero-quote">"No venimos a Ushuaia por el clima cálido. Venimos porque aquí, en el último rincón de América, algo cambia en vos."</p>
        </div>
        <div class="scroll-indicator">
            <svg xmlns="http://www.w3.org/2000/svg" fill="none" viewBox="0 0 24 24" stroke-width="1.5" stroke="currentColor">
                <path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5" />
            </svg>
        </div>
    </header>

    <!-- Unique Things -->
    <section>
        <div class="section-header fade-in">
            <span class="section-icon">🏔️</span>
            <h2>Cosas que no vas a encontrar en ningún otro lado</h2>
            <p class="section-subtitle">El fin de una civilización, el comienzo de todo</p>
        </div>
        
        <div class="features-grid">
            <div class="feature-card fade-in">
                <h3>Naturaleza única</h3>
                <ul>
                    <li>Es la única ciudad argentina que tiene cordillera, mar y bosque todas juntas.</li>
                    <li>Desde tu ventana podés ver glaciares que llegan hasta el agua, nubes que chocan contra cumbres nevadas y el Canal de Beagle, donde el Pacífico y el Atlántico se encuentran.</li>
                </ul>
            </div>
            
            <div class="feature-card fade-in">
                <h3>El final de la ruta</h3>
                <ul>
                    <li>La Ruta Nacional 3 termina acá mismo. De verdad.</li>
                    <li>Es el Kilómetro 0 de la Panamericana y el lugar habitado más austral del mundo.</li>
                    <li>Tomarse una foto frente a ese letrero es un ritual.</li>
                </ul>
            </div>
        </div>
    </section>

    <div class="divider"></div>

    <!-- Adventures with Images -->
    <section class="adventures-section">
        <div class="section-header fade-in">
            <span class="section-icon">🚢</span>
            <h2>Aventuras que solo existen acá</h2>
        </div>
        
        <div class="adventures-grid">
            <!-- Canal de Beagle -->
            <div class="adventure-card fade-in">
                <div class="adventure-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/pinguinosexp.com/c849ffa30f77700a29aead1701b9062af4f662a1.jpg" alt="Canal de Beagle - Faro Les Eclaireurs" class="adventure-image">
                </div>
                <div class="adventure-content">
                    <h3>Navegar por el Canal de Beagle</h3>
                    <p>Verás islas de lobos marinos, pingüinos de Magallanes y faros solitarios que parecen sacados de una novela.</p>
                </div>
            </div>

            <!-- Tren del Fin del Mundo -->
            <div class="adventure-card fade-in">
                <div class="adventure-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/tripin.travel/e5dce19beedb463a9ee0eb1fc05c28666d356aba.jpg" alt="Tren del Fin del Mundo" class="adventure-image">
                </div>
                <div class="adventure-content">
                    <h3>Tren del Fin del Mundo</h3>
                    <p>Antes era el tren de los presos del penal de Ushuaia – ahora es un viaje por bosques y ríos glaciares.</p>
                </div>
            </div>

            <!-- Parque Nacional -->
            <div class="adventure-card fade-in">
                <div class="adventure-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/viajeydescubra.com/1f9e0ded8de09fc77f96ca5fbe3bc86603260c86.jpg" alt="Parque Nacional Tierra del Fuego" class="adventure-image">
                </div>
                <div class="adventure-content">
                    <h3>Parque Nacional Tierra del Fuego</h3>
                    <p>Caminos donde el silencio es tan profundo que podés escuchar tu propio corazón.</p>
                </div>
            </div>

            <!-- Cruceros a la Antártida -->
            <div class="adventure-card fade-in">
                <div class="adventure-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/tierraspolares.es/ee6dfa87e6562c86e5fefe0402a0a0e0e87faa1c.jpg" alt="Crucero a la Antártida desde Ushuaia" class="adventure-image">
                </div>
                <div class="adventure-content">
                    <h3>Cruceros a la Antártida</h3>
                    <p>El 90% de los viajes al continente blanco salen desde Ushuaia. Se siente más como un salto que un simple viaje.</p>
                </div>
            </div>
        </div>
    </section>

    <div class="divider"></div>

    <!-- Gastronomy with Images -->
    <section>
        <div class="section-header fade-in">
            <span class="section-icon">🦀</span>
            <h2>Gastronomía del fin del mundo</h2>
        </div>
        
        <div class="food-grid">
            <div class="food-card fade-in">
                <div class="food-image-wrapper">
                    <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de?w=600&h=400&fit=crop" alt="Centolla - King Crab" class="food-image">
                </div>
                <div class="food-content">
                    <h3>Centolla</h3>
                    <p>Capturada en las aguas heladas del canal – es dulce y firme. No es langosta, es mejor.</p>
                </div>
            </div>
            
            <div class="food-card fade-in">
                <div class="food-image-wrapper">
                    <img src="https://images.unsplash.com/photo-1600891964092-4316c288032e?w=600&h=400&fit=crop" alt="Cordero fueguino" class="food-image">
                </div>
                <div class="food-content">
                    <h3>Cordero fueguino</h3>
                    <p>Criado al aire libre, con sabor a hierbas de esta tierra tan lejana.</p>
                </div>
            </div>
            
            <div class="food-card fade-in">
                <div class="food-image-wrapper">
                    <img src="https://images.unsplash.com/photo-1606312619070-d48b4c652a52?w=600&h=400&fit=crop" alt="Chocolate artesanal" class="food-image">
                </div>
                <div class="food-content">
                    <h3>Chocolate artesanal</h3>
                    <p>Porque cuando hace frío, hay que abrigarse, y el buen chocolate lo hace bien.</p>
                </div>
            </div>
        </div>
    </section>

    <div class="divider"></div>

    <!-- Seasons with Images -->
    <section>
        <div class="section-header fade-in">
            <span class="section-icon">❄️</span>
            <h2>Cuándo ir</h2>
            <p class="section-subtitle">Y por qué cada estación dice ser la mejor</p>
        </div>
        
        <div class="seasons-container">
            <div class="season-card season-summer fade-in">
                <div class="season-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/media.vogue.mx/616c86ea996189ddb980abd42a383dc13bb1ac08.jpg" alt="Ushuaia en verano" class="season-image">
                </div>
                <div class="season-body">
                    <span class="season-tag">Verano</span>
                    <h3>Diciembre – Marzo</h3>
                    <p>Días muy largos, navegación perfecta y trekking sin demasiada nieve.</p>
                </div>
            </div>
            
            <div class="season-card season-winter fade-in">
                <div class="season-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/excursionesenushuaia.com/a8ad05609cd13200e9a7c33a09fd8560afb7fdb2.jpg" alt="Cerro Castor - Esquí en invierno" class="season-image">
                </div>
                <div class="season-body">
                    <span class="season-tag">Invierno</span>
                    <h3>Junio – Septiembre</h3>
                    <p>Hay nieve, se puede esquiar en Cerro Castor y hay esa luz azul del cielo fueguino que no existe en otro lado.</p>
                </div>
            </div>
            
            <div class="season-card season-autumn fade-in">
                <div class="season-image-wrapper">
                    <img src="https://kimi-web-img.moonshot.cn/img/fotos.perfil.com/8d75e504e82f9cc6bf20a8f85614ea9f628f7ad0.jpg" alt="Bosque lenga en otoño" class="season-image">
                </div>
                <div class="season-body">
                    <span class="season-tag">Otoño</span>
                    <h3>Marzo – Junio</h3>
                    <p>Los árboles lenga se ponen rojos y dorados. No dura mucho, pero es intenso – y pocos la conocen.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Closing -->
    <section class="closing">
        <div class="fade-in">
            <p class="closing-quote">"Ushuaia no es solo un destino más. Es una pregunta que te hacés cuando mirás un mapa: '¿Y si voy hasta el final?' Y cuando llegás, descubrís que el final era solo el comienzo de una historia nueva."</p>
            <p class="closing-author">— Fin del Mundo</p>
        </div>
    </section>

    <script>
        // Intersection Observer for scroll animations
        const observerOptions = {
            threshold: 0.1,
            rootMargin: '0px 0px -50px 0px'
        };

        const observer = new IntersectionObserver((entries) => {
            entries.forEach(entry => {
                if (entry.isIntersecting) {
                    entry.target.classList.add('visible');
                }
            });
        }, observerOptions);

        document.querySelectorAll('.fade-in').forEach(el => {
            observer.observe(el);
        });
    </script>

</body>
</html>
