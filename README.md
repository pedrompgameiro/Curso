<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="theme-color" content="#6366f1">
    <meta name="description" content="TesteMaster - Plataforma completa para treinamento CTFL ISTQB/BSTQB. Simulados, flashcards, glossário e exercícios práticos para testers júnior.">
    <title>TesteMaster - Treinamento CTFL ISTQB/BSTQB</title>
    <link rel="manifest" href="data:application/json;base64,eyJuYW1lIjoiVGVzdGVNYXN0ZXIgQ1RGTCIsInNob3J0X25hbWUiOiJUZXN0ZU1hc3RlciIsInN0YXJ0X3VybCI6Ii4iLCJkaXNwbGF5Ijoic3RhbmRhbG9uZSIsImJhY2tncm91bmRfY29sb3IiOiIjZmZmZmZmIiwidGhlbWVfY29sb3IiOiIjNjM2NmYxIn0=">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        :root {
            --primary: #6366f1;
            --primary-dark: #4f46e5;
            --secondary: #ec4899;
            --accent: #10b981;
            --dark: #1e293b;
            --light: #f8fafc;
            --gray: #64748b;
            --gradient-1: linear-gradient(135deg, #6366f1 0%, #8b5cf6 100%);
            --gradient-2: linear-gradient(135deg, #ec4899 0%, #f43f5e 100%);
            --gradient-3: linear-gradient(135deg, #10b981 0%, #06b6d4 100%);
            --shadow: 0 10px 40px -10px rgba(0,0,0,0.1);
            --shadow-lg: 0 25px 50px -12px rgba(0,0,0,0.25);
        }

        body {
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
            background: var(--light);
            color: var(--dark);
            line-height: 1.6;
            overflow-x: hidden;
        }

        /* Header & Navigation */
        header {
            background: rgba(255,255,255,0.9);
            backdrop-filter: blur(20px);
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            border-bottom: 1px solid rgba(99,102,241,0.1);
        }

        nav {
            max-width: 1200px;
            margin: 0 auto;
            padding: 1rem 2rem;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo {
            font-size: 1.5rem;
            font-weight: 800;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            display: flex;
            align-items: center;
            gap: 0.5rem;
        }

        .nav-links {
            display: flex;
            gap: 2rem;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: var(--dark);
            font-weight: 500;
            transition: color 0.3s;
            position: relative;
        }

        .nav-links a:hover {
            color: var(--primary);
        }

        .mobile-menu {
            display: none;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--dark);
        }

        /* Hero Section */
        .hero {
            margin-top: 80px;
            padding: 4rem 2rem;
            background: linear-gradient(135deg, #f0f9ff 0%, #e0e7ff 100%);
            position: relative;
            overflow: hidden;
        }

        .hero::before {
            content: '';
            position: absolute;
            top: -50%;
            right: -10%;
            width: 600px;
            height: 600px;
            background: var(--gradient-1);
            opacity: 0.1;
            border-radius: 50%;
            animation: float 20s infinite ease-in-out;
        }

        @keyframes float {
            0%, 100% { transform: translate(0, 0) rotate(0deg); }
            50% { transform: translate(-30px, -30px) rotate(180deg); }
        }

        .hero-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 4rem;
            align-items: center;
            position: relative;
            z-index: 1;
        }

        .hero-text h1 {
            font-size: 3.5rem;
            line-height: 1.1;
            margin-bottom: 1.5rem;
            background: linear-gradient(135deg, var(--dark) 0%, var(--primary) 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .hero-text p {
            font-size: 1.25rem;
            color: var(--gray);
            margin-bottom: 2rem;
        }

        .cta-buttons {
            display: flex;
            gap: 1rem;
            flex-wrap: wrap;
        }

        .btn {
            padding: 1rem 2rem;
            border-radius: 12px;
            font-weight: 600;
            text-decoration: none;
            transition: all 0.3s;
            border: none;
            cursor: pointer;
            font-size: 1rem;
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
        }

        .btn-primary {
            background: var(--gradient-1);
            color: white;
            box-shadow: 0 4px 15px rgba(99,102,241,0.4);
        }

        .btn-primary:hover {
            transform: translateY(-2px);
            box-shadow: 0 8px 25px rgba(99,102,241,0.5);
        }

        .btn-secondary {
            background: white;
            color: var(--primary);
            border: 2px solid var(--primary);
        }

        .btn-secondary:hover {
            background: var(--primary);
            color: white;
        }

        .hero-stats {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .stat-card {
            background: white;
            padding: 1.5rem;
            border-radius: 16px;
            box-shadow: var(--shadow);
            text-align: center;
        }

        .stat-number {
            font-size: 2rem;
            font-weight: 800;
            color: var(--primary);
        }

        .stat-label {
            color: var(--gray);
            font-size: 0.875rem;
        }

        .hero-visual {
            position: relative;
        }

        .exam-card {
            background: white;
            border-radius: 24px;
            padding: 2rem;
            box-shadow: var(--shadow-lg);
            transform: rotate(3deg);
            transition: transform 0.3s;
        }

        .exam-card:hover {
            transform: rotate(0deg) scale(1.02);
        }

        .progress-ring {
            width: 200px;
            height: 200px;
            margin: 0 auto 1.5rem;
            position: relative;
        }

        .progress-ring svg {
            transform: rotate(-90deg);
        }

        .progress-ring-circle {
            fill: none;
            stroke-width: 12;
        }

        .progress-ring-bg {
            stroke: #e2e8f0;
        }

        .progress-ring-progress {
            stroke: url(#gradient);
            stroke-linecap: round;
            stroke-dasharray: 565.48;
            stroke-dashoffset: 141.37;
            transition: stroke-dashoffset 1s ease;
        }

        /* Features Section */
        .features {
            padding: 6rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .section-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .section-header h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .section-header p {
            color: var(--gray);
            font-size: 1.125rem;
            max-width: 600px;
            margin: 0 auto;
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        .feature-card {
            background: white;
            border-radius: 20px;
            padding: 2rem;
            box-shadow: var(--shadow);
            transition: all 0.3s;
            border: 1px solid rgba(99,102,241,0.1);
            cursor: pointer;
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: var(--gradient-1);
            transform: scaleX(0);
            transition: transform 0.3s;
        }

        .feature-card:hover {
            transform: translateY(-5px);
            box-shadow: var(--shadow-lg);
        }

        .feature-card:hover::before {
            transform: scaleX(1);
        }

        .feature-icon {
            width: 60px;
            height: 60px;
            border-radius: 16px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
            margin-bottom: 1.5rem;
        }

        .feature-card:nth-child(1) .feature-icon { background: linear-gradient(135deg, #dbeafe 0%, #bfdbfe 100%); }
        .feature-card:nth-child(2) .feature-icon { background: linear-gradient(135deg, #fce7f3 0%, #fbcfe8 100%); }
        .feature-card:nth-child(3) .feature-icon { background: linear-gradient(135deg, #d1fae5 0%, #a7f3d0 100%); }
        .feature-card:nth-child(4) .feature-icon { background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%); }
        .feature-card:nth-child(5) .feature-icon { background: linear-gradient(135deg, #e0e7ff 0%, #c7d2fe 100%); }
        .feature-card:nth-child(6) .feature-icon { background: linear-gradient(135deg, #fce7f3 0%, #fbcfe8 100%); }

        .feature-card h3 {
            font-size: 1.25rem;
            margin-bottom: 0.75rem;
            color: var(--dark);
        }

        .feature-card p {
            color: var(--gray);
            font-size: 0.95rem;
        }

        /* Syllabus Section */
        .syllabus {
            background: var(--dark);
            color: white;
            padding: 6rem 2rem;
            position: relative;
            overflow: hidden;
        }

        .syllabus::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cg fill='none' fill-rule='evenodd'%3E%3Cg fill='%236366f1' fill-opacity='0.05'%3E%3Cpath d='M36 34v-4h-2v4h-4v2h4v4h2v-4h4v-2h-4zm0-30V0h-2v4h-4v2h4v4h2V6h4V4h-4zM6 34v-4H4v4H0v2h4v4h2v-4h4v-2H6zM6 4V0H4v4H0v2h4v4h2V6h4V4H6z'/%3E%3C/g%3E%3C/g%3E%3C/svg%3E");
        }

        .syllabus-content {
            max-width: 1200px;
            margin: 0 auto;
            position: relative;
            z-index: 1;
        }

        .syllabus-header {
            text-align: center;
            margin-bottom: 4rem;
        }

        .syllabus-header h2 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
        }

        .chapters-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(350px, 1fr));
            gap: 1.5rem;
        }

        .chapter-card {
            background: rgba(255,255,255,0.05);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.1);
            border-radius: 16px;
            padding: 1.5rem;
            transition: all 0.3s;
            cursor: pointer;
        }

        .chapter-card:hover {
            background: rgba(255,255,255,0.1);
            transform: translateX(10px);
            border-color: var(--primary);
        }

        .chapter-number {
            display: inline-block;
            width: 40px;
            height: 40px;
            background: var(--gradient-1);
            border-radius: 10px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            margin-bottom: 1rem;
        }

        .chapter-card h3 {
            font-size: 1.125rem;
            margin-bottom: 0.5rem;
        }

        .chapter-card p {
            color: rgba(255,255,255,0.6);
            font-size: 0.9rem;
        }

        .chapter-topics {
            display: flex;
            flex-wrap: wrap;
            gap: 0.5rem;
            margin-top: 1rem;
        }

        .topic-tag {
            background: rgba(99,102,241,0.2);
            color: #a5b4fc;
            padding: 0.25rem 0.75rem;
            border-radius: 20px;
            font-size: 0.75rem;
        }

        /* Quiz Section */
        .quiz-section {
            padding: 6rem 2rem;
            max-width: 800px;
            margin: 0 auto;
        }

        .quiz-container {
            background: white;
            border-radius: 24px;
            box-shadow: var(--shadow-lg);
            overflow: hidden;
        }

        .quiz-header {
            background: var(--gradient-1);
            color: white;
            padding: 2rem;
            text-align: center;
        }

        .quiz-progress {
            display: flex;
            justify-content: space-between;
            align-items: center;
            margin-bottom: 1rem;
        }

        .progress-bar {
            flex: 1;
            height: 8px;
            background: rgba(255,255,255,0.3);
            border-radius: 4px;
            margin: 0 1rem;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: white;
            border-radius: 4px;
            transition: width 0.3s;
            width: 0%;
        }

        .quiz-body {
            padding: 2rem;
        }

        .question {
            font-size: 1.25rem;
            font-weight: 600;
            margin-bottom: 1.5rem;
            color: var(--dark);
            line-height: 1.4;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 1rem;
        }

        .option {
            background: #f8fafc;
            border: 2px solid #e2e8f0;
            border-radius: 12px;
            padding: 1rem 1.5rem;
            cursor: pointer;
            transition: all 0.2s;
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .option:hover {
            border-color: var(--primary);
            background: #eef2ff;
        }

        .option.selected {
            border-color: var(--primary);
            background: #eef2ff;
        }

        .option.correct {
            border-color: var(--accent);
            background: #d1fae5;
        }

        .option.wrong {
            border-color: #ef4444;
            background: #fee2e2;
        }

        .option-letter {
            width: 32px;
            height: 32px;
            border-radius: 8px;
            background: white;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 700;
            color: var(--primary);
            border: 2px solid #e2e8f0;
        }

        .quiz-footer {
            padding: 1.5rem 2rem;
            border-top: 1px solid #e2e8f0;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .btn-quiz {
            padding: 0.75rem 2rem;
            border-radius: 8px;
            font-weight: 600;
            cursor: pointer;
            border: none;
            transition: all 0.3s;
        }

        .btn-next {
            background: var(--gradient-1);
            color: white;
        }

        .btn-next:disabled {
            opacity: 0.5;
            cursor: not-allowed;
        }

        /* Flashcards Section */
        .flashcards {
            background: linear-gradient(135deg, #fef3c7 0%, #fde68a 100%);
            padding: 6rem 2rem;
        }

        .flashcards-content {
            max-width: 800px;
            margin: 0 auto;
        }

        .flashcard-container {
            perspective: 1000px;
            height: 400px;
            margin: 2rem 0;
        }

        .flashcard {
            width: 100%;
            height: 100%;
            position: relative;
            transform-style: preserve-3d;
            transition: transform 0.6s;
            cursor: pointer;
        }

        .flashcard.flipped {
            transform: rotateY(180deg);
        }

        .flashcard-face {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            background: white;
            border-radius: 24px;
            box-shadow: var(--shadow-lg);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            padding: 3rem;
            text-align: center;
        }

        .flashcard-back {
            transform: rotateY(180deg);
            background: var(--gradient-1);
            color: white;
        }

        .flashcard-category {
            position: absolute;
            top: 1.5rem;
            left: 1.5rem;
            background: rgba(99,102,241,0.1);
            color: var(--primary);
            padding: 0.5rem 1rem;
            border-radius: 20px;
            font-size: 0.875rem;
            font-weight: 600;
        }

        .flashcard-back .flashcard-category {
            background: rgba(255,255,255,0.2);
            color: white;
        }

        .flashcard-term {
            font-size: 1.75rem;
            font-weight: 700;
            color: var(--dark);
            margin-bottom: 1rem;
        }

        .flashcard-definition {
            font-size: 1.125rem;
            line-height: 1.6;
            color: var(--gray);
        }

        .flashcard-back .flashcard-definition {
            color: rgba(255,255,255,0.95);
        }

        .flashcard-controls {
            display: flex;
            justify-content: center;
            gap: 1rem;
            margin-top: 2rem;
        }

        .btn-control {
            width: 50px;
            height: 50px;
            border-radius: 50%;
            border: none;
            background: white;
            box-shadow: var(--shadow);
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.25rem;
            transition: all 0.3s;
        }

        .btn-control:hover {
            transform: scale(1.1);
            box-shadow: var(--shadow-lg);
        }

        /* Progress Tracker */
        .progress-section {
            padding: 6rem 2rem;
            max-width: 1200px;
            margin: 0 auto;
        }

        .stats-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1.5rem;
            margin-top: 3rem;
        }

        .stat-box {
            background: white;
            border-radius: 16px;
            padding: 1.5rem;
            box-shadow: var(--shadow);
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .stat-icon {
            width: 50px;
            height: 50px;
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.5rem;
        }

        .stat-info h4 {
            color: var(--gray);
            font-size: 0.875rem;
            margin-bottom: 0.25rem;
        }

        .stat-info .value {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--dark);
        }

        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            padding: 4rem 2rem 2rem;
            margin-top: 4rem;
        }

        .footer-content {
            max-width: 1200px;
            margin: 0 auto;
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 3rem;
        }

        .footer-section h3 {
            margin-bottom: 1rem;
            color: var(--primary);
        }

        .footer-section ul {
            list-style: none;
        }

        .footer-section a {
            color: rgba(255,255,255,0.7);
            text-decoration: none;
            line-height: 2;
            transition: color 0.3s;
        }

        .footer-section a:hover {
            color: white;
        }

        .footer-bottom {
            max-width: 1200px;
            margin: 3rem auto 0;
            padding-top: 2rem;
            border-top: 1px solid rgba(255,255,255,0.1);
            text-align: center;
            color: rgba(255,255,255,0.5);
        }

        /* Mobile Responsive */
        @media (max-width: 768px) {
            .nav-links {
                display: none;
            }

            .mobile-menu {
                display: block;
            }

            .hero-content {
                grid-template-columns: 1fr;
                text-align: center;
            }

            .hero-text h1 {
                font-size: 2.5rem;
            }

            .hero-stats {
                grid-template-columns: 1fr;
            }

            .features-grid,
            .chapters-grid {
                grid-template-columns: 1fr;
            }

            .cta-buttons {
                justify-content: center;
            }

            .flashcard-container {
                height: 350px;
            }
        }

        /* Animations */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .animate-in {
            animation: fadeIn 0.6s ease-out forwards;
        }

        /* Hidden sections */
        .section-content {
            display: none;
        }

        .section-content.active {
            display: block;
        }

        /* Results modal */
        .modal-overlay {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(0,0,0,0.5);
            display: none;
            align-items: center;
            justify-content: center;
            z-index: 2000;
            backdrop-filter: blur(5px);
        }

        .modal-overlay.active {
            display: flex;
        }

        .modal {
            background: white;
            border-radius: 24px;
            padding: 3rem;
            max-width: 500px;
            width: 90%;
            text-align: center;
            animation: scaleIn 0.3s ease;
        }

        @keyframes scaleIn {
            from { transform: scale(0.9); opacity: 0; }
            to { transform: scale(1); opacity: 1; }
        }

        .modal-icon {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background: var(--gradient-3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 2.5rem;
            margin: 0 auto 1.5rem;
        }

        .modal h2 {
            margin-bottom: 1rem;
            color: var(--dark);
        }

        .score-display {
            font-size: 3rem;
            font-weight: 800;
            background: var(--gradient-1);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            margin: 1rem 0;
        }

        .install-prompt {
            position: fixed;
            bottom: 20px;
            left: 50%;
            transform: translateX(-50%);
            background: white;
            padding: 1rem 2rem;
            border-radius: 50px;
            box-shadow: var(--shadow-lg);
            display: none;
            align-items: center;
            gap: 1rem;
            z-index: 1500;
            animation: slideUp 0.3s ease;
        }

        @keyframes slideUp {
            from { transform: translate(-50%, 100px); opacity: 0; }
            to { transform: translate(-50%, 0); opacity: 1; }
        }

        .install-prompt.active {
            display: flex;
        }
    </style>
</head>
<body>

    <!-- Header -->
    <header>
        <nav>
            <div class="logo">
                <span>🧪</span>
                <span>TesteMaster</span>
            </div>
            <ul class="nav-links">
                <li><a href="#home" onclick="showSection('home')">Início</a></li>
                <li><a href="#simulado" onclick="showSection('quiz')">Simulado</a></li>
                <li><a href="#flashcards" onclick="showSection('flashcards')">Flashcards</a></li>
                <li><a href="#conteudo" onclick="showSection('syllabus')">Conteúdo</a></li>
                <li><a href="#progresso" onclick="showSection('progress')">Progresso</a></li>
            </ul>
            <button class="mobile-menu" onclick="toggleMenu()">☰</button>
        </nav>
    </header>

    <!-- Hero Section -->
    <section id="home" class="section-content active">
        <div class="hero">
            <div class="hero-content">
                <div class="hero-text">
                    <h1>Torne-se um Tester Certificado CTFL</h1>
                    <p>Plataforma completa para treinamento ISTQB/BSTQB. Simulados realistas, flashcards interativos e conteúdo atualizado para a versão 4.0 do syllabus.</p>
                    <div class="cta-buttons">
                        <a href="#" class="btn btn-primary" onclick="showSection('quiz'); return false;">
                            <span>▶</span> Iniciar Simulado
                        </a>
                        <a href="#" class="btn btn-secondary" onclick="showSection('flashcards'); return false;">
                            <span>🎴</span> Estudar Flashcards
                        </a>
                    </div>
                    <div class="hero-stats">
                        <div class="stat-card">
                            <div class="stat-number">500+</div>
                            <div class="stat-label">Questões</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">6</div>
                            <div class="stat-label">Capítulos</div>
                        </div>
                        <div class="stat-card">
                            <div class="stat-number">40</div>
                            <div class="stat-label">Minutos/Exame</div>
                        </div>
                    </div>
                </div>
                <div class="hero-visual">
                    <div class="exam-card">
                        <svg width="0" height="0">
                            <defs>
                                <linearGradient id="gradient" x1="0%" y1="0%" x2="100%" y2="0%">
                                    <stop offset="0%" style="stop-color:#6366f1;stop-opacity:1" />
                                    <stop offset="100%" style="stop-color:#8b5cf6;stop-opacity:1" />
                                </linearGradient>
                            </defs>
                        </svg>
                        <div class="progress-ring">
                            <svg width="200" height="200">
                                <circle class="progress-ring-circle progress-ring-bg" cx="100" cy="100" r="90"></circle>
                                <circle class="progress-ring-circle progress-ring-progress" cx="100" cy="100" r="90" id="progressCircle"></circle>
                            </svg>
                            <div style="position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center;">
                                <div style="font-size: 2.5rem; font-weight: 800; color: var(--primary);" id="progressPercent">75%</div>
                                <div style="font-size: 0.875rem; color: var(--gray);">Aprovado</div>
                            </div>
                        </div>
                        <h3 style="text-align: center; margin-bottom: 1rem;">Simulado CTFL v4.0</h3>
                        <div style="display: flex; justify-content: space-between; font-size: 0.875rem; color: var(--gray);">
                            <span>40 questões</span>
                            <span>26 acertos mín.</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>

        <!-- Features -->
        <div class="features">
            <div class="section-header">
                <h2>Como podemos ajudar sua preparação</h2>
                <p>Recursos completos baseados no syllabus oficial CTFL v4.0 do ISTQB/BSTQB</p>
            </div>
            <div class="features-grid">
                <div class="feature-card" onclick="showSection('quiz')">
                    <div class="feature-icon">📝</div>
                    <h3>Simulados Realistas</h3>
                    <p>Questões no formato oficial do exame com 40 perguntas e tempo limitado. Feedback detalhado por capítulo.</p>
                </div>
                <div class="feature-card" onclick="showSection('flashcards')">
                    <div class="feature-icon">🎴</div>
                    <h3>Flashcards Interativos</h3>
                    <p>Memorize os conceitos-chave do glossário ISTQB com cartões de estudo interativos e gamificados.</p>
                </div>
                <div class="feature-card" onclick="showSection('syllabus')">
                    <div class="feature-icon">📚</div>
                    <h3>Syllabus Completo</h3>
                    <p>Todos os 6 capítulos do CTFL v4.0 organizados com objetivos de aprendizagem (K1, K2, K3).</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🎯</div>
                    <h3>Técnicas de Teste</h3>
                    <p>Pratique Particionamento de Equivalência, Análise de Valor Limite, Tabela de Decisão e Transição de Estado.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">📊</div>
                    <h3>Relatórios de Progresso</h3>
                    <p>Acompanhe seu desempenho por capítulo e identifique pontos fracos para focar seus estudos.</p>
                </div>
                <div class="feature-card">
                    <div class="feature-icon">🤝</div>
                    <h3>Abordagens Ágeis</h3>
                    <p>Conteúdo atualizado sobre testes em contexto Ágil, DevOps e Continuous Delivery.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Quiz Section -->
    <section id="quiz" class="section-content quiz-section">
        <div class="section-header">
            <h2>Simulado CTFL v4.0</h2>
            <p>Teste seus conhecimentos com questões no padrão oficial ISTQB/BSTQB</p>
        </div>
        
        <div class="quiz-container">
            <div class="quiz-header">
                <div class="quiz-progress">
                    <span id="currentQuestion">1</span>
                    <div class="progress-bar">
                        <div class="progress-fill" id="quizProgress"></div>
                    </div>
                    <span id="totalQuestions">10</span>
                </div>
                <div style="font-size: 0.875rem; opacity: 0.9;">Capítulo: <span id="currentChapter">Fundamentos de Teste</span></div>
            </div>
            
            <div class="quiz-body">
                <div class="question" id="questionText">
                    O que é teste de software de acordo com o ISTQB?
                </div>
                <div class="options" id="optionsContainer">
                    <!-- Options will be populated by JS -->
                </div>
            </div>
            
            <div class="quiz-footer">
                <button class="btn-quiz btn-secondary" id="btnPrev" onclick="prevQuestion()" disabled>Anterior</button>
                <button class="btn-quiz btn-next" id="btnNext" onclick="nextQuestion()" disabled>Próxima</button>
            </div>
        </div>
    </section>

    <!-- Flashcards Section -->
    <section id="flashcards" class="section-content flashcards">
        <div class="flashcards-content">
            <div class="section-header">
                <h2>Flashcards CTFL</h2>
                <p>Clique no card para revelar a definição</p>
            </div>
            
            <div class="flashcard-container">
                <div class="flashcard" id="flashcard" onclick="flipCard()">
                    <div class="flashcard-face flashcard-front">
                        <span class="flashcard-category" id="cardCategory">Fundamentos</span>
                        <h3 class="flashcard-term" id="cardTerm">Teste de Software</h3>
                        <p style="color: var(--gray); margin-top: 2rem;">Clique para ver a definição</p>
                    </div>
                    <div class="flashcard-face flashcard-back">
                        <span class="flashcard-category" id="cardCategoryBack">Fundamentos</span>
                        <p class="flashcard-definition" id="cardDefinition">
                            Conjunto de atividades para descobrir defeitos e avaliar a qualidade dos artefatos de software. Inclui planejamento, preparação, avaliação de critérios de saída e relatório de resultados.
                        </p>
                    </div>
                </div>
            </div>
            
            <div class="flashcard-controls">
                <button class="btn-control" onclick="prevCard()">◀</button>
                <button class="btn-control" onclick="shuffleCards()">🔀</button>
                <button class="btn-control" onclick="nextCard()">▶</button>
            </div>
            
            <div style="text-align: center; margin-top: 1rem; color: var(--gray);">
                <span id="cardCounter">1</span> / <span id="totalCards">20</span>
            </div>
        </div>
    </section>

    <!-- Syllabus Section -->
    <section id="syllabus" class="section-content">
        <div class="syllabus">
            <div class="syllabus-content">
                <div class="syllabus-header">
                    <h2>Syllabus CTFL v4.0</h2>
                    <p>6 capítulos fundamentais para sua certificação</p>
                </div>
                
                <div class="chapters-grid">
                    <div class="chapter-card" onclick="showChapterDetail(1)">
                        <div class="chapter-number">1</div>
                        <h3>Fundamentos de Teste</h3>
                        <p>O que é teste, por que é necessário, princípios de teste, atividades de teste e habilidades essenciais.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Teste vs QA</span>
                            <span class="topic-tag">Erro, Defeito, Falha</span>
                            <span class="topic-tag">7 Princípios</span>
                        </div>
                    </div>
                    
                    <div class="chapter-card" onclick="showChapterDetail(2)">
                        <div class="chapter-number">2</div>
                        <h3>Teste Durante o SDLC</h3>
                        <p>Contexto do SDLC, níveis de teste, tipos de teste e teste de manutenção.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Teste Unitário</span>
                            <span class="topic-tag">Teste de Integração</span>
                            <span class="topic-tag">Teste de Sistema</span>
                            <span class="topic-tag">Teste de Aceitação</span>
                        </div>
                    </div>
                    
                    <div class="chapter-card" onclick="showChapterDetail(3)">
                        <div class="chapter-number">3</div>
                        <h3>Teste Estático</h3>
                        <p>Conceitos de teste estático, processo de feedback e revisão.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Revisões</span>
                            <span class="topic-tag">Análise Estática</span>
                            <span class="topic-tag">Checklists</span>
                        </div>
                    </div>
                    
                    <div class="chapter-card" onclick="showChapterDetail(4)">
                        <div class="chapter-number">4</div>
                        <h3>Análise e Modelagem de Teste</h3>
                        <p>Técnicas caixa-preta, caixa-branca e baseadas na experiência.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Particionamento</span>
                            <span class="topic-tag">Valor Limite</span>
                            <span class="topic-tag">Tabela de Decisão</span>
                            <span class="topic-tag">Transição de Estado</span>
                        </div>
                    </div>
                    
                    <div class="chapter-card" onclick="showChapterDetail(5)">
                        <div class="chapter-number">5</div>
                        <h3>Gerenciamento de Teste</h3>
                        <p>Planejamento, monitoramento, controle e conclusão dos testes.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Plano de Teste</span>
                            <span class="topic-tag">Gestão de Riscos</span>
                            <span class="topic-tag">Relatórios</span>
                            <span class="topic-tag">Métricas</span>
                        </div>
                    </div>
                    
                    <div class="chapter-card" onclick="showChapterDetail(6)">
                        <div class="chapter-number">6</div>
                        <h3>Ferramentas de Teste</h3>
                        <p>Suporte de ferramentas, benefícios e riscos da automação.</p>
                        <div class="chapter-topics">
                            <span class="topic-tag">Ferramentas de Gestão</span>
                            <span class="topic-tag">Automação</span>
                            <span class="topic-tag">Teste de Performance</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Progress Section -->
    <section id="progress" class="section-content progress-section">
        <div class="section-header">
            <h2>Seu Progresso</h2>
            <p>Acompanhe sua evolução nos estudos</p>
        </div>
        
        <div class="stats-grid">
            <div class="stat-box">
                <div class="stat-icon" style="background: #dbeafe;">📊</div>
                <div class="stat-info">
                    <h4>Simulados Realizados</h4>
                    <div class="value" id="statQuizzes">0</div>
                </div>
            </div>
            <div class="stat-box">
                <div class="stat-icon" style="background: #d1fae5;">✅</div>
                <div class="stat-info">
                    <h4>Taxa de Acerto</h4>
                    <div class="value" id="statAccuracy">0%</div>
                </div>
            </div>
            <div class="stat-box">
                <div class="stat-icon" style="background: #fef3c7;">🎴</div>
                <div class="stat-info">
                    <h4>Flashcards Estudados</h4>
                    <div class="value" id="statCards">0</div>
                </div>
            </div>
            <div class="stat-box">
                <div class="stat-icon" style="background: #fce7f3;">⏱️</div>
                <div class="stat-info">
                    <h4>Tempo de Estudo</h4>
                    <div class="value" id="statTime">0h</div>
                </div>
            </div>
        </div>

        <div style="margin-top: 3rem; background: white; padding: 2rem; border-radius: 16px; box-shadow: var(--shadow);">
            <h3 style="margin-bottom: 1.5rem;">Desempenho por Capítulo</h3>
            <div id="chapterPerformance">
                <!-- Will be populated by JS -->
            </div>
        </div>
    </section>

    <!-- Results Modal -->
    <div class="modal-overlay" id="resultModal">
        <div class="modal">
            <div class="modal-icon">🎉</div>
            <h2>Simulado Concluído!</h2>
            <p>Sua pontuação:</p>
            <div class="score-display" id="finalScore">0/10</div>
            <p id="resultMessage">Continue estudando!</p>
            <button class="btn btn-primary" onclick="closeModal()" style="margin-top: 1.5rem;">
                Continuar Estudando
            </button>
        </div>
    </div>

    <!-- Install Prompt -->
    <div class="install-prompt" id="installPrompt">
        <span>📱</span>
        <span>Instale o TesteMaster para acesso offline</span>
        <button class="btn btn-primary" onclick="installApp()" style="padding: 0.5rem 1rem;">Instalar</button>
        <button onclick="dismissInstall()" style="background: none; border: none; cursor: pointer;">✕</button>
    </div>

    <!-- Footer -->
    <footer>
        <div class="footer-content">
            <div class="footer-section">
                <h3>TesteMaster</h3>
                <p style="color: rgba(255,255,255,0.7); line-height: 1.6;">
                    Plataforma independente de estudos para certificação CTFL ISTQB/BSTQB. Não afiliada oficialmente ao ISTQB®.
                </p>
            </div>
            <div class="footer-section">
                <h3>Links Úteis</h3>
                <ul>
                    <li><a href="https://www.istqb.org/" target="_blank">ISTQB Official</a></li>
                    <li><a href="https://bstqb.org.br/" target="_blank">BSTQB Brasil</a></li>
                    <li><a href="https://istqb.org/certifications/certified-tester-foundation-level-ctfl-v4-0/" target="_blank">Syllabus v4.0</a></li>
                </ul>
            </div>
            <div class="footer-section">
                <h3>Recursos</h3>
                <ul>
                    <li><a href="#" onclick="showSection('quiz'); return false;">Simulados</a></li>
                    <li><a href="#" onclick="showSection('flashcards'); return false;">Flashcards</a></li>
                    <li><a href="#" onclick="showSection('syllabus'); return false;">Syllabus</a></li>
                </ul>
            </div>
        </div>
        <div class="footer-bottom">
            <p>© 2024 TesteMaster - Preparação CTFL v4.0</p>
        </div>
    </footer>

    <script>
        // Data
        const questions = [
            {
                chapter: "Fundamentos de Teste",
                question: "Qual a diferença entre erro (error), defeito (defect) e falha (failure) segundo o ISTQB?",
                options: [
                    "Erro é ação humana, defeito é o problema no código, falha é o comportamento incorreto observado",
                    "São sinônimos e podem ser usados indistintamente",
                    "Erro é do compilador, defeito é do programador, falha é do sistema",
                    "Erro é grave, defeito é médio, falha é leve"
                ],
                correct: 0,
                explanation: "Erro (mistake) é a ação humana que produz algo incorreto. Defeito (bug) é o problema no código. Falha é o comportamento incorreto observado durante a execução."
            },
            {
                chapter: "Fundamentos de Teste",
                question: "Qual dos seguintes NÃO é um dos 7 princípios fundamentais de teste?",
                options: [
                    "Teste mostra a presença de defeitos, não sua ausência",
                    "Teste exaustivo é impossível",
                    "Teste deve ser feito apenas no final do desenvolvimento",
                    "Agrupamento de defeitos (clustering)"
                ],
                correct: 2,
                explanation: "Teste deve começar cedo no ciclo de vida (princípio do início antigo). Testar apenas no final viola os princípios fundamentais."
            },
            {
                chapter: "Análise e Modelagem",
                question: "Na técnica de Particionamento de Equivalência, qual o princípio fundamental?",
                options: [
                    "Dividir dados em partições que devem ser tratadas igualmente pelo sistema",
                    "Testar apenas os valores limites de cada campo",
                    "Criar uma tabela com todas as combinações possíveis",
                    "Testar transições entre estados do sistema"
                ],
                correct: 0,
                explanation: "Particionamento de Equivalência divide dados em classes de equivalência onde todos os valores da classe devem ser tratados igualmente pelo sistema."
            },
            {
                chapter: "Análise e Modelagem",
                question: "Na Análise de Valor Limite (Boundary Value Analysis), quais valores devem ser testados para um campo que aceita 1 a 100?",
                options: [
                    "0, 1, 100, 101",
                    "Apenas 1 e 100",
                    "1, 50, 100",
                    "Todos os valores de 1 a 100"
                ],
                correct: 0,
                explanation: "AVL testa os valores nos limites: mínimo-1, mínimo, máximo, máximo+1 (0, 1, 100, 101) para detectar erros comuns nos limites."
            },
            {
                chapter: "Teste Durante SDLC",
                question: "Qual nível de teste verifica a interação entre componentes?",
                options: [
                    "Teste de Integração",
                    "Teste Unitário",
                    "Teste de Sistema",
                    "Teste de Aceitação"
                ],
                correct: 0,
                explanation: "Teste de Integração foca nas interfaces e interações entre componentes ou subsistemas."
            },
            {
                chapter: "Teste Durante SDLC",
                question: "O que caracteriza o Teste de Aceitação (Acceptance Testing)?",
                options: [
                    "É realizado para determinar se atende aos requisitos de negócio e está pronto para uso",
                    "Testa funções individuais do código",
                    "Verifica o desempenho sob carga",
                    "Testa a segurança contra invasões"
                ],
                correct: 0,
                explanation: "Teste de Aceitação verifica se o sistema atende aos critérios de aceitação e está pronto para ser entregue ao usuário final."
            },
            {
                chapter: "Gerenciamento de Teste",
                question: "Qual a finalidade do Relatório de Resumo de Teste (Test Summary Report)?",
                options: [
                    "Resumir as atividades de teste e os resultados ao final de um nível de teste",
                    "Listar apenas os defeitos encontrados",
                    "Planejar os próximos testes",
                    "Documentar requisitos de teste"
                ],
                correct: 0,
                explanation: "O Test Summary Report resume atividades, resultados, cobertura e decisões ao final de um nível de teste."
            },
            {
                chapter: "Análise e Modelagem",
                question: "Na Tabela de Decisão, o que representa uma regra?",
                options: [
                    "Uma combinação única de condições e ações esperadas",
                    "Um único caso de teste",
                    "O número de condições na tabela",
                    "O resultado de um teste executado"
                ],
                correct: 0,
                explanation: "Cada regra na tabela de decisão representa uma combinação específica de condições de entrada e as ações esperadas."
            },
            {
                chapter: "Ferramentas de Teste",
                question: "Qual o principal risco da automação de testes?",
                options: [
                    "Expectativas irreais sobre benefícios e custos de manutenção excessivos",
                    "Execução muito rápida dos testes",
                    "Melhor cobertura de teste",
                    "Redução de testes manuais"
                ],
                correct: 0,
                explanation: "Riscos incluem expectativas irreais, subestimação de esforço de manutenção e dependência excessiva da ferramenta."
            },
            {
                chapter: "Teste Estático",
                question: "Qual a diferença entre revisão informal e formal?",
                options: [
                    "Revisão formal tem processo definido com papéis e entrada/saída documentada; informal não",
                    "Revisão informal é melhor que a formal",
                    "Revisão formal não encontra defeitos",
                    "Não há diferença prática"
                ],
                correct: 0,
                explanation: "Revisões formais seguem processo definido (planejamento, kick-off, revisão individual, reunião, retrabalho, follow-up). Informais são mais flexíveis."
            }
        ];

        const flashcardsData = [
            { category: "Fundamentos", term: "Teste de Software", definition: "Conjunto de atividades para descobrir defeitos e avaliar a qualidade dos artefatos de software. Inclui planejamento, preparação, avaliação de critérios de saída e relatório de resultados." },
            { category: "Fundamentos", term: "Erro (Error)", definition: "Ação humana que produz um resultado incorreto (mistake). É a causa de um defeito." },
            { category: "Fundamentos", term: "Defeito (Defect/Bug)", definition: "Imperfeição ou problema em um artefato de trabalho que pode causar uma falha. Também chamado de bug." },
            { category: "Fundamentos", term: "Falha (Failure)", definition: "Evento em que um componente ou sistema não realiza uma função requerida dentro dos limites especificados." },
            { category: "Fundamentos", term: "Cobertura de Teste", definition: "Grau em que os requisitos, código ou funcionalidades foram exercitados por um conjunto de testes, expresso em porcentagem." },
            { category: "Técnicas", term: "Particionamento de Equivalência", definition: "Técnica caixa-preta que divide dados de entrada em classes de equivalência (partições) onde todos os valores devem ser tratados igualmente pelo sistema." },
            { category: "Técnicas", term: "Análise de Valor Limite", definition: "Técnica caixa-preta que testa valores nos limites das partições (mínimo-1, mínimo, máximo, máximo+1) onde defeitos tendem a ocorrer." },
            { category: "Técnicas", term: "Teste de Transição de Estado", definition: "Técnica caixa-preta baseada em máquina de estados finitos. Testa transições válidas e inválidas entre estados do sistema." },
            { category: "Técnicas", term: "Teste de Ramificação", definition: "Técnica caixa-branca que mede a porcentagem de ramificações (decisões) do código que foram exercitadas pelos testes." },
            { category: "Técnicas", term: "Teste Exploratório", definition: "Técnica baseada na experiência onde o testador aprende sobre o sistema enquanto projeta e executa testes simultaneamente." },
            { category: "Níveis", term: "Teste Unitário", definition: "Nível de teste que foca em unidades individuais de código (funções, métodos, classes), geralmente feito pelos desenvolvedores." },
            { category: "Níveis", term: "Teste de Integração", definition: "Nível de teste que foca nas interfaces e interações entre componentes ou subsistemas." },
            { category: "Níveis", term: "Teste de Sistema", definition: "Nível de teste que verifica o sistema completo e integrado contra os requisitos especificados." },
            { category: "Níveis", term: "Teste de Aceitação", definition: "Nível de teste formal para determinar se o sistema satisfaz os critérios de aceitação e está pronto para entrega." },
            { category: "Gerenciamento", term: "Plano de Teste", definition: "Documento que descreve o escopo, abordagem, recursos e cronograma das atividades de teste planejadas." },
            { category: "Gerenciamento", term: "Risco de Produto", definition: "Risco relacionado ao objeto de teste (ex: funcionalidade crítica pode falhar em produção)." },
            { category: "Gerenciamento", term: "Risco de Projeto", definition: "Risco relacionado ao gerenciamento do projeto de teste (ex: atrasos, falta de recursos)." },
            { category: "Ágil", term: "Teste de Regressão", definition: "Teste de mudanças para detectar defeitos introduzidos ou descobertos em áreas não modificadas do software." },
            { category: "Ágil", term: "Débito Técnico", definition: "Custo adicional futuro causado por escolher uma solução fácil agora em vez de usar uma abordagem melhor que levaria mais tempo." },
            { category: "Ferramentas", term: "Automação de Teste", definition: "Uso de software para controlar execução de testes, comparação de resultados esperados vs reais, e controle de pré-condições." }
        ];

        // State
        let currentQuestionIndex = 0;
        let selectedOption = null;
        let answers = [];
        let currentCardIndex = 0;
        let userStats = {
            quizzes: 0,
            correct: 0,
            total: 0,
            cardsStudied: 0,
            studyTime: 0
        };

        // Navigation
        function showSection(sectionId) {
            document.querySelectorAll('.section-content').forEach(section => {
                section.classList.remove('active');
            });
            document.getElementById(sectionId).classList.add('active');
            window.scrollTo(0, 0);
            
            if (sectionId === 'quiz') {
                resetQuiz();
            } else if (sectionId === 'flashcards') {
                updateCard();
            } else if (sectionId === 'progress') {
                updateStats();
            }
        }

        function toggleMenu() {
            const nav = document.querySelector('.nav-links');
            nav.style.display = nav.style.display === 'flex' ? 'none' : 'flex';
        }

        // Quiz Functions
        function resetQuiz() {
            currentQuestionIndex = 0;
            answers = [];
            selectedOption = null;
            loadQuestion();
        }

        function loadQuestion() {
            const q = questions[currentQuestionIndex];
            document.getElementById('currentQuestion').textContent = currentQuestionIndex + 1;
            document.getElementById('totalQuestions').textContent = questions.length;
            document.getElementById('currentChapter').textContent = q.chapter;
            document.getElementById('questionText').textContent = q.question;
            
            const progress = ((currentQuestionIndex) / questions.length) * 100;
            document.getElementById('quizProgress').style.width = progress + '%';
            
            const optionsContainer = document.getElementById('optionsContainer');
            optionsContainer.innerHTML = '';
            
            const letters = ['A', 'B', 'C', 'D'];
            q.options.forEach((option, index) => {
                const div = document.createElement('div');
                div.className = 'option';
                div.onclick = () => selectOption(index, div);
                div.innerHTML = `
                    <div class="option-letter">${letters[index]}</div>
                    <div>${option}</div>
                `;
                optionsContainer.appendChild(div);
            });
            
            document.getElementById('btnPrev').disabled = currentQuestionIndex === 0;
            document.getElementById('btnNext').disabled = true;
            document.getElementById('btnNext').textContent = 
                currentQuestionIndex === questions.length - 1 ? 'Finalizar' : 'Próxima';
        }

        function selectOption(index, element) {
            document.querySelectorAll('.option').forEach(opt => opt.classList.remove('selected'));
            element.classList.add('selected');
            selectedOption = index;
            document.getElementById('btnNext').disabled = false;
        }

        function nextQuestion() {
            answers.push(selectedOption);
            
            if (currentQuestionIndex < questions.length - 1) {
                currentQuestionIndex++;
                selectedOption = null;
                loadQuestion();
            } else {
                finishQuiz();
            }
        }

        function prevQuestion() {
            if (currentQuestionIndex > 0) {
                currentQuestionIndex--;
                selectedOption = answers[currentQuestionIndex];
                loadQuestion();
                
                // Restore selection
                if (selectedOption !== null) {
                    document.querySelectorAll('.option')[selectedOption].classList.add('selected');
                    document.getElementById('btnNext').disabled = false;
                }
            }
        }

        function finishQuiz() {
            let correct = 0;
            answers.forEach((answer, index) => {
                if (answer === questions[index].correct) correct++;
            });
            
            userStats.quizzes++;
            userStats.correct += correct;
            userStats.total += questions.length;
            
            document.getElementById('finalScore').textContent = `${correct}/${questions.length}`;
            const percentage = (correct / questions.length) * 100;
            let message = '';
            if (percentage >= 65) {
                message = 'Parabéns! Você foi aprovado! 🎉';
            } else {
                message = 'Continue estudando! Você chegará lá! 💪';
            }
            document.getElementById('resultMessage').textContent = message;
            document.getElementById('resultModal').classList.add('active');
        }

        function closeModal() {
            document.getElementById('resultModal').classList.remove('active');
            showSection('home');
        }

        // Flashcard Functions
        function updateCard() {
            const card = flashcardsData[currentCardIndex];
            document.getElementById('cardCategory').textContent = card.category;
            document.getElementById('cardCategoryBack').textContent = card.category;
            document.getElementById('cardTerm').textContent = card.term;
            document.getElementById('cardDefinition').textContent = card.definition;
            document.getElementById('cardCounter').textContent = currentCardIndex + 1;
            document.getElementById('totalCards').textContent = flashcardsData.length;
            
            // Reset flip
            document.getElementById('flashcard').classList.remove('flipped');
            
            userStats.cardsStudied++;
        }

        function flipCard() {
            document.getElementById('flashcard').classList.toggle('flipped');
        }

        function nextCard() {
            currentCardIndex = (currentCardIndex + 1) % flashcardsData.length;
            updateCard();
        }

        function prevCard() {
            currentCardIndex = (currentCardIndex - 1 + flashcardsData.length) % flashcardsData.length;
            updateCard();
        }

        function shuffleCards() {
            for (let i = flashcardsData.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [flashcardsData[i], flashcardsData[j]] = [flashcardsData[j], flashcardsData[i]];
            }
            currentCardIndex = 0;
            updateCard();
        }

        // Stats Functions
        function updateStats() {
            document.getElementById('statQuizzes').textContent = userStats.quizzes;
            const accuracy = userStats.total > 0 ? Math.round((userStats.correct / userStats.total) * 100) : 0;
            document.getElementById('statAccuracy').textContent = accuracy + '%';
            document.getElementById('statCards').textContent = Math.min(userStats.cardsStudied, flashcardsData.length);
            document.getElementById('statTime').textContent = Math.floor(userStats.studyTime / 60) + 'h';
            
            // Chapter performance simulation
            const chapters = ['Fundamentos', 'SDLC', 'Teste Estático', 'Técnicas', 'Gerenciamento', 'Ferramentas'];
            const performanceDiv = document.getElementById('chapterPerformance');
            performanceDiv.innerHTML = '';
            
            chapters.forEach((chapter, index) => {
                const score = Math.floor(Math.random() * 40) + 60; // Simulated score
                const div = document.createElement('div');
                div.style.marginBottom = '1rem';
                div.innerHTML = `
                    <div style="display: flex; justify-content: space-between; margin-bottom: 0.5rem;">
                        <span>${chapter}</span>
                        <span style="font-weight: 600; color: ${score >= 65 ? 'var(--accent)' : '#ef4444'}">${score}%</span>
                    </div>
                    <div style="height: 8px; background: #e2e8f0; border-radius: 4px; overflow: hidden;">
                        <div style="height: 100%; width: ${score}%; background: ${score >= 65 ? 'var(--accent)' : '#ef4444'}; border-radius: 4px; transition: width 1s;"></div>
                    </div>
                `;
                performanceDiv.appendChild(div);
            });
        }

        function showChapterDetail(chapter) {
            alert(`Capítulo ${chapter} selecionado! Aqui você teria acesso ao conteúdo completo do syllabus com vídeos, textos e exercícios específicos.`);
        }

        // PWA Install
        let deferredPrompt;
        
        window.addEventListener('beforeinstallprompt', (e) => {
            e.preventDefault();
            deferredPrompt = e;
            setTimeout(() => {
                document.getElementById('installPrompt').classList.add('active');
            }, 3000);
        });

        function installApp() {
            if (deferredPrompt) {
                deferredPrompt.prompt();
                deferredPrompt.userChoice.then((choiceResult) => {
                    if (choiceResult.outcome === 'accepted') {
                        document.getElementById('installPrompt').classList.remove('active');
                    }
                    deferredPrompt = null;
                });
            }
        }

        function dismissInstall() {
            document.getElementById('installPrompt').classList.remove('active');
        }

        // Track study time
        setInterval(() => {
            if (document.visibilityState === 'visible') {
                userStats.studyTime++;
            }
        }, 60000); // Every minute

        // Animate progress ring on load
        window.addEventListener('load', () => {
            setTimeout(() => {
                const circle = document.getElementById('progressCircle');
                if (circle) {
                    circle.style.strokeDashoffset = '141.37';
                }
            }, 500);
        });

        // Service Worker for PWA
        if ('serviceWorker' in navigator) {
            navigator.serviceWorker.register('data:text/javascript,' + encodeURIComponent(`
                self.addEventListener('install', e => self.skipWaiting());
                self.addEventListener('fetch', e => e.respondWith(fetch(e.request).catch(() => new Response('Offline'))));
            `)).catch(() => {});
        }
    </script>
</body>
</html>
