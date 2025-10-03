<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Signup Form Project</title>
    <meta name="description" content="A modern, accessible signup form inspired by Figma design focusing on user validation and visual feedback.">
    <link rel="icon" href="favicon.ico" type="image/x-icon">
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>Signup</h1>
        <p>Create your account below by filling in the required details.</p>
    </header>
    <main>
        <section>
            <form id="signupForm" novalidate>
                <div>
                    <label for="fullName">Full Name</label>
                    <input type="text" id="fullName" name="fullName" required>
                </div>
                <div>
                    <label for="email">Email</label>
                    <input type="email" id="email" name="email" required>
                </div>
                <div>
                    <label for="password">Password</label>
                    <input type="password" id="password" name="password" minlength="8" required>
                </div>
                <div>
                    <label for="confirmPassword">Confirm Password</label>
                    <input type="password" id="confirmPassword" name="confirmPassword" minlength="8" required>
                </div>
                <div>
                    <label for="dob">Date of Birth</label>
                    <input type="date" id="dob" name="dob" required>
                </div>
                <div>
                    <label>Role</label>
                    <input type="radio" id="student" name="role" value="Student" required>
                    <label for="student">Student</label>
                    <input type="radio" id="employee" name="role" value="Employee">
                    <label for="employee">Employee</label>
                </div>
                <div>
                    <input type="checkbox" id="terms" name="terms" required>
                    <label for="terms">I agree to all the Terms and Conditions</label>
                </div>
                <button type="submit">Sign Up</button>
                <div id="feedback"></div>
            </form>
        </section>
        <aside>
            <!-- Additional info or links -->
            <p>Already have an account? <a href="#login">Log in here</a>.</p>
        </aside>
    </main>
    <footer>
        <small>&copy; 2025 Signup Project</small>
    </footer>
    <script>
        document.getElementById('signupForm').addEventListener('submit', function(event) {
            event.preventDefault();
            let valid = true;
            let feedback = "";

            const email = document.getElementById('email').value;
            const password = document.getElementById('password').value;
            const confirmPassword = document.getElementById('confirmPassword').value;

            // Email validation
            const emailReg = /^[^@s]+@[^@s]+.[^@s]+$/;
            if(!emailReg.test(email)) {
                feedback += "Invalid email address.<br>";
                valid = false;
            }

            // Password validation
            if(password.length < 8) {
                feedback += "Password must be at least 8 characters.<br>";
                valid = false;
            }
            if(password !== confirmPassword) {
                feedback += "Passwords do not match.<br>";
                valid = false;
            }

            if(valid){
                feedback = "Signup successful!";
                // Form can be submitted via AJAX or proceed as needed
            }
            document.getElementById('feedback').innerHTML = feedback;
            document.getElementById('feedback').style.color = valid ? "green" : "red";
        });
    </script>
</body>
</html>
