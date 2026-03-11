# Justificación de la Estructura de Carpetas

## Nivel Superior
- **`habite_project/`** — Configuración central de Django (settings, URLs, WSGI). Separa la configuración del proyecto de la lógica de negocio.
- **`tienda/`** — Aplicación Django que encapsula toda la lógica relacionada con la tienda, siguiendo el patrón modular de Django.

## Dentro de `tienda/` (Arquitectura en Capas)

### Capa de Presentación:
- **`views.py`** — Vistas tradicionales (HTML)
- **`api_views.py`** — Vistas para API REST
- **`templates/`** — Templates HTML (separados de la lógica)
- **`urls.py`** — Rutas de la aplicación

### Capa de Lógica de Negocio:
- **`domain/`** — Lógica de dominio pura (builders, entidades)
  - Independiente de frameworks
  - Reutilizable en otros contextos
- **`services.py`** — Lógica de aplicación (casos de uso)

### Capa de Datos:
- **`models.py`** — Modelos Django (entidades persistentes)
- **`infra/`** — Infraestructura (factories, repositorios)
- **`migrations/`** — Control de versión de base de datos

### Otros:
- **`serializers.py`** — Conversión de datos (DTO pattern)
- **`admin.py`** — Panel administrativo Django
- **`tests.py`** — Tests unitarios
- **`management/commands/`** — Comandos personalizados Django

## Ventajas de esta organización
- ✓ **Separación de responsabilidades** — Cada carpeta tiene un propósito claro  
- ✓ **Escalabilidad** — Fácil agregar nuevas características  
- ✓ **Testabilidad** — Lógica de dominio desacoplada  
- ✓ **Mantenibilidad** — Código organizado y predecible  
- ✓ **Clean Architecture + DDD** — Sigue principios modernos de arquitectura

***
<img width="1100" height="1024" alt="Diagrama de secuencia" src="https://github.com/user-attachments/assets/843be94e-f7d6-4f28-a08b-421813459284" />

***
El sistema está preparado para integrarse con un **API Gateway** gracias a su arquitectura basada en **APIs REST y separación de capas**, lo que facilita la escalabilidad y la distribución de la carga. Las funcionalidades principales del sistema se exponen mediante endpoints bajo la ruta `/api/`, lo que permite que un API Gateway actúe como punto de entrada único para todas las solicitudes externas.

Al utilizar **Django REST Framework**, las APIs siguen estándares REST con métodos HTTP como `GET` y `POST`, respuestas en formato JSON y códigos de estado HTTP, lo que permite que un API Gateway pueda enrutar y gestionar fácilmente las solicitudes hacia el backend.

La arquitectura del proyecto también separa claramente las responsabilidades en diferentes capas, como la capa de API (`api_views.py`), la lógica de negocio (`services.py`), el dominio (`builders.py`), la infraestructura (`factories.py`) y los modelos de datos (`models.py`). Esta separación permite escalar el sistema agregando nuevas instancias del backend sin afectar la lógica interna.

Además, la lógica de negocio está centralizada en servicios reutilizables como `PedidoService`, lo que facilita ejecutar el sistema en múltiples instancias si se implementa un balanceador de carga detrás del API Gateway. También se utilizan transacciones de base de datos (`@transaction.atomic`) para garantizar la consistencia de los datos incluso cuando el sistema se ejecuta en entornos distribuidos.

Gracias a esta estructura, el sistema puede evolucionar fácilmente hacia una arquitectura más escalable donde un **API Gateway** reciba las solicitudes de clientes (web o móviles) y las distribuya entre múltiples instancias del backend, permitiendo balanceo de carga, autenticación centralizada, control de tráfico y monitoreo del sistema.