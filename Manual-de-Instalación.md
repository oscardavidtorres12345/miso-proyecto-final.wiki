# Manual de Instalación — TravelHub

## 1. Requisitos previos

> **Sistema operativo:** Los comandos de este manual están escritos para **macOS/Linux**. En Windows se recomienda usar [WSL2](https://learn.microsoft.com/es-es/windows/wsl/install) o Git Bash para ejecutarlos correctamente.

| Componente | Versión mínima | Cómo instalar (macOS) |
|---|---|---|
| Docker & Docker Compose | 24.x | `brew install docker` o Docker Desktop |
| Node.js | 22 LTS | `brew install node@22` |
| Python | 3.11+ | `brew install python@3.11` |
| JDK | 17 | `brew install openjdk@17` |
| Android SDK (solo APK) | API 36 | Android Studio → SDK Manager |
| Stripe CLI (solo pagos) | latest | `brew install stripe/stripe-cli/stripe` |
| Git | 2.x | `brew install git` |

---

## 2. Stack local con Docker

Desde la **raíz del repo**:

```bash
# 1. Clonar y entrar
git clone https://github.com/oscardavidtorres12345/miso-proyecto-final.git
cd miso-proyecto-final

# 2. Crear el archivo firebase-service-account.json (REQUERIDO para booking-service)
# Ver sección 2.1 abajo antes de continuar.

# 3. Levantar TODO el sistema
docker compose up --build
```

### 2.1 Firebase Service Account (obligatorio para booking-service)

El `booking-service` requiere un archivo `firebase-service-account.json` en la **raíz del repositorio** para enviar notificaciones push. Sin este archivo Docker Compose falla al iniciar.

**Opción A — Usar un archivo de prueba (sin notificaciones reales):**

```bash
cat > firebase-service-account.json << 'EOF'
{
  "type": "service_account",
  "project_id": "travelhub-push-demo",
  "private_key_id": "placeholder",
  "private_key": "-----BEGIN RSA PRIVATE KEY-----\nMIIEowIBAAKCAQEA0Z3VS5JJcds3xHn/ygWep4mSq9n9PXGNBBzBJG3GLCo=\n-----END RSA PRIVATE KEY-----\n",
  "client_email": "firebase-adminsdk@travelhub-push-demo.iam.gserviceaccount.com",
  "client_id": "000000000000000000000",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token"
}
EOF
```

> Con este archivo placeholder el servicio arranca pero las notificaciones push **no se envían**. Para notificaciones reales se necesita una cuenta de Firebase real.

**Opción B — Credenciales reales de Firebase:**

1. Ir a [Firebase Console](https://console.firebase.google.com) → Proyecto → Configuración → Cuentas de servicio
2. Click en **"Generar nueva clave privada"**
3. Guardar el archivo como `firebase-service-account.json` en la raíz del repo

### 2.2 URLs de los servicios

| Servicio | URL local | Notas |
|---|---|---|
| **web-app** | http://localhost:3000 | Interfaz web principal |
| identity-service | http://localhost:8001/docs | API docs (Swagger) |
| search-service | http://localhost:8002/docs | API docs (Swagger) |
| booking-service | http://localhost:8004/docs | API docs (Swagger) |
| payment-service | http://localhost:8005/docs | API docs (Swagger) |
| inventory-service | http://localhost:8006/docs | API docs (Swagger) |
| **Mailpit** (emails) | http://localhost:8025 | Bandeja de emails de prueba |
| Redis | localhost:6380 | Cache (conectar con redis-cli) |

Para **bajar** todo:

```bash
docker compose down -v   # -v borra los volúmenes (DBs)
```

### 2.3 Verificar que el stack funciona (smoke test)

```bash
# Esperar ~60 segundos a que todos los servicios inicien, luego:
curl -s http://localhost:8001/docs | grep -q "TravelHub" && echo "✅ identity-service OK" || echo "❌ identity-service FAIL"
curl -s http://localhost:8002/docs | grep -q "TravelHub" && echo "✅ search-service OK"   || echo "❌ search-service FAIL"
curl -s http://localhost:8004/docs | grep -q "TravelHub" && echo "✅ booking-service OK"  || echo "❌ booking-service FAIL"
curl -s http://localhost:8005/health | grep -q "ok"      && echo "✅ payment-service OK"  || echo "❌ payment-service FAIL"
curl -s http://localhost:3000       | grep -q "TravelHub" && echo "✅ web-app OK"         || echo "❌ web-app FAIL"
```

---

## 3. Despliegue en AWS con Terraform

> **ℹ️ Nota sobre otros proveedores de nube:**
> La arquitectura está definida con Terraform usando el **provider de AWS**. Si se desea desplegar en **Azure, GCP u otro proveedor**, es necesario ajustar los módulos dentro de `infrastructure/terraform/modules/` (por ejemplo, cambiar `aws_vpc` por `azurerm_virtual_network`, `aws_eks` por `google_container_cluster`, etc.) y actualizar los providers en `infrastructure/terraform/environments/dev/main.tf`. El resto de la lógica (Helm, Docker, CI/CD) permanece igual.

### 3.1 Requisitos

| Componente | Versión / Cómo instalar |
|---|---|
| Terraform CLI | 1.7+ — `brew install terraform` |
| AWS CLI | 2.x — `brew install awscli` |
| Cuenta AWS | con IAM user/role que tenga permisos de `AdministratorAccess` |

Configure las credenciales:

```bash
aws configure
# AWS Access Key ID:     AKIA...
# AWS Secret Access Key: xxxx
# Default region:        us-east-1
```

### 3.2 Estructura de Terraform

```
infrastructure/terraform/
├── environments/
│   └── dev/          # Variables y main.tf del ambiente
├── modules/
│   ├── eks/          # Cluster Kubernetes (EKS)
│   ├── vpc/          # Redes, subnets, NAT, IGW
│   ├── rds/          # PostgreSQL multi-tenant
│   ├── elasticache/  # Redis
│   ├── cdn/          # CloudFront
│   ├── waf/          # Firewall de aplicación web
│   ├── sqs/          # Colas de mensajes
│   └── karpenter/    # Auto-scaling de nodos EKS
```

### 3.3 Pasos de despliegue

```bash
cd infrastructure/terraform/environments/dev

# 1. Inicializar providers y módulos
terraform init

# 2. Ver el plan de recursos a crear
terraform plan

# 3. Aplicar (tarda ~25-30 min la primera vez)
terraform apply --auto-approve
```

Recursos que se crean:

| Recurso AWS | Descripción |
|---|---|
| **VPC + Subnets** | 2 AZs, públicas + privadas, NAT Gateway, Internet Gateway |
| **EKS** | Cluster Kubernetes `travelhub-dev` + node group managed (t3.small) |
| **RDS PostgreSQL** | Instancia `db.t3.micro` + 6 bases de datos (multi-tenant) |
| **ElastiCache Redis** | Cluster Redis para caché de búsqueda |
| **CloudFront** | CDN con WAF (protección SQLi, XSS, rate limiting) |
| **ECR** | 6 repositorios Docker (uno por microservicio) |
| **SQS** | Colas para eventos de booking y payment |
| **IAM + OIDC** | Roles IRSA para pods de Kubernetes |

### 3.4 Variables personalizables

Se pueden sobreescribir variables creando un archivo `terraform.tfvars`:

```hcl
# infrastructure/terraform/environments/dev/terraform.tfvars
project     = "travelhub"
environment = "dev"
region      = "us-east-1"

# Tamaño del cluster EKS
node_instance_type = "t3.small"
node_desired_size  = 2
node_max_size      = 10
```

O pasarlas inline:

```bash
terraform apply --auto-approve -var="node_instance_type=t3.medium"
```

### 3.5 Pasos post-Terraform (desplegar los servicios)

Terraform crea la infraestructura pero **no despliega las imágenes Docker**. Después del `apply` hay que configurar el pipeline de CI/CD:

**Paso 1 — Configurar kubectl:**
```bash
aws eks update-kubeconfig --name travelhub-dev --region us-east-1
kubectl get nodes   # debe mostrar los nodos EKS
```

**Paso 2 — Configurar GitHub Secrets** (necesarios para que el CD funcione):

Ir a **GitHub → repositorio → Settings → Secrets and variables → Actions** y crear:

| Secret | Valor |
|---|---|
| `AWS_ACCESS_KEY_ID` | Clave de acceso del IAM user |
| `AWS_SECRET_ACCESS_KEY` | Clave secreta del IAM user |

El IAM user necesita las políticas: `AmazonEC2ContainerRegistryPowerUser` + permisos de `kubectl` sobre el cluster.

**Paso 3 — Ejecutar el pipeline de CD:**

Ir a **GitHub → Actions → "CD — Build & Deploy to EKS"** → click **"Run workflow"** → `force_all: true`.

Esto compila las imágenes Docker, las sube a ECR y las despliega en EKS. Tarda ~15-20 minutos.

**Paso 4 — Verificar el despliegue:**
```bash
kubectl get pods -n travelhub       # todos los pods deben estar Running
kubectl get ingress -n travelhub    # muestra el Load Balancer URL
```

### 3.6 Costo estimado en AWS

> **⚠️ Importante:** Este stack tiene un costo real. Destruirlo cuando no se use.

| Recurso | Costo aproximado |
|---|---|
| EKS cluster + 2 nodos t3.small | ~$3/día |
| RDS db.t3.micro | ~$1/día |
| NAT Gateway | ~$1.5/día |
| ElastiCache, CloudFront, WAF | ~$0.5/día |
| **Total estimado** | **~$6-8 por día** |

### 3.7 Destruir la infraestructura

```bash
cd infrastructure/terraform/environments/dev
terraform destroy --auto-approve
```

> **⚠️ Atención:** `terraform destroy` puede fallar si quedan recursos "huérfanos" creados por Kubernetes (LoadBalancers, ENIs, Security Groups). Si ocurre, elimínelos manualmente desde la consola de AWS o con AWS CLI y vuelva a ejecutar `terraform destroy`.

---

## 4. Stripe — Webhook local

El **payment-service** necesita recibir webhooks de Stripe para confirmar pagos.

### 4.1 Configurar keys (opcional si usas las de test del repo)

```bash
cp services/payment-service/.env.example services/payment-service/.env
# Editar .env con tus keys reales desde https://dashboard.stripe.com/test/apikeys
```

### 4.2 Escuchar webhooks (dejar corriendo en una terminal aparte)

```bash
stripe login   # sólo la primera vez
stripe listen --forward-to http://localhost:8005/api/v1/payments/webhook
```

Copie el **Webhook signing secret** que imprime (ej: `whsec_xxx`) y agréguelo:

- a `services/payment-service/.env` como `STRIPE_WEBHOOK_SECRET`
- o al shell: `export STRIPE_WEBHOOK_SECRET=whsec_xxx`

> **⚠️ Importante:** `stripe listen` debe quedar corriendo durante toda la prueba de pagos. Sin él, los pagos quedan en estado "pendiente".

### 4.3 Tarjetas de prueba

| Número | Resultado |
|---|---|
| `4242 4242 4242 4242` | ✅ Éxito |
| `4000 0000 0000 0002` | ❌ Rechazado |

---

## 5. App móvil — Expo Go (desarrollo)

```bash
cd clients/mobile-app

# 1. Instalar dependencias
npm install

# 2. Crear .env apuntando al backend local
cat > .env << 'EOF'
EXPO_PUBLIC_IDENTITY_URL=http://localhost:8001/api/v1
EXPO_PUBLIC_SEARCH_URL=http://localhost:8002/api/v1
EXPO_PUBLIC_ACCOMMODATION_URL=http://localhost:8003/api/v1
EXPO_PUBLIC_BOOKING_URL=http://localhost:8004/api/v1
EXPO_PUBLIC_PAYMENT_URL=http://localhost:8005/api/v1
EXPO_PUBLIC_INVENTORY_URL=http://localhost:8006/api/v1
EXPO_PUBLIC_WEB_APP_URL=http://localhost:3000
EOF

# 3. Iniciar Metro bundler
npm start
```

Escanee el QR con **Expo Go** (disponible en App Store / Play Store).
La app recarga automáticamente cuando se guardan cambios.

> **Android Emulator:** Expo Go no funciona bien en emulador. Use un dispositivo físico o el modo nativo (sección 6).

---

## 6. App móvil — Build APK (Android)

### 6.1 Requisitos

- JDK 17+
- Android SDK (instalado vía Android Studio)
- Gradle wrapper ya viene en `android/gradlew`

### 6.2 Build release APK

```bash
cd clients/mobile-app

# 1. Instalar dependencias
npm ci

# 2. Crear .env apuntando a producción (o local según se prefiera)
cat > .env << 'EOF'
EXPO_PUBLIC_IDENTITY_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_SEARCH_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_ACCOMMODATION_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_BOOKING_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_PAYMENT_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_INVENTORY_URL=https://d1kqum1uiiv5u6.cloudfront.net/api/v1
EXPO_PUBLIC_WEB_APP_URL=https://d1kqum1uiiv5u6.cloudfront.net
EOF

# 3. Build release APK
cd android
./gradlew assembleRelease
```

El APK queda en:

```
android/app/build/outputs/apk/release/app-release.apk
```

Instálelo en el dispositivo:

```bash
adb install android/app/build/outputs/apk/release/app-release.apk
```

### 6.3 Build vía CI/CD (sin Android SDK local)

Si no se tiene el Android SDK instalado, el pipeline de GitHub Actions compila el APK automáticamente:

1. Ir a **GitHub → Actions → "CD — Build & Deploy to EKS"**
2. Click **"Run workflow"** → `force_all: true`
3. Al terminar, ir al job **"Build Mobile Release APK"** → sección **Artifacts**
4. Descargar `mobile-app-release-apk.zip` → extraer → instalar `app-release.apk`

### 6.4 Build para iOS (solo macOS)

El build de iOS requiere macOS + Xcode + una **Apple Developer Account** ($99/año). No es posible en Linux ni Windows.

```bash
cd clients/mobile-app

# Instalar dependencias de CocoaPods
cd ios && pod install && cd ..

# Build Detox iOS (debug)
npx detox build -c ios.sim.debug

# O build para dispositivo físico (requiere certificado de distribución)
# Usar Xcode → Product → Archive
```

> Para distribución en TestFlight o App Store se necesita configurar signing certificates y provisioning profiles en Xcode.

---

## 7. Tests locales

### 7.1 Tests unitarios backend (requiere Python 3.11+)

```bash
# payment-service
cd services/payment-service
pip install -r requirements.txt
pytest tests/unit/ --cov=src --cov-fail-under=70

# identity-service
cd services/identity-service
pip install -r requirements.txt
pytest tests/unit/ --cov=src

# search-service
cd services/search-service
pip install -r requirements.txt
pytest tests/unit/ --cov=src
```

### 7.2 Tests unitarios web-app

```bash
cd clients/web-app
npm ci
npm run test:coverage
```

### 7.3 Tests unitarios mobile-app

```bash
cd clients/mobile-app
npm ci
npm run test:unit:ci
```

### 7.4 Tests E2E web (requiere stack Docker levantado)

```bash
cd clients/web-app
npx playwright install --with-deps chromium
BASE_URL=http://localhost:3000 npx playwright test tests/e2e/HU002/
```

### 7.5 Tests E2E móvil (requiere emulador Android)

```bash
cd clients/mobile-app
npm run test:e2e:build:android
bash tests/e2e/run-e2e-with-mock.sh
```

---

## 8. Troubleshooting

| Problema | Solución |
|---|---|
| `firebase-service-account.json: no such file` | Crear el archivo en la raíz del repo (ver sección 2.1) |
| `SDK location not found` al compilar APK | `echo "sdk.dir=$HOME/Library/Android/sdk" > clients/mobile-app/android/local.properties` |
| `Project is incompatible with this version of Expo Go` | Verificar `expo ~54.0.0` en `package.json` y usar Expo Go 54.x |
| Stripe webhook falla con "Invalid signature" | Verificar que `STRIPE_WEBHOOK_SECRET` coincida con el valor impreso por `stripe listen` |
| Docker tarda en iniciar search-service | El servicio espera que `search_db` exista; si no, crearla manualmente o reiniciar el contenedor |
| `Cannot find module './package.json'` en mobile | `rm -rf node_modules package-lock.json && npm install` |
| booking-service en CrashLoopBackOff en K8s | Verificar que el Secret `firebase-service-account` exista en el namespace `travelhub` |
| `terraform destroy` falla con DependencyViolation | Eliminar manualmente los Load Balancers creados por K8s desde la consola AWS (EC2 → Load Balancers) y volver a ejecutar |
| CD pipeline falla con "No credentials" | Verificar que `AWS_ACCESS_KEY_ID` y `AWS_SECRET_ACCESS_KEY` estén en GitHub Secrets |
| Web-app no carga en http://localhost:5173 | En Docker el puerto correcto es **http://localhost:3000** (nginx, no Vite dev server) |

---

## 9. Resumen rápido

### Opción A — Local con Docker

```bash
# Terminal 1: levantar stack completo
cp /ruta/a/firebase-service-account.json ./   # requerido
docker compose up --build

# Terminal 2: Stripe webhook
stripe listen --forward-to http://localhost:8005/api/v1/payments/webhook

# Web-app disponible en: http://localhost:3000
# Mailpit (emails) en:   http://localhost:8025
```

### Opción B — AWS con Terraform + CI/CD

```bash
# 1. Crear infraestructura
cd infrastructure/terraform/environments/dev
terraform apply --auto-approve

# 2. Configurar kubectl
aws eks update-kubeconfig --name travelhub-dev --region us-east-1

# 3. Disparar CD desde GitHub Actions (Run workflow → force_all=true)
# 4. App disponible en: https://d1kqum1uiiv5u6.cloudfront.net
```

### App móvil

```bash
# Desarrollo (Expo Go)
cd clients/mobile-app && npm start

# APK Android (producción)
cd clients/mobile-app/android && ./gradlew assembleRelease
# APK en: android/app/build/outputs/apk/release/app-release.apk
```
