<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Winner| Sports Shopping</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

body {
    background: #f1f4f8;
    color: #222;
}

/* HEADER */

header {
    background: #101c36;
    color: white;
    padding: 20px;
    text-align: center;
}

header h1 {
    color: #ffca05;
    font-size: 35px;
}

/* NAVIGATION */

nav {
    background: #ffca05;
    padding: 15px;
    text-align: center;
}

nav a {
    text-decoration: none;
    color: #101c36;
    font-weight: bold;
    margin: 15px;
}

/* BANNER */

.banner {
    background: linear-gradient(120deg,#101c36,#147d92);
    color: white;
    padding: 65px 20px;
    text-align: center;
}

.banner h2 {
    font-size: 38px;
    margin-bottom: 15px;
}

.banner button {
    background: #ffca05;
    padding: 13px 30px;
    border: none;
    border-radius: 7px;
    margin-top: 20px;
    cursor: pointer;
    font-weight: bold;
}

/* FILTER */

.filters {
    text-align: center;
    padding: 20px;
}

.filters button {
    margin: 5px;
    padding: 10px 18px;
    background: #101c36;
    color: white;
    border: none;
    border-radius: 5px;
    cursor: pointer;
}

/* PRODUCTS */

.products {
    padding: 30px;
}

.products h2 {
    text-align: center;
    margin-bottom: 25px;
    color: #101c36;
}

.product-grid {
    display: grid;
    grid-template-columns:
    repeat(auto-fit,minmax(220px,1fr));
    gap: 22px;
}

.card {
    background: white;
    padding: 15px;
    text-align: center;
    border-radius: 12px;
    box-shadow: 0 3px 12px #0002;
    transition: 0.3s;
}

.card:hover {
    transform: translateY(-5px);
}

.card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 8px;
}

.card h3 {
    margin: 12px 0;
}

.price {
    color: green;
    font-weight: bold;
    font-size: 21px;
    margin: 12px;
}

button {
    cursor: pointer;
}

.add-btn {
    background: #ffca05;
    border: none;
    padding: 12px;
    border-radius: 6px;
    font-weight: bold;
}

/* CART */

.cart, .checkout {
    background: white;
    margin: 25px;
    padding: 25px;
    border-radius: 12px;
}

.cart h2, .checkout h2 {
    margin-bottom: 20px;
    color: #101c36;
}

.cart-item {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 10px;
    padding: 12px;
    border-bottom: 1px solid #ddd;
}

.remove {
    background: #e53935;
    color: white;
    border: none;
    padding: 7px;
    border-radius: 5px;
}

input, select {
    width: 100%;
    padding: 13px;
    margin: 10px 0;
    border: 1px solid #ccc;
    border-radius: 6px;
}

.place-btn {
    background: #087b42;
    color: white;
    padding: 14px 25px;
    border: none;
    border-radius: 6px;
    font-weight: bold;
}

/* ORDER CONFIRMATION */

#confirmation {
    display: none;
    text-align: center;
    background: white;
    padding: 40px 20px;
    margin: 30px auto;
    max-width: 550px;
    border-radius: 15px;
    box-shadow: 0 3px 15px #0002;
}

#confirmation h1 {
    font-size: 85px;
}

#confirmation h2 {
    color: green;
    margin: 15px;
}

footer {
    background: #101c36;
    color: white;
    text-align: center;
    padding: 25px;
    margin-top: 30px;
}

@media(max-width:600px) {
    nav a {
        display: inline-block;
        margin: 7px;
    }

    .products {
        padding: 12px;
    }

    .cart, .checkout {
        margin: 12px;
    }
}
</style>
</head>

<body>

<header>
    <h1>🏆 Winner</h1>
    <p>Sports Shopping Store</p>
    <p>For Boys & Girls</p>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#products">Products</a>
    <a href="#cart">Cart 🛒</a>
    <a href="#checkout">Checkout</a>
</nav>

<section class="banner" id="home">
    <h2>WELCOME TO SPORTIFY</h2>
    <h3>PLAY HARD. LOOK SMART.</h3>
    <p>All Sports Products at One Place</p>
    <button onclick="location.href='#products'">
        SHOP NOW
    </button>
</section>

<div class="filters">
    <button onclick="filterProducts('All')">All</button>
    <button onclick="filterProducts('Boys')">Boys</button>
    <button onclick="filterProducts('Girls')">Girls</button>
    <button onclick="filterProducts('Shoes')">Shoes</button>
    <button onclick="filterProducts('Equipment')">Equipment</button>
