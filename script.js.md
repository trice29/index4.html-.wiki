// ========================================
// MILESTONE 3 JAVASCRIPT
// ========================================


// ========================================
// INTERACTION #1: MOBILE MENU
// ========================================

const menuToggle = document.querySelector("#menu-toggle");
const mainNav = document.querySelector("#main-nav");

if (menuToggle && mainNav) {

    menuToggle.addEventListener("click", function () {

        const menuIsOpen =
            menuToggle.getAttribute("aria-expanded") === "true";

        menuToggle.setAttribute(
            "aria-expanded",
            String(!menuIsOpen)
        );

        mainNav.classList.toggle("show");
    });
}


// ========================================
// INTERACTION #2: CONTACT FORM VALIDATION
// ========================================

const contactForm = document.querySelector("#contact-form");

if (contactForm) {

    const nameInput = document.querySelector("#name");
    const emailInput = document.querySelector("#email");
    const messageInput = document.querySelector("#message");

    const nameError = document.querySelector("#name-error");
    const emailError = document.querySelector("#email-error");
    const messageError = document.querySelector("#message-error");

    const formSuccess = document.querySelector("#form-success");


    // NAME VALIDATION

    nameInput.addEventListener("input", function () {

        if (nameInput.value.trim() !== "") {

            nameError.textContent = "";

            nameInput.removeAttribute("aria-invalid");
        }
    });


    // EMAIL VALIDATION

    emailInput.addEventListener("input", function () {

        if (
            emailInput.value.trim() !== "" &&
            emailInput.validity.valid
        ) {

            emailError.textContent = "";

            emailInput.removeAttribute("aria-invalid");
        }
    });


    // MESSAGE VALIDATION

    messageInput.addEventListener("input", function () {

        if (messageInput.value.trim() !== "") {

            messageError.textContent = "";

            messageInput.removeAttribute("aria-invalid");
        }
    });


    // FORM SUBMISSION

    contactForm.addEventListener("submit", function (event) {

        event.preventDefault();

        let formIsValid = true;


        // Clear previous messages

        nameError.textContent = "";
        emailError.textContent = "";
        messageError.textContent = "";
        formSuccess.textContent = "";


        // CHECK NAME

        if (nameInput.value.trim() === "") {

            nameError.textContent =
                "Please enter your name.";

            nameInput.setAttribute(
                "aria-invalid",
                "true"
            );

            formIsValid = false;
        }


        // CHECK EMAIL

        if (emailInput.value.trim() === "") {

            emailError.textContent =
                "Please enter your email address.";

            emailInput.setAttribute(
                "aria-invalid",
                "true"
            );

            formIsValid = false;

        } else if (!emailInput.validity.valid) {

            emailError.textContent =
                "Please enter a valid email address.";

            emailInput.setAttribute(
                "aria-invalid",
                "true"
            );

            formIsValid = false;
        }


        // CHECK MESSAGE

        if (messageInput.value.trim() === "") {

            messageError.textContent =
                "Please enter a message.";

            messageInput.setAttribute(
                "aria-invalid",
                "true"
            );

            formIsValid = false;
        }


        // SUCCESS MESSAGE

        if (formIsValid) {

            formSuccess.textContent =
                "Your message has been submitted successfully!";

            contactForm.reset();
        }

    });
}