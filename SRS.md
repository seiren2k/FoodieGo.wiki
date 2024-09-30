# 1. Introduction

## 1.1 Purpose
Our project “FoodieGo” aims to create a user-friendly and highly interactive web platform that connects users with restaurants or caterers, so that customers can order food online and have it delivered right to their door. We are committed to offering consumers an easy and reliable food ordering experience while providing them with a reasonably wide variety of food choices. With real-time tracking, smart logistics, and recommendations, we optimize the overall customer experience and support local restaurants to reach more customers and expand their services through delivery. The most important impact of this delivery service platform is making everyday food far more accessible and hassle-free.

## 1.2 Intended Audience
- **Consumers:** The primary audience for this platform is urban consumers who are looking for ease and speed along with choice in eating out.
- **Local restaurants:** The platform also targets easy-delivery restaurants & cafes planning to find new customers, grow their online activity, and raise sales by means of delivery.
- **Delivery Personnel:** The platform will also cater to gig economy workers, including delivery drivers, providing them with flexible earning opportunities.

## 1.3 Intended Use
The food delivery system is designed to provide users with a simple, user-friendly interface that allows them to effortlessly browse, order, and receive food from local restaurants. The primary users of the system will include customers looking to enjoy restaurant meals at home, restaurant owners managing orders, and delivery personnel fulfilling those orders. The system aims to streamline the food ordering process and improve the user experience with features that are intuitive and accessible.

### Key Functions for End Users
- **User Account Management:** Users will have the ability to create a new account, providing essential information such as name, email, phone number, and address. They will be able to securely log in and log out of their accounts.
- **Restaurant Listings:** The system will display a list of nearby restaurants based on the user's location. Users will also be able to search for any specific restaurant of their own choice.
- **Restaurant Menus:** Upon selecting a restaurant, users will be able to view the restaurant's menu, complete with descriptions, and prices of the available food items.
- **Order Customization:** Users can add or remove food items to and from their cart. They will be able to view the cart at any time to modify quantities or remove items before placing the order.
- **Placing Orders:** Once the cart is finalized, users can proceed to place an order by confirming the restaurant, delivery address, and payment method. They can also apply promotional codes or discounts at checkout, if available.
- **Order Cancellation:** Users will have the option to cancel their order within a specific time frame, depending on the restaurant's policies.
- **Payment Options:** The system will support multiple secure payment methods, including online payment or cash on delivery, ensuring convenience and flexibility for users.

## 1.4 Product Scope
The goal of this food delivery system is to provide a convenient platform that connects customers with local restaurants, enabling easy ordering and delivery of food. The product aims to simplify the ordering process, expand restaurant reach, and create a scalable solution that enhances user satisfaction while driving revenue growth.

### Benefits
- **Customer Convenience:** Users can easily order food from their favorite restaurants and have it delivered to their doorsteps.
- **Increased Restaurant Reach:** Restaurants gain access to a wider customer base, increasing their sales potential.
- **Revenue Growth:** The platform generates revenue through restaurant commissions, delivery fees, and premium services.

### Objectives
- **User-Friendly Interface:** Offer a simple, intuitive interface for browsing restaurants, placing orders, and tracking deliveries.
- **Operational Efficiency:** Automate key processes to reduce manual efforts for restaurants and delivery personnel.
- **Scalability:** Ensure the system can handle growth in users and transactions as the business expands.

### Alignment with Business Goals
- **Revenue Generation:** The platform supports business growth through increased order volumes and partnerships with restaurants.
- **Customer Retention:** Focus on delivering a seamless experience to encourage repeat usage and build brand loyalty.
- **Market Expansion:** Target a broad customer base, helping the business penetrate new markets and grow its footprint.

## 1.5 Risk Definitions
This section outlines the potential risks associated with the development, deployment, and operation of the food delivery system. Identifying these risks helps mitigate potential issues that could impact the success of the project.

### Technical Risks
- **System Scalability:** As the user base grows, there is a risk that the system may face performance issues or downtime if it is not designed to scale effectively.
- **Integration Failures:** The system depends on third-party services such as payment gateways and location-based APIs. Any failure in these integrations could prevent users from placing orders, making payments, or tracking deliveries.
- **Data Security Breaches:** Since the platform handles sensitive user information (e.g., payment details, personal addresses), there is a risk of data breaches if proper security measures (e.g., encryption, secure authentication) are not in place.

### Operational Risks
- **Order and Delivery Delays:** Inconsistent or delayed deliveries due to restaurant inefficiencies or delivery personnel issues could lead to user dissatisfaction and reduced platform trust.
- **Restaurant Partnership Management:** Miscommunications or discrepancies between the platform and restaurant partners regarding menu updates, pricing, or availability may result in incorrect orders or poor user experience.

### Financial Risks
- **Revenue Model Instability:** The platform’s revenue model, which relies on commissions and delivery fees, may be negatively impacted by rising competition, restaurants pulling out, or unanticipated operational costs.
- **High Customer Acquisition Costs:** A high cost to acquire new users due to aggressive marketing and promotions may strain the business financially, especially if customer retention rates are lower than expected.

### Legal and Compliance Risks
- **Regulatory Compliance:** The platform must adhere to local laws and regulations regarding food safety, delivery logistics, and data protection. Failure to comply may result in legal action, fines, or the suspension of services.

### User Adoption Risks
- **Low User Engagement:** If the platform fails to meet user expectations in terms of ease of use, variety of restaurant choices, or timely delivery, user adoption may be lower than anticipated, impacting overall platform growth.
- **Market Competition:** Strong competition from established food delivery platforms could limit the platform's ability to gain a significant market share.