</div>

<section class="products" id="products">
    <h2>🔥 OUR SPORTS COLLECTION</h2>
    <div class="product-grid" id="productList"></div>
</section>

<section class="cart" id="cart">
    <h2>🛒 MY CART</h2>

    <div id="cartItems">
        Your cart is empty.
    </div>

    <br>
    <h3 id="total">Total: ₹0</h3>

    <br>
    <button onclick="clearCart()">
        Clear Cart
    </button>
</section>

<section class="checkout" id="checkout">

    <h2>📦 DELIVERY DETAILS</h2>

    <form id="orderForm">

        <input type="text"
        id="customer"
        placeholder="Customer Name"
        required>

        <input type="tel"
        id="phone"
        placeholder="Mobile Number"
        pattern="[0-9]{10}"
        required>

        <input type="text"
        id="address"
        placeholder="Full Delivery Address"
        required>

        <input type="text"
        id="city"
        placeholder="City"
        required>

        <input type="text"
        id="pincode"
        placeholder="Pincode"
        pattern="[0-9]{6}"
        required>

        <h3>💳 PAYMENT METHOD</h3>

        <select id="payment" required>
            <option value="">Select Payment</option>
            <option value="Cash on Delivery">
                Cash on Delivery
            </option>
            <option value="Google Pay">
                Google Pay (GPay)
            </option>
        </select>

        <button class="place-btn" type="submit">
            PLACE ORDER
        </button>

    </form>
</section>

<!-- CONFIRMATION -->

<section id="confirmation">

    <h1>👍</h1>

    <h2>YOUR ORDER IS CONFIRMED!</h2>

    <p>Thank you for shopping with SPORTIFY.</p>

    <br>

    <div id="orderDetails"></div>

    <br>

    <h3>🎉 HAPPY SHOPPING!</h3>

    <button onclick="location.reload()">
        Continue Shopping
    </button>

</section>

<footer>
    <h2>🏆 SPORTIFY</h2>
    <p>Your Favourite Sports Shopping Store</p>
    <p>© 2026 SPORTIFY All Rights Reserved</p>
</footer>

<script>

// PRODUCT DATA IN JSON FORMAT

const products = [

{
id:1,
name:"Running Sports Shoes",
category:"Shoes",
gender:"Boys",
game:"Running",
price:1499,
image:"https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
},

{
id:2,
name:"Girls Sports Shoes",
category:"Shoes",
gender:"Girls",
game:"Running",
price:1599,
image:"https://images.unsplash.com/photo-1543163521-1bf539c55dd2?w=500"
},

{
id:3,
name:"Sports T-Shirt",
category:"Clothing",
gender:"Boys",
game:"Cricket",
price:599,
image:"https://images.unsplash.com/photo-1521572163474-6864f9cf17ab?w=500"
},

{
id:4,
name:"Girls Sports T-Shirt",
category:"Clothing",
gender:"Girls",
game:"Fitness",
price:649,
image:"https://images.unsplash.com/photo-1503342217505-b0a15ec3261c?w=500"
},

{
id:5,
name:"Track Pants",
category:"Clothing",
gender:"Boys",
game:"Football",
price:899,
image:"https://images.unsplash.com/photo-1552902865-b72c031ac5ea?w=500"
},

{
id:6,
name:"Girls Track Pants",
category:"Clothing",
gender:"Girls",
game:"Athletics",
price:949,
image:"https://images.unsplash.com/photo-1506629905607-d9c297dce5e9?w=500"
},

{
id:7,
name:"Knee Support Band",
category:"Accessories",
gender:"Boys",
game:"Basketball",
price:299,
image:"https://images.unsplash.com/photo-1599058917212-d750089bc07c?w=500"
},

{
id:8,
name:"Sports Jacket",
category:"Clothing",
gender:"Girls",
game:"Fitness",
price:1199,
image:"https://images.unsplash.com/photo-1551028719-00167b16eac5?w=500"
},

{
id:9,
name:"Football",
category:"Equipment",
gender:"Boys",
game:"Football",
price:699,
image:"https://images.unsplash.com/photo-1614632537423-1e6c2e7e0c7c?w=500"
},

{
id:10,
name:"Basketball",
category:"Equipment",
gender:"Girls",
game:"Basketball",
price:799,
image:"https://images.unsplash.com/photo-1519861531473-9200262188bf?w=500"
},

{
id:11,
name:"Badminton Racket",
category:"Equipment",
gender:"Boys",
game:"Badminton",
price:999,
image:"https://images.unsplash.com/photo-1626224583764-f87db24ac4ea?w=500"
},

{
id:12,
name:"Cricket Bat",
category:"Equipment",
gender:"Girls",
game:"Cricket",
price:1299,
image:"https://images.unsplash.com/photo-1531415074968-036ba1b575da?w=500"
},

{
id:13,
name:"Sports Leggings",
category:"Clothing",
gender:"Girls",
game:"Fitness",
price:799,
image:"https://images.unsplash.com/photo-1506629905607-d9c297dce5e9?w=500"
},

{
id:14,
name:"Sports Upper",
category:"Clothing",
gender:"Boys",
game:"Football",
price:1099,
image:"https://images.unsplash.com/photo-1551488831-00ddcb6c6bd3?w=500"
}

];

