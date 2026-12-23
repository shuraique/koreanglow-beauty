<div align="center">

<img src="assets/banner-live.svg" alt="KoreanGlow Beauty — Live E-Commerce Platform" width="100%"/>

<br/>

[![Visit Live Website](https://img.shields.io/badge/LIVE_WEBSITE-koreanglowbeauty.in-4f46e5?style=for-the-badge&logo=googlechrome&logoColor=white)](https://koreanglowbeauty.in/)
![Status](https://img.shields.io/badge/Status-Production_Live-10b981?style=for-the-badge)
![Visibility](https://img.shields.io/badge/Source_Code-Private_Commercial-0b2545?style=for-the-badge&logo=lock&logoColor=818cf8)

</div>

> **Note:** This is a **public showcase repository** documenting architecture, features, and integrations for the live commercial store **[koreanglowbeauty.in](https://koreanglowbeauty.in/)**. Production source code, payment keys, shipping credentials, and customer records are intentionally kept private for security.

## Overview

**KoreanGlow Beauty** (`koreanglowbeauty.in`) is a live production e-commerce website built and deployed end-to-end as a **Freelance Full-Stack Developer** project (`2025`), automating customer payments, order notifications, and shipping-label generation.

## Core Features

| Module | What It Delivers |
| :--- | :--- |
| **Storefront & Checkout** | Responsive product browsing, shopping cart, and streamlined checkout experience |
| **Razorpay Payments** | Integrated online payment gateway with checkout and transaction verification |
| **Shiprocket Fulfillment** | Automated shipping workflow with courier tracking integration |
| **Auto Shipping Labels** | Automatic shipping-label generation delivered to admin upon order confirmation |
| **Email Order Flow** | Transactional email notifications for real-time customer and admin order updates |

## Order Fulfillment Flow

```text
Customer Places Order
        │
        ▼
  Razorpay Payment Gateway
        │
        ├──► Automated Order Email (Customer + Admin)
        │
        └──► Shiprocket Shipping API
                  │
                  └──► Automatic Shipping Label → Admin
```

## Tech Stack

- **Frontend:** HTML5, CSS3, Tailwind CSS, JavaScript
- **Backend & Automation:** Node.js, Automated Email Workflows
- **Integrations:** Razorpay Payment Gateway, Shiprocket Shipping API

## Author

Built by **Shuraique Ahmed Kamal** — [GitHub](https://github.com/shuraique) · [LinkedIn](https://www.linkedin.com/in/shuraiq-ahmed) · [Live Store](https://koreanglowbeauty.in/)
