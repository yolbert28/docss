# Inventario

**Nombre Técnico:** `stock`

## 📝 Descripción Breve
> Controla la existencia, entrada y salida de equipos necesarios para el servicio de internet (routers, ONUs, antenas, bobinas de fibra, conectores), garantizando que las cuadrillas siempre tengan el material necesario.

## 🏢 Departamentos Involucrados
*   Almacén / Logística
*   Soporte Técnico / Instalaciones
*   Compras

## 🔄 Flujo de Uso Principal (El más común)
1.  **Paso 1:** Se recibe mercancía de los proveedores (ej. 100 routers Wi-Fi y 50 ONUs) y se registra su ingreso en el almacén principal.
2.  **Paso 2:** Cada mañana, se realiza una transferencia de inventario desde el almacén principal hacia el "almacén virtual" (que representa el vehículo de la cuadrilla técnica) con los materiales para las instalaciones del día.
3.  **Paso 3:** Al finalizar y validar una instalación, el router y los metros de fibra utilizados se descuentan automáticamente del inventario del técnico y quedan vinculados permanentemente al contrato del cliente.

## 🔗 Dependencias
*   **Módulos Requeridos:** `purchase` (Compras), `sales` (Ventas), `product` (Productos).
*   **Servicios Externos (Opcional):** Escáneres de códigos de barras y códigos QR (a través de app móvil).

## 💡 Posibles Mejoras (Roadmap)
*   Rastreo estricto por número de serie (Serial Number) y dirección MAC para saber exactamente qué equipo físico está instalado en la casa de cada cliente, lo que facilita las garantías y bloqueos remotos de equipos.
*   Alertas de stock mínimo para bobinas de fibra y routers, generando automáticamente órdenes de compra al proveedor cuando el inventario baja del umbral de seguridad estimado para 1 semana de instalaciones.
*   Automatizar la "devolución de equipos": cuando un cliente cancela el servicio, el sistema debe crear de inmediato una orden de recogida para los técnicos, y una vez desinstalado, enviar ese equipo a un almacén de "Revisión/Refurbish".
