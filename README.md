<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ultraplay</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #0e0e0e;
            color: white;
        }

        header {
            background: #111;
            padding: 20px;
            text-align: center;
            font-size: 32px;
            font-weight: bold;
            letter-spacing: 2px;
        }

        .section {
            padding: 30px;
            text-align: center;
        }

        .planos {
            display: flex;
            justify-content: center;
            gap: 30px;
            flex-wrap: wrap;
        }

        .card {
            background: #1a1a1a;
            padding: 25px;
            border-radius: 10px;
            width: 250px;
            box-shadow: 0 0 10px #000;
        }

        .card h2 {
            margin-bottom: 10px;
        }

        .links a {
            display: block;
            margin: 10px 0;
            background: #ff0000;
            padding: 12px;
            border-radius: 8px;
            color: white;
            text-decoration: none;
            font-weight: bold;
        }

        .contato {
            font-size: 20px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <header>ULTRAPLAY</header>

    <div class="section">
        <h1>Planos</h1>

        <div class="planos">
            <div class="card">
                <h2>1 Mês</h2>
                <p>R$ 29,90</p>
            </div>

            <div class="card">
                <h2>2 Telas</h2>
                <p>R$ 45,00</p>
            </div>
        </div>
    </div>

    <div class="section">
        <h1>Vídeos</h1>

        <div class="links">
            <a href="https://getsnap.link/9f3uqDUKnjh?share_arg3=copy%20link" target="_blank">Vídeo 1</a>
            <a href="https://getsnap.link/3VH9iSpeEW3?share_arg3=copy%20link" target="_blank">Vídeo 2</a>
        </div>
    </div>

    <div class="section">
        <h1>Contato</h1>
        <div class="contato">
            📞 (19) 99620-0420 <br>
            📞 (19) 98185-7131
        </div>
    </div>

</body>
</html>
