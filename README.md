<h1><!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>The Magic Paper Box by packmosiac</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Comfortaa:wght@400;700&family=Afacad+Flux:wght@400;600&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.1/css/all.min.css">
    <style>
        * { box-sizing: border-box; scroll-behavior: smooth; }
        body {
            background-color: #f0f2f5;
            margin: 0;
            padding: 0;
            font-family: 'Afacad Flux', sans-serif;
        }

        /* Full page sections for a "slide-like" website feel */
        section {
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 40px;
            position: relative;
            overflow: hidden;
            border-bottom: 2px solid #e2e8f0;
        }

        .slide-content {
            background-color: #ffffff;
            border-radius: 32px;
            box-shadow: 0 20px 50px rgba(0,0,0,0.08);
            width: 100%;
            max-width: 1100px;
            padding: 60px;
            z-index: 1;
        }

        /* Abstract blobs for a premium look */
        section::before {
            content: '';
            position: absolute;
            top: -10%; right: -10%;
            width: 400px; height: 400px;
            background: radial-gradient(circle, rgba(255, 130, 58, 0.15) 0%, transparent 70%);
            border-radius: 50%;
        }

        h1, h2, h3 { font-family: 'Comfortaa', cursive; color: #1e293b; margin: 0; }
        h1 { font-size: clamp(40px, 8vw, 70px); line-height: 1.1; color: #ff823a; }
        .slide-title { font-size: 38px; margin-bottom: 30px; color: #ff823a; }
        p { font-size: 22px; color: #475569; line-height: 1.6; }

        .tiled-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-top: 30px;
        }

        .tile {
            background-color: #f8fafc;
            border-radius: 24px;
            padding: 25px;
            text-align: center;
            border: 2px solid #f1f5f9;
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .tile:hover { 
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.05);
        }
        .tile i { font-size: 40px; color: #ff823a; margin-bottom: 15px; display: block; }

        .image-wrapper {
            border-radius: 20px;
            overflow: hidden;
            margin: 20px 0;
            background: #eee;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        .image-wrapper img { width: 100%; height: auto; display: block; }

        .footer-brand {
            background: linear-gradient(135deg, #ff823a 0%, #bc84ee 100%);
            color: white;
            text-align: center;
            padding: 100px 20px;
        }
        .footer-brand h2 { color: white; font-size: 50px; margin-bottom: 20px; }
        
        .btn-scroll {
            display: inline-block;
            margin-top: 20px;
            padding: 15px 30px;
            background-color: #ff823a;
            color: white;
            text-decoration: none;
            border-radius: 50px;
            font-weight: bold;
            transition: background 0.3s;
        }
        .btn-scroll:hover { background-color: #e66b2a; }

        @media (max-width: 768px) {
            .slide-content { padding: 30px; }
            .slide-title { font-size: 28px; }
        }
    </style>
</head>
<body>

    <!-- Section 1: Intro -->
    <section id="intro">
        <div class="slide-content" style="text-align: center;">
            <h1>The Magic Paper Box!</h1>
            <p>Brought to you by <strong>packmosiac</strong></p>
            <div class="image-wrapper" style="max-width: 500px; margin: 40px auto;">
                <img src="https://images.unsplash.com/photo-1589939705384-5185137a7f0f?auto=format&fit=crop&q=80&w=1000" alt="Packaging Box">
            </div>
            <p>Scroll down to see the magic! ↓</p>
            <a href="#definition" class="btn-scroll">Start Exploring</a>
        </div>
    </section>

    <!-- Section 2: Technical Definition -->
    <section id="definition">
        <div class="slide-content">
            <h2 class="slide-title">What is a Monocarton?</h2>
            <p>It's a fancy name for a box made from <strong>one single sheet</strong> of paperboard. It's like one giant piece of paper that folds into a house!</p>
            <div class="tiled-grid">
                <div class="tile">
                    <i class="fa-solid fa-scroll"></i>
                    <h3>One Piece</h3>
                    <p>No extra parts needed. Simple and clean!</p>
                </div>
                <div class="tile">
                    <i class="fa-solid fa-shapes"></i>
                    <h3>Smart Folds</h3>
                    <p>Designed with math to be extra strong.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 3: Manufacturing -->
    <section id="making">
        <div class="slide-content">
            <h2 class="slide-title">How It's Made</h2>
            <p>Big machines work like magic to build these boxes fast!</p>
            <div class="tiled-grid">
                <div class="tile" style="border-bottom: 4px solid #ff823a;">
                    <i class="fa-solid fa-print"></i>
                    <h3>Printing</h3>
                    <p>Stamping pretty colors onto the paper.</p>
                </div>
                <div class="tile" style="border-bottom: 4px solid #dcfd8b;">
                    <i class="fa-solid fa-scissors"></i>
                    <h3>Cutting</h3>
                    <p>Like a giant cookie cutter for paper!</p>
                </div>
                <div class="tile" style="border-bottom: 4px solid #bc84ee;">
                    <i class="fa-solid fa-hand-holding-heart"></i>
                    <h3>Folding</h3>
                    <p>Robots fold and glue it in a blink!</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 4: Sustainability -->
    <section id="earth">
        <div class="slide-content">
            <h2 class="slide-title">Helping the Earth</h2>
            <p>When the tea is gone, the box gets a new life!</p>
            <div class="tiled-grid">
                <div class="tile">
                    <i class="fa-solid fa-recycle"></i>
                    <h3>Blue Bin</h3>
                    <p>Put it in the recycling bin!</p>
                </div>
                <div class="tile">
                    <i class="fa-solid fa-water"></i>
                    <h3>Paper Bath</h3>
                    <p>It turns back into mush for new boxes.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Section 5: Brand/Call to Action -->
    <section class="footer-brand">
        <div>
            <h2>Follow packmosiac</h2>
            <p style="color: white; opacity: 0.9; font-size: 24px; margin-bottom: 40px;">Join us for more adventures in packaging science!</p>
            <div class="tiled-grid" style="max-width: 900px; margin: 0 auto;">
                <div class="tile"><i class="fa-solid fa-flask"></i><h3 style="color:#333">Science</h3></div>
                <div class="tile"><i class="fa-solid fa-leaf"></i><h3 style="color:#333">Sustainability</h3></div>
                <div class="tile"><i class="fa-solid fa-pen-nib"></i><h3 style="color:#333">Design</h3></div>
            </div>
            <p style="margin-top: 50px; color: white; font-weight: bold; font-size: 18px;">© 2024 packmosiac | Packaging for the Future</p>
        </div>
    </section>

</body>
</html></h1>
