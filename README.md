<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Como Baixar Minecraft no Navegador</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #121212;
            color: #fff;
        }

        header {
            background: #1f1f1f;
            padding: 20px;
            text-align: center;
            font-size: 26px;
            font-weight: bold;
            box-shadow: 0 0 10px #000;
        }

        .container {
            max-width: 900px;
            margin: auto;
            padding: 20px;
        }

        h2 {
            color: #4caf50;
            margin-top: 40px;
        }

        .step {
            background: #1e1e1e;
            border-radius: 10px;
            padding: 20px;
            margin-top: 20px;
            box-shadow: 0 0 10px #000;
        }

        img {
            width: 100%;
            border-radius: 10px;
            margin-top: 10px;
        }

        .btn {
            display: inline-block;
            background: #4caf50;
            padding: 12px 20px;
            margin-top: 15px;
            border-radius: 8px;
            text-decoration: none;
            color: #fff;
            font-size: 18px;
            transition: 0.3s;
        }

        .btn:hover {
            background: #3a8d40;
        }

        footer {
            margin-top: 40px;
            text-align: center;
            padding: 20px;
            background: #1f1f1f;
        }

        /* JS Animations */
        .fade {
            opacity: 0;
            transform: translateY(20px);
            transition: 0.6s;
        }
        .fade.show {
            opacity: 1;
            transform: translateY(0);
        }
    </style>
</head>

<body>

<header>Como Baixar Minecraft no Navegador</header>

<div class="container">

    <h2>Passo 1 — Acesse o Site Oficial</h2>
    <div class="step fade">
        <p>Existem versões de Minecraft que funcionam diretamente no navegador. Uma das mais usadas é o Minecraft Classic.</p>
        <a class="btn" href="https://classic.minecraft.net" target="_blank">Abrir Minecraft Classic</a>
        <img src="https://i.imgur.com/IpF5U4P.png">
    </div>

    <h2>Passo 2 — Entre no Jogo</h2>
    <div class="step fade">
        <p>Ao abrir o site, o jogo vai carregar automaticamente no navegador. Não é necessário instalar nada.</p>
        <img src="https://i.imgur.com/5jOfxZx.png">
    </div>

    <h2>Passo 3 — Criar Sala e Jogar</h2>
    <div class="step fade">
        <p>Você pode criar uma sala e enviar o link para amigos, ou jogar sozinho explorando e construindo.</p>
        <img src="https://i.imgur.com/jqMbkH7.png">
    </div>

</div>

<footer>Site criado por Miguel — 2025</footer>

<script>
    // Mostrar animações quando o usuário rolar
    const fades = document.querySelectorAll('.fade');

    function checkFade() {
        fades.forEach(f => {
            const rect = f.getBoundingClientRect();
            if (rect.top < window.innerHeight - 80) {
                f.classList.add("show");
            }
        });
    }

    window.addEventListener("scroll", checkFade);
    checkFade();
</script>

</body>
</html>
