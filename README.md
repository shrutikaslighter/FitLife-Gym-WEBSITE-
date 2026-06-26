<html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>FitLife Gym</title>

<style>
body{
    margin:0;
    font-family:Arial, sans-serif;
    background:linear-gradient(to right, lightgreen, lightblue);
}

.student{
    text-align:center;
    background:#222;
    color:white;
    padding:10px;
}

header{
    background:#333;
    color:white;
    text-align:center;
    padding:20px;
}

img{
    display:block;
    margin:auto;
    border-radius:15px;
}

nav{
    background:#444;
    text-align:center;
    padding:15px;
}

nav a{
    color:white;
    text-decoration:none;
    margin:15px;
    font-weight:bold;
}

.hero{
    text-align:center;
    padding:50px;
    background:#d4f5d4;
}

button{
    padding:10px 20px;
    background:#28a745;
    color:white;
    border:none;
    border-radius:5px;
    cursor:pointer;
}

button:hover{
    background:#1e7e34;
}

section{
    padding:25px;
}

.plan{
    background:white;
    margin:15px;
    padding:20px;
    border-radius:10px;
    box-shadow:0px 2px 8px gray;
}

footer{
    background:#333;
    color:white;
    text-align:center;
    padding:15px;
}
</style>

</head>
<body>

<div class="student">
    <h2>Shrutika Sawankar</h2>
    <h3>CS25177</h3>
</div>

<header>
    <h1>FITLIFE GYM</h1>

    <img src="https://template.canva.com/EAF2Y2GC7I0/1/0/1600w-_sI8okZdr8M.jpg"
    height="500" width="600">

    <p>Your Fitness Journey Starts Here</p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#services">Services</a>
    <a href="#plans">Plans</a>
    <a href="#contact">Contact</a>
</nav>

<section class="hero">
    <h2>Stay Fit, Stay Healthy</h2>
    <p>Join our gym and transform your body.</p>

    <button onclick="alert('Welcome to FitLife Gym! Thank you for joining.')">
        Join Now
    </button>
</section>

<section id="about">
    <h2>About Us</h2>
    <p>
        FitLife Gym provides modern equipment, professional trainers,
        and personalized workout programs.
    </p>
</section>

<section id="services">
    <h2>Our Services</h2>
    <ul>
        <li>Weight Training</li>
        <li>Cardio Exercises</li>
        <li>Personal Training</li>
        <li>Yoga Classes</li>
    </ul>
</section>

<section id="plans">
    <h2>Membership Plans</h2>

    <div class="plan">
        <h3>Basic Plan</h3>
        <p>₹1000 / Month</p>
    </div>

    <div class="plan">
        <h3>Premium Plan</h3>
        <p>₹2500 / Month</p>
    </div>
</section>

<section id="contact">
    <h2>Contact Us</h2>
    <p>Email: fitlifegym@gmail.com</p>
    <p>Phone: +91 9876543210</p>
</section>

<footer>
    <p>&copy; 2026 FitLife Gym. All Rights Reserved.</p>
</footer>

</body>
</html>
