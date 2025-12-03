# HTML-Restaurant-design
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>DelishDine Restaurant</title>

    <style>
        body {
            margin: 0;
            font-family: Arial, sans-serif;
            background: #f7f7f7;
        }

        header {
            background: #ff6347;
            padding: 20px;
            color: white;
            text-align: center;
            font-size: 28px;
            font-weight: bold;
        }

        nav {
            background: #333;
            padding: 10px;
            text-align: center;
        }

        nav a {
            color: white;
            padding: 12px 20px;
            text-decoration: none;
            font-size: 18px;
        }

        nav a:hover {
            background: #ff6347;
        }

        .section {
            padding: 40px;
            text-align: center;
        }

        /* Menu Section */
        .menu-items {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 30px;
        }

        .item {
            background: white;
            padding: 20px;
            width: 250px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        /* Reservation Form */
        form {
            background: white;
            width: 350px;
            margin: auto;
            padding: 20px;
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }

        form input, form button {
            width: 90%;
            padding: 12px;
            margin: 10px 0;
            border-radius: 5px;
            border: 1px solid #ccc;
        }

        button {
            background: #ff6347;
            color: white;
            border: none;
            font-size: 18px;
            cursor: pointer;
        }

        button:hover {
            opacity: 0.8;
        }

        /* Reviews */
        .review-box {
            background: white;
            width: 300px;
            margin: 15px auto;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 0 8px rgba(0,0,0,0.1);
        }

    </style>
</head>
<body>

<header>🍽️ DelishDine Restaurant</header>

<nav>
    <a href="#home">Home</a>
    <a href="#menu">Menu</a>
    <a href="#reserve">Reservation</a>
    <a href="#reviews">Reviews</a>
</nav>

<!-- HOME -->
<section class="section" id="home">
    <h2>Welcome to DelishDine</h2>
    <p>Your favourite place for delicious food and a cozy ambience.</p>
</section>

<!-- MENU -->
<section class="section" id="menu">
    <h2>Our Menu</h2>

    <div class="menu-items">
        <div class="item">
            <h3>Margherita Pizza</h3>
            <p>₹299</p>
        </div>
        <div class="item">
            <h3>Pasta Alfredo</h3>
            <p>₹249</p>
        </div>
        <div class="item">
            <h3>Veg Burger</h3>
            <p>₹149</p>
        </div>
        <div class="item">
            <h3>Chocolate Shake</h3>
            <p>₹120</p>
        </div>
    </div>
</section>

<!-- RESERVATION -->
<section class="section" id="reserve">
    <h2>Online Reservation</h2>

    <form id="reservationForm">
        <input type="text" id="name" placeholder="Your Name" required>
        <input type="number" id="people" placeholder="Number of People" required>
        <input type="date" id="date" required>
        <button type="submit">Reserve Table</button>
    </form>

    <p id="confirmation" style="color: green; font-weight: bold; margin-top: 15px;"></p>
</section>

<!-- REVIEWS -->
<section class="section" id="reviews">
    <h2>Customer Reviews</h2>

    <div id="reviewList">
        <div class="review-box">⭐ "Amazing food and great service!" – Rohan</div>
        <div class="review-box">⭐ "Best pizza in town!" – Sneha</div>
    </div>

    <h3>Add Your Review</h3>
    <form id="reviewForm">
        <input type="text" id="reviewText" placeholder="Write a review..." required>
        <button type="submit">Submit</button>
    </form>
</section>

<script>
    // Reservation Submission
    document.getElementById("reservationForm").addEventListener("submit", function(event) {
        event.preventDefault();

        let name = document.getElementById("name").value;
        let date = document.getElementById("date").value;

        document.getElementById("confirmation").innerText =
            "Thank you " + name + "! Your table is booked for " + date + ".";
    });

    // Add Customer Review
    document.getElementById("reviewForm").addEventListener("submit", function(event) {
        event.preventDefault();

        let reviewText = document.getElementById("reviewText").value;

        let box = document.createElement("div");
        box.className = "review-box";
        box.innerText = "⭐ " + reviewText;

        document.getElementById("reviewList").appendChild(box);

        document.getElementById("reviewText").value = "";
    });
</script>

</body>
</html>
