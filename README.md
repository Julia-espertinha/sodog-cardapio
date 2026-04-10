<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <title>Só Dog Lanches</title>

    <style>

        body {
            background: #111;
            font-family: Arial;
            color: white;
            margin: 0;
        }

        header {
            background: black;
            text-align: center;
            padding: 25px;
            border-bottom: 3px solid red;
        }

            header h1 {
                color: yellow;
                font-size: 28px;
                margin-bottom: 10px;
            }

        .info {
            font-size: 14px;
            margin: 5px 0;
        }

        a {
            color: yellow;
            text-decoration: none;
            font-weight: bold;
        }

        .container {
            width: 90%;
            max-width: 900px;
            margin: auto;
            padding: 20px;
            margin-bottom: 140px;
        }

        .item {
            display: grid;
            grid-template-columns: 200px 1fr 140px;
            margin-bottom: 12px;
            border: 1px solid red;
            border-radius: 8px;
        }

        .nome {
            background: #e53935;
            padding: 12px;
            font-weight: bold;
            text-align: center;
            font-size: 20px;
            letter-spacing: 1px;
        }

        .desc {
            padding: 12px;
            font-size: 14px;
        }

        .preco {
            background: white;
            color: black;
            font-weight: bold;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            border-left: 3px solid red;
            gap: 5px;
        }

        .botao {
            background: green;
            color: white;
            padding: 6px 10px;
            border: none;
            border-radius: 5px;
            font-size: 13px;
            cursor: pointer;
        }

            .botao:hover {
                background: #00c853;
            }

        .bebidas {
            text-align: center;
            font-size: 26px;
            color: yellow;
            margin-top: 40px;
        }

        .carrinho {
            position: fixed;
            bottom: 0;
            left: 0;
            right: 0;
            background: black;
            padding: 10px;
            border-top: 3px solid red;
            max-height: 220px;
            overflow: auto;
        }

        .item-carrinho {
            font-size: 14px;
            margin-bottom: 5px;
        }

        .remover {
            background: red;
            color: white;
            border: none;
            margin-left: 10px;
            cursor: pointer;
        }

        .finalizar {
            width: 100%;
            margin-top: 10px;
            padding: 18px;
            background: green;
            color: white;
            border: none;
            font-weight: bold;
            font-size: 18px;
            border-radius: 8px;
            cursor: pointer;
        }
    </style>
</head>

