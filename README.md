
<!DOCTYPE html>
<html>
<head>
    <title>My Dream Website</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #d6f5f5;
            margin: 20px;
        }

        header {
            background-color: #003b5c;
            color: white;
            text-align: center;
            padding: 30px;
            border-radius: 10px;
        }

        nav {
            background-color: #007c91;
            text-align: center;
            padding: 15px;
        }

        nav a {
            color: white;
            text-decoration: none;
            margin: 15px;
            font-weight: bold;
        }

        nav a:hover {
            color: #a7f3e5;
        }

        .container {
            display: flex;
            gap: 15px;
            margin-top: 15px;
        }

        .box {
            background-color: #ffffff;
            padding: 20px;
            flex: 1;
            border-radius: 10px;
            border: 2px solid #b2e4e8;
        }

        h2 {
            color: #007c91;
        }

        footer {
            background-color: #003b5c;
            color: white;
            text-align: center;
            padding: 15px;
            margin-top: 15px;
            border-radius: 10px;
        }
    </style>
</head>

<body>

    <header>
        <h1>MY DREAM WEBSITE</h1>
        <p>Welcome to my personal website!</p>
    </header>

    <nav>
        <a href="#home">Home</a>
        <a href="#about">About Me</a>
        <a href="#dream">My Dream</a>
        <a href="#contact">Contact</a>
    </nav>

    <div class="container">

        <div class="box" id="home">
            <h2>Welcome!</h2>
            <p>Hello! My name is ________.</p>
            <p>Welcome to my personal website.</p>
            <p>This website is all about me and my dreams.</p>
        </div>

        <div class="box" id="dream">
            <h2>My Dream</h2>
            <p>My dream is to ________________.</p>
            <p>I want to achieve this because ________________.</p>
        </div>

    </div>

    <div class="container">

        <div class="box" id="about">
            <h2>About Me</h2>
            <p>I am a student who enjoys ________________.</p>
            <p>My hobbies are ________________.</p>
        </div>

        <div class="box" id="contact">
            <h2>Contact Me</h2>
            <p>Email: __________________</p>
            <p>Facebook: __________________</p>
        </div>

    </div>

    <footer>
        <p>© 2026 My Dream Website</p>
        <p>Created by: __________________</p>
    </footer>

</body>
</html>
