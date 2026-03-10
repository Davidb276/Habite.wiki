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
