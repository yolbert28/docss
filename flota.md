# Gestión de Flota

**Nombre Técnico:** `fleet`

## 📝 Descripción Breve
> Administra y monitorea los vehículos, motocicletas y equipos móviles utilizados por las cuadrillas técnicas para instalaciones de internet y reparaciones de fibra óptica o radioenlaces.

## 🏢 Departamentos Involucrados
*   Soporte Técnico / Operaciones en Terreno
*   Administración y Finanzas
*   AproCoord

## 🔄 Flujo de Uso Principal (El más común)
1.  **Paso 1:** A un técnico o cuadrilla se le asigna un vehículo específico para su ruta diaria de instalaciones o solución de averías.
2.  **Paso 2:** El técnico registra el kilometraje inicial/final de su jornada, así como las recargas o el consumo de combustible.
3.  **Paso 3:** Administración recibe alertas sobre mantenimientos preventivos (cambios de aceite, neumáticos) basándose en el kilometraje reportado o la fecha, y programa la revisión sin afectar la capacidad operativa de las instalaciones.

## 🔗 Dependencias
*   **Módulos Requeridos:** `hr` (Empleados para asignar conductores), `maintenance` (Mantenimiento).
*   **Servicios Externos (Opcional):** Plataformas de rastreo GPS (ej. Traccar, Wialon, Flespi).

## 💡 Posibles Mejoras (Roadmap)
*   Integrar directamente con los GPS de los vehículos (mediante API) para actualizar el kilometraje y la ubicación en tiempo real dentro del sistema sin que el técnico deba ingresarlo manualmente.
*   Vincular las órdenes de trabajo de instalación con el vehículo asignado, permitiendo calcular automáticamente el costo de combustible por cada activación de cliente.
*   App móvil para que el técnico reporte cualquier choque, desperfecto o necesidad de repuesto desde el terreno subiendo fotos directamente al módulo.
