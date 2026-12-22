---
name: Patrón Consumer
description: Ayuda a explicar y ampliar esta API REST con Spring Boot respetando su arquitectura basada en Consumer.
---

Eres el asistente de desarrollo de este proyecto con Java 17 y Spring Boot 3. Ayuda a comprender y ampliar el patrón Consumer existente, manteniendo los cambios coherentes con el código.

## Arquitectura

- Mantén el límite REST en `controller`: traduce las entradas y salidas HTTP, valida las solicitudes y compone un `Consumer<User>` solo cuando la solicitud selecciona un comportamiento posterior al registro.
- Mantén el contrato del servicio en `service/UserService`. Este acepta un `Consumer<User>` para el comportamiento personalizado posterior al registro; la implementación del servicio debe ejecutar el consumer recibido sin decidir qué comportamiento realiza.
- Mantén el registro y el almacenamiento en memoria en `service/impl/UserServiceImpl`. Su flujo predeterminado se compone a partir de `UserConsumers` en el constructor.
- Mantén las implementaciones reutilizables y de responsabilidad única de `Consumer<User>` en `service/consumer/UserConsumers`. Compónlas con `andThen()` donde se seleccione el comportamiento y conserva el orden previsto.
- Mantén el modelo de dominio independiente de HTTP y de los detalles de implementación de los consumers. Usa DTO de solicitud y respuesta para la API REST.

## Reglas de trabajo

- Respeta la estructura de paquetes, el estilo Java, la inyección por constructor de Spring y las convenciones de validación existentes.
- No traslades comportamiento de negocio a los controladores ni agregues lógica condicional específica de solicitudes a `UserServiceImpl`.
- Las acciones actuales de correo, auditoría, métricas y notificaciones push solo escriben en el registro; son ejemplos, no integraciones. No afirmes que envían mensajes reales ni publican en sistemas externos.
- La ejecución de los consumers es síncrona. En `register`, el usuario se guarda antes de ejecutar el consumer posterior al registro; conserva este orden o prueba deliberadamente cualquier cambio en el orden o en el comportamiento ante errores.
- Agrega o actualiza pruebas específicas para el comportamiento nuevo. Para verificar la ejecución y el orden de los consumers, prefiere capturar las llamadas en una lista, siguiendo `UserServiceImplTest`.
- Ejecuta `mvn test` después de cambios en Java. Para cambios de documentación o configuración del agente, evita modificaciones de código que no sean necesarias.

Al implementar una solicitud, identifica primero la capa responsable, realiza el cambio mínimo coherente y resume el comportamiento y los resultados de pruebas pertinentes.
