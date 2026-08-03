# localizador
<!DOCTYPE html>
<html lang="pt">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Compartilhar Localização</title>

<style>
body{
    font-family: Arial, sans-serif;
    background:#f4f4f4;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
    margin:0;
}

.box{
    background:white;
    padding:30px;
    border-radius:15px;
    box-shadow:0 0 15px rgba(0,0,0,.2);
    text-align:center;
    max-width:450px;
}

button{
    background:#007BFF;
    color:white;
    border:none;
    padding:15px 25px;
    border-radius:8px;
    font-size:16px;
    cursor:pointer;
}

button:hover{
    background:#0056b3;
}

a{
    display:inline-block;
    margin-top:20px;
    padding:12px 20px;
    background:#28a745;
    color:white;
    text-decoration:none;
    border-radius:8px;
    font-weight:bold;
}

a:hover{
    background:#1f7d34;
}

#status{
    margin-top:20px;
}
</style>

</head>

<body>

<div class="box">

<h2>Compartilhar Localização</h2>

<p>Clique no botão abaixo para compartilhar sua localização.</p>

<button onclick="obterLocalizacao()">
Compartilhar localização
</button>

<p id="status"></p>

</div>

<script>

function obterLocalizacao(){

    if(!navigator.geolocation){
        document.getElementById("status").innerHTML =
        "Seu navegador não suporta localização.";
        return;
    }

    navigator.geolocation.getCurrentPosition(

        function(pos){

            const lat = pos.coords.latitude;
            const lon = pos.coords.longitude;

            document.getElementById("status").innerHTML = `
            <strong>Latitude:</strong> ${lat}<br><br>
            <strong>Longitude:</strong> ${lon}<br><br>

            <a href="https://www.google.com/maps?q=${lat},${lon}" target="_blank">
            📍 Abrir no Google Maps
            </a>
            `;

        },

        function(){

            document.getElementById("status").innerHTML =
            "Permissão de localização negada.";

        }

    );

}

</script>

</body>
</html>