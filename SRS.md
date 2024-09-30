## 1. Introduction
### 1.1 Purpose
Our project “FoodieGo” aims to create a user-friendly and highly interactive web platform that connects users with restaurants or caterers, so that customers can order food online and have it delivered right to their door. We are committed to offering consumers an easy and reliable food ordering experience while providing them with a reasonably wide variety of food choices. With real-time tracking, smart logistics, and recommendations, we optimize the overall customer experience and support local restaurants to reach more customers and expand their services through delivery. The most important impact of this delivery service platform is making everyday food far more accessible and hassle-free.

### 1.2 Intended Audience
- **Consumers**: Urban consumers looking for ease and speed along with a variety of eating-out choices.
- **Local Restaurants**: Easy-delivery restaurants & cafes planning to grow their online activity and sales via delivery.
- **Delivery Personnel**: Gig workers, including delivery drivers, seeking flexible earning opportunities.

### 1.3 Intended Use
The food delivery system is designed to provide users with a simple, user-friendly interface for browsing, ordering, and receiving food from local restaurants. The primary users include customers, restaurant owners, and delivery personnel, with the system designed to streamline the food ordering process.

#### Key Functions for End Users:
- **User Account Management**: Create accounts, securely log in/out.
- **Restaurant Listings**: Browse restaurants based on location.
- **Restaurant Menus**: View menus with descriptions and prices.
- **Order Customization**: Modify cart items before placing an order.
- **Placing Orders**: Confirm orders and apply promotional codes.
- **Order Cancellation**: Cancel orders within a specific timeframe.
- **Payment Options**: Support for multiple payment methods.

### 1.4 Product Scope
The platform connects customers with local restaurants for easy ordering and delivery of food.

#### Benefits:
- **Customer Convenience**: Order food and have it delivered.
- **Increased Restaurant Reach**: Access a wider customer base.
- **Revenue Growth**: Generate revenue through commissions, delivery fees, and premium services.

#### Objectives:
- **User-Friendly Interface**: Simple interface for users.
- **Operational Efficiency**: Automate key processes.
- **Scalability**: Handle growth in users and transactions.

### 1.5 Risk Definitions
#### Technical Risks:
- **System Scalability**: Risk of performance issues as the user base grows.
- **Integration Failures**: Third-party failures (e.g., payment gateways).
- **Data Security Breaches**: Risk of breaches without proper security measures.

#### Operational Risks:
- **Order and Delivery Delays**: Due to restaurant inefficiencies or personnel issues.
- **Restaurant Partnership Management**: Miscommunications may lead to incorrect orders.

#### Financial Risks:
- **Revenue Model Instability**: Impact of competition and rising costs.
- **High Customer Acquisition Costs**: Strain due to aggressive marketing.

#### Legal and Compliance Risks:
- **Regulatory Compliance**: Adherence to food safety and data protection laws.

#### User Adoption Risks:
- **Low User Engagement**: Failure to meet user expectations.
- **Market Competition**: Limitation due to competition.

#### External Risks:
- **Supply Chain Disruptions**: Restaurant closures or delivery personnel shortages.

## 2. Overall Description
### 2.1 User Classes and Characteristics
- **Customers**: Order food, expect fast and convenient experiences.
- **Administrators**: Oversee day-to-day operations, update menus, manage orders.

### 2.2 User Needs
#### Customer Needs:
- **Simple Ordering**: Easy browsing and order placement.
- **Efficient Payment**: Secure and quick payment process.
- **Order Tracking**: Real-time updates on food preparation and delivery.
- **Account Management**: Manage account details and order history.

#### Administrator Needs:
- **Menu Management**: Update food items, change availability.
- **Order Management**: Process and monitor customer orders.
- **User and Transaction Oversight**: Manage customer profiles and payments.

### 2.3 Operating Environment
The platform operates as a web-based application, compatible with desktops, laptops, tablets, and mobile phones. It uses a PHP backend and MySQL database, and it is designed to be scalable and efficient.

### 2.4 Constraints
- **Cross-Platform Compatibility**: Supports Android, iOS, and web browsers.
- **Third-Party Integration**: Connect with payment and mapping services.
- **Scalability**: Handle up to 50 concurrent users.
- **Compliance**: Adhere to data privacy and payment compliance standards.

### 2.5 Assumptions
- Users have a stable internet connection.
- The platform will be compatible with modern devices and browsers.
- Vendors will integrate their inventory systems with the platform.

## 3. Requirements

### 3.1 Functional Requirements
#### Login
- **Priority**: High
- **Estimate**: 1 week
- **User Story**: As an admin, I want to log into my account using my Google credentials.
- **Acceptance Criteria**: The system should redirect to Google login and verify credentials via the Google API.

#### Order Food
- **Priority**: Medium
- **Estimate**: 1 week
- **User Story**: As a user, I want to browse and view available food items.
- **Acceptance Criteria**: The system should display food items matching the search criteria.

#### Cancel Food
- **Priority**: Medium
- **Estimate**: 1 week
- **User Story**: As a user, I want to cancel a food item after ordering.
- **Acceptance Criteria**: The system should cancel the order and show a confirmation.

#### Add Food Item
- **Priority**: High
- **Estimate**: 1 week
- **User Story**: As an admin, I want to add a new food item to the menu.
- **Acceptance Criteria**: The system should update the menu and display the new item.

#### Delete Food Item
- **Priority**: High
- **Estimate**: 1 week
- **User Story**: As an admin, I want to delete a food item from the menu.
- **Acceptance Criteria**: The system should remove the food item from the menu.

#### Check Customer Profile
- **Priority**: Medium
- **Estimate**: 1 week
- **User Story**: As an admin, I want to check the status of a customer’s order.
- **Acceptance Criteria**: The system should display the customer’s profile and order status.

#### Payment
- **Priority**: High
- **Estimate**: 1 week
- **User Story**: As a user, I want to pay for my order.
- **Acceptance Criteria**: The system should process the payment and show a success message.

#### Log out
- **Priority**: High
- **Estimate**: 1 week
- **User Story**: As a user, I want to log out securely.
- **Acceptance Criteria**: The system should log the user out and show a confirmation message.

### 3.2 Non-Functional Requirements
#### Performance Requirements:
- Handle up to 50 concurrent users.
- Page load times should not exceed 5 seconds.
- Payments processed within 10 seconds.
- Database queries should return results within 5 seconds.

#### Safety Requirements:
- Include basic data validation checks.
- Back up user inputs periodically.
- Provide simple error recovery options.

#### Security Requirements:
- Sensitive data should be hashed and salted.
- Two-factor authentication for admin accounts.
- User sessions expire after 30 minutes of inactivity.
- Secure payment data handling, adhering to industry standards.

#### Quality Requirements:
- Maintain 95% uptime.
- Ensure a simple and easy-to-navigate user interface.
- Design for future updates, with sufficient documentation.