<body>

    <header>
        <h1>🌭 SÓ DOG LANCHES</h1>

        <p class="info">Aceitamos Crédito • Débito • Pix</p>

        <p class="info">
            📱 <a href="https://wa.me/5515997199982">15 99719-9982</a>
        </p>

        <p class="info">
            📍 <a href="https://www.google.com/maps/search/?api=1&query=Rua+Anália+Pereira,+880+Votorantim" target="_blank">
                Rua Anália Pereira, 880 - Vila Pedroso, Votorantim - SP
            </a>
        </p>

    </header>

    <div class="container">

        <!-- ITENS -->
        <div class="item">
            <div class="nome">DOG SIMPLES</div>
            <div class="desc">1 salsicha, purê, maionese, catchup, mostarda, vinagrete, milho, molho de alho, batata palha</div>
            <div class="preco">
                13,00
                <button class="botao" onclick="add('DOG SIMPLES')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">DOG DUPLO</div>
            <div class="desc">2 salsichas, purê, maionese, catchup, mostarda, vinagrete, milho, molho de alho, batata palha</div>
            <div class="preco">
                16,00
                <button class="botao" onclick="add('DOG DUPLO')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">DOG TRIPLO</div>
            <div class="desc">3 salsichas, maionese, purê, catchup, mostarda, vinagrete, milho, catupiry ou cheddar, molho de alho e batata palha</div>
            <div class="preco">
                22,00
                <button class="botao" onclick="add('DOG TRIPLO')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">CALADOG</div>
            <div class="desc">1 salsicha, maionese, purê, catchup, mostarda, vinagrete, milho, calabresa, molho de alho, batata palha</div>
            <div class="preco">
                18,00
                <button class="botao" onclick="add('CALADOG')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">DOG BACON</div>
            <div class="desc">1 salsicha, maionese, purê, catchup, mostarda, vinagrete, milho, bacon, molho de alho, batata palha</div>
            <div class="preco">
                20,00
                <button class="botao" onclick="add('DOG BACON')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">DOG ESPECIAL</div>
            <div class="desc">1 salsicha, maionese, purê, catchup, mostarda, vinagrete, milho, calabresa, bacon, molho de alho, batata palha</div>
            <div class="preco">
                21,00
                <button class="botao" onclick="add('DOG ESPECIAL')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">SUPER DOG</div>
            <div class="desc">2 salsichas, maionese, purê, catchup, mostarda, vinagrete, milho, calabresa, bacon, catupiry ou cheddar, molho de alho, batata palha</div>
            <div class="preco">
                26,00
                <button class="botao" onclick="add('SUPER DOG')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">DOG TURBO</div>
            <div class="desc">2 salsichas, maionese, purê, catchup, mostarda, vinagrete, milho, calabresa, bacon, catupiry ou cheddar, hambúrguer, mussarela, presunto, molho de alho, batata palha</div>
            <div class="preco">
                38,00
                <button class="botao" onclick="add('DOG TURBO')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">FRANGÃO</div>
            <div class="desc">Maionese, catchup, mostarda, vinagrete, milho, frango desfiado, catupiry ou cheddar, mussarela, molho de alho, batata palha</div>
            <div class="preco">
                26,00
                <button class="botao" onclick="add('FRANGÃO')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">FRANBACON</div>
            <div class="desc">Maionese, catchup, mostarda, vinagrete, milho, frango desfiado, bacon, catupiry ou cheddar, molho de alho, batata palha</div>
            <div class="preco">
                28,00
                <button class="botao" onclick="add('FRANBACON')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">X-BURGUER</div>
            <div class="desc">Maionese, catchup, mostarda, hambúrguer, catupiry, mussarela, presunto, molho de alho, batata palha</div>
            <div class="preco">
                21,00
                <button class="botao" onclick="add('X-BURGUER')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">X-SALADA</div>
            <div class="desc">Maionese, catchup, mostarda, hambúrguer, catupiry, mussarela, presunto, tomate, alface, molho de alho, batata palha</div>
            <div class="preco">
                24,00
                <button class="botao" onclick="add('X-SALADA')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">X-BACON</div>
            <div class="desc">Maionese, catchup, mostarda, hambúrguer, bacon, catupiry, mussarela, presunto, alface, vinagrete, molho de alho, batata palha</div>
            <div class="preco">
                29,00
                <button class="botao" onclick="add('X-BACON')">Adicionar</button>
            </div>
        </div>

        <div class="item">
            <div class="nome">X-TUDO</div>
            <div class="desc">Maionese, catchup, mostarda, hambúrguer, 2 ovos, bacon, calabresa, catupiry, mussarela, presunto, vinagrete, milho, molho de alho, batata palha</div>
            <div class="preco">
                40,00
                <button class="botao" onclick="add('X-TUDO')">Adicionar</button>
            </div>
        </div>

        <div class="bebidas">
            🥤 TEMOS BEBIDAS
        </div>

    </div>

    <div class="carrinho">
        <div id="lista"></div>
        <button class="finalizar" onclick="finalizar()">FINALIZAR PEDIDO</button>
    </div>

    <script>

        let carrinho = [];

        function add(nome) {
            let obs = prompt("Remover algo? (ex: sem milho, sem maionese)");
            carrinho.push({ nome, obs });
            atualizar();
        }

        function atualizar() {
            let lista = document.getElementById("lista");
            lista.innerHTML = "";

            carrinho.forEach((item, i) => {
                lista.innerHTML += `
            <div class="item-carrinho">
                ${item.nome} ${item.obs ? "(Sem: " + item.obs + ")" : ""}
                <button class="remover" onclick="remover(${i})">X</button>
            </div>
            `;
            });
        }

        function remover(i) {
            carrinho.splice(i, 1);
            atualizar();
        }

        function finalizar() {
            let texto = "Pedido:%0A";

            carrinho.forEach(item => {
                texto += "- " + item.nome;
                if (item.obs) {
                    texto += " (Sem: " + item.obs + ")";
                }
                texto += "%0A";
            });

            window.open("https://wa.me/5515997199982?text=" + texto);
        }

    </script>

</body>
</html>
