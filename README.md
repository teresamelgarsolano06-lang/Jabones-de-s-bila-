
  
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Jabones de Sábila</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', sans-serif;
        }

        body {
            background-color: #e6f7e6;
            color: #333;
            line-height: 1.6;
        }

        .header-section {
            text-align: center;
            padding: 40px 20px 20px;
        }

        .logo-circle {
            width: 140px;
            height: 140px;
            background: white;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin: 0 auto 25px;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .logo-img {
            width: 80px;
            height: 80px;
        }

        h1 {
            font-size: 2.8rem;
            color: #2d7d2d;
        }

        .subtitulo {
            font-size: 1.3rem;
            color: #3a8f3a;
            margin-bottom: 30px;
        }

        .nav-buttons {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 15px;
            margin-bottom: 50px;
        }

        .nav-btn {
            background: #fff;
            border: none;
            padding: 12px 30px;
            font-size: 18px;
            color: #2d7d2d;
            border-radius: 50px;
            cursor: pointer;
            box-shadow: 0 3px 8px rgba(0,0,0,0.08);
            transition: 0.3s;
        }

        .nav-btn:hover {
            background: #d9f2d9;
        }

        section {
            padding: 30px 20px;
            max-width: 1000px;
            margin: 0 auto;
        }

        h2 {
            font-size: 2.2rem;
            color: #2d7d2d;
            text-align: center;
            margin-bottom: 10px;
        }

        .divider {
            width: 100px;
            height: 3px;
            background: #47a047;
            margin: 0 auto 40px;
            border-radius: 3px;
        }

        .bienvenido-texto {
            text-align: center;
            font-size: 1.3rem;
            max-width: 700px;
            margin: 0 auto 30px;
        }

        .btn-ver {
            display: block;
            width: fit-content;
            margin: 0 auto;
            background: #47a047;
            color: white;
            border: none;
            padding: 15px 40px;
            font-size: 1.2rem;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-ver:hover {
            background: #3a8f3a;
        }

        .productos-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 25px;
        }

        .producto-card {
            background: white;
            padding: 30px 20px;
            border-radius: 15px;
            text-align: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.05);
        }

        .producto-img {
            width: 120px;
            height: 120px;
            object-fit: contain;
            margin-bottom: 15px;
        }

        .producto-nombre {
            font-size: 1.5rem;
            color: #2d7d2d;
            margin-bottom: 10px;
        }

        .producto-desc {
            color: #666;
            margin-bottom: 15px;
            font-size: 1rem;
        }

        .producto-precio {
            font-size: 2rem;
            color: #b36b00;
            font-weight: bold;
            margin-bottom: 20px;
        }

        .btn-agregar {
            background: #90c987;
            color: white;
            border: none;
            padding: 10px 25px;
            font-size: 1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-agregar:hover {
            background: #78b86e;
        }

        .nosotros h3 {
            font-size: 1.8rem;
            color: #b36b00;
            text-align: center;
            margin: 30px 0 15px;
        }

        .nosotros p {
            font-size: 1.1rem;
            text-align: center;
            max-width: 700px;
            margin: 0 auto;
        }

        .frase {
            font-size: 1.4rem;
            color: #2d7d2d;
            text-align: center;
            margin: 40px 0;
            font-style: italic;
        }

        .carrito {
            text-align: center;
        }

        .carrito-vacio {
            font-size: 1.2rem;
            color: #777;
            margin: 20px 0;
        }

        .total {
            font-size: 2rem;
            color: #2d7d2d;
            font-weight: bold;
            margin: 20px 0;
        }

        .btn-vaciar {
            background: #f8c4c4;
            color: #b30000;
            border: none;
            padding: 10px 25px;
            font-size: 1rem;
            border-radius: 50px;
            cursor: pointer;
            transition: 0.3s;
        }

        .btn-vaciar:hover {
            background: #f4a8a8;
        }

        .contacto {
            text-align: center;
        }

        .contacto h2 {
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
        }

        .contacto p {
            font-size: 1.2rem;
            margin: 15px 0;
        }

        footer {
            background: #cde8cd;
            text-align: center;
            padding: 25px;
            font-size: 1.1rem;
            color: #2d7d2d;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <div class="header-section">
        <div class="logo-circle">
            <img src="logo-sabila.png" alt="Logo Jabones de Sábila" class="logo-img">
        </div>
        <h1>Jabones de Sábila</h1>
        <p class="subtitulo">Naturales y Artesanales — Calidad Premium para tu piel</p>
        
        <div class="nav-buttons">
            <button class="nav-btn">Inicio</button>
            <button class="nav-btn">Catálogo</button>
            <button class="nav-btn">Nosotros</button>
            <button class="nav-btn">Mi carrito 🛒</button>
            <button class="nav-btn">Contacto</button>
        </div>
    </div>

    <section>
        <h2>¡Bienvenidos!</h2>
        <div class="divider"></div>
        <p class="bienvenido-texto">
            Jabones artesanales elaborados con sábila fresca y los mejores ingredientes naturales. Hechos a mano con dedicación y amor para cuidar tu piel.
        </p>
        <button class="btn-ver">Ver nuestros productos</button>
    </section>

    <section>
        <h2>Nuestros Productos</h2>
        <div class="divider"></div>
        
        <div class="productos-grid">
            
            <div class="producto-card">
                <img src="jabon-sabila.jpg" alt="Jabón de Sábila Puro" class="producto-img">
                <h3 class="producto-nombre">Jabón de Sábila Puro</h3>
                <p class="producto-desc">100% natural, suave e hidratante</p>
                <p class="producto-precio">42 Bs</p>
                <button class="btn-agregar">Agregar al carrito 🛒</button>
            </div>

            <div class="producto-card">
                <img src="jabon-lavanda.jpg" alt="Jabón con Lavanda" class="producto-img">
                <h3 class="producto-nombre">Jabón con Lavanda</h3>
                <p class="producto-desc">Relajante y delicado con tu piel</p>
                <p class="producto-precio">45 Bs</p>
                <button class="btn-agregar">Agregar al carrito 🛒</button>
            </div>

            <div class="producto-card">
                <img src="jabon-miel.jpg" alt="Jabón con Miel" class="producto-img">
                <h3 class="producto-nombre">Jabón con Miel</h3>
                <p class="producto-desc">Hidratación profunda y suavidad</p>
                <p class="producto-precio">48 Bs</p>
                <button class="btn-agregar">Agregar al carrito 🛒</button>
            </div>

            <div class="producto-card">
                <img src="jabon-premium.jpg" alt="Edición Especial Premium" class="producto-img">
                <h3 class="producto-nombre">Edición Especial Premium</h3>
                <p class="producto-desc">Sábila + mezcla de aceites esenciales</p>
                <p class="producto-precio">55 Bs</p>
                <button class="btn-agregar">Agregar al carrito 🛒</button>
            </div>

        </div>
    </section>

    <section class="nosotros">
        <h2>Nosotros</h2>
        <div class="divider"></div>
        
        <h3>Bienvenidos a Jabones de Sábila</h3>
        <p>Somos un emprendimiento dedicado a crear jabones artesanales de la más alta calidad. Utilizamos sábila de cultivo local e ingredientes seleccionados, sin químicos agresivos ni aditivos artificiales.</p>
        
        <h3>Nuestra Misión</h3>
        <p>Ofrecer productos naturales de primera calidad, cuidando cada detalle para que tu piel reciba lo mejor de la naturaleza.</p>
        
        <h3>Nuestra Visión</h3>
        <p>Ser reconocidos como una marca de confianza y excelencia, valorada por la calidad y pureza de nuestros productos artesanales.</p>
        
        <p class="frase">"Lo natural, hecho con amor, vale más" 💚</p>
    </section>

    <section class="carrito">
        <h2>🛒 Mi Carrito de Compras</h2>
        <div class="divider"></div>
        <p class="carrito-vacio">Tu carrito está vacío.</p>
        <p class="total">Total: 0 Bs</p>
        <button class="btn-vaciar">Vaciar carrito</button>
    </section>

    <section class="contacto">
        <h2>📞 Contáctanos</h2>
        <div class="divider"></div>
        <p>📱 Teléfono: 69373245</p>
        <p>Gracias por elegir productos naturales 💚</p>
    </section>

    <footer>
        <p>🌿 Jabones de Sábila — Calidad Premium, hecho a mano 💚</p>
    </footer>

</body>
</html>
 
 
