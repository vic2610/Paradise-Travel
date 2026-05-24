<!DOCTYPE html>
<html lang="pt-br">

<head>
    <meta charset="UTF-8">
    <title>Paradise Travel</title>

    <link rel="stylesheet" href="style.css">
</head>

<body>


    <header>

        <h1>Paradise Travel</h1>

        <input type="text" placeholder="Pesquisar viagens">

        <nav>
            <a href="">Início</a>                              
            <a href="">Viagens</a>
            <a href="">Contato</a>
        </nav>

    </header>


    <section class="banner">

        <h2>Viaje pelo mundo</h2>

        <p>Escolha o melhor destino.</p>

    </section>

   




    <section class="cards">

        <div class="card">

            <img src="https://images.openai.com/static-rsc-4/pdnHYywWXO2BiFLO5hay7ft2uGj0jaV93IYKKilKJhGyv1iS8lAXbzFQLyQQ3hGbxhrv6sNcx1eKjCdIBzwuUCTHLxpryRs0syubQcxIQjfwykDJyI8I5HQV5j-vc3NFyoZiwY2LVLYQEtsmwIC_l2FqFRfco1D8CCf9e3V5czB4U96FT0yuWxZjvD9X8J63?purpose=fullsize">

            <h3>Santorini</h3>

            <p>R$ 9.000</p>

            <button>Contato</button>

        </div>

        <div class="card">

            <img src="https://images.openai.com/static-rsc-4/qDS9JX5pAD-rwpfKtpcm5mH5Tnymeg7bXhiLC8zaTVDB7Dln4q333FiBqqmGOlCa378ufg06KCN6xxt4iBhYT63kskwbH7BLyhb7djT5MgIs2MOjJB39kktOdeD40PdGb9Ni48y6fRg3AVqU6pR5zApX1wKF2cSNEZ4z6hlrvfkFh44WdU8z8fCSXs9TrhAE?purpose=fullsize">

            <h3>Maldives</h3>

            <p>R$ 8.800</p>

            <button>Contato</button>

        </div>

        <div class="card">

            <img src="https://images.openai.com/static-rsc-4/ZX_-A_BERX9Bb0J7y5nZZNJYHNp929ElSjAnwOfmp0HXAzOUsXowzsKU0wwYdowMagsPlguI5dhsWgXZLkIBvguYc4ZK0XqNCDc13h7u6IIXQ37DnATbs7k5XcB_I6TyiFRXKqqZsYwXKy15qZBg3Bq9cWa3Ea4U2hyfNmz3rtE5XEFJ-DWTcqiViaQCKTFj?purpose=fullsize">

            <h3>Paris</h3>

            <p>R$ 11.200</p>

            <button>Contato</button>

        </div>

        <div class="card">

            <img src="https://images.unsplash.com/photo-1519046904884-53103b34b206">

            <h3>Havaí</h3>

            <p>R$ 9.100</p>

            <button>Contato</button>

        </div>

        <div class="card">

            <img src="https://images.openai.com/static-rsc-4/Lo6pm8qV75z6BfCJI4iRmvbd3gMXN1d5c7xTDo_jVJGDMXW_m81j9JEBHrdkcs7c2S25f_QT_I6d4xd4Vrn7_uD5m-QZvu6AeyebNJa3OzULwyfMoaHAWFDOcgDB5wSdAwQheK6M5iiD_iZi-dWqi04aShdqfqElZ7CVIZcL9EVPdtwK4tDb4nJIGFVhw7f2?purpose=fullsize">

            <h3>Machu Picchu</h3>

            <p>R$ 9.200</p>

            <button>Contato</button>

        </div>

        <div class="card">

            <img src="https://images.openai.com/static-rsc-4/WXrN_pJHFNQLSlmP0hPvo97DVinVlXsmqzFbM3PxnQv9sWzri-XLObBHV8vdlBBfbEvCouoOjWzKecd5ZXJeeNiADFEs7C06Mg3ARRJTxUMEQhWtaambx1meEhpmjrNz7s4H_JSKywupHLdEfFx931chw-Q3sjNwY69VoW8YZK0WCcZwYJL-1tigZNFKxWVB?purpose=fullsize">

            <h3>Bora Bora</h3>

            <p>R$ 7.900</p>

            <button>Contato</button>

        </div>

    </section>
    

    

    <footer>

        <h2>Paradise Travel</h2>

        <p>Transformando sonhos em viagens inesquecíveis.</p>

        <p>Email: Paradise_Travel@gmail.com</p>

        <p>Instagram: @Paradise.Travel_</p>

    </footer>

</body>

</html>




body{
    margin: 0;
    font-family: Arial;
    background-color: #f2f2f2;
}


header{
    background-color: white;

    display: flex;

    justify-content: space-between;

    align-items: center;

    padding: 20px;
}

header h1{
    color: rgb(15, 15, 105);
}

nav a{
    text-decoration: none;

    margin-left: 15px;

    color: black;
}


header input{
    padding: 10px;

    width: 250px;

    border-radius: 5px;

    border: 1px solid gray;
}


.banner{
    background-image: url("https://images.unsplash.com/photo-1501785888041-af3ef285b470");

    background-size: cover;

    background-position: center;

    height: 300px;

    display: flex;

    flex-direction: column;

    justify-content: center;

    align-items: center;

    color: white;

    text-align: center;
}

.banner h2{
    font-size: 45px;

    font-family: Georgia;

    margin-bottom: 10px;
}

.banner p{
    font-size: 20px;
}



.cards{
    display: grid;

    grid-template-columns: repeat(3, 250px);

    justify-content: center;

    gap: 30px;

    padding: 40px;
}

.card{
    background-color: white;

    padding: 10px;

    border-radius: 10px;

    text-align: center;

    box-shadow: 0px 2px 5px lightgray;
}

.card img{
    width: 100%;

    height: 150px;

    object-fit: cover;

    border-radius: 10px;
}

.card button{
    background-color: rgb(15, 15, 105);

    color: white;

    border: none;

    padding: 10px;

    border-radius: 5px;

    width: 100%;
}



.contato-lateral{
    position: fixed;

    right: 20px;

    bottom: 20px;

    background-color: white;

    padding: 20px;

    border-radius: 10px;

    box-shadow: 0px 2px 10px lightgray;

    width: 220px;
}

.contato-lateral button{
    background-color: rgb(15, 15, 105);

    color: white;

    border: none;

    padding: 10px;

    border-radius: 5px;

    width: 100%;
}



footer{
    background-color: #090032;

    color: white;

    text-align: center;

    padding: 30px;

    margin-top: 20px;
}


