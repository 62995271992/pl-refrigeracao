<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PL Refrigeração | Orçamento</title>

<style>
body {
    font-family: Arial, Helvetica, sans-serif;
    background: #ffffff;
    color: #333;
    margin: 0;
    padding: 15px;
}

h1 {
    text-align: center;
    color: #0b5ed7;
}

.section {
    border: 1px solid #e0e0e0;
    border-radius: 8px;
    padding: 15px;
    margin-bottom: 15px;
}

.section h2 {
    margin-top: 0;
    color: #0b5ed7;
    font-size: 18px;
}

label {
    display: block;
    margin-bottom: 8px;
}

button {
    width: 100%;
    padding: 15px;
    font-size: 16px;
    background: #0b5ed7;
    color: #fff;
    border: none;
    border-radius: 8px;
    cursor: pointer;
}

button:hover {
    background: #094cb3;
}
</style>
</head>

<body>

<h1>PL REFRIGERAÇÃO</h1>

<form id="orcamentoForm">

<div class="section">
<h2>Serviços</h2>
<label><input type="checkbox" value="Instalação de ar-condicionado"> Instalação de ar-condicionado</label>
<label><input type="checkbox" value="Higienização"> Higienização</label>
<label><input type="checkbox" value="Reparo em ar-condicionado"> Reparo em ar-condicionado</label>
<label><input type="checkbox" value="Visita técnica"> Visita técnica</label>
<label><input type="checkbox" value="Desinstalação"> Desinstalação</label>
<label><input type="checkbox" value="Somente orçamento"> Somente orçamento</label>
</div>

<div class="section">
<h2>Tipo de aparelho</h2>
<label><input type="checkbox" value="Inverter"> Inverter</label>
<label><input type="checkbox" value="Convencional"> Convencional</label>
</div>

<div class="section">
<h2>Marca</h2>
<label><input type="checkbox" value="LG"> LG</label>
<label><input type="checkbox" value="Samsung"> Samsung</label>
<label><input type="checkbox" value="Midea"> Midea</label>
<label><input type="checkbox" value="Springer"> Springer</label>
<label><input type="checkbox" value="TCL"> TCL</label>
<label><input type="checkbox" value="Philco"> Philco</label>
<label><input type="checkbox" value="Agratto"> Agratto</label>
</div>

<div class="section">
<h2>Local de instalação</h2>
<label><input type="checkbox" value="Casa"> Casa</label>
<label><input type="checkbox" value="Apartamento"> Apartamento</label>
<label><input type="checkbox" value="Sobrado"> Sobrado</label>
</div>

<button type="button" onclick="enviarWhatsApp()">Solicitar orçamento pelo WhatsApp</button>

</form>

<script>
function enviarWhatsApp() {
    let selecionados = [];
    document.querySelectorAll('input[type="checkbox"]:checked').forEach(item => {
        selecionados.push(item.value);
    });

    let mensagem = "Olá, gostaria de solicitar um orçamento com a PL REFRIGERAÇÃO.%0A%0A";
    mensagem += "Serviços selecionados:%0A• " + selecionados.join("%0A• ");

    let numero = "5562995271992";
    window.open("https://wa.me/" + numero + "?text=" + mensagem, "_blank");
}
</script>

</body>
</html>
