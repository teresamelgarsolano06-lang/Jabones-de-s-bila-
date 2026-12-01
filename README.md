<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Jabones de Sábila</title>
<style>
*{margin:0;padding:0;box-sizing:border-box;font-family:Arial,sans-serif}
body{background:#eaf9ea}
header{background:#d4f0d4;text-align:center;padding:30px 20px}
.logo{width:120px;height:120px;border-radius:50%;object-fit:cover;border:4px solid white;margin-bottom:15px}
h1{color:#256b25;font-size:26px;margin-bottom:5px}
.sub{color:#3a7d3a;margin-bottom:20px;font-size:16px}
nav button{background:white;border:none;padding:9px 16px;margin:4px;border-radius:20px;color:#2d7d2d;font-size:15px}
section{max-width:100%;margin:0 auto;padding:30px 20px}
h2{text-align:center;color:#256b25;margin-bottom:10px;font-size:22px}
.linea{width:100px;height:3px;background:#47a047;margin:0 auto 25px;border-radius:2px}
.intro{text-align:center;color:#444;margin-bottom:30px;line-height:1.6}
.productos{display:grid;grid-template-columns:1fr;gap:25px}
@media(min-width:600px){.productos{grid-template-columns:repeat(2,1fr)}}
.tarjeta{background:white;padding:20px;border-radius:15px;text-align:center;box-shadow:0 3px 10px rgba(0,0,0,0.05)}
.foto{width:100%;height:180px;object-fit:cover;border-radius:10px;margin-bottom:15px}
h3{color:#256b25;margin-bottom:8px;font-size:17px}
.desc{color:#777;font-size:14px;margin-bottom:10px}
.precio{color:#a05c00;font-size:22px;font-weight:bold;margin:12px 0}
.btn{background:#85c77b;color:white;border:none;padding:9px 20px;border-radius:20px;font-size:15px}
.nosotros p{text-align:center;color:#444;max-width:500px;margin:0 auto 20px;line-height:1.6}
.frase{text-align:center;color:#256b25;font-style:italic;margin-top:30px;font-size:17px}
.centro{text-align:center}
.total{font-size:22px;color:#256b25;font-weight:bold;margin:15px 0}
.btn-vaciar{background:#f8d0d0;color:#992222;border:none;padding:9px 20px;border-radius:20px}
footer{background:#cde8cd;text-align:center;padding:25px;color:#256b25;margin-top:20px;font-size:14px}
</style>
</head>
<body>

<header>
<img src="https://images.unsplash.com/photo-1600857062241-92e193d78224?w=300&h=300&fit=crop" alt="Logo Jabones de Sábila" class="logo">
<h1>🌿 Jabones de Sábila</h1>
<p class="sub">✨ Naturales • Artesanales • Premium ✨</p>
<nav>
<button>Inicio</button>
<button>Catálogo</button>
<button>Nosotros</button>
<button>Carrito 🛒</button>
<button>Contacto</button>
</nav>
</header>

<section>
<h2>¡Bienvenidos!</h2>
<div class="linea"></div>
<p class="intro">Jabones artesanales elaborados con sábila fresca y los mejores ingredientes naturales. Hechos a mano con amor para cuidar tu piel. 🌿</p>
</section>

<section>
<h2>Nuestros Productos</h2>
<div class="linea"></div>
<div class="productos">

<div class="tarjeta">
<img src="https://images.unsplash.com/photo-1600857062241-92e193d78224?w=450&h=300&fit=crop" alt="Jabón de Sábila Puro" class="foto">
<h3>🧼 Jabón de Sábila Puro</h3>
<p class="desc">100% natural, suave e hidratante</p>
<p class="precio">42 Bs</p>
<button class="btn">Agregar al carrito 🛒</button>
</div>

<div class="tarjeta">
<img src="https://images.unsplash.com/photo-1615715170367-3c01d16a2b79?w=450&h=300&fit=crop" alt="Jabón con Lavanda" class="foto">
<h3>🌸 Jabón con Lavanda</h3>
<p class="desc">Relajante y delicado con tu piel</p>
<p class="precio">45 Bs</p>
<button class="btn">Agregar al carrito 🛒</button>
</div>

<div class="tarjeta">
<img src="https://images.unsplash.com/photo-1611241851315-8093a0b5b78d?w=450&h=300&fit=crop" alt="Jabón con Miel" class="foto">
<h3>🍯 Jabón con Miel</h3>
<p class="desc">Hidratación profunda y suavidad</p>
<p class="precio">48 Bs</p>
<button class="btn">Agregar al carrito 🛒</button>
</div>

<div class="tarjeta">
<img src="https://images.unsplash.com/photo-1607006344300-15038a3f0c76?w=450&h=300&fit=crop" alt="Edición Premium" class="foto">
<h3>✨ Edición Especial Premium</h3>
<p class="desc">Sábila + aceites esenciales</p>
<p class="precio">55 Bs</p>
<button class="btn">Agregar al carrito 🛒</button>
</div>

</div>
</section>

<section class="nosotros">
<h2>Nosotros</h2>
<div class="linea"></div>
<h3 style="color:#a05c00;text-align:center;margin-bottom:10px">Bienvenidos a Jabones de Sábila</h3>
<p>Somos un emprendimiento dedicado a crear jabones artesanales de la más alta calidad. Utilizamos sábila de cultivo local e ingredientes seleccionados, sin químicos agresivos. 🌱</p>
<h3 style="color:#a05c00;text-align:center;margin:20px 0 10px">Nuestra Misión</h3>
<p>Ofrecer productos naturales de primera calidad, cuidando cada detalle para tu piel.</p>
<h3 style="color:#a05c00;text-align:center;margin:20px 0 10px">Nuestra Visión</h3>
<p>Ser reconocidos como una marca de confianza y excelencia en productos artesanales naturales.</p>
<p class="frase">"Lo natural, hecho con amor, vale más" 💚</p>
</section>

<section class="centro">
<h2>🛒 Mi Carrito</h2>
<div class="linea"></div>
<p>Tu carrito está vacío. ¡Explora nuestros productos! 🧼</p>
<p class="total">Total: 0 Bs</p>
<button class="btn-vaciar">Vaciar carrito</button>
</section>

<section class="centro">
<h2>📞 Contáctanos</h2>
<div class="linea"></div>
<p style="font-size:16px;margin:8px 0">📱 Teléfono: <strong>69373245</strong></p>
<p style="font-size:16px">Gracias por elegir productos naturales 💚</p>
</section>

<footer>
<p><strong>🌿 Jabones de Sábila</strong> — Calidad Premium, hecho a mano con amor 💚</p>
<p style="margin-top:8px">Trinidad, Beni • Bolivia 🇧🇴</p>
</footer>

</body>
</html>
            
            
            

        .