### External Risks
- **Supply Chain Disruptions:** Any disruptions in the supply chain, such as restaurant closures or delivery personnel shortages, could impact the platform’s ability to fulfill orders.

# 2. Overall Description

## 2.1 User Classes and Characteristics
The platform targets two distinct user groups: customers and administrators. These groups interact with the system in different ways, each requiring specific features and functionality.

### Customers
- **Tech-Savvy:** Many customers are comfortable with mobile apps and online platforms, making navigation and order placement a familiar process.
- **Occasional Users:** Some users may only use the platform sporadically, requiring a straightforward interface that allows them to quickly browse, order, and pay without a steep learning curve.
- **Demand for Customization:** Customers often prefer to customize their orders, expecting flexible options for food selection, special instructions, and quantity adjustments.
- **Security-Conscious:** Given that payment involves financial transactions, users are cautious about sharing sensitive information and expect the platform to implement robust security measures.

### Administrators
- **Highly Skilled:** Admins are proficient with the system’s backend and understand how to manage food inventories, user data, and payments through a more complex administrative interface.
- **Task-Oriented:** Their primary focus is on updating menus, processing customer requests, monitoring orders, and ensuring that deliveries are timely and accurate.
- **Real-Time Responsiveness:** Admins must continuously monitor incoming orders and update the availability of menu items in real-time to ensure customers have accurate options when browsing.
- **Problem Solvers:** In addition to managing the platform, admins handle customer queries, order issues, and payment disputes, requiring good decision-making and problem-solving abilities.

## 2.2 User Needs
Understanding the needs of both user classes is essential for creating a functional and user-friendly platform. The needs of customers and administrators are distinct but interconnected, and the platform must cater to both effectively.

### Customer Needs
- **Simple and Quick Ordering:** Customers need a streamlined process for browsing food items, adding them to the cart, customizing their orders, and checking out.
- **Efficient Payment Process:** Users need a secure, fast, and reliable payment system with various payment options like debit/credit cards, mobile payments, and third-party payment gateways.
- **Order Tracking and Updates:** After placing an order, customers want real-time tracking of their food’s preparation and delivery status.
- **Account Management and Personalization:** Customers need access to account management features such as updating personal information, managing delivery addresses, viewing order history, and saving preferences for faster future orders.

### Administrator Needs
- **Real-Time Menu and Order Management:** Administrators require tools to update food items, change availability, and set pricing based on stock levels or daily specials.
- **User and Transaction Oversight:** Admins need the ability to view and manage customer profiles, including viewing order histories and addressing customer concerns.
- **Order Cancellation and Refunds:** As customer orders may occasionally require modifications or cancellations, administrators need tools that allow them to swiftly cancel orders or offer refunds when necessary.
- **System Monitoring and Performance:** Admins must ensure that the platform operates smoothly, particularly during peak order times.

## 2.3 Operating Environment
The platform will operate as a web-based application accessible from a variety of devices, including desktops, laptops, tablets, and mobile phones. The design of the platform ensures compatibility with modern web browsers like Google Chrome, Mozilla Firefox, Safari, and Microsoft Edge.

### Web Technology Stack
- **Server-Side:** PHP
- **Database:** MySQL
- **Front End:** HTML, CSS, and JavaScript

### Device and Platform Compatibility
- The platform is responsive and designed for mobile devices, tablets, and desktops.

### Security Features
- SSL encryption for secure data transmission, particularly during payment transactions.

## 2.4 Constraints
- **Cross-Platform Compatibility:** The system must support Android, iOS smartphones, tablets, and desktop browser solutions.
- **Third-Party Integration:** The system must integrate with payment, mapping, and other real-time services.
- **Scalability:** The system must accommodate at least 50 concurrent users and handle high loads during peak hours.
- **Compliance:** The system must comply with data privacy regulations, payment standards, and local food safety regulations.

## 2.5 Assumptions
- **User Access:** Users are expected to have a Wi-Fi or mobile data internet connection with adequate bandwidth.
- **Device Compatibility:** Users will access the application via compatible devices.
- **Vendor Participation:** Vendors are expected to align their inventory systems with the platform for constant updates.
- **User Familiarity:** Users are assumed to have basic knowledge of using mobile and web applications.
- **Payment Method Acceptance:** Users will have access to various payment methods.
- **Delivery Partner Availability:** The system is expected to have sufficient delivery partners available during peak and non-peak hours.

# 3. Requirements

## 3.1 Functional Requirements
- **Login:** Admins can log in using their Google credentials.
- **Order Food:** Users can browse and view available food items.
- **Cancel Food:** Users can cancel an ordered food item.
- **Add Food Item:** Admins can add new food items to the menu.
- **Delete Food Item:** Admins can delete unavailable food items.
- **Check Customer Profile:** Admins can view customer profiles and order statuses.
- **Payment:** Users can pay for their orders using linked payment methods.
- **Log Out:** Users can log out securely from their accounts.

## 3.2 Non-Functional Requirements
- **Performance Requirements:**
  - The system should handle up to 50 concurrent users without significant delays.
  - Page load times should not exceed 5 seconds under normal conditions.
  - Payments must process within 10 seconds on average.
- **Safety Requirements:**
  - Basic data validation and backup mechanisms should be in place.
- **Security Requirements:**
  - Sensitive data should be hashed and encrypted.
  - Admins should use two-factor authentication where feasible.
  - Sessions should expire after 30 minutes of inactivity.
- **Quality Requirements:**
  - The system should maintain 95% uptime.
  - User interfaces should be easy to navigate.
  - Error messages should guide users effectively.
