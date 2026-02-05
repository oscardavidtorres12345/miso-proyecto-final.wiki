# Definición de Frameworks y Ambientes

## 1. Framework para Pruebas

**Framework seleccionado**: Playwright

- Testing E2E cross-browser (Chrome, Firefox, Safari)
- Soporte para web y mobile web
- Auto-waiting y retry automático
- Screenshots y videos de fallos

---

## 2. Framework para Componente Web

**Framework seleccionado**: React 18+ con TypeScript

### Stack Principal
- UI Framework: React 18.2+
- Lenguaje: TypeScript 5+
- State Management: Redux Toolkit
- UI Components: Material-UI (MUI) v5
- Routing: React Router v6
- HTTP Client: Axios + React Query

### Testing
- Framework: Jest + React Testing Library
- Cobertura mínima: 70% para componentes críticos

### Internacionalización
- Librería: react-i18next
- Idiomas soportados: Español, Inglés, Portugués

---

## 3. Framework para Componente Móvil

**Framework seleccionado**: React Native con TypeScript

### Stack Principal
- Framework: React Native 0.73+
- Lenguaje: TypeScript 5+
- State Management: Redux Toolkit
- Navigation: React Navigation v6
- UI Components: React Native Paper

### Testing
- Framework: Jest + React Native Testing Library
- Cobertura mínima: 70% para flujos críticos

### Internacionalización
- Librería: react-i18next + react-native-localize
- Idiomas soportados: Español, Inglés, Portugués
- Detección automática del idioma del dispositivo

---

## 4. Ambiente Cloud para Backend

**Proveedor Cloud**: AWS (Amazon Web Services)

### Servicios AWS
- **Compute**: Amazon ECS con Fargate (contenedores serverless)
- **Base de Datos**: Amazon RDS PostgreSQL 15 (Multi-AZ)
- **Cache**: Amazon ElastiCache for Redis
- **Mensajería**: Amazon MSK (Kafka)
- **Storage**: Amazon S3
- **Networking**: Application Load Balancer + CloudFront
- **Security**: AWS Secrets Manager + WAF
- **Monitoring**: CloudWatch + X-Ray

### Herramientas para Testing

#### Testing Backend
- Framework: pytest
- Coverage: pytest-cov
- Mocking: pytest-mock
- Cobertura mínima: 70%

#### Testing de Estrés/Carga
- Herramienta: Locust
- Objetivo: Validar 800 TPM en picos
- Métricas: Latencia, throughput, tasa de error

#### CI/CD
- Plataforma: GitHub Actions
- Pipeline: lint → test → build → deploy
- Deployment: Blue-green para zero downtime

### Ambientes
1. **Development**: Local con Docker Compose
2. **Staging**: AWS (réplica de producción)
3. **Production**: AWS (Multi-AZ, auto-scaling)

---

**Responsable**: Equipo 10 - TravelHub  
**Fecha**: Febrero 4, 2026