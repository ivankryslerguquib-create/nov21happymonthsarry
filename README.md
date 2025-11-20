<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy Monthsary</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="container">
        <h1 class="title">💖💖 Happy Monthsary lovey 💖💖</h1>
        <h1 class="title">Thank you for being my comfort my happiness and favorite person</h1>
        <h1 class="title">I love you so much, lovey😘</h1>>


        <!-- Floating Hearts -->
        <div class="hearts">
            <span>❤️</span>
            <span>💗</span>
            <span>💖</span>
            <span>💓</span>
            <span>💕</span>
        </div>
    </div>
</body>
</html>

/* General Page Style */
body {
    margin: 0;
    height: 100vh;
    display: flex;
    justify-content: center;
    align-items: center;
    background: linear-gradient(120deg, #ff9eb3, #ffc4d6);
    overflow: hidden;
    font-family: "Poppins", sans-serif;
}

/* Main Text Container */
.container {
    text-align: center;
    animation: fadeIn 2s ease forwards;
    opacity: 0;
}

/* Title Animation */
.title {
    font-size: 60px;
    color: #fff;
    text-shadow: 0 0 15px #ff1e56, 0 0 30px #ff1e56;
    animation: glow 2s ease-in-out infinite alternate;
    margin: 0;
}

/* Sub Message */
.message {
    font-size: 22px;
    color: #fff;
    margin-top: 10px;
    animation: fadeInUp 2.2s ease forwards;
    opacity: 0;
}

/* Floating Hearts */
.hearts span {
    position: absolute;
    bottom: -50px;
    font-size: 30px;
    animation: floatUp 5s linear infinite;
    opacity: 0.8;
}

/* Random positions for hearts */
.hearts span:nth-child(1) { left: 10%; animation-delay: 0s; }
.hearts span:nth-child(2) { left: 30%; animation-delay: 1s; }
.hearts span:nth-child(3) { left: 50%; animation-delay: 2s; }
.hearts span:nth-child(4) { left: 70%; animation-delay: 1.5s; }
.hearts span:nth-child(5) { left: 90%; animation-delay: 0.5s; }
.hearts span:nth-child(6) { left: 20%; animation-delay: 2.5s; }

/* Animations */
@keyframes glow {
    from { text-shadow: 0 0 10px #ff5789; }
    to   { text-shadow: 0 0 25px #ff1e56, 0 0 50px #ff1e56; }
}

@keyframes fadeIn {
    to { opacity: 1; }
}

@keyframes fadeInUp {
    to {
        opacity: 1;
        transform: translateY(-10px);
    }
}

@keyframes floatUp {
    0% {
        transform: translateY(0);
        opacity: 0.8;
    }
    100% {
        transform: translateY(-600px);
        opacity: 0;
    }
}
