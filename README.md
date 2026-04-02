# URL Shortener Microservices - Azure Edition

Enterprise-grade URL shortener built with microservices architecture on Azure, featuring zero-trust security, distributed tracing, and comprehensive monitoring.

## Architecture Overview

This solution implements a complete microservices architecture with:

- **3 Microservices**: URL Shortener, Redirect Service, Analytics Service
- **Azure Services**: AKS, SQL Database, Cosmos DB, Redis, Service Bus, API Management, Key Vault
- **Zero-Trust Security**: Network policies, managed identities, private endpoints
- **Observability**: OpenTelemetry, Application Insights, .NET Aspire Dashboard
- **CI/CD**: Azure DevOps pipelines with automated testing and deployment
- **Infrastructure as Code**: Bicep templates for all Azure resources

## Repository Structure

```
.
├── Design/                          # Architecture documentation
│   ├── HLD/                         # High-Level Design documents
│   └── LLD/                         # Low-Level Design documents
├── src/                             # Source code
│   ├── UrlShortener/                # URL creation and management
│   ├── RedirectService/             # High-performance redirect service
│   ├── AnalyticsService/            # Click tracking and analytics
│   ├── ApiGateway/                  # API Management configurations
│   └── Shared/                      # Shared libraries
├── infrastructure/                  # Infrastructure as Code
│   ├── bicep/                       # Azure Bicep templates
│   │   ├── main.bicep              # Main deployment template
│   │   └── modules/                # Resource-specific modules
│   └── kubernetes/                  # Kubernetes manifests
├── pipelines/                       # Azure DevOps CI/CD pipelines
│   ├── UrlShortener/
│   ├── RedirectService/
│   └── AnalyticsService/
├── tests/                           # Test projects
└── AspireHost.AppHost/             # .NET Aspire orchestration

```

## Design Patterns

- **API Gateway Pattern**: Centralized entry point with Azure API Management
- **Database per Service**: Independent data stores for each service
- **Event-Driven Architecture**: Async messaging via Azure Service Bus
- **CQRS**: Separate read/write operations
- **Circuit Breaker**: Fault tolerance with Polly
- **Retry Pattern**: Transient fault handling
- **Service Discovery**: Kubernetes DNS-based discovery
- **Strangler Fig**: Gradual modernization support

## Technology Stack

### Backend
- .NET 8.0
- ASP.NET Core Web API / Minimal APIs
- Entity Framework Core
- Polly for resilience

### Azure Services
- **Compute**: Azure Kubernetes Service (AKS)
- **Data**: Azure SQL Database, Cosmos DB, Redis Cache
- **Messaging**: Azure Service Bus
- **Security**: Azure Key Vault, Azure AD, Managed Identities
- **Networking**: Azure Front Door, API Management, Private Link
- **Observability**: Application Insights, Log Analytics
- **DevOps**: Azure DevOps, Container Registry

### Observability
- OpenTelemetry
- Serilog for structured logging
- Application Insights
- .NET Aspire Dashboard (local development)

## Prerequisites

- .NET 8.0 SDK
- Docker Desktop
- Azure CLI
- kubectl
- Azure subscription
- Azure DevOps account

## Local Development with .NET Aspire

.NET Aspire provides an excellent local development experience with service orchestration and a unified dashboard.

### Setup

```bash
cd AspireHost.AppHost
dotnet run
```

This will:
- Start all three microservices
- Provision local Redis and SQL Server containers
- Open the Aspire Dashboard at https://localhost:15888
- Enable distributed tracing visualization

### Aspire Dashboard Features

- View all running services
- Monitor logs in real-time
- Trace requests across services
- View metrics and health status
- Test service endpoints

## Deployment

### 1. Deploy Infrastructure

```bash
cd infrastructure/bicep

az login
az account set --subscription "your-subscription-id"

az deployment sub create \
  --location eastus \
  --template-file main.bicep \
  --parameters environment=prod
```

### 2. Configure Azure DevOps

1. Create a new project in Azure DevOps
2. Import this repository
3. Create service connections:
   - Azure Resource Manager connection
   - Azure Container Registry connection
   - Kubernetes service connection
4. Create pipeline from `pipelines/UrlShortener/azure-pipelines.yml`
5. Repeat for other services

### 3. Deploy Services

Push to `main` branch to trigger production deployment:

```bash
git push origin main
```

## Zero-Trust Security

### Network Security
- All services deployed in private subnets
- Network policies restrict pod-to-pod communication
- Azure Front Door with WAF
- Private endpoints for Azure services

### Identity & Access
- Managed Identities for all services
- Azure AD integration for authentication
- RBAC at all levels
- No hardcoded credentials

### Data Security
- Encryption at rest (TDE for SQL, default for Cosmos)
- Encryption in transit (TLS 1.3)
- Secrets stored in Key Vault
- Data classification and retention policies

## Monitoring & Observability

### Distributed Tracing
- Correlation IDs for request tracking
- OpenTelemetry instrumentation
- End-to-end trace visualization in Application Insights

### Logging
- Structured logging with Serilog
- Centralized in Log Analytics
- Real-time log streaming

### Metrics
- Custom business metrics
- Infrastructure metrics
- Auto-scaling based on metrics

### Alerts
- High error rate
- Performance degradation
- Resource utilization
- Security events

## API Documentation

### URL Shortener API

```
POST /api/v1/urls
GET /api/v1/urls/{shortCode}
PUT /api/v1/urls/{shortCode}
DELETE /api/v1/urls/{shortCode}
GET /api/v1/urls
```

### Redirect API

```
GET /{shortCode}
```

### Analytics API

```
GET /api/v1/analytics/{shortCode}?period=7d
GET /api/v1/analytics/dashboard
```

## Performance

- **Response Time**: < 200ms (P95)
- **Throughput**: 10,000 requests/second
- **Availability**: 99.95% SLA
- **Cache Hit Ratio**: > 80%

## Scaling

### Horizontal Scaling
- HPA configured for all services
- Scale based on CPU, memory, and custom metrics
- Min replicas: 3 (URL Shortener), 5 (Redirect), 2 (Analytics)
- Max replicas: 10, 50, 10 respectively

### Database Scaling
- SQL Database with read replicas
- Cosmos DB with provisioned throughput
- Redis cluster for distributed caching

## Cost Optimization

- Resource tagging for cost allocation
- Auto-scaling to match demand
- Reserved instances for baseline capacity
- Azure Cost Management integration

## Testing

### Unit Tests
```bash
dotnet test tests/UrlShortener.Tests/
```

### Integration Tests
```bash
dotnet test tests/Integration.Tests/
```

### Load Testing
```bash
cd tests/LoadTests
k6 run load-test.js
```

## Contributing

1. Create a feature branch
2. Make changes
3. Run tests
4. Submit pull request
5. CI pipeline validates changes
6. Deploy to dev environment
7. Manual approval for production

## Troubleshooting

### Check service health
```bash
kubectl get pods -n production
kubectl logs <pod-name> -n production
```

### View Application Insights
Navigate to Azure Portal → Application Insights → Failures/Performance

### Access Kubernetes Dashboard
```bash
az aks browse --resource-group url-shortener-prod-rg --name url-shortener-prod-aks
```

## License

MIT License

## Support

For issues and questions, please open a GitHub issue or contact the development team.

## Architecture Diagrams

See `Design/HLD/Architecture-Overview.md` for detailed architecture diagrams and design decisions.

## Security

Please report security vulnerabilities to security@example.com
