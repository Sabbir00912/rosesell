# RoseSell

Building AI course project

## Summary

RoseSell is an AI sales and support assistant for F-commerce and e-commerce shops. It unifies Messenger, WhatsApp, Instagram, and website chat, answers from shop data, collects orders, verifies payments, and syncs confirmed orders to Google Sheets.

## Background

Online shops receive customer messages on several platforms. Owners repeatedly answer product questions, collect order details, verify payments, and record confirmed orders. Manual work is slow, and delayed replies can cause lost sales.

I created RoseSell to bring customer conversations, orders, payments, and shop knowledge into one dashboard. The assistant replies in the customer's language and hands the conversation to a moderator when human help is needed.

## How is it used?

A shop owner connects Messenger, WhatsApp, Instagram, or a website chat widget, adds products and business knowledge, and connects their own AI provider. Customers chat through the platforms they already use.

The owner can monitor conversations, reply personally, pause automation, manage orders and payments, and review confirmed orders. If the owner takes over, the AI stays silent until automation is resumed.

[Open the live demo](https://rosesell-demo.netlify.app)

![RoseSell dashboard](https://rosesell-demo.netlify.app/marketing/dashboard.png)

![RoseSell inbox](https://rosesell-demo.netlify.app/marketing/inbox.png)

![RoseSell products](https://rosesell-demo.netlify.app/marketing/products.png)

![RoseSell orders](https://rosesell-demo.netlify.app/marketing/orders.png)

![RoseSell payments](https://rosesell-demo.netlify.app/marketing/payments.png)

![RoseSell settings](https://rosesell-demo.netlify.app/marketing/settings.png)

## Data sources and AI methods

RoseSell uses each shop's product catalogue, prices, business information, customer conversations, orders, and payment claims. The shop owner provides their own AI API key and can use Gemini, OpenAI, OpenRouter, or a custom OpenAI-compatible provider.

The system combines structured shop data and business knowledge with a large language model to generate replies. Rule-based safeguards control order collection, payment verification, human takeover, and moderator handover.

## Challenges

The assistant must not invent products, prices, or policies. It must protect shop and customer data, recognize when a human moderator is needed, and never ask for sensitive payment information such as a PIN or OTP.

RoseSell uses shop-specific knowledge, permission checks, encrypted provider secrets, payment verification by sender number and TrxID, and human takeover controls to reduce these risks.

## What next?

RoseSell can grow with better analytics, more commerce integrations, improved multilingual support, and tools that help shop owners understand customers and improve sales while keeping human control.

## Acknowledgments

This project was created by Sabbir Hussain for the Building AI course. The RoseSell name, interface, screenshots, and project description belong to the project owner. The public repository contains only this README; the source code remains private and no open-source license is granted.
