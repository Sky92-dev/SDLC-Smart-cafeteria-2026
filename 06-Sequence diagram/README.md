# Sequence Diagrams - Food Ordering System

This document brings together the sequence diagrams for a food ordering system. Each diagram shows how users (customers and vendors), the frontend, controllers, services, the database, and external systems interact in a specific use case.

## Architecture Overview

The system follows an architecture inspired by **.NET MVC**, with responsibilities separated into layers:

- **Frontend (View):** Displays information, collects user input, and sends requests through HTTP APIs such as `GET` and `POST`.
- **Controllers:** Receive requests, perform basic context and authorization checks, call services, and return HTTP responses such as `200 OK`, `201 Created`, or `400 Bad Request`.
- **Services (Business Logic):** Apply business rules, validate data, and coordinate work between system components.
- **Database:** Stores and retrieves data such as menus, orders, payments, and pickup time slots.
- **External Services / Background Jobs:** Integrate with the payment gateway and notification service, and run scheduled work such as payment timeout checks where required.

The diagrams show `Controllers` and `Services` as separate components to make their responsibilities clear. This design extends the traditional MVC pattern with a service layer.

## Diagrams in This Collection

1. [01-Customer Order Menu.pdf](./01-Customer%20Order%20Menu.pdf) - The customer selects a store and menu items, views items that are available, adds items to the cart, adjusts quantities or notes, chooses a pickup time slot, and confirms the order. The system validates the selected items and slot capacity before creating the order and payment record. Validation failures are returned to the customer.
2. [02-Customer Payment.pdf](./02-Customer%20Payment.pdf) - The system displays a QR code for payment and receives a webhook from the payment gateway. It verifies the signature and amount before updating the payment and order statuses and sending notifications. The customer polls the order status, while a timeout job cancels unpaid orders after the payment deadline and releases the reserved slot capacity.
3. [03-Vendor received menu.pdf](./03-Vendor%20received%20menu.pdf) - The vendor receives and manages incoming orders, updates their status as food is prepared, and notifies the customer when the status changes. The diagram covers order validation and confirmation, rejection or handling cases where a menu item or capacity is unavailable, and completing the order.
4. [04-Vendor Add menu.pdf](./04-Vendor%20Add%20menu.pdf) - The vendor opens menu management, loads the existing menu list, opens the add-menu form, submits menu information, and validates it. When the data is valid, the system saves the new menu item and returns `201 Created`; otherwise, it returns validation errors.

## How to Read the Diagrams

- Read messages from top to bottom in chronological order.
- A lifeline represents a user or system component participating in the interaction.
- Solid arrows represent calls or requests; dashed arrows represent responses.
- `alt` frames show conditional branches, such as success/failure or valid/invalid input.
- `opt` frames show optional steps that occur only when a user chooses them.
- `loop` frames show repeated actions, such as selecting multiple menu items or polling an order status.
- `par` frames show activities that can run in parallel.
- SQL notes illustrate database reads or updates associated with the flow.

## Overall Workflow

1. The customer selects menu items and a pickup time slot. The system validates the request and creates the order.
2. The system creates a payment record, displays a QR code, and sets a payment expiration time.
3. The payment gateway sends the result through a webhook. After validating it, the system confirms the order and sends notifications.
4. The vendor receives the order and updates its status while preparing it, until the order is completed.
5. The vendor can add menu items through menu management so they can be made available to customers.

## Notes

- Endpoint names, DTOs, statuses, and SQL statements in the diagrams are design examples that explain the intended interactions; they do not necessarily represent an implemented system.
- Payment should be confirmed using a webhook whose authenticity has been verified with the gateway. The system should not rely solely on a result shown in the customer's browser.
- The server should verify vendor permissions and the `storeId` scope whenever it reads or modifies store data.
