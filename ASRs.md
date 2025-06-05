# Atributos de Calidad y Restricciones Arquitectónicas (ASRs)

## 1. Atributos de Calidad (Quality Attributes)

| Atributo          | Descripción                                                                 |
|-------------------|----------------------------------------------------------------------------|
| **Disponibilidad** | Sistema accesible 24/7 para reservas desde cualquier dispositivo           |
| **Usabilidad**     | Interfaz intuitiva para clientes y empleados sin capacitación técnica     |
| **Rendimiento**    | Respuesta en <2 segundos para reservas y consultas                         |
| **Seguridad**      | Protección de datos personales (nombre, teléfono, email)                  |
| **Escalabilidad**  | Soporta aumento del 20% en reservas sin degradación                       |
| **Mantenibilidad** | Código modular para futuras integraciones (WhatsApp/SMS)                  |

## 2. Restricciones Arquitectónicas

| Restricción                     | Justificación                                                            |
|---------------------------------|--------------------------------------------------------------------------|
| **Frontend en JavaScript**       | Cumple requerimiento tecnológico y permite desarrollo rápido             |
| **Persistencia sin DB**         | Uso de localStorage/JSON Server para MVP en 2 semanas                    |
| **Diseño Mobile-First**         | Acceso desde celulares (clientes) y tablets (empleados)                  |
| **Sin autenticación**           | Identificador único de reserva simplifica flujo                          |
| **Límite de mesas fijo**        | Valida disponibilidad en tiempo real para evitar sobre-reservas          |

## ASRs Clave (Priorizados)

1. ✅ **Validación de capacidad en tiempo real**  
   - Evita errores de sobre-reservas que afectan operaciones

2. ✅ **Confirmación inmediata al cliente**  
   - Mejora experiencia de usuario y reduce llamadas de confirmación

3. ✅ **Acceso multiplataforma**  
   - Clientres reservan desde móviles, empleados gestionan desde tablets/PC

4. ✅ **Persistencia básica**  
   - localStorage mantiene datos entre sesiones sin requerir backend complejo
