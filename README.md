# lojaglam.netlify.app
/lojaglam-ecommerce

index.html
products.html
product.html
cart.html

/css
   style.css

/js
   app.js
   cart.js
   products.js

/data
   products.json

/images
<!DOCTYPE html>
<html lang="pt-BR">

<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Loja Glam | Moda Feminina</title>

<link rel="stylesheet" href="css/style.css">

</head>

<body>

<header>

<h1>Loja Glam</h1>

<nav>

<a href="index.html">Home</a>
<a href="products.html">Produtos</a>
<a href="cart.html">Carrinho</a>
<a href="#contato">Contato</a>

</nav>

</header>

<section class="hero">

<h2>Moda Feminina Elegante</h2>

<p>Peças exclusivas para mulheres modernas</p>

<a href="products.html" class="btn">Ver Coleção</a>

</section>

<section class="featured">

<h2>Produtos em Destaque</h2>

<div id="featured-products" class="grid"></div>

</section>

<section id="contato">

<h2>Contato</h2>

<p>WhatsApp: (98) 98810-7439</p>

<a href="https://wa.me/5598988107439" class="btn">Falar no WhatsApp</a>

</section>

<footer>

<p>© 2026 Loja Glam</p>

</footer>

<script src="js/app.js"></script>

</body>

</html>
body{
font-family:Arial;
margin:0;
background:#f8f8f8;
}

header{
display:flex;
justify-content:space-between;
align-items:center;
padding:20px;
background:#111;
color:white;
}

nav a{
margin:10px;
color:white;
text-decoration:none;
}

.hero{
text-align:center;
padding:80px;
background:linear-gradient(120deg,#ff6fa5,#ff9fc5);
color:white;
}

.btn{
background:#111;
color:white;
padding:12px 20px;
border-radius:5px;
text-decoration:none;
}

.grid{
display:grid;
grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
gap:20px;
padding:30px;
}

.product-card{
background:white;
border-radius:8px;
padding:15px;
box-shadow:0 4px 10px rgba(0,0,0,0.1);
text-align:center;
}

.product-card img{
width:100%;
}

.price{
color:#ff4d88;
font-weight:bold;
}[
{
"id":1,
"name":"Vestido Glam Rosa",
"price":129.90,
"image":"https://via.placeholder.com/300",
"category":"Vestidos",
"stock":10
},

{
"id":2,
"name":"Conjunto Elegante",
"price":159.90,
"image":"https://via.placeholder.com/300",
"category":"Conjuntos",
"stock":8
},

{
"id":3,
"name":"Blusa Fashion",
"price":79.90,
"image":"https://via.placeholder.com/300",
"category":"Blusas",
"stock":12
}
]fetch("data/products.json")
.then(res => res.json())
.then(data => {

const container = document.getElementById("featured-products");

data.forEach(product => {

const card = document.createElement("div");

card.classList.add("product-card");

card.innerHTML = `

<img src="${product.image}">

<h3>${product.name}</h3>

<p class="price">R$ ${product.price}</p>

<button onclick="addToCart(${product.id})">
Adicionar ao Carrinho
</button>

`;

container.appendChild(card);

});

});

function addToCart(id){

let cart = JSON.parse(localStorage.getItem("cart")) || [];

cart.push(id);

localStorage.setItem("cart", JSON.stringify(cart));

alert("Produto adicionado ao carrinho");

}Produto
↓
Carrinho
↓
Finalizar pedido
↓
WhatsApp
