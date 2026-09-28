# CRM (Gestión de Relación con Clientes)

**Nombre Técnico:** `crm`

## 📝 Descripción Breve
> Gestiona las oportunidades de venta y la captación de nuevos clientes de internet, desde el primer contacto o solicitud de factibilidad hasta la conversión a contrato de servicio.

## 🏢 Departamentos Involucrados
*   Ventas 
*   Marketing
*   Atención al Cliente (Nivel 1)

## 🔄 Flujo de Uso Principal (El más común)
1.  **Paso 1:** Ingresa una nueva solicitud de servicio (lead) proveniente de la web, redes sociales o llamada telefónica solicitando información sobre planes de internet.
2.  **Paso 2:** El asesor comercial verifica la factibilidad técnica (cobertura) en la zona del cliente.
3.  **Paso 3:** Si hay cobertura, se envía una cotización y al ser aceptada, la oportunidad se marca como "Ganada", derivando en la programación de la instalación.

## 🔗 Dependencias
*   **Módulos Requeridos:** `base`, `sales` (Ventas), `contacts` (Contactos).


## 💡 Posibles Mejoras (Roadmap)
*   Integrar un mapa de calor o cobertura de fibra óptica/antenas directamente en el CRM para que el vendedor confirme factibilidad en segundos sin consultar a soporte.
*   Crear encuestas automáticas de motivo de pérdida cuando una oportunidad es rechazada (ej. precio muy alto, no hay cobertura en su zona).
