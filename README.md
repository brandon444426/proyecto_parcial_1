## Comandos Útiles

### Desarrollo
bash
# Ejecutar todas las pruebas
npm run test:all

# Ejecutar solo pruebas unitarias
npm run test:unit

# Ejecutar pruebas E2E
npm run test:e2e

# Linting y formato de código
npm run lint
npm run format

# Construir para producción
npm run build


### Docker
bash
# Construir imagen
docker build -t technova/inventory-platform .

# Ejecutar con Docker Compose
docker-compose up -d

# Ver logs
docker-compose logs -f


### Base de Datos
bash
# Backup de base de datos
pg_dump technova_inventory > backup.sql

# Restaurar backup
psql technova_inventory < backup.sql

# Ejecutar migraciones
mvn flyway:migrate


## API Endpoints

### Autenticación
- POST /api/v1/auth/login - Iniciar sesión
- POST /api/v1/auth/logout - Cerrar sesión
- POST /api/v1/auth/refresh - Renovar token

### Productos
- GET /api/v1/products - Listar productos
- POST /api/v1/products - Crear producto
- GET /api/v1/products/{id} - Obtener producto
- PUT /api/v1/products/{id} - Actualizar producto
- DELETE /api/v1/products/{id} - Eliminar producto

### Inventario
- GET /api/v1/inventory - Estado del inventario
- POST /api/v1/inventory/movements - Registrar movimiento
- GET /api/v1/inventory/reports - Generar reportes

Documentación completa de la API: http://localhost:8080/swagger-ui.html

## Despliegue

### Entorno de Staging
bash
# Desplegar a staging
kubectl apply -f k8s/staging/

# Verificar despliegue
kubectl get pods -n staging


### Entorno de Producción
bash
# Desplegar a producción (requiere aprobación)
kubectl apply -f k8s/production/

# Verificar estado
kubectl get pods -n production


## Monitoreo

- *Métricas*
- *Logs*
- *Health Check*

## Contribución

### Flujo de Trabajo
1. Crear rama feature desde develop
2. Desarrollar funcionalidad
3. Ejecutar pruebas localmente
4. Crear Pull Request
5. Revisión de código (2 aprobaciones requeridas)
6. Merge automático tras aprobación

## Licencia
 Brandon
 