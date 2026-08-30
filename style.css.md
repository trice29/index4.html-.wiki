/* ========================================
   GENERAL PAGE STYLING
   ======================================== */

* {
    box-sizing: border-box;
}

body {
    font-family: Arial, sans-serif;
    margin: 0;
    background-color: #eaf6ff;
    color: #222;
    line-height: 1.6;
}


/* ========================================
   HEADER
   ======================================== */

header {
    background: linear-gradient(135deg, #0066cc, #5b2c83);
    color: white;
    text-align: center;
    padding: 30px 20px;
    border-bottom: 6px solid #ffd166;
}

h1 {
    margin: 0 0 20px;
    font-size: 2.2rem;
}

h2 {
    color: #00509d;
}


/* ========================================
   NAVIGATION
   ======================================== */

nav {
    display: flex;
    justify-content: center;
    gap: 20px;
    flex-wrap: wrap;
}

nav a {
    color: white;
    text-decoration: none;
    font-weight: bold;
    padding: 10px 18px;
    border-radius: 20px;
    background-color: rgba(255, 255, 255, 0.15);
}

nav a:hover,
nav a:focus {
    background-color: #ffd166;
    color: #222;
}


/* ========================================
   MENU BUTTON
   ======================================== */

#menu-toggle {
    display: none;
    padding: 10px 20px;
    background-color: #ffd166;
    color: #222;
    border: none;
    border-radius: 20px;
    font-weight: bold;
    font-size: 16px;
    cursor: pointer;
}

#menu-toggle:hover,
#menu-toggle:focus {
    background-color: white;
}


/* ========================================
   MAIN CONTENT
   ======================================== */

main {
    max-width: 1000px;
    margin: 0 auto;
    padding: 30px 20px;
}


/* ========================================
   SECTIONS
   ======================================== */

section {
    background-color: white;
    border: 3px solid #66c7f4;
    padding: 25px;
    margin-bottom: 25px;
    border-radius: 15px;
    box-shadow: 0 4px 10px rgba(0, 80, 150, 0.12);
}

section:nth-child(even) {
    border-color: #a978d1;
}


/* ========================================
   IMAGE
   ======================================== */

img {
    max-width: 100%;
    height: auto;
    display: block;
    margin: 20px auto 0;
    border-radius: 12px;
    border: 4px solid #ffd166;
}


/* ========================================
   LISTS
   ======================================== */

li {
    margin-bottom: 8px;
}

li::marker {
    color: #0066cc;
}


/* ========================================
   CONTACT FORM
   ======================================== */

form {
    max-width: 600px;
}

label {
    display: block;
    font-weight: bold;
    color: #00509d;
    margin-top: 16px;
}

input,
textarea {
    width: 100%;
    padding: 12px;
    margin-top: 6px;
    border: 2px solid #66c7f4;
    border-radius: 8px;
    font-family: Arial, sans-serif;
    font-size: 16px;
    background-color: #f8fcff;
}

input:focus,
textarea:focus {
    outline: 3px solid #ffd166;
    border-color: #00509d;
}

textarea {
    min-height: 150px;
    resize: vertical;
}


/* ========================================
   SUBMIT BUTTON
   ======================================== */

form button {
    margin-top: 18px;
    padding: 12px 24px;
    background-color: #0066cc;
    color: white;
    border: none;
    border-radius: 25px;
    cursor: pointer;
    font-size: 16px;
    font-weight: bold;
}

form button:hover,
form button:focus {
    background-color: #5b2c83;
}


/* ========================================
   FORM ERROR MESSAGES
   ======================================== */

.error {
    color: #9b1c1c;
    font-weight: bold;
    margin: 5px 0 12px;
}

input[aria-invalid="true"],
textarea[aria-invalid="true"] {
    border: 3px solid #9b1c1c;
}

#form-success {
    color: #176b2c;
    font-weight: bold;
    margin-top: 15px;
}


/* ========================================
   FOOTER
   ======================================== */

footer {
    background: linear-gradient(135deg, #5b2c83, #0066cc);
    color: white;
    text-align: center;
    padding: 20px;
    margin-top: 20px;
}


/* ========================================
   MOBILE DESIGN
   ======================================== */

@media (max-width: 768px) {

    #menu-toggle {
        display: inline-block;
    }

    #main-nav {
        display: none;
        flex-direction: column;
        gap: 12px;
        margin-top: 18px;
    }

    #main-nav.show {
        display: flex;
    }

    nav a {
        display: block;
        width: 100%;
    }

    main {
        padding: 20px 14px;
    }

    section {
        padding: 20px;
    }

    h1 {
        font-size: 1.8rem;
    }
}
