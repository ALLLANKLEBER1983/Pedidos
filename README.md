Readme - Sistema De Pedidos (java + Rabbit Mq)
📦 Order System — Java + RabbitMQ

A simple and scalable order processing system built in Java, using RabbitMQ for asynchronous communication and event-driven flow.

This README is based on and aligned with the repository:

GitHub: https://github.com/ALLLANKLEBER1983/Pedidos

🎯 Overview

This project demonstrates a distributed order processing architecture, where services communicate through RabbitMQ instead of synchronous REST calls. This approach makes the system more resilient, scalable, and loosely coupled.

The workflow includes:

Receiving an order

Publishing an order.created event

Processing payment and inventory asynchronously

Sending order status updates and notifications

🧩 Architecture
[Client] -> HTTP -> [Order Service]
                          |
                          v (publish)
                  [RabbitMQ Exchange]
                     /       |       \
                    v        v        v
       [Payment Service] [Inventory Service] [Notification Service]
                     \       |       /
                      v      v      v
                  [Order Status Update]
🚀 Technologies Used
Technology	Purpose
Java 17+	Language core
Spring Boot	Web + AMQP integration
RabbitMQ	Message broker
Maven	Build tool
Docker	Environment setup (optional)
✨ Key Concepts

Event-Driven Architecture (EDO)

Asynchronous Message Processing

Idempotent Consumers to avoid double processing

Dead Letter Queue (DLQ) for retry strategy

Loose coupling between microservices

📁 Suggested Project Structure
Pedidos/
├── order-service/
├── payment-service/
├── inventory-service/
├── notification-service/
├── docker-compose.yml
└── README.md
🛠️ Local Setup
1. Start RabbitMQ using Docker
docker-compose up -d

RabbitMQ UI Dashboard: http://localhost:15672

2. Configure Spring Boot
spring:
  rabbitmq:
    host: localhost
    port: 5672
    username: user
    password: password
3. Run Each Service
mvn spring-boot:run
🔌 Example RabbitMQ Configuration (Java)
@Configuration
public class RabbitConfig {


    public static final String ORDER_EXCHANGE = "orders.exchange";
    public static final String ORDER_CREATED_QUEUE = "orders.created.queue";


    @Bean
    Exchange orderExchange() {
        return ExchangeBuilder.topicExchange(ORDER_EXCHANGE).durable(true).build();
    }


    @Bean
    Queue orderCreatedQueue() {
        return QueueBuilder.durable(ORDER_CREATED_QUEUE).build();
    }


    @Bean
    Binding bindOrderCreated(Queue orderCreatedQueue, Exchange orderExchange) {
        return BindingBuilder.bind(orderCreatedQueue).to(orderExchange).with("order.created").noargs();
    }
}
📨 Publishing Events (Order Service)
@Service
public class OrderPublisher {


    private final AmqpTemplate amqpTemplate;


    public OrderPublisher(AmqpTemplate amqpTemplate) {
        this.amqpTemplate = amqpTemplate;
    }


    public void publishOrderCreated(Order order) {
        amqpTemplate.convertAndSend("orders.exchange", "order.created", order);
    }
}
🧾 Consuming Events (Payment Service)
@Component
public class PaymentConsumer {


    @RabbitListener(queues = "orders.created.queue")
    public void handleOrderCreated(Order order) {
        // process payment here
        // publish success or failure event afterwards
    }
}
🧪 Testing

Unit testing of message publishing and consumption

Integration testing using Testcontainers (recommended)

📦 Deployment Notes

Scale services independently according to message load

Monitor RabbitMQ queue sizes and worker throughput

Use DLQ for error handling and retries

📝 License

This project is open-source and free to modify.

If you'd like, I can now: ✅ Generate English commit messages style guide ✅ Create API Swagger documentation section ✅ Produce diagram PNG for README
