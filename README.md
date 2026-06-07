# Fruit-fiesta
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Fresh Fruits Order</title>

<style>
body{
font-family:Arial,sans-serif;
background:#f5f5f5;
margin:0;
padding:20px;
text-align:center;
}

h1{
color:#28a745;
}

.product{
background:white;
padding:15px;
margin:15px auto;
max-width:300px;
border-radius:10px;
box-shadow:0 2px 5px rgba(0,0,0,0.1);
}

button{
background:#25D366;
color:white;
border:none;
padding:10px 20px;
border-radius:5px;
cursor:pointer;
font-size:16px;
}
</style>
</head>

<body>

<h1>🍎 Fresh Fruits Store</h1>

<div class="product">
<h2>Apple</h2>
<p>₹120 / Kg</p>
<button onclick="orderFruit('Apple')">Order Now</button>
</div>

<div class="product">
<h2>Banana</h2>
<p>₹60 / Dozen</p>
<button onclick="orderFruit('Banana')">Order Now</button>
</div>

<div class="product">
<h2>Mango</h2>
<p>₹150 / Kg</p>
<button onclick="orderFruit('Mango')">Order Now</button>
</div>

<script>
function orderFruit(fruit){
let msg = `New Fruit Order:%0AProduct: ${fruit}`;
window.open(
`https://wa.me/919876543210?text=${msg}`,
'_blank'
);
}
</script>

</body>
</html>
