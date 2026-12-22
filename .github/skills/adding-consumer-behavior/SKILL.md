---
name: adding-consumer-behavior
description: Agrega o modifica comportamientos posteriores al registro con el patrón Consumer<User> componible del proyecto.
---

# Agregar comportamientos posteriores al registro

Sigue este flujo cuando un cambio agregue, quite o seleccione una acción que se ejecuta después de registrar a un usuario.

1. Determina si el comportamiento pertenece al flujo de registro predeterminado o si lo selecciona una solicitud de la API. Mantén la selección en el controlador solo cuando la solicitud la indique explícitamente.
2. Implementa cada acción reutilizable como un método específico que devuelva `Consumer<User>` en `service/consumer/UserConsumers`. Sigue las convenciones existentes de componentes Spring y registro de eventos.
3. Compón las acciones seleccionadas con `andThen()` en el punto donde se eligen y conserva el orden requerido. Usa el flujo predeterminado existente en `UserServiceImpl` para las acciones que siempre deben ejecutarse; no hagas que esa implementación decida comportamientos específicos del cliente.
4. Pasa el comportamiento personalizado mediante `UserService.register(request, consumer)`. Mantén el registro y el almacenamiento en la implementación del servicio, y ejecuta el consumer recibido según el contrato existente.
5. Agrega pruebas específicas que verifiquen que se invoque la acción y, cuando corresponda, que las acciones encadenadas se ejecuten en orden. Sigue `UserServiceImplTest`: captura los efectos en una lista en lugar de introducir mocks innecesarios.
6. Ejecuta `mvn test` e informa claramente de cualquier error.

## Consideraciones específicas del proyecto

- Los consumers actuales de auditoría, correo, métricas y notificaciones push solo escriben mensajes en el registro; son ejemplos, no integraciones externas.
- Los consumers se ejecutan de forma síncrona después de guardar al usuario. Si uno lanza una excepción, la llamada de registro falla aunque el usuario ya se haya guardado en memoria. No cambies este comportamiento accidentalmente.
- No agregues endpoints ni dependencias salvo que la solicitud lo requiera.
