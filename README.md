<DOCTYPE html>
<html>
<head>
    <title>Smart Phone Shop</title>

    <style>
        body {
            font-family: Arial;
            text-align: center;
            background-color: lightgray;
        }

        .login, .shop {
            background-color: white;
            padding: 30px;
            margin: 50px auto;
            width: 350px;
            border-radius: 10px;
        }

        input {
            padding: 10px;
            margin: 5px;
            width: 80%;
        }

        button {
            padding: 10px 20px;
            background-color: blue;
            color: white;
            border: none;
            border-radius: 5px;
        }

        .phone {
            border: 1px solid gray;
            margin: 15px;
            padding: 15px;
            border-radius: 10px;
        }

        .phone img {
            width: 150px;
            height: 180px;
            object-fit: contain;
        }
    </style>
</head>

<body>

<!-- LOGIN PAGE -->
<div class="login" id="loginPage">

    <h1>📱 Smart Phone Shop</h1>

    <h2>Login</h2>

    <input type="text" placeholder="Username" id="username" required>
    <br>

    <input type="password" placeholder="Password" id="password" required>
    <br><br>

    <button onclick="login()">Login</button>

</div>


<!-- PHONE SHOP -->
<div class="shop" id="shopPage" style="display:none; width:80%;">

    <h1>📱 SMART PHONE SHOP</h1>

    <p>Welcome to our Phone Shop!</p>

    <hr>

    <h2>Our Phones</h2>

    <div class="phone">
        <h3>📱 iPhone 15</h3>
        <p>Price: ₹60,000</p>
        <button>Buy Now</button>
    </div>

    <div class="phone">
        <h3>📱 Samsung Galaxy S24</h3>
        <p>Price: ₹70,000</p>
        <button>Buy Now</button>
    </div>

    <div class="phone">
        <h3>📱 OnePlus 12</h3>
        <p>Price: ₹55,000</p>
        <button>Buy Now</button>
    </div>

    <hr>

    <p>© 2026 Smart Phone Shop</p>

</div>


<script>

function login() {

    var username = document.getElementById("username").value;
    var password = document.getElementById("password").value;

    if (username != "" && password != "") {

        document.getElementById("loginPage").style.display = "none";
        document.getElementById("shopPage").style.display = "block";

    } else {

        alert("Please enter username and password");

    }
}

</script>

</body>
</html>
