## Módulo Estrangulado: Pagos, Facturación y Notificaciones

## Matriz de Decisión

| Módulo | Carga CPU/IO | Frecuencia de Cambio | Acoplamiento al Monolito | Decisión |
|---|---|---|---|---|
| Autenticación | Baja | Media | Alta | Mantener en Django |
| Catálogo / Productos | Baja | Media | Alta | Mantener en Django |
| Carrito | Media | Media | Alta | Mantener en Django |
| Inventario | Media | Media | Muy alta | Mantener en Django |
| Checkout (orquestación del pedido) | Media | Media | Alta | Mantener en Django |
| Pagos / Facturación PDF / Notificaciones | Alta | Alta | Media | Estrangular con Flask |

## Justificación

El candidato con mejor relación impacto-beneficio para Strangler Pattern fue el dominio de pagos, facturación y notificaciones. En el flujo original, el monolito concentraba operaciones sensibles a latencia externa (pasarela y mensajería) y tareas costosas (generación de factura PDF), lo que incrementaba el tiempo de respuesta y el riesgo de degradar funcionalidades no relacionadas.

Al migrar estas responsabilidades a un microservicio en Flask se obtienen beneficios claros:

- Aislamiento de fallas: errores o lentitud en pagos/facturas no comprometen directamente el resto del sistema.
- Escalabilidad independiente: este componente puede escalar según demanda sin sobredimensionar catálogo, autenticación o carrito.
- Evolución más rápida: integraciones con proveedores externos se actualizan sin afectar módulos estables del monolito.
- Mejor operación: se facilita observabilidad, troubleshooting y tuning específico del módulo estrangulado.

La decisión actual mantiene checkout como orquestación del pedido en Django y delega en Flask las capacidades especializadas de pago/facturación/notificación. Esto reduce complejidad de migración, preserva coherencia de negocio en el monolito y permite una transición progresiva, controlada y reversible.

## Alcance actual del estrangulamiento

El enrutamiento por borde dirige estas rutas al microservicio:

- POST /api/v2/facturas/generar
- POST /api/v2/pagos/procesar
- POST /api/v2/notificaciones/whatsapp

Con este enfoque, la arquitectura evita fragmentación prematura y aplica microservicios solo donde existe justificación técnica real.