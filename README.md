# RoseSell

Final project for the Building AI course

## Summary

RoseSell is an AI-assisted sales and customer-support platform for F-commerce and e-commerce shops. It unifies Messenger, WhatsApp, Instagram, and website chat, answers customers from shop data, collects orders, verifies payments, and syncs confirmed orders to Google Sheets.

[Open the live demo](https://rosesell-demo.netlify.app) · [Demo login](https://rosesell-demo.netlify.app/login)

![RoseSell dashboard](https://rosesell-demo.netlify.app/marketing/dashboard.png)

## Background

Many online shops receive customer messages across several platforms. Owners and staff must repeatedly answer product questions, check availability, collect order details, verify payments, and record confirmed orders. Doing this manually is slow, and delayed replies can mean lost sales.

RoseSell was created to bring these conversations and tasks into one dashboard. The assistant uses the shop's own product and business information, communicates naturally in the customer's language, and hands the conversation to a moderator when human attention is needed.

## How is it used?

A shop owner connects Messenger, WhatsApp, Instagram, or a website chat widget, adds products and business knowledge, and connects their own AI provider. Customers then chat through the platforms they already use.

The owner can monitor conversations, take over personally, pause automation, manage orders and payments, and review confirmed orders. If the owner replies personally, the AI stays silent in that conversation until automation is resumed.

## Main features

- Unified inbox for Messenger, WhatsApp, Instagram, and website chat
- Bring-your-own Meta app connection with a guided setup wizard
- Bring-your-own AI key: Gemini, OpenAI, OpenRouter, or a custom OpenAI-compatible provider
- Product catalogue and business-knowledge training
- Training through an in-app conversation
- Human takeover and moderator handover
- Order collection and order management
- bKash, Nagad, and card payment settings
- Payment verification using the sender number and TrxID
- Confirmed-order sync to the shop owner's Google Sheet
- Customer portal for orders, payment claims, and linked website chat
- Role-based access for Admin, Staff, Viewer, and Customer demo accounts
- Branding, currency, timezone, SMTP, payment, AI, Google Sheets, and channel settings
- Interface languages: Bangla, English, and Hindi
- Responsive dashboard for desktop, tablet, and mobile

## Screenshots

| Inbox | Products |
| --- | --- |
| ![RoseSell inbox](https://rosesell-demo.netlify.app/marketing/inbox.png) | ![RoseSell products](https://rosesell-demo.netlify.app/marketing/products.png) |

| Orders | Payments |
| --- | --- |
| ![RoseSell orders](https://rosesell-demo.netlify.app/marketing/orders.png) | ![RoseSell payments](https://rosesell-demo.netlify.app/marketing/payments.png) |

![RoseSell settings](https://rosesell-demo.netlify.app/marketing/settings.png)

## Data sources and AI methods

RoseSell uses data supplied by each shop, including its product catalogue, prices, business information, customer conversations, orders, and payment claims. The shop owner provides their own AI API key and can choose Gemini, OpenAI, OpenRouter, or a custom OpenAI-compatible provider.

The system combines the shop's structured data and knowledge with a large language model to produce customer replies. It also uses rule-based safeguards for orders, payment verification, human takeover, and moderator handover.

## Technology

- Next.js 16 with the App Router
- React 19 and TypeScript
- Tailwind CSS 4
- PostgreSQL 16 with pgvector
- Drizzle ORM
- Better Auth
- Vitest and Playwright
- Netlify for the public demo deployment

## Challenges

The assistant must not invent products, prices, or policies. It also needs to recognize when a customer requires a human moderator, protect customer and shop data, and avoid asking for sensitive payment information such as a PIN or OTP.

RoseSell addresses these challenges through shop-specific knowledge, server-side permission checks, encrypted provider secrets, payment verification by sender number and TrxID, and human takeover controls.

## What next?

RoseSell can grow with better analytics, more commerce integrations, improved multilingual support, and additional tools that help shop owners understand customers and improve sales without losing human control.

## Acknowledgments

This is a Building AI course project created by Sabbir Hussain. The RoseSell name, interface, screenshots, and project description belong to the project owner.

## Source code and copyright

This public repository is a project showcase and contains only this README. The RoseSell source code is maintained in a separate private repository. Copyright remains with the project owner, and no open-source license is granted by this README.
