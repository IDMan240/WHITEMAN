# Freelance Paystack Verifier

## 🚀 Overview
A secure fintech solution that enables freelancers to verify bank account details instantly before initiating payments. Built to solve the problem of payment errors and fraud by implementing secure server-side API communication.

## 🏗️ Architecture
This project utilizes a **Client-Server Architecture** to ensure robust security and production-grade performance. 



* **Frontend:** A responsive UI for mobile devices that focuses on user experience. It sends data to the server without ever touching sensitive API keys.
* **Backend:** A secure Node.js/Express server hosted on Render. This acts as a proxy to communicate with the Paystack API, ensuring that **private Secret Keys remain hidden** from the browser environment.

## 🔑 Key Technical Highlights
* **Security First:** Eliminated client-side API key exposure by migrating logic to a protected backend environment.
* **Cloud Deployment:** Fully deployed web service on Render with automated environment variable management.
* **API Integration:** Integrated Paystack Bank Resolve API with proper error handling and request sanitization.

## 🛠️ Tech Stack
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla)
* **Backend:** Node.js, Express, `cors`
* **Deployment:** Render (PaaS)
* **API:** Paystack API

## 📋 How to Run Locally
1. Clone the repository: `git clone [your-repo-link]`
2. Install dependencies: `npm install`
3. Set your environment variables (PAYSTACK_SECRET_KEY) in a `.env` file.
4. Start the server: `node server.js`

## 🔗 Live Demo
[Link to your deployed Render URL here]
