# ⚡ HashPulse Analyzer

HashPulse is a sleek, responsive, and secure client-side password analyzer and generator. It evaluates the strength of a user's password using real-time entropy calculation and creates cryptographically secure, high-entropy passwords directly in the browser.

Live Demo: https://adiiithyaan.github.io/hashpulse-analyzer/
---

## ✨ Features

- **Real-Time Entropy Analysis:** Instantly checks passwords based on the size of the character pool used and length, giving a precise bit-entropy reading.
- **Visual Strength Meter:** Features a smooth, dynamic progress bar that shifts color from Very Weak (Red) to Strong (Green) based on security tiers.
- **Estimated Crack Time:** Gives users an immediate concept of their password's strength (e.g., *Instant*, *Seconds*, *Months to Years*, *Centuries*).
- **CSPRNG Password Generator:** Uses the browser's native Web Crypto API (`window.crypto.getRandomValues`) instead of standard math utilities, guaranteeing truly unpredictable, mathematically sound random generation.
- **Guaranteed Diversity:** Automatically ensures that at least one character from every checked category (Uppercase, Lowercase, Numbers, Symbols) is injected into your generated password.
- **Click-to-Copy:** An elegant, built-in dynamic clipboard system with visual success confirmation.

---

## 🛠️ Built With

- **HTML5:** Semantic architecture layout.
- **CSS3:** Modern dark-mode interface styled with modular CSS variables, Grid, Flexbox, and customized transitions.
- **JavaScript (Vanilla):** Light, zero-dependency engine managing the evaluation math and character array sorting.

-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

