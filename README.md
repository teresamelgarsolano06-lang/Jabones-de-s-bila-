# Jabones-de-s-bila-
Naturales y Artesanales calidad premium para la piel 

 
html
  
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
      font-family: Arial, sans-serif;
    }
    body {
      background: linear-gradient(to bottom, #d4efd4, #f0f9f0);
      min-height: 100vh;
      text-align: center;
      padding-bottom: 40px;
    }

    /* 🌿 CABECERA */
    .logo-circle {
      width: 140px;
      height: 140px;
      background: #fff;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin: 40px auto 20px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.05);
    }
    .logo-icon {
      font-size: 60px;
      color: #2e7d32;
    }
    h1 {
      font-size: 42px;
      color: #2e7d32;
      margin-bottom: 10px;
    }
    .subtitulo {
      font-size: 22px;
      color: #388e3c;
      line-height: 1.4;
      margin-bottom: 40px;
    }

    /* 🧭 BOTONES DE NAVEGACIÓN */
    .nav-buttons {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
      max-width: 500px;
      margin: 0 auto 60px;
      padding: 0 20px;
    }
    .nav-btn {
      background: #fff;
      border: none;
      padding: 15px 25px;
      border-radius: 50px;
      font-size: 20px;
      color: #2e7d32;
      box-shadow: 0 3px 8px rgba(0,0,0,0.05);
    }
    .nav-btn:nth-child(5) {
      grid-column: 1 / -1;
    }

    hr.divider {
      border: none;
      border-top: 3px solid #81c784;
      max-width: 150px;
      margin: 10px auto 30px;
    }

    /* 🌸 SECCIONES */
    section {
      padding: 50px 25px;
      max-width: 500px;
      margin: 0 auto;
    }
    section h2 {
      font-size: 38px;
      color: #2e7d32;
      margin-bottom: 15px;
    }
    .bienvenido-texto {
      font-size: 22px;
      color: #444;
      line-height: 1.6;
      margin-bottom: 35px;
    }
    .btn-ver-productos {
      background: #4caf50;
      color: #fff;
      border: none;
      padding: 15px 40px;
      border-radius: 50px;
      font-size: 20px;
    }

    /* 🛍️ PRODUCTOS */
    .producto {
      background: #fff;
      border-radius: 16px;
      padding: 30px 20px;
      margin-bottom: 30px;
      box-shadow: 0 4px 12px rgba(0,0,0,0.04);
    }
    .producto img {
      width: 120px;
      height: 120px;
      object-fit: cover;
      border-radius: 50%;
      margin-bottom: 20px;
    }
    .producto h3 {
      font-size: 28px;
      color: #2e7d32;
      margin-bottom: 10px;
    }
    .producto .descripcion {
      font-size: 19px;
      color: #777;
      margin-bottom: 15px;
    }
    .producto .precio {
      font-size: 36px;
      color: #8b4513;
      font-weight: bold;
      margin-bottom: 20px;
    }
    .btn-agregar {
      background: #a5d6a7;
      color: #2e7d32;
      border: none;
      padding: 12px 35px;
      border-radius: 50px;
      font-size: 19px;
    }

    /* 📖 NOSOTROS */
    .nosotros h3 {
      font-size: 28px;
      color: #8b4513;
      margin: 40px 0 20px;
    }
    .nosotros p {
      font-size: 20px;
      color: #444;
      line-height: 1.6;
    }
    .frase {
      font-size: 26px;
      color: #2e7d32;
      font-style: italic;
      margin: 50px 0;
    }

    /* 🛒 CARRITO */
    .carrito h3 {
      font-size: 34px;
      color: #2e7d32;
      margin-bottom: 30px;
    }
    .carrito p {
      font-size: 22px;
      color: #777;
      margin-bottom: 20px;
    }
    .carrito .total {
      font-size: 32px;
      color: #2e7d32;
      font-weight: bold;
      margin-bottom: 30px;
    }
    .btn-vaciar {
      background: #ffccbc;
      color: #d84315;
      border: none;
      padding: 12px 30px;
      border-radius: 50px;
      font-size: 19px;
    }

    /* 📞 CONTACTO */
    .contacto h3 {
      font-size: 34px;
      color: #2e7d32;
      margin-bottom: 30px;
    }
    .contacto p {
      font-size: 22px;
      color: #444;
      margin: 15px 0;
    }

    /* 🌱 PIE DE PÁGINA */
    footer {
      background: #d4efd4;
      padding: 30px;
      margin-top: 50px;
      font-size: 20px;
      color: #2e7d32;
    }
  </style>
</head>
<body>

  <!-- 🌿 CABECERA -->
  <div class="logo-circle">
    <span class="logo-icon">🌿</span>
  </div>
  <h1>Jabones de Sábila</h1>
  <p class="subtitulo">Naturales y Artesanales — Calidad<br>Premium para tu piel</p>

  <div class="nav-buttons">
    <button class="nav-btn">Inicio</button>
    <button class="nav-btn">Catálogo</button>
    <button class="nav-btn">Nosotros</button>
    <button class="nav-btn">Mi carrito 🛒</button>
    <button class="nav-btn">Contacto</button>
  </div>

  <!-- 🌸 BIENVENIDOS -->
  <section>
    <h2>¡Bienvenidos!</h2>
    <hr class="divider">
    <p class="bienvenido-texto">Jabones artesanales elaborados con sábila fresca y los mejores ingredientes naturales. Hechos a mano con dedicación y amor para cuidar tu piel.</p>
    <button class="btn-ver-productos">Ver nuestros productos</button>
  </section>

  <!-- 🛍️ NUESTROS PRODUCTOS -->
  <section>
    <h2>Nuestros Productos</h2>
    <hr class="divider">

    <!-- 🟢 JABÓN DE SÁBILA -->
    <div class="producto">
      <img src="sabila.jpg" alt="Jabón de Sábila Puro">
      <h3>Jabón de Sábila Puro</h3>
      <p class="descripcion">100% natural, suave e hidratante</p>
      <p class="precio">42 Bs</p>
      <button class="btn-agregar">Agregar al carrito 🛒</button>
    </div>

    <!-- 💜 JABÓN CON LAVANDA -->
    <div class="producto">
      <img src="lavanda.jpg" alt="Jabón con Lavanda">
      <h3>Jabón con Lavanda</h3>
      <p class="descripcion">Relajante y delicado con tu piel</p>
      <p class="precio">45 Bs</p>
      <button class="btn-agregar">Agregar al carrito 🛒</button>
    </div>

    <!-- 🍯 JABÓN CON MIEL -->
    <div class="producto">
      <img src="miel.jpg" alt="Jabón con Miel">
      <h3>Jabón con Miel</h3>
      <p class="descripcion">Hidratación profunda y suavidad</p>
      <p class="precio">48 Bs</p>
      <button class="btn-agregar">Agregar al carrito 🛒</button>
    </div>

    <!-- ✨ EDICIÓN PREMIUM -->
    <div class="producto">
      <img src="premium.jpg" alt="Edición Especial Premium">
      <h3>Edición Especial Premium</h3>
      <p class="descripcion">Sábila + mezcla de aceites esenciales</p>
      <p class="precio">55 Bs</p>
      <button class="btn-agregar">Agregar al carrito 🛒</button>
    </div>
  </section>

  <!-- 📖 NOSOTROS -->
  <section class="nosotros">
    <h2>Nosotros</h2>
    <hr class="divider">

    <h3>Bienvenidos a Jabones de Sábila</h3>
    <p>Somos un emprendimiento dedicado a crear jabones artesanales de la más alta calidad. Utilizamos sábila de cultivo local e ingredientes seleccionados, sin químicos agresivos ni aditivos artificiales.</p>

    <h3>Nuestra Misión</h3>
    <p>Ofrecer productos naturales de primera calidad, cuidando cada detalle para que tu piel reciba lo mejor de la naturaleza.</p>

    <h3>Nuestra Visión</h3>
    <p>Ser reconocidos como una marca de confianza y excelencia, valorada por la calidad y pureza de nuestros productos artesanales.</p>

    <p class="frase">"Lo natural, hecho con amor, vale más" 💚</p>
  </section>

  <!-- 🛒 MI CARRITO -->
  <section class="carrito">
    <h2>🛒 Mi Carrito de Compras</h2>
    <hr class="divider">
    <p>Tu carrito está vacío.</p>
    <p class="total">Total: 0 Bs</p>
    <button class="btn-vaciar">Vaciar carrito</button>
  </section>

  <!-- 📞 CONTACTO -->
  <section class="contacto">
    <h2>📞 Contáctanos</h2>
    <hr class="divider">
    <p>📱 Teléfono: 69373245</p>
    <p>Gracias por elegir productos naturales 💚</p>
  </section>

  <!-- 🌱 PIE DE PÁGINA -->
  <footer>
    🌿 Jabones de Sábila — Calidad Premium, hecho a mano 💚
  </footer>

</body>
</html>
 
 
 
