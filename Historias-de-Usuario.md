# Historias de Usuario

## HU1:

**Como** cliente del restaurante,  
**quiero** reservar una mesa desde una página web,  
**para** no tener que llamar o ir presencialmente al local.

### Criterios de aceptación:
- El sistema debe permitir seleccionar la fecha, hora y número de personas.
- Debe solicitar información de contacto (nombre y teléfono o correo).
- No debe permitir reservas fuera del horario de atención.
- El sistema debe verificar disponibilidad antes de confirmar la reserva.
- Al enviar la solicitud, debe mostrarse un mensaje de confirmación con los datos ingresados.

---

## HU2:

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

## HU3:

**Como** cliente del restaurante,  
**quiero** poder cancelar una reserva que hice previamente desde la página web,  
**para** liberar la mesa en caso de que no pueda asistir.

### Criterios de aceptación:
- El cliente debe poder acceder a sus reservas mediante un identificador o enlace seguro.
- Debe haber un botón o enlace para cancelar la reserva.
- Al cancelar, se debe pedir confirmación antes de eliminar la reserva.
- La reserva debe eliminarse inmediatamente y dejar de aparecer en el sistema.
- El cliente debe recibir un mensaje confirmando la cancelación exitosa.
