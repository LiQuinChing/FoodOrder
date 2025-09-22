A cloud-native food ordering and delivery platform designed with a microservices architecture.
The system separates responsibilities into independent services for restaurant management, order handling, delivery coordination, payments, and notifications, all communicating via RESTful APIs.

Key features include:

🛒 Customer Web Client – browse restaurants, place and track orders in real time.

🍴 Restaurant Management Service – add/update menus, manage orders, set availability.

🚚 Delivery Management Service – automatic assignment of drivers based on location & availability, live delivery tracking.

💳 Payment Integration – secure online transactions through third-party payment gateways.

📩 Notification Service – SMS/email confirmations and delivery updates for customers and drivers.

🔐 Authentication & Roles – role-based access for customers, restaurants, and delivery personnel.

🐳 Microservices Orchestration – Docker + Kubernetes for containerization, scalability, and deployment.

This project demonstrates how a modern food delivery system can be built by decoupling functionality into modular services, ensuring scalability, fault-isolation, and ease of maintenance.

