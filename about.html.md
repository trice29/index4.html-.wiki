<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>About Me - Volleyball</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <header>
        <h1>About Me</h1>

        <button id="menu-toggle" type="button" aria-expanded="false" aria-controls="main-nav">
            Menu
        </button>

        <nav id="main-nav">
            <a href="index4.html">Home</a>
            <a href="projects.html">Projects</a>
            <a href="about.html">About/Contact</a>
        </nav>
    </header>

    <main>

        <section>
            <h2>About Me</h2>

            <p>
                My name is Latrice Pratt. I enjoy volleyball because it keeps
                me active and gives me the opportunity to work with other
                people. I also enjoy learning about technology and web
                development.
            </p>
        </section>

        <section>
            <h2>Contact Me</h2>

            <form id="contact-form" novalidate>

                <label for="name">Name:</label>

                <input
                    type="text"
                    id="name"
                    name="name"
                    required
                    aria-describedby="name-error"
                >

                <p id="name-error" class="error" aria-live="polite"></p>


                <label for="email">Email:</label>

                <input
                    type="email"
                    id="email"
                    name="email"
                    required
                    aria-describedby="email-error"
                >

                <p id="email-error" class="error" aria-live="polite"></p>


                <label for="message">Message:</label>

                <textarea
                    id="message"
                    name="message"
                    required
                    aria-describedby="message-error"
                ></textarea>

                <p id="message-error" class="error" aria-live="polite"></p>


                <button type="submit">Send Message</button>

                <p id="form-success" aria-live="polite"></p>

            </form>
        </section>

    </main>

    <footer>
        <p>Created by Latrice Pratt 2026</p>
    </footer>

    <script src="script.js"></script>

</body>
</html>