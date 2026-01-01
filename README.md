<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Grocery Mart</title>

<style>
body {
    font-family: Arial, sans-serif;
    margin: 0;
    background: #f4f4f4;
}

header {
    background: #2e7d32;
    color: #fff;
    padding: 15px;
    display: flex;
    justify-content: space-between;
    align-items: center;
}

nav a {
    color: white;
    margin-left: 15px;
    text-decoration: none;
    font-weight: bold;
}

section {
    padding: 20px;
}

.product-list {
    display: flex;
    gap: 20px;
    flex-wrap: wrap;
}

.product {
    background: white;
    width: 200px;
    padding: 15px;
    border-radius: 6px;
    text-align: center;
    box-shadow: 0 2px 5px rgba(0,0,0,0.2);
}

.product img {
    width: 100%;
}

button {
    background: #2e7d32;
    color: white;
    border: none;
    padding: 8px;
    cursor: pointer;
    border-radius: 4px;
}

button:hover {
    background: #1b5e20;
}

#cart {
    display: none;
    background: white;
    margin: 20px;
    padding: 15px;
    border-radius: 6px;
}

footer {
    background: #333;
    color: white;
    text-align: center;
    padding: 10px;
}
</style>
</head>

<body>

<header>
<h1>🛒 Grocery Mart</h1>
<nav>
<a href="#home">Home</a>
<a href="#products">Products</a>
<a href="#" onclick="showCart()">Cart (<span id="cart-count">0</span>)</a>
</nav>
</header>

<section id="home">
<h2>Welcome to Grocery Mart</h2>
<p>Fresh groceries delivered to your door 🚚</p>
</section>

<section id="products">
<h2>Our Products</h2>
<div class="product-list">

<div class="product">
<img src="https://via.placeholder.com/150">
<h3>Apples</h3>
<p>₹120 / kg</p>
<button onclick="addToCart('Apples',120)">Add to Cart</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/150">
<h3>Bananas</h3>
<p>₹60 / dozen</p>
<button onclick="addToCart('Bananas',60)">Add to Cart</button>
</div>

<div class="product">
<img src="https://via.placeholder.com/150">
<h3>Milk</h3>
<p>₹55 / litre</p>
<button onclick="addToCart('Milk',55)">Add to Cart</button>
</div>

</div>
</section>

<section id="cart">
<h2>Your Cart</h2>
<ul id="cart-items"></ul>
<p><strong>Total: ₹<span id="cart-total">0</span></strong></p>
<button onclick="checkout()">Checkout</button>
</section>

<footer>
<p>© 2026 Grocery Mart | All Rights Reserved</p>
</footer>

<script>
let cart = [];
let total = 0;

function addToCart(name, price) {
    cart.push({name, price});
    total += price;
    document.getElementById("cart-count").innerText = cart.length;
    alert(name + " added to cart");
}

function showCart() {
    document.getElementById("cart").style.display = "block";
    renderCart();
}

function renderCart() {
    let list = document.getElementById("cart-items");
    list.innerHTML = "";

    cart.forEach(item => {
        let li = document.createElement("li");
        li.innerText = item.name + " - ₹" + item.price;
        list.appendChild(li);
    });

    document.getElementById("cart-total").innerText = total;
}

function checkout() {
    if(cart.length === 0){
        alert("Cart is empty!");
        return;
    }
    alert("Order placed successfully! Total ₹" + total);
    cart = [];
    total = 0;
    document.getElementById("cart-count").innerText = 0;
    document.getElementById("cart-items").innerHTML = "";
    document.getElementById("cart-total").innerText = 0;
}
</script>

</body>
</html>
