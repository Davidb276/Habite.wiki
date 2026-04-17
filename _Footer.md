# Justificación de la Estructura de Carpetas

## Nivel Superior
- **habite_project/** contiene la configuración central de Django (settings, URLs, WSGI/ASGI). Separa la configuración global de la lógica de negocio.
- **tienda/** agrupa el núcleo funcional del e-commerce dentro del monolito Django (catálogo, carrito, pedidos, usuarios, vistas y APIs internas).
- **flask_payment_service/** implementa el microservicio estrangulado para pagos, facturación y notificaciones.
- **docker-compose.yml**, **Dockerfile** y **nginx.conf** definen la capa de despliegue, orquestación y enrutamiento entre servicios.

---

## Dentro de tienda/ (Arquitectura en Capas)

### Capa de Presentación
- **views.py** contiene las vistas HTML tradicionales.
- **templates/** contiene las plantillas HTML separadas de la lógica de negocio.
- **urls.py** centraliza el enrutamiento web y API del monolito.
- **api/api_views.py** define endpoints REST de la aplicación Django.
- **api/serializers.py** transforma entidades a objetos de transferencia para API.

### Capa de Lógica de Negocio
- **services.py** centraliza casos de uso y reglas de aplicación.
- **domain/** contiene lógica de dominio reutilizable y desacoplada del framework (builders, estrategias, interfaces y excepciones).

### Capa de Datos e Infraestructura
- **models.py** modela entidades persistentes con ORM.
- **infra/factories.py** gestiona la construcción/selección de componentes de infraestructura.
- **migrations/** versiona la evolución del esquema de base de datos.
- **db.sqlite3** soporta el entorno local de desarrollo.

### Soporte Operativo
- **admin.py** habilita la gestión administrativa.
- **tests.py** concentra pruebas automatizadas.
- **management/commands/** permite tareas operativas reproducibles (seed de datos, inventario, categorías, usuarios).

---

## Capa de Integración y Strangler Pattern
- **nginx.conf** funciona como router de borde: enruta tráfico web al monolito Django y enruta rutas de pagos/facturas/notificaciones al microservicio Flask.
- **app.py** desacopla la generación de facturas PDF y el procesamiento de pagos, reduciendo presión sobre Django.
- **docker-compose.yml** orquesta Django, Flask y Nginx como servicios independientes, facilitando operación y escalado.

---

## Ventajas de esta organización
- **Separación de responsabilidades**: límites claros entre presentación, dominio, datos, integración y operación.
- **Escalabilidad progresiva**: migración por módulos con Strangler Pattern sin reescritura total.
- **Mantenibilidad**: estructura predecible y fácil de extender.
- **Testabilidad**: dominio y casos de uso más desacoplados.
- **Operación consistente**: despliegue reproducible con Docker Compose.
- **Evolución futura**: base preparada para escalar a arquitectura distribuida.

---

## Preparación para API Gateway

El sistema está preparado para integrarse con un API Gateway gracias a su enfoque híbrido: monolito modular más microservicio estrangulado. Actualmente, Nginx ya actúa como punto de entrada único y enruta solicitudes por ruta hacia Django o Flask, lo que facilita migrar a un API Gateway dedicado sin rediseñar el dominio.

Las APIs siguen convenciones REST (métodos HTTP, JSON y códigos de estado), por lo que se pueden incorporar fácilmente políticas de autenticación centralizada, rate limiting, observabilidad, versionado y seguridad. Además, la separación entre capa web, lógica de negocio, dominio, infraestructura y datos permite escalar horizontalmente los componentes según carga.

La lógica crítica permanece encapsulada en servicios y componentes reutilizables, mientras que la infraestructura en contenedores permite despliegues consistentes. Esta estructura reduce acoplamiento, mejora resiliencia y habilita balanceo de carga y distribución de tráfico en escenarios de crecimiento.

---

## Diagrama de Secuencia

<img width="1100" height="1024" alt="Diagrama de secuencia" src="https://github.com/user-attachments/assets/843be94e-f7d6-4f28-a08b-421813459284" />