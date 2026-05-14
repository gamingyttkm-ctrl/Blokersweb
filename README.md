<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Blokers Development | Konstruksi & Interior</title>
    <!-- Menambahkan Font Awesome untuk ikon sosial media -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        /* Dasar & Tipografi */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            line-height: 1.6;
            color: #333;
            background-color: #f4f4f4;
            scroll-behavior: smooth;
        }

        /* Navigasi */
        nav {
            background: #fff;
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo-text {
            font-weight: bold;
            font-size: 1.5rem;
            letter-spacing: 1px;
            color: #222;
            display: flex;
            align-items: center;
        }

        nav ul {
            list-style: none;
            display: flex;
            align-items: center;
        }

        nav ul li {
            margin-left: 20px;
        }

        nav ul li a {
            text-decoration: none;
            color: #555;
            font-weight: 500;
            transition: color 0.3s;
        }

        nav ul li a:hover {
            color: #000;
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.7), rgba(0,0,0,0.7)), url('https://images.unsplash.com/photo-1541976535050-b6973afb3d55?q=80&w=2000') no-repeat center center/cover;
            height: 90vh;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: #fff;
            text-align: center;
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 10px;
            text-transform: uppercase;
        }

        /* Tombol WhatsApp Melayang */
        .whatsapp-float {
            position: fixed;
            bottom: 30px;
            right: 30px;
            background-color: #25d366;
            color: #FFF;
            border-radius: 50px;
            text-align: center;
            font-size: 30px;
            box-shadow: 2px 2px 3px #999;
            z-index: 100;
            width: 60px;
            height: 60px;
            display: flex;
            justify-content: center;
            align-items: center;
            text-decoration: none;
            transition: transform 0.3s;
        }

        .whatsapp-float:hover {
            transform: scale(1.1);
            color: #fff;
        }

        /* Container & Grid */
        .container {
            width: 90%;
            max-width: 1100px;
            margin: auto;
            padding: 80px 0;
        }

        .section-title {
            text-align: center;
            margin-bottom: 50px;
            font-size: 2.5rem;
        }

        .services-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
        }

        .service-card {
            background: #fff;
            padding: 40px;
            border-radius: 12px;
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
            text-align: center;
            transition: transform 0.3s;
        }

        .service-card i {
            font-size: 3rem;
            margin-bottom: 20px;
            color: #222;
        }

        /* Footer */
        footer {
            background: #111;
            color: #fff;
            text-align: center;
            padding: 50px 0;
        }

        .social-links a {
            color: #fff;
            font-size: 1.5rem;
            margin: 0 15px;
            text-decoration: none;
            transition: opacity 0.3s;
        }

        .social-links a:hover {
            opacity: 0.7;
        }

        .cta-button {
            display: inline-block;
            background: #fff;
            color: #222;
            padding: 15px 35px;
            text-decoration: none;
            font-weight: bold;
            border-radius: 30px;
            margin-top: 25px;
            transition: background 0.3s;
        }

        .cta-button:hover {
            background: #ddd;
        }
    </style>
</head>
<body>

    <nav>
        <div class="logo-text">
            <!-- Tempatkan file 1000226561.jpg sebagai logo kecil jika diinginkan -->
            BLOKERS DEVELOPMENT
        </div>
        <ul>
            <li><a href="#home">Beranda</a></li>
            <li><a href="#services">Layanan</a></li>
            <li><a href="https://www.instagram.com/blokers_development" target="_blank"><i class="fab fa-instagram"></i> Instagram</a></li>
        </ul>
    </nav>

    <!-- Tombol WhatsApp Melayang -->
    <a href="https://wa.me/6282190480779" class="whatsapp-float" target="_blank">
        <i class="fab fa-whatsapp"></i>
    </a>

    <section class="hero" id="home">
        <!-- Referensi Visual: Logo 1000226561.jpg memperkuat identitas brand -->
        <h1>BLOKERS DEVELOPMENT</h1>
        <p>Konstruksi Sipil • Paving Block • Interior & Plafon</p>
        <a href="https://wa.me/6282190480779" class="cta-button" target="_blank">KONSULTASI SEKARANG</a>
    </section>

    <div class="container" id="services">
        <h2 class="section-title">Layanan Kami</h2>
        <div class="services-grid">
            <div class="service-card">
                <i class="fas fa-trowel-bricks"></i>
                <h3>Konstruksi & Paving</h3>
                <p>Pengerjaan jalan beton dan pemasangan paving block berkualitas tinggi untuk area parkir, jalan, dan taman.</p>
            </div>
            <div class="service-card">
                <i class="fas fa-couch"></i>
                <h3>Desain Interior</h3>
                <p>Transformasi ruangan dengan pemasangan plafon PVC/Gypsum yang rapi dan desain interior yang modern.</p>
            </div>
            <div class="service-card">
                <i class="fas fa-door-closed"></i>
                <h3>Rolling Door</h3>
                <p>Instalasi rolling door yang kokoh dan aman untuk ruko atau gudang Anda.</p>
            </div>
        </div>
    </div>

    <footer>
        <div class="container" style="padding: 0;">
            <h3>Hubungi Kami</h3>
            <p>Kabupaten Soppeng, Sulawesi Selatan</p>
            <div class="social-links">
                <a href="https://wa.me/6282190480779" target="_blank"><i class="fab fa-whatsapp"></i></a>
                <a href="https://www.instagram.com/blokers_development" target="_blank"><i class="fab fa-instagram"></i></a>
            </div>
            <p style="margin-top: 30px; font-size: 0.8rem; opacity: 0.5;">&copy; 2026 Blokers Development. All Rights Reserved.</p>
        </div>
    </footer>

</body>
</html>
