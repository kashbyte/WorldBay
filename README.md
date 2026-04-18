# 🌍 WorldBay  
### A Full-Stack E-Commerce Platform with Smart Moderation & Global Reach

WorldBay is a full-stack e-commerce web application built using **Spring Boot (Java)** for the backend and **HTML/CSS** for the frontend. It simulates a real-world online marketplace where buyers and sellers interact, while administrators ensure platform integrity through automated and manual moderation systems.

---

## 🚀 Overview

WorldBay is designed to go beyond a basic e-commerce store by integrating:
- Intelligent product validation  
- Role-based system control  
- Real-world payment processing  
- Platform monetization strategies  

It reflects how modern marketplaces manage trust, security, and scalability.

---

## 👥 User Roles

### 🛍️ Buyer
- Browse and search for products  
- View detailed product information  
- Purchase items securely via PayPal  

---

### 🏪 Seller
- Add and manage product listings  
- Upload product images (validated by external API)  
- Receive warnings for invalid or inappropriate listings  
- Promote products through sponsored listings  

---

### 🛡️ Admin
- Monitor platform activity  
- Ban or unban sellers  
- Enforce platform rules and moderation policies  

---

## ✨ Core Features

### 💳 PayPal Payment Integration
- Secure checkout using PayPal API  
- Simulates real-world transaction flow  

---

### 🌍 Currency Converter
- Dynamically converts product prices  
- Supports international users  
- Uses external API for real-time exchange rates  

---

### 🧠 AI-Based Image Validation
- Validates seller-uploaded product images using an external API  
- Detects inappropriate or incorrect content  

**Moderation Workflow:**
- ⚠️ First and second violations → Warning issued  
- ❌ Third violation → Seller is automatically banned  
- 🔓 Only admin can unban sellers  

---

### 📢 Sponsored Product System
- Sellers can pay to promote products  
- Sponsored products appear at the top of listings  
- Simulates real-world advertising and monetization  

---

### 🔒 Role-Based Access Control
- Different permissions for Buyer, Seller, and Admin  
- Secure backend logic implemented in Spring Boot  

---

## 🛠️ Tech Stack

| Layer        | Technology |
|-------------|-----------|
| Backend      | Spring Boot (Java) |
| Frontend     | HTML, CSS |
| Database     | MySQL |
| Payment      | PayPal API |
| External APIs| Image Validation API, Currency Exchange API |
| Build Tool   | Maven |

---

## ⚙️ Setup & Installation

### 1. Clone the repository
git clone https://github.com/kashbyte/WorldBay.git
cd WorldBay

2. Configure environment variables
Add your PayPal API credentials
Configure your database in application.properties

3. Run the application

4. Access the application
http://localhost:8080

📸 Screenshots:
<img width="1857" height="841" alt="image" src="https://github.com/user-attachments/assets/5ea71ad3-510f-4124-92d2-400a0508fcc8" />
