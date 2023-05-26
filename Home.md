<!DOCTYPE html>
<html>
<head>
    <title>FastCash - Simulador de Empréstimo</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            margin-top: 50px;
            background-image: url("https://img.freepik.com/vetores-gratis/fundo-branco-monocromatico-de-estilo-de-papel_52683-66443.jpg?w=2000");
            background-size: cover;
        }

        h1 {
            color: green;
            font-size: 28px;
            font-weight: bold;
            font-family: fantasy;
        }

        h2 {
            color: black;
            font-size: 20px;
            font-weight: bold;
            font-family: Arial, sans-serif;
        }

        form {
            display: inline-block;
            text-align: left;
            padding: 20px;
            border: 1px solid #ccc;
            border-radius: 5px;
            background-color: #fff;
            box-shadow: 0px 0px 10px rgba(0, 0, 0, 0.1);
        }

        label {
            display: block;
            margin-bottom: 10px;
            color: #333;
            font-weight: bold;
        }

        input[type="text"],
        input[type="number"] {
            padding: 5px;
            width: 200px;
            border: 1px solid #ccc;
            border-radius: 3px;
        }

        input[readonly] {
            background-color: #eee;
        }

        button {
            margin-top: 10px;
            padding: 10px 20px;
            border: none;
            border-radius: 3px;
            color: #fff;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        button.calcula-parcela {
            background-color: #ff0000;
        }

        button.calcula-parcela:hover {
            background-color: #cc0000;
        }

        button.reiniciar-simulacao {
            background-color: #00aa00;
        }

        button.reiniciar-simulacao:hover {
            background-color: #008800;
        }

        button.enviar-whatsapp {
            background-color: #00aa00;
        }

        button.enviar-whatsapp:hover {
            background-color: #008800;
        }

        .valor-parcela {
            font-size: 18px;
            font-weight: bold;
            color: #00aa00;
        }

        .taxa {
            font-size: 14px;
            font-weight: bold;
            color: #ff0000;
            margin-top: 5px;
        }
    </style>
</head>
<body>
    <h1>FastCash</h1>
    <h2>Simulador de Empréstimo</h2>
    <form id="simulador-form">
        <label for="nome">Nome e Sobrenome:</label>
        <input type="text" id="nome" required><br><br>

        <label for="valor-emprestimo">Valor do Empréstimo (R$):</label>
        <input type="number" id="valor-emprestimo" step="0.01" required><br><br>

        <label for="numero-parcelas">Número de Parcelas (12-18):</label>
        <input type="number" id="numero-parcelas" min="12" max="18" required><br><br>

        <button type="button" class="calcula-parcela" onclick="calcularParcela()">Calcular Parcela</button><br><br>

        <label for="valor-parcela">Valor da Parcela:</label>
        <input type="text" id="valor-parcela" class="valor-parcela" readonly><br>

        <label for="taxa">Taxa de Juros:</label>
        <input type="text" id="taxa" class="taxa" readonly><br><br>

        <button type="button" class="reiniciar-simulacao" onclick="reiniciarSimulacao()">Reiniciar Simulação</button><br><br>

        <button type="button" class="enviar-whatsapp" onclick="enviarWhatsapp()">Enviar por WhatsApp</button>
    </form>

    <script>
        // Função para formatar um valor em moeda
        function formatarMoeda(valor) {
            return "R$ " + valor.toFixed(2).replace(".", ",");
        }

        // Função para calcular o valor da parcela
        function calcularParcela() {
            var valorEmprestimo = parseFloat(document.getElementById("valor-emprestimo").value);
            var numeroParcelas = parseInt(document.getElementById("numero-parcelas").value);

            var taxaJuros = 1.99 / 100; // Taxa fixa de 1,99%
            var valorTotal = valorEmprestimo + (valorEmprestimo * taxaJuros * numeroParcelas);
            var valorParcela = valorTotal / numeroParcelas;

            document.getElementById("valor-parcela").value = formatarMoeda(valorParcela);
            document.getElementById("taxa").value = "1.99%";
        }

        // Função para reiniciar a simulação
        function reiniciarSimulacao() {
            document.getElementById("simulador-form").reset();
            document.getElementById("valor-parcela").value = "";
            document.getElementById("taxa").value = "";
        }

        // Função para enviar por WhatsApp
        function enviarWhatsapp() {
            var nome = document.getElementById("nome").value;
            var valorEmprestimo = parseFloat(document.getElementById("valor-emprestimo").value);
            var numeroParcelas = parseInt(document.getElementById("numero-parcelas").value);
            var valorParcela = parseFloat(document.getElementById("valor-parcela").value.replace("R$ ", "").replace(",", "."));

            var mensagem = "Olá, " + nome + "!\n\nA simulação do seu empréstimo foi criada com sucesso.\n\n" +
                "Valor do Empréstimo: " + formatarMoeda(valorEmprestimo) + "\n" +
                "Número de Parcelas: " + numeroParcelas + "\n" +
                "Valor da Parcela: " + formatarMoeda(valorParcela) + " por mês.\n\n" +
                "Aproveite essa oportunidade!\n\n" +
                "Atenciosamente,\n" +
                "FastCash";

            var whatsappUrl = "https://wa.me/5571991046601?text=" + encodeURIComponent(mensagem);
            window.open(whatsappUrl);
        }
    </script>
</body>
</html>
	