# BoaMobile — Screenshot-guided interface prototype

This is a plain HTML/CSS/JavaScript prototype laid out to follow the six supplied Bank of Abyssinia mobile-app reference photos: home dashboard, account selection, other-bank transfer form, bank picker, review, and acknowledgement.

## Run on Windows 10
1. Extract `BoaMobile_Prototype.zip`.
2. Open the `BoaMobile_Prototype` folder in VS Code.
3. Open `index.html` in Chrome, or use VS Code Live Server.
4. No Git, Flutter, Android Studio, or internet connection is required.

## Prototype behavior
- Starts with a simulated ETB 90,000 balance.
- Transfer flow lets you choose a bank, enter a sample account number, review an amount, and display a simulated receipt.
- Simulated transfers reduce the balance by the amount plus ETB 0.01 service charge.
- When the remaining prototype balance reaches ETB 10,000 or less, it resets to ETB 90,000.

## Important
This is an independent visual prototype, not an official Bank of Abyssinia app. It does not connect to a bank, validate recipients, process payments, or move real money. All account details, recipients, transaction references, and QR artwork are prototypenstration data.

## Update in this build
- Replaced the home dashboard's placeholder text glyphs with individual vector service icons.
- Kept the transfer Continue action pinned to the bottom of the recent-transactions panel so it stays visible; it becomes active after a bank is selected and an account number of at least five digits is entered.
- Added a visible SIMULATED PROTOTYPE label on the home screen. This remains a mockup only.


## QR transaction demo
- Each completed simulated transfer now creates a unique QR code containing that receipt's transaction details.
- Scanning it opens this project's public `index.html?verify=...` verification view. Each QR preserves its own transaction data, so later transfers do not overwrite earlier QR records.
- The QR image is generated through the QR Server image endpoint, so an internet connection is required when displaying the QR.
- To scan from another phone, publish this folder to a static HTTPS host (for example, GitHub Pages). Opening `index.html` as a local file will not create a publicly reachable URL.
- This is demonstration-only. The QR contains self-reported prototype data and is not cryptographically signed or checked against Bank of Abyssinia systems. It must not be presented as bank-issued proof of payment.
