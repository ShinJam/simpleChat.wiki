# ✔️ Frontend
```
VITE_API_URL={API_URL}
```

# ✔️ Backend
```
# Stage status to start server:
#   - "dev", for start server without graceful shutdown
#   - "prod", for start server with graceful shutdown
STAGE_STATUS=staging

# Server settings:
SERVER_READ_TIMEOUT=60
SERVER_URL=0.0.0.0:80

# JWT settings:
JWT_REFRESH_KEY=refresh
JWT_REFRESH_KEY_EXPIRE_HOURS_COUNT=720
JWT_SECRET_KEY=secret
JWT_SECRET_KEY_EXPIRE_MINUTES_COUNT=15

# Database settings:
# Postgres
DATABASE_URL=postgres://{DB_USER}:{DB_PASSWORD}@{DB_HOST}/{DB_NAME}?sslmode=disable

# Redis settings:
REDIS_DB_NUMBER=0
REDIS_URL={REDIS_HOST}
```
# ✔️ Terraform
```
environment = "staging"
# provider
#account = ""
region = "ap-northeast-2"
# vpc
cidr             = "10.0.0.0/16"
azs              = ["ap-northeast-2c", "ap-northeast-2b"]
private_subnets  = ["10.0.3.0/24", "10.0.4.0/24"]
public_subnets   = ["10.0.1.0/24", "10.0.2.0/24"]
database_subnets = ["10.0.5.0/24", "10.0.6.0/24"]
# ec2
ami_id                = "ami-0f66bf23ed74d9284"
jenkins_instance_type = "t2.small"
server_instance_type  = "t2.micro"
# RDS
engine_version      = "14.1"
instance_class      = "db.t3.micro"
apply_immediately   = true
database_name       = ""
username            = ""
password            = ""
deletion_protection = false
# Redis
redis_engine_version = "6.x"
redis_family         = "redis6.x"
redis_instance_type  = "cache.t2.micro"
# eks
eks_cluster_name = "kuve-cluster"
eks_instance_type         = "t3.small"
eks_node_min_size         = "2"
eks_node_max_size         = "4"
eks_desired_node_capacity = "2"
```