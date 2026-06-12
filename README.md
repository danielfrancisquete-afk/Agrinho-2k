<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Agrinho 2026 - Agro Forte, Futuro Sustentável</title>
    <style>
        /* Variáveis de Cores Principais pedidas */
        :root {
            --verde-principal: #2E7D32;
            --verde-claro: #A5D6A7;
            --marrom-terra: #6D4C41;
            --marrom-escuro: #3E2723;
            --amarelo-sol: #FBC02D;
            --azul-agua: #0288D1;
            --branco-fundo: #FFFFFF;
            --cinza-suave: #F5F5F5;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }

        body {
            background-color: var(--branco-fundo);
            color: var(--marrom-escuro);
            line-height: 1.6;
        }

        /* Topo e Menu de Navegação */
        header {
            background-color: var(--verde-principal);
            border-bottom: 5px solid var(--amarelo-sol);
            padding: 15px 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo {
            color: var(--branco-fundo);
            font-size: 24px;
            font-weight: bold;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .logo span {
            color: var(--amarelo-sol);
        }

        nav a {
            color: var(--branco-fundo);
            text-decoration: none;
            margin-left: 20px;
            font-weight: 600;
            transition: color 0.3s;
        }

        nav a:hover {
            color: var(--amarelo-sol);
        }

        /* Banner Principal / Hero */
        .hero {
            background: linear-gradient(rgba(62, 39, 35, 0.6), rgba(46, 125, 50, 0.6)), 
                        url('https://unsplash.com') no-repeat center center/cover;
            height: 450px;
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            text-align: center;
            color: var(--branco-fundo);
            padding: 0 20px;
        }

        .hero h1 {
            font-size: 42px;
            text-shadow: 2px 2px 8px rgba(0,0,0,0.7);
            margin-bottom: 10px;
        }

        .hero p {
            font-size: 20px;
            background-color: rgba(2, 136, 209, 0.85); /* Destaque em Azul */
            padding: 8px 20px;
            border-radius: 20px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.2);
            font-weight: bold;
        }

        /* Seções Gerais */
        section {
            padding: 60px 10%;
        }

        .section-title {
            text-align: center;
            font-size: 32px;
            color: var(--verde-principal);
            margin-bottom: 40px;
            position: relative;
        }

        .section-title::after {
            content: '';
            display: block;
            width: 80px;
            height: 4px;
            background-color: var(--amarelo-sol);
            margin: 10px auto 0;
            border-radius: 2px;
        }

        /* Grade de Conteúdo / Cards */
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 30px;
        }

        .card {
            background-color: var(--cinza-suave);
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
            border-top: 4px solid var(--marrom-terra);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-5px);
        }

        .card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
        }

        .card-content {
            padding: 20px;
        }

        .card-content h3 {
            color: var(--verde-principal);
            margin-bottom: 10px;
        }

        .card-content p {
            font-size: 15px;
            color: var(--marrom-escuro);
        }

        /* Caixa de Legenda de Destaque */
        .legenda-bloco {
            background-color: #E8F5E9; /* Fundo esverdeado suave */
            border-left: 6px solid var(--verde-principal);
            padding: 15px;
            margin-top: 15px;
            font-style: italic;
            font-size: 14px;
        }

        /* Seção Sobre o Projeto */
        .about-box {
            background-color: var(--marrom-terra);
            color: var(--branco-fundo);
            border-radius: 12px;
            padding: 40px;
            display: flex;
            align-items: center;
            gap: 30px;
            flex-wrap: wrap;
        }

        .about-text {
            flex: 1;
            min-widh: 280px;
        }

        .about-text h2 {
            color: var(--amarelo-sol);
            margin-bottom: 15px;
        }

        .about-img {
            flex: 1;
            min-width: 280px;
            border: 5px solid var(--branco-fundo);
            border-radius: 8px;
            max-height: 250px;
            object-fit: cover;
        }

        /* Rodapé */
        footer {
            background-color: var(--marrom-escuro);
            color: var(--branco-fundo);
            text-align: center;
            padding: 25px;
            border-top: 5px solid var(--verde-principal);
            font-size: 14px;
        }

        footer span {
            color: var(--amarelo-sol);
        }

        /* Responsividade Básica */
        @media (max-width: 768px) {
            header { flex-direction: column; gap: 15px; }
            .hero h1 { font-size: 30px; }
            section { padding: 40px 5%; }
        }
    </style>