// CART

let cart = [];

// DISPLAY PRODUCTS

function displayProducts(data) {

    let list = document.getElementById("productList");

    list.innerHTML = "";

    data.forEach(p => {

        list.innerHTML += `

        <div class="card">

            <img src="${p.image}"
            alt="${p.name}"
            onerror="this.src='https://placehold.co/400x300?text=Sports+Product'">

            <h3>${p.name}</h3>

            <p>${p.gender}</p>

            <p>Game: ${p.game}</p>

            <div class="price">₹${p.price}</div>

            <button class="add-btn"
            onclick="addToCart(${p.id})">

                ADD TO CART 🛒

            </button>

        </div>

        `;

    });

}

// FILTER PRODUCTS

function filterProducts(type) {

    if(type === "All") {
        displayProducts(products);
    }

    else if(type === "Boys" || type === "Girls") {

        displayProducts(
            products.filter(p => p.gender === type)
        );

    }

    else {

        displayProducts(
            products.filter(p => p.category === type)
        );

    }

}

// ADD TO CART

function addToCart(id) {

    let product = products.find(p => p.id === id);

    let existing = cart.find(p => p.id === id);

    if(existing) {
        existing.quantity++;
    }

    else {
        cart.push({...product, quantity:1});
    }

    displayCart();

    alert(product.name + " added to cart!");

}

// DISPLAY CART

function displayCart() {

    let items = document.getElementById("cartItems");

    let total = 0;

    items.innerHTML = "";

    if(cart.length === 0) {
        items.innerHTML = "Your cart is empty.";
    }

    cart.forEach(p => {

        let amount = p.price * p.quantity;

        total += amount;

        items.innerHTML += `

        <div class="cart-item">

            <span>${p.name} x ${p.quantity}</span>

            <span>₹${amount}</span>

            <button class="remove"
            onclick="removeItem(${p.id})">

                Remove

            </button>

        </div>

        `;

    });

    document.getElementById("total").innerText =
    "Total: ₹" + total;

}

// REMOVE PRODUCT

function removeItem(id) {

    cart = cart.filter(p => p.id !== id);

    displayCart();

}

// CLEAR CART

function clearCart() {

    cart = [];

    displayCart();

}

// ORDER CONFIRMATION

document.getElementById("orderForm")
.addEventListener("submit", function(e) {

    e.preventDefault();

    if(cart.length === 0) {

        alert("Please add products to cart!");

        return;

    }

    let name = document.getElementById("customer").value;

    let phone = document.getElementById("phone").value;

    let address = document.getElementById("address").value;

    let city = document.getElementById("city").value;

    let pincode = document.getElementById("pincode").value;

    let payment = document.getElementById("payment").value;

    let total = cart.reduce((sum,p) =>
        sum + p.price * p.quantity, 0);

    document.getElementById("orderDetails").innerHTML = `

        <p><b>Customer:</b> ${name}</p><br>

        <p><b>Mobile:</b> ${phone}</p><br>

        <p><b>Address:</b> ${address}</p><br>

        <p><b>City:</b> ${city}</p><br>

        <p><b>Pincode:</b> ${pincode}</p><br>

        <p><b>Payment:</b> ${payment}</p><br>

        <p><b>Total Amount:</b> ₹${total}</p>

    `;

    document.getElementById("confirmation").style.display =
    "block";

    document.getElementById("confirmation")
    .scrollIntoView({behavior:"smooth"});

    cart = [];

    displayCart();

    this.reset();

});

// INITIAL DISPLAY

displayProducts(products);

displayCart();

</script>

</body>
</html>
