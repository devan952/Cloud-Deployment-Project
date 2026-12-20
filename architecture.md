
# Cloud Architecture – Web Application

## 1. Project Overview
This project designs a simple web application using cloud services. The architecture focuses on scalability, security, availability, and cost optimization.

## 2. Architecture Diagram

```text
          Users
            |
            v
      Internet Gateway
            |
            v
     Cloud Load Balancer
            |
            v
      Web Application
            |
            v
       Cloud Database
            |
            v
       Cloud Storage
```

## 3. Cloud Services Used

| Service | Purpose |
|---|---|
| Amazon EC2 | Hosts the web application |
| Amazon S3 | Stores images and static files |
| Amazon RDS | Manages the database |
| Elastic Load Balancing | Distributes incoming traffic |
| Amazon CloudWatch | Monitors application performance |

## 4. Why These Services?

- **Amazon EC2:** Provides virtual servers to run the application.
- **Amazon S3:** Offers secure and scalable file storage.
- **Amazon RDS:** Simplifies database management.
- **Elastic Load Balancing:** Distributes traffic across servers.
- **Amazon CloudWatch:** Monitors resources and application health.

## 5. Monthly Cost Estimation

| AWS Service | Estimated Monthly Cost |
|---|---:|
| Amazon EC2 | $8.00 |
| Amazon S3 | $1.00 |
| Amazon RDS | $15.00 |
| Load Balancer | $18.00 |
| CloudWatch | $2.00 |
| **Total** | **$44.00** |

Note: These are illustrative estimates, not live AWS quotes. Actual costs depend on region, usage, and configuration.

## 6. Security

- Use IAM roles and permissions.
- Enable HTTPS for secure communication.
- Configure security groups.
- Enable database backups.
- Monitor application activity.

## 7. Conclusion

This cloud architecture provides a simple, scalable, secure, and cost-effective solution for hosting a web application using AWS cloud services.
