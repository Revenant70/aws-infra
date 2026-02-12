## What I built

- Containerized Python Flask app with Docker
- Deployed on AWS EC2
- Proper security group configuration
- Auto-Restarts on crash or reboot
- Accessible publicly on port 80

## What I learned

- Security groups control inbound/outbound traffic at resource level
- .pem files require chmod 400 before SSH will accept them
- CIDR notation is shorthand for subnet masks (/24 = 255.255.255.0)

## In Progress

- [ ] VPC with public/private subnets
- [ ] Full Terraform infrastructure as code
- [ ] CI/CD pipeline with GitHub Actions
- [ ] Application Load Balancer
- [ ] RDS database

## Future Improvements

- [ ] HTTPS with SSL certificate
- [ ] Kubernetes orchestration
- [ ] Monitoring with CloudWatch
- [ ] Blue/green deployments
