<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Priyesh Kathe · Full‑Stack Developer</title>
    <!-- Font Awesome 6 (free) -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0-beta3/css/all.min.css">
    <!-- Google Fonts: Inter + Fira Code -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,300;14..32,400;14..32,500;14..32,600;14..32,700&family=Fira+Code:wght@400;500&display=swap" rel="stylesheet">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            background: linear-gradient(145deg, #0b1219 0%, #101c26 100%);
            color: #e3e9f2;
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            padding: 2rem 1rem;
        }

        .container {
            max-width: 1100px;
            margin: 0 auto;
            display: flex;
            flex-direction: column;
            gap: 2.5rem;
        }

        /* ===== HEADER BANNER ===== */
        .hero {
            background: radial-gradient(ellipse at 30% 40%, #1f3a47, #0a141c 80%);
            border-radius: 2.5rem;
            padding: 2.5rem 2rem 2rem;
            box-shadow: 0 25px 40px -15px rgba(0, 0, 0, 0.8), inset 0 1px 3px rgba(255, 255, 255, 0.05);
            border: 1px solid rgba(0, 217, 255, 0.15);
            position: relative;
            overflow: hidden;
            transition: box-shadow 0.3s;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -20%;
            width: 80%;
            height: 200%;
            background: radial-gradient(circle, rgba(0, 217, 255, 0.08) 0%, transparent 70%);
            pointer-events: none;
        }

        .hero-content {
            display: flex;
            flex-direction: column;
            align-items: center;
            text-align: center;
            gap: 1.2rem;
            position: relative;
            z-index: 2;
        }

        .hero h1 {
            font-size: 3.8rem;
            font-weight: 700;
            letter-spacing: -0.02em;
            background: linear-gradient(135deg, #ffffff 0%, #a0e0ff 80%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            text-shadow: 0 0 20px rgba(0, 217, 255, 0.3);
            line-height: 1.2;
        }

        .hero-tagline {
            font-family: 'Fira Code', monospace;
            font-size: 1.2rem;
            color: #8ac9e0;
            background: rgba(0, 217, 255, 0.08);
            padding: 0.5rem 1.5rem;
            border-radius: 60px;
            border-left: 3px solid #00d9ff;
            border-right: 3px solid #00d9ff;
            display: inline-block;
            backdrop-filter: blur(4px);
            letter-spacing: 0.3px;
        }

        .social-links {
            display: flex;
            gap: 1.2rem;
            flex-wrap: wrap;
            justify-content: center;
            margin-top: 0.5rem;
        }

        .badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            padding: 0.6rem 1.4rem;
            border-radius: 40px;
            background: rgba(20, 30, 40, 0.7);
            backdrop-filter: blur(8px);
            border: 1px solid rgba(0, 217, 255, 0.25);
            font-weight: 500;
            font-size: 0.95rem;
            transition: all 0.25s ease;
            color: #d4e6ff;
            text-decoration: none;
            letter-spacing: 0.2px;
        }

        .badge i {
            font-size: 1.1rem;
            color: #00d9ff;
        }

        .badge:hover {
            background: #1a2f3f;
            border-color: #00d9ff;
            transform: translateY(-2px);
            box-shadow: 0 8px 18px -6px rgba(0, 217, 255, 0.4);
            color: white;
        }

        /* ===== SECTION CARDS ===== */
        .section-card {
            background: rgba(16, 26, 36, 0.7);
            backdrop-filter: blur(10px);
            border-radius: 2rem;
            padding: 2rem 2rem;
            border: 1px solid rgba(0, 217, 255, 0.1);
            box-shadow: 0 15px 30px -12px rgba(0, 0, 0, 0.7), inset 0 1px 0 rgba(255, 255, 255, 0.03);
            transition: border-color 0.3s, box-shadow 0.3s;
        }

        .section-card:hover {
            border-color: rgba(0, 217, 255, 0.3);
            box-shadow: 0 22px 35px -14px rgba(0, 180, 255, 0.2), inset 0 1px 0 rgba(255, 255, 255, 0.05);
        }

        .section-title {
            font-size: 1.9rem;
            font-weight: 600;
            margin-bottom: 1.8rem;
            display: flex;
            align-items: center;
            gap: 0.75rem;
            letter-spacing: -0.01em;
        }

        .section-title i {
            color: #00d9ff;
            font-size: 2rem;
            filter: drop-shadow(0 0 8px #00d9ff66);
        }

        /* ===== ABOUT ME YAML BLOCK ===== */
        .yaml-block {
            background: #0a1219;
            border-radius: 1.5rem;
            padding: 1.6rem 1.8rem;
            font-family: 'Fira Code', monospace;
            font-size: 0.95rem;
            border-left: 5px solid #00d9ff;
            box-shadow: inset 0 0 20px rgba(0, 0, 0, 0.6);
            white-space: pre-wrap;
            word-break: break-word;
            color: #b8d8e8;
            overflow-x: auto;
            line-height: 1.7;
        }

        .yaml-block .key {
            color: #7fc9ff;
        }

        .yaml-block .value {
            color: #c7e2f0;
        }

        .mindset-quote {
            margin-top: 1.4rem;
            padding: 1rem 1.8rem;
            background: rgba(0, 217, 255, 0.06);
            border-radius: 40px;
            font-style: italic;
            font-weight: 400;
            color: #a0d4ee;
            display: inline-block;
            border: 1px solid rgba(0, 217, 255, 0.2);
            font-size: 1.1rem;
        }

        /* ===== TECH STACK ===== */
        .stack-grid {
            display: flex;
            flex-direction: column;
            gap: 2rem;
        }

        .stack-category {
            display: flex;
            flex-direction: column;
            gap: 0.8rem;
        }

        .stack-category h3 {
            font-weight: 500;
            font-size: 1.2rem;
            color: #b0d4f0;
            letter-spacing: 0.5px;
            text-transform: uppercase;
            opacity: 0.9;
            display: flex;
            align-items: center;
            gap: 8px;
            border-bottom: 1px dashed rgba(0, 217, 255, 0.2);
            padding-bottom: 0.5rem;
        }

        .stack-icons {
            display: flex;
            flex-wrap: wrap;
            gap: 0.9rem 1.4rem;
            align-items: center;
            padding: 0.5rem 0;
        }

        .stack-icons img {
            height: 38px;
            width: auto;
            filter: drop-shadow(0 4px 8px rgba(0, 0, 0, 0.5));
            transition: transform 0.2s, filter 0.2s;
        }

        .stack-icons img:hover {
            transform: scale(1.1);
            filter: drop-shadow(0 0 12px #00d9ffaa);
        }

        /* ===== PROJECTS & STATS CARDS ===== */
        .project-pin {
            display: flex;
            justify-content: center;
            margin: 0.5rem 0;
        }

        .project-pin img {
            max-width: 100%;
            border-radius: 1rem;
            border: 1px solid rgba(0, 217, 255, 0.25);
            box-shadow: 0 10px 20px -5px rgba(0, 0, 0, 0.7);
            transition: transform 0.25s, box-shadow 0.25s;
        }

        .project-pin img:hover {
            transform: scale(1.01);
            box-shadow: 0 18px 30px -8px #00d9ff30;
        }

        .stats-grid {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            gap: 1.2rem;
        }

        .stats-grid img {
            width: calc(50% - 0.6rem);
            min-width: 250px;
            border-radius: 1rem;
            border: 1px solid rgba(0, 217, 255, 0.15);
            background: #0e1a23;
            transition: all 0.2s;
        }

        .stats-grid img:hover {
            border-color: #00d9ff80;
            box-shadow: 0 12px 24px -8px #00d9ff40;
        }

        .trophy-grid {
            display: flex;
            justify-content: center;
        }

        .trophy-grid img {
            width: 100%;
            max-width: 100%;
            border-radius: 1rem;
        }

        /* ===== CONNECT / FOOTER ===== */
        .connect-row {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            justify-content: center;
            margin: 0.5rem 0 1rem;
        }

        .connect-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.6rem;
            padding: 0.8rem 1.8rem;
            border-radius: 50px;
            background: #101f2b;
            border: 1px solid rgba(0, 217, 255, 0.2);
            font-weight: 500;
            color: #cbdae9;
            text-decoration: none;
            transition: 0.2s;
            font-size: 1rem;
        }

        .connect-badge i {
            font-size: 1.3rem;
        }

        .connect-badge:hover {
            background: #1e3345;
            border-color: #00d9ff;
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 10px 18px -8px #00b8ff;
        }

        .footer-note {
            text-align: center;
            opacity: 0.8;
            font-size: 0.95rem;
            margin-top: 1rem;
        }

        .quote-block {
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 1.2rem;
            padding: 1rem 0;
        }

        .quote-block img {
            max-width: 90%;
            border-radius: 14px;
        }

        .visitor-badge {
            margin: 0.5rem 0;
        }

        .visitor-badge img {
            height: 28px;
            border-radius: 50px;
        }

        hr {
            border: none;
            height: 1px;
            background: linear-gradient(90deg, transparent, #00d9ff40, transparent);
            margin: 0.5rem 0;
        }

        /* micro interactions */
        .glow-text {
            text-shadow: 0 0 10px #00d9ff80;
        }

        /* responsive */
        @media (max-width: 700px) {
            body { padding: 1rem 0.8rem; }
            .hero h1 { font-size: 2.6rem; }
            .section-card { padding: 1.6rem; }
            .hero-tagline { font-size: 1rem; }
            .stats-grid img { width: 100%; }
            .badge { padding: 0.5rem 1rem; font-size: 0.85rem; }
        }

        @media (max-width: 450px) {
            .hero h1 { font-size: 2rem; }
            .section-title { font-size: 1.6rem; }
            .yaml-block { font-size: 0.8rem; padding: 1rem; }
        }
    </style>
</head>
<body>
    <div class="container">

        <!-- ===== HERO / HEADER ===== -->
        <div class="hero">
            <div class="hero-content">
                <h1>PRIYESH KATHE</h1>
                <div class="hero-tagline">
                    <i class="fas fa-code" style="margin-right: 8px;"></i> Building Ideas Into Reality
                </div>
                <div class="social-links">
                    <a href="https://github.com/priyeshkathe" class="badge" target="_blank">
                        <i class="fab fa-github"></i> GitHub
                    </a>
                    <a href="https://priyeshkathe.netlify.app/" class="badge" target="_blank">
                        <i class="fas fa-globe"></i> Portfolio
                    </a>
                </div>
            </div>
        </div>

        <!-- ===== ABOUT ME ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-user-astronaut"></i> 
                <span>About Me</span>
            </div>
            <div class="yaml-block">
<span class="key">name:</span> <span class="value">Priyesh Kathe</span>
<span class="key">role:</span> <span class="value">Fourth-Year IT Engineering Student</span>
<span class="key">location:</span> <span class="value">India 🇮🇳</span>

<span class="key">interests:</span>
  - Full-Stack Development
  - Software Engineering
  - Artificial Intelligence & ML
  - Data Structures & Algorithms

<span class="key">currently_learning:</span>
  - Java & DSA
  - Backend Development
  - AI & Machine Learning

<span class="key">mindset:</span> <span class="value">"Learn. Build. Break. Fix. Repeat."</span>
            </div>
            <div style="margin-top: 1.5rem; display: flex; flex-wrap: wrap; gap: 0.8rem 1.5rem; justify-content: center;">
                <span style="background: #0f1f2b; padding: 0.4rem 1.2rem; border-radius: 40px; border: 1px solid #00d9ff30;"><i class="fas fa-laptop-code" style="color: #00d9ff; margin-right: 8px;"></i>Full‑Stack</span>
                <span style="background: #0f1f2b; padding: 0.4rem 1.2rem; border-radius: 40px; border: 1px solid #00d9ff30;"><i class="fas fa-brain" style="color: #00d9ff; margin-right: 8px;"></i>AI & ML</span>
                <span style="background: #0f1f2b; padding: 0.4rem 1.2rem; border-radius: 40px; border: 1px solid #00d9ff30;"><i class="fas fa-code-branch" style="color: #00d9ff; margin-right: 8px;"></i>DSA</span>
            </div>
            <div style="text-align: center; margin-top: 1.5rem;">
                <span class="mindset-quote">✨ Learn. Build. Break. Fix. Repeat. ✨</span>
            </div>
        </div>

        <!-- ===== TECH STACK ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-microchip"></i>
                <span>Tech Stack & Tools</span>
            </div>
            <div class="stack-grid">
                <div class="stack-category">
                    <h3><i class="fas fa-code"></i> Languages</h3>
                    <div class="stack-icons">
                        <img src="https://skillicons.dev/icons?i=c,cpp,java,python,js,html,css&theme=dark" alt="languages" />
                    </div>
                </div>
                <div class="stack-category">
                    <h3><i class="fas fa-layer-group"></i> Frontend & Backend</h3>
                    <div class="stack-icons">
                        <img src="https://skillicons.dev/icons?i=react,nodejs,express,bootstrap,django,flask,fastapi&theme=dark" alt="frameworks" />
                    </div>
                </div>
                <div class="stack-category">
                    <h3><i class="fas fa-database"></i> Databases & Cloud</h3>
                    <div class="stack-icons">
                        <img src="https://skillicons.dev/icons?i=mongodb,mysql,sqlite,firebase,supabase,gcp&theme=dark" alt="databases" />
                    </div>
                </div>
                <div class="stack-category">
                    <h3><i class="fas fa-tools"></i> Tools & Platforms</h3>
                    <div class="stack-icons">
                        <img src="https://skillicons.dev/icons?i=git,github,vscode,figma,postman,npm,vercel,netlify&theme=dark" alt="tools" />
                    </div>
                </div>
                <div class="stack-category">
                    <h3><i class="fas fa-paint-brush"></i> Other Technologies</h3>
                    <div class="stack-icons">
                        <img src="https://skillicons.dev/icons?i=flutter,latex,blender,canva&theme=dark" alt="other" />
                    </div>
                </div>
            </div>
        </div>

        <!-- ===== FEATURED PROJECTS ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-rocket"></i>
                <span>Featured Projects</span>
            </div>
            <div class="project-pin">
                <a href="https://github.com/priyeshkathe/Spotify-Clone-CSS" target="_blank">
                    <img src="https://github-readme-stats.vercel.app/api/pin/?username=priyeshkathe&repo=Spotify-Clone-CSS&theme=tokyonight&hide_border=true&bg_color=0d1b26&title_color=00d9ff&icon_color=00d9ff" alt="Spotify Clone CSS" style="width: 100%; max-width: 450px;" />
                </a>
            </div>
            <p style="text-align: center; margin-top: 1rem; opacity: 0.9; font-size: 0.98rem;">
                <i class="fas fa-arrow-right" style="color: #00d9ff; margin-right: 6px;"></i>
                Explore my repositories for more projects, experiments, and development work.
            </p>
        </div>

        <!-- ===== GITHUB ANALYTICS ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-chart-line"></i>
                <span>GitHub Analytics</span>
            </div>
            <div class="stats-grid">
                <img src="https://github-readme-stats.vercel.app/api?username=priyeshkathe&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true&rank_icon=github&bg_color=0d1b26&title_color=00d9ff&icon_color=00d9ff" alt="GitHub Stats" />
                <img src="https://github-readme-streak-stats.demolab.com?user=priyeshkathe&theme=tokyonight&hide_border=true&background=0d1b26&ring=00d9ff&fire=00d9ff&currStreakLabel=00d9ff" alt="Streak Stats" />
                <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=priyeshkathe&layout=compact&theme=tokyonight&hide_border=true&langs_count=8&bg_color=0d1b26&title_color=00d9ff" alt="Top Languages" style="width: 100%; max-width: 500px;" />
            </div>
        </div>

        <!-- ===== GITHUB ACHIEVEMENTS ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-trophy"></i>
                <span>GitHub Achievements</span>
            </div>
            <div class="trophy-grid">
                <img src="https://github-profile-trophy.vercel.app/?username=priyeshkathe&theme=tokyonight&no-frame=true&no-bg=true&margin-w=10&column=6&bg_color=0d1b26" alt="GitHub Trophies" />
            </div>
        </div>

        <!-- ===== CONNECT WITH ME ===== -->
        <div class="section-card">
            <div class="section-title">
                <i class="fas fa-handshake"></i>
                <span>Connect With Me</span>
            </div>
            <div class="connect-row">
                <a href="https://linkedin.com/in/Priyeshkathe" class="connect-badge" target="_blank">
                    <i class="fab fa-linkedin-in" style="color: #0A66C2;"></i> LinkedIn
                </a>
                <a href="https://instagram.com/_priyessh__06" class="connect-badge" target="_blank">
                    <i class="fab fa-instagram" style="color: #E4405F;"></i> Instagram
                </a>
                <a href="mailto:priyeshkathe1234@gmail.com" class="connect-badge">
                    <i class="fas fa-envelope" style="color: #EA4335;"></i> Gmail
                </a>
                <a href="https://priyeshkathe.netlify.app/" class="connect-badge" target="_blank">
                    <i class="fas fa-globe" style="color: #00C7B7;"></i> Portfolio
                </a>
            </div>
        </div>

        <!-- ===== QUOTE & VISITOR ===== -->
        <div class="section-card" style="text-align: center;">
            <div class="section-title" style="justify-content: center;">
                <i class="fas fa-quote-left"></i>
                <span>Developer Mindset</span>
            </div>
            <div class="quote-block">
                <p style="font-size: 1.4rem; font-weight: 300; font-style: italic; color: #c2e0f0; letter-spacing: -0.01em;">
                    “Great things are built one line of code at a time.”
                </p>
                <img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=tokyonight" alt="Dev quote" style="max-width: 100%; border-radius: 16px;" />
                <div class="visitor-badge">
                    <img src="https://komarev.com/ghpvc/?username=priyeshkathe&label=PROFILE+VIEWS&color=00D9FF&style=flat-square" alt="Profile views" />
                </div>
            </div>
        </div>

        <!-- ===== FOOTER ===== -->
        <div style="text-align: center; padding: 0.5rem 0 1rem;">
            <hr style="margin-bottom: 1.5rem;" />
            <p style="font-size: 1.1rem; font-weight: 400;">
                <i class="fas fa-heart" style="color: #00d9ff; margin-right: 6px;"></i>
                Thanks for visiting! Let's build something amazing. 🚀
            </p>
            <p style="opacity: 0.6; font-size: 0.85rem; margin-top: 0.8rem;">
                <i class="fas fa-code"></i> Priyesh Kathe · Full‑Stack Developer
            </p>
        </div>

    </div>
</body>
</html>
