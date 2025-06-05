

## HU1:
Prioridad: Alta (H) <br/>
**Como** cliente del restaurante,  
**quiero** reservar una mesa desde una página web,  
**para** no tener que llamar o ir presencialmente al local.

### Criterios de aceptación:
- El sistema debe permitir seleccionar la fecha, hora y número de personas.
- Debe solicitar información de contacto (nombre y teléfono).
- No debe permitir reservas fuera del horario de atención.
- Al enviar la solicitud, debe mostrarse un mensaje de confirmación con los datos ingresados.

---

## HU2:
Prioridad: Media (M) <br/>
**Como** empleado del restaurante,  
**quiero** ver una lista de todas las reservas programadas para hoy,  
**para** organizar las mesas y estar preparado para recibir a los clientes.

### Criterios de aceptación:
- La vista debe mostrar la lista de reservas con hora, nombre del cliente y número de personas.
- Las reservas deben estar ordenadas cronológicamente.
- Debe poder accederse desde cualquier dispositivo del restaurante (PC, tablet, etc.).
- Solo deben mostrarse las reservas correspondientes a la fecha actual.
- Si no hay reservas, debe mostrarse un mensaje indicando "Sin reservas registradas para hoy".

---

## HU3 :
Prioridad: Media (M) <br/>
Como empleado del restaurante,
quiero poder cancelar una reserva hecha por un cliente desde el sistema web,
para liberar la mesa en caso de que el cliente no pueda asistir o haya solicitado la cancelación.

Criterios de aceptación:
- El empleado debe poder acceder a la lista de reservas registradas.

- Debe haber un botón o enlace para cancelar cada reserva.

- Al cancelar, se debe pedir confirmación antes de eliminar la reserva.

- La reserva debe eliminarse inmediatamente y dejar de aparecer en el sistema.

- El sistema debe mostrar un mensaje confirmando que la reserva fue cancelada con éxito.