</head>
<body>

    <!-- Menu Superior -->
    <header>
        <div class="logo">🌱 Agrinho <span>2026</span></div>
        <nav>
            <a href="#inicio">Início</a>
            <a href="#pilares">Sustentabilidade</a>
            <a href="#sobre">O Programa</a>
        </nav>
    </header>

    <!-- Banner Principal -->
    <div class="hero" id="inicio">
        <h1>Agro Forte, Futuro Sustentável</h1>
        <p>Equilíbrio entre Produção e Meio Ambiente</p>
    </div>

    <!-- Pilares da Agricultura Sustentável -->
    <section id="pilares">
        <h2 class="section-title">Pilares do Nosso Campo</h2>
        <div class="grid">
            
            <!-- Card 1: Plantações e Solo -->
            <div class="card">
                <img src="https://unsplash.com" alt="Plantação verdejante">
                <div class="card-content">
                    <h3>Tecnologia no Campo</h3>
                    <p>O uso de rotação de culturas e bioinsumos protege a terra, mantendo os nutrientes do solo ativos sem agredir a biodiversidade local.</p>
                    <div class="legenda-bloco">
                        <strong>Legenda:</strong> Sistemas modernos de plantio direto ajudam a reter água e reduzem as emissões de carbono na atmosfera.
                    </div>
                </div>
            </div>

            <!-- Card 2: Preservação da Água -->
            <div class="card">
                <img src="https://unsplash.com" alt="Irrigação inteligente">
                <div class="card-content">
                    <h3>Gestão de Recursos Hídricos</h3>
                    <p>A irrigação inteligente direciona a quantidade exata de água necessária para cada planta, evitando o desperdício dos nossos mananciais.</p>
                    <div class="legenda-bloco">
                        <strong>Legenda:</strong> Gotas de eficiência: a tecnologia azul aliada ao cuidado ambiental garante água limpa para as próximas gerações.
                    </div>
                </div>
            </div>

            <!-- Card 3: Energia Limpa -->
            <div class="card">
                <img src="https://unsplash.com" alt="Energia renovável na fazenda">
                <div class="card-content">
                    <h3>Energia Limpa e Renovável</h3>
                    <p>Fazendas modernas aproveitam a força do sol e do vento para gerar sua própria eletricidade, fechando um ciclo completo de sustentabilidade.</p>
                    <div class="legenda-bloco">
                        <strong>Legenda:</strong> Painéis solares e turbinas integradas transformam propriedades rurais em modelos de autossuficiência ecológica.
                    </div>
                </div>
            </div>

        </div>
    </section>

    <!-- Sobre o Concurso Agrinho -->
    <section id="sobre" style="background-color: var(--cinza-suave);">
        <div class="about-box">
            <div class="about-text">
                <h2>Concurso Agrinho 2026</h2>
                <p>O Programa Agrinho completa décadas movendo a educação do campo e da cidade! Em 2026, desafiamos estudantes e professores a pensarem no amanhã da nossa produção alimentícia.</p>
                <br>
                <p>Através da pesquisa, inovação, robótica e redação, construímos juntos a resposta de como produzir de forma responsável, protegendo nossas florestas e gerando riqueza social.</p>
            </div>
            <img class="about-img" src="https://unsplash.com" alt="Crianças estudando a natureza">
        </div>
    </section>

    <!-- Rodapé -->
    <footer>
