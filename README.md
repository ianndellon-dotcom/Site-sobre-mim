# minhas-características


<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Minhas características :)</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    background-color: white;
    color: #222;
    line-height: 1.7;
}

header {
    background: #f5f5f5;
    padding: 25px;
    text-align: center;
    border-bottom: 1px solid #ddd;
}

header h1 {
    font-size: 30px;
}

nav {
    background: white;
    padding: 15px;
    text-align: center;
    border-bottom: 1px solid #ddd;
}

nav a {
    text-decoration: none;
    color: #333;
    margin: 12px;
    font-weight: bold;
}

nav a:hover {
    color: #2675d8;
}

section {
    max-width: 1000px;
    margin: auto;
    padding: 45px 20px;
    border-bottom: 1px solid #eee;
}

h2 {
    font-size: 25px;
    margin-bottom: 15px;
    color: #222;
}

p {
    font-size: 16px;
    margin-bottom: 20px;
}

.galeria {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 22px;
    margin-top: 25px;
}

.item {
    text-align: center;
}

.item a {
    color: #222;
    text-decoration: none;
    font-weight: bold;
}

.item img {
    width: 100%;
    height: 150px;
    object-fit: cover;
    border-radius: 8px;
    border: 1px solid #ddd;
    transition: 0.2s;
}

.item img:hover {
    opacity: 0.8;
}

.item p {
    margin-top: 8px;
    font-weight: bold;
}

.sonhos {
    background: #f7f7f7;
    padding: 25px;
    border-radius: 8px;
}

footer {
    background: #f5f5f5;
    text-align: center;
    padding: 35px 20px;
    margin-top: 30px;
}

footer p {
    margin: 0;
    font-weight: bold;
}
</style>
</head>

<body>

<header>
    <h1>Minhas características :)</h1>
</header>

<nav>
    <a href="#inicio">Início</a>
    <a href="#sobre">Quem sou eu?</a>
    <a href="#hobbies">Hobbies</a>
    <a href="#comidas">Comidas</a>
    <a href="#sonhos">Sonhos</a>
</nav>

<section id="inicio">
    <h2><b>Bem-vindo ao meu site</b></h2>
    <p>esse aqui é um site que vai falar sobre as minhas características Hobbies e coisas que eu gosto muito</p>
</section>

<section id="sobre">
    <h2><b>Quem sou eu?</b></h2>
    <p>
    Meu nome é Iann Dellon Mendes Ferreira tenho 16 anos e eu nasci em 2010
    faço aniversário dia 06/10, sou um pouco atrapalhando tenho uma memória não tão boa mas eu sou uma pessoa calma e simpática.

    O que eu mais faço é jogar e dormir, mas também gosto bastante de ver vídeos e séries 'principalmente os de ficção científica'. Outra coisa que eu gosto muito é de malhar mesmo eu não treinando com muita frequência
    </p>
</section>

<section id="hobbies">
    <h2><b>Coisas que eu mais gosto de fazer</b></h2>
    <p>Como eu já disse gosto muito de jogar mas os principais jogos que eu jogo são:</p>

    <div class="galeria">

        <div class="item">
            <a href="https://www.bigbluebubble.com/my-singing-monsters/" target="_blank" rel="noopener noreferrer">
                <img src="https://msmpokegamer.b-cdn.net/game-images/Wordmarks%20%26%20Logos/App%20Icon/My%20Singing%20Monsters--mpg-ea77a18d5084b284b3a820ec.webp" alt="Capa ou ícone de My Singing Monsters">
                <p>My singing monsters</p>
            </a>
        </div>

        <div class="item">
            <a href="https://store.steampowered.com/app/322170/Geometry_Dash/" target="_blank" rel="noopener noreferrer">
                <img src="https://cxl-web-prod-uploads.s3.amazonaws.com/public/11a6762e8d7ac05e93963afe9f97306daab422fd.png" alt="Ícone de Geometry Dash">
                <p>Geometry dash</p>
            </a>
        </div>

        <div class="item">
            <a href="https://play.google.com/store/search?q=Meowdoku&c=apps" target="_blank" rel="noopener noreferrer">
                <img src="https://dl.memuplay.com/new_market/img/com.oakever.meowdoku.icon.2026-05-30-00-57-11.png" alt="Ícone de Meowdoku">
                <p>Meowdoku</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.mortalkombat.com/" target="_blank" rel="noopener noreferrer">
                <img src="https://i5.walmartimages.com/seo/Mortal-Kombat-For-Xbox-360_12b7fc03-d1ed-4754-aa45-be02d208c687.7e4f6dfd408ed9d2929dd737b9a286f6.jpeg?odnBg=FFFFFF&odnHeight=768&odnWidth=768" alt="Capa de Mortal Kombat">
                <p>Mortal kombat</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.miniclip.com/games/8-ball-pool-multiplayer/en/" target="_blank" rel="noopener noreferrer">
                <img src="https://is1-ssl.mzstatic.com/image/thumb/Purple211/v4/74/5c/61/745c6160-c9d9-804c-d2ae-6a9ecd8f1fe8/AppIcon-0-0-1x_U007emarketing-0-8-0-85-220.png/512x512bb.jpg" alt="Ícone de 8 Ball Pool">
                <p>8 ball pool</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.minecraft.net/pt-br" target="_blank" rel="noopener noreferrer">
                <img src="https://i5.walmartimages.com/asr/cadf0037-11aa-4631-a0ec-6604ee5eeb78.292b0abe137f449fa560891d17e7460c.jpeg" alt="Capa de Minecraft">
                <p>Minecraft</p>
            </a>
        </div>

    </div>
</section>

<section id="comidas">
    <h2><b>Minhas comidas preferidas</b></h2>
    <p>Mesmo n comendo com frequência essas comidas eu adoro comer elas quando eu compro que são:</p>

    <div class="galeria">

        <div class="item">
            <a href="https://www.tudogostoso.com.br/busca?q=pizza" target="_blank" rel="noopener noreferrer">
                <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591" alt="Pizza">
                <p>Pizza</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.tudogostoso.com.br/busca?q=salada+de+frutas" target="_blank" rel="noopener noreferrer">
                <img src="https://images.unsplash.com/photo-1490474418585-ba9bad8fd0ea" alt="Salada de frutas">
                <p>Salada de frutas</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.tudogostoso.com.br/busca?q=picanha" target="_blank" rel="noopener noreferrer">
                <img src="https://images.unsplash.com/photo-1546833999-b9f581a1996d" alt="Picanha">
                <p>Picanha</p>
            </a>
        </div>

        <div class="item">
            <a href="https://www.tudogostoso.com.br/busca?q=chocolate" target="_blank" rel="noopener noreferrer">
                <img src="https://images.unsplash.com/photo-1511381939415-e44015466834" alt="Chocolate">
                <p>Chocolate</p>
            </a>
        </div>

    </div>
</section>

<section id="sonhos">
    <h2><b>O que eu quero ser no futuro e os meus maiores sonhos</b></h2>

    <div class="sonhos">
        <p>
        no futuro quero ser desenvolvedor de jogos ou de IAs que possa ajudar os desenhistas e um dos principais sonhos que eu quero realizar é pode aposentar os meus pais para eles finalmente descansarem e ter uma a minha própria família sustentada só por mim
        </p>
    </div>
</section>

<footer>
    <p>Muito obrigado por vir nesse site e que a sua vida seja iluminada por Deus, amém</p>
</footer>

</body>
</html>
