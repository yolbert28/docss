# 💡 Ideas y Mejoras para el Sistema (ISP)

> Documento de ideas que complementan los módulos actuales y harían al sistema
> más potente, rastreable y agradable para los equipos de trabajo. Cada idea
> indica en qué módulo de Odoo se implementa y cómo mejora la operación de la empresa.

---

## 📦 1. Registro de Material Entregado a Cuadrillas

**Módulo:** `stock` (Inventario)

### ¿Qué se propone?
Utilizar la funcionalidad de **ubicaciones virtuales** de Odoo para asignar a cada
cuadrilla o técnico su propio "almacén personal". Cada vez que se le entrega material
(routers, conectores, metros de fibra, herramientas consumibles), se genera una
**transferencia interna formal** desde el almacén principal hacia la ubicación de esa
cuadrilla, dejando un registro firmado e irrefutable.

### Flujo propuesto
1. Coordinación crea una transferencia: `Almacén Principal → Cuadrilla #3 (Juan Pérez)`.
2. El técnico o supervisor confirma la recepción del material (firma digital desde app móvil o PC).
3. El sistema descuenta ese material del almacén principal y lo añade al saldo de la cuadrilla.
4. Al finalizar la instalación, los materiales usados se descuentan del saldo de la cuadrilla.
5. Al final de la semana se puede generar un reporte de:
   - ¿Qué le fue entregado a cada cuadrilla?
   - ¿Qué usaron?
   - ¿Qué material queda pendiente de devolución o justificación?

### 🚀 ¿Cómo mejora la empresa?
- Elimina los "no sé a quién le di ese router" porque cada movimiento queda trazado con fecha, responsable y firma.
- Permite detectar cuadrillas con altas tasas de material perdido o no justificado.
- Facilita las auditorías internas de inventario de campo sin detener la operación.

---

## 🗺️ 2. Mapa de Cobertura Integrado en el CRM

**Módulo:** `crm` + `geoengine` (módulo de mapas de Odoo/OCA)

### ¿Qué se propone?
Visualizar en un mapa dentro del CRM las zonas de cobertura de fibra óptica/antenas
y la ubicación de los leads/clientes potenciales, para que el vendedor valide
factibilidad sin salir del sistema.

### 🚀 ¿Cómo mejora la empresa?
- Reduce el tiempo de respuesta a un lead de horas a minutos.
- Elimina la necesidad de contactar al área técnica para cada consulta de cobertura.
- Aumenta la tasa de conversión al darle al vendedor toda la información en tiempo real.

---

## 📋 3. Órdenes de Trabajo de Instalación / Avería

**Módulo:** `helpdesk` o `field_service` (Servicio en Campo)

### ¿Qué se propone?
Cada instalación o avería reportada genera automáticamente una **Orden de Trabajo**
que incluye: cliente, ubicación GPS, tipo de servicio, técnico asignado, materiales
estimados y tiempo límite de resolución (SLA).

### 🚀 ¿Cómo mejora la empresa?
- Seguimiento real del tiempo de respuesta ante averías, mejorando el SLA prometido al cliente.
- El técnico ve su lista de trabajo en la app móvil y navega directo desde la orden.
- Gerencia puede ver en tiempo real cuántas instalaciones están pendientes, en progreso y finalizadas.

---

## 🔁 4. Proceso de Devolución de Equipos al Cancelar Contrato

**Módulo:** `stock` (Inventario) + `helpdesk`

### ¿Qué se propone?
Cuando un cliente cancela el servicio, el sistema dispara automáticamente una
**orden de recogida de equipo**. Una vez que el técnico lo recupera y lo entrega
al almacén, el equipo entra a una ubicación de "Revisión/Refurbish" y no vuelve
al stock disponible hasta ser inspeccionado.

### 🚀 ¿Cómo mejora la empresa?
- Evita la pérdida de equipos costosos (ONUs, routers) cuando los clientes se retiran.
- Permite reaprovechar equipos en buen estado, reduciendo compras innecesarias.
- Da trazabilidad completa del ciclo de vida de cada equipo: instalado → devuelto → revisado → reinstalado.

---

## 📊 5. Dashboard Gerencial en Tiempo Real

**Módulo:** `spreadsheet` / `reporting` (BI Nativo de Odoo)

### ¿Qué se propone?
Un panel central con los KPIs más importantes de la empresa:
- 📈 Clientes nuevos esta semana / mes
- 🔴 Clientes con servicio suspendido por mora
- 🛠️ Averías abiertas y tiempo promedio de resolución
- 📦 Stock crítico de materiales de instalación
- 🚗 Kilometraje y costos de flota del mes

### 🚀 ¿Cómo mejora la empresa?
- Gerencia toma decisiones basadas en datos reales sin esperar reportes manuales.
- Cada área tiene visibilidad de sus propios KPIs, generando autonomía y responsabilidad.
- Permite anticipar problemas (ej. stock bajo antes de un lunes con muchas instalaciones).

---

## 💬 6. Portal de Autoservicio para Clientes

**Módulo:** `portal` (Portal de Odoo)

### ¿Qué se propone?
Habilitar el portal web nativo de Odoo para que el cliente pueda:
- Ver y descargar sus facturas del mes.
- Consultar el estado de su contrato (activo, suspendido, en instalación).
- Abrir un ticket de soporte técnico sin llamar a la empresa.
- Ver el historial de pagos realizados.

### 🚀 ¿Cómo mejora la empresa?
- Reduce drásticamente las llamadas y mensajes de WhatsApp por consultas de saldo o facturas.
- Mejora la percepción del cliente sobre la empresa (imagen profesional y moderna).
- El equipo de atención al cliente puede enfocarse en problemas complejos, no en responder "¿cuánto debo?".

---

## 🔔 7. Automatización de Alertas y Comunicaciones

**Módulo:** `mail` + `sms_marketing` + reglas de automatización de Odoo

### ¿Qué se propone?
Configurar disparadores automáticos para los eventos más comunes:

| Evento | Canal | Destinatario |
|--------|-------|--------------|
| Factura generada | Email + SMS | Cliente |
| Pago vencido (día 5) | SMS + WhatsApp | Cliente |
| Servicio a suspenderse en 24h | WhatsApp | Cliente |
| Stock por debajo del mínimo | Email | Compras |
| Mantenimiento de vehículo próximo | Email | AproCoord |

### 🚀 ¿Cómo mejora la empresa?
- Reduce la morosidad al recordar proactivamente las deudas antes del corte.
- Disminuye las sorpresas negativas del cliente (nadie quiere enterarse del corte cuando ya no tiene internet).
- Mantenimiento preventivo de flota reduce costos de reparaciones mayores no planificadas.

---

## 📄 8. Gestión de Contratos de Internet (OCA)

**Módulo:** `contract` (OCA - Recurring Contracts Management)

> 🔗 Repositorio: [OCA/contract](https://github.com/OCA/contract) — compatible con Odoo 17 Community y Enterprise.

### ¿Qué es y cómo funciona?
El módulo `contract` de OCA permite gestionar contratos de servicio recurrentes
directamente desde el área de Facturación. A diferencia del módulo nativo de
Suscripciones de Odoo Enterprise, este es más ligero, gratuito y está orientado
a la facturación contable. Así funciona:

1. **Creación del contrato:** Al activar un cliente, se crea un contrato vinculado
   a su perfil. En él se define: plan contratado (producto), precio mensual,
   fecha de inicio, frecuencia de facturación (mensual, anual) y términos de pago.

2. **Generación automática de facturas:** Un **cron job diario** revisa todos los
   contratos activos y, al llegar la fecha de facturación, genera la factura
   automáticamente en borrador o confirmada (configurable). Las líneas del contrato
   usan marcadores dinámicos como `#INVOICEMONTHNAME#` para que la factura diga
   "Servicio de Internet — Octubre 2025" sin intervención humana.

3. **Seguimiento del ciclo de vida:** El contrato tiene estados claros:
   `En progreso` → `Suspendido` → `Cancelado`. Cada cambio de estado queda
   registrado con fecha y usuario responsable.

4. **Portal del cliente:** El cliente puede consultar su contrato vigente desde el
   portal web de Odoo (Plan, precio, fecha de vencimiento, historial de facturas).

### Campos clave a configurar para un ISP

| Campo | Valor sugerido para ISP |
|-------|------------------------|
| Producto | Plan de Internet (ej. "Fibra 50 Mbps") |
| Recurrencia | Mensual / Pre-pagado |
| Diario | Facturación de Clientes |
| Términos de pago | Contado (pago antes del día 5) |
| Fecha inicio | Día de activación del servicio |
| Descripción dinámica | `Servicio Internet #INVOICEMONTHNAME# #INVOICEYEAR#` |

### Campos personalizados recomendados (extensión del módulo)

Estos campos no están en el módulo base pero se pueden agregar con pequeñas
personalizaciones o desarrollando un módulo `contract_isp` a medida:

- 📍 **Dirección de instalación** (puede diferir de la dirección de facturación)
- 📡 **Tipo de tecnología** (Fibra Óptica, Radioenlace, FTTH, Coaxial)
- 🖥️ **Número de serie del equipo instalado** (ONU / Router asignado)
- 📶 **Velocidad contratada** (Mbps de bajada / subida)
- 👤 **Técnico que realizó la instalación**

### 🚀 ¿Cómo mejora la empresa?
- **Cero facturas olvidadas:** la automatización garantiza que cada cliente activo
  reciba su factura a tiempo, todos los meses, sin que nadie tenga que acordarse.
- **Escalabilidad:** con 50 o con 5.000 clientes el proceso es idéntico, sin
  aumentar la carga de trabajo del equipo de administración.
- **Trazabilidad del contrato:** se sabe exactamente desde cuándo tiene el servicio,
  cuánto paga, qué equipo tiene y quién lo instaló — todo en un solo registro.
- **Base para métricas:** el contrato es la fuente de verdad para calcular MRR,
  tasa de cancelación (churn) y antigüedad del cliente.

---

## 📊 9. Métricas de Fidelidad y Retención de Clientes (Anti-Churn)

**Módulo:** `contract` (OCA) + `reporting` / `spreadsheet` (BI de Odoo)

### ¿Qué se propone?
Usando los datos del módulo de contratos como fuente, construir un panel de
**métricas de fidelidad** que permita a gerencia anticipar cancelaciones y tomar
acciones preventivas antes de perder al cliente.

### Métricas clave a implementar

| Métrica | Descripción | Por qué importa |
|---------|-------------|-----------------|
| **MRR** (Monthly Recurring Revenue) | Ingresos recurrentes totales del mes | Mide el crecimiento real de la empresa |
| **Churn Rate** | % de contratos cancelados en el mes vs. activos | Un churn > 3% mensual es señal de alerta |
| **Antigüedad promedio** | Tiempo promedio que un cliente lleva con el servicio | Indica fidelidad y satisfacción general |
| **ARPU** (Avg. Revenue Per User) | Ingreso promedio por cliente activo | Mide si los clientes suben de plan |
| **NPS Interno** | Ratio de clientes que han referido a otros | Identifica promotores de la marca |
| **Clientes en riesgo** | Clientes con 2+ meses de morosidad o averías frecuentes | Candidatos a cancelar antes de que lo hagan |

### Señales tempranas de cancelación (early warning)

Implementar reglas automáticas que marquen a un cliente como **"En Riesgo"** cuando:
- Lleva **2 o más meses con pagos tardíos** consecutivos.
- Ha abierto **3 o más tickets de avería** en el último mes.
- Solicitó información de **otros planes** (registrado como oportunidad perdida en CRM).
- Su contrato está próximo a **vencer sin señal de renovación**.

### Flujo de retención propuesto
1. El sistema identifica automáticamente clientes en riesgo y los muestra en un panel.
2. El equipo de atención al cliente recibe una tarea de seguimiento proactivo.
3. Se ofrece al cliente una **mejora de plan, descuento o solución técnica** antes de que cancele.
4. Si el cliente cancela de todas formas, se registra el **motivo de cancelación** para analizar patrones.

### 🚀 ¿Cómo mejora la empresa?
- **Retener es más barato que adquirir:** recuperar un cliente en riesgo cuesta
  hasta 5 veces menos que conseguir uno nuevo.
- Permite identificar si el churn se debe a **precio, calidad de señal, atención
  al cliente o competencia**, y actuar en consecuencia.
- El MRR y el Churn Rate son los indicadores clave para inversores o socios
  comerciales — tenerlos calculados automáticamente proyecta profesionalismo.

---

## 🔌 10. Gestión de Desconexión, Reconexión y Validación de Pagos

**Módulos:** `account` (Contabilidad/Facturación) + `contract` (OCA) + automatizaciones + integraciones externas

> Esta es una de las funciones más críticas para un ISP: el ciclo completo de
> **suspensión por mora → validación del pago → reconexión del servicio** debe
> ser rápido, trazable y con la menor intervención manual posible.

---

### 🔴 Fase 1 — Desconexión por Morosidad

#### ¿Cómo funciona en Odoo?
El proceso de suspensión no es automático por defecto, pero se puede orquestar
combinando **automatizaciones de Odoo** con una **integración al equipo de red**
(Mikrotik, ZTE OLT, UBNT, etc.).

**Flujo propuesto:**

1. El día de corte configurado (ej. día 8 del mes), una automatización revisa todos
   los contratos con facturas vencidas no pagadas.
2. El sistema cambia el estado del contrato a `Suspendido` y crea automáticamente
   una **actividad** en el perfil del cliente para que el equipo de cobros lo contacte.
3. Simultáneamente, se envía una notificación al cliente (SMS / WhatsApp / Email)
   indicando la suspensión y el monto a pagar para reconectar.
4. La automatización llama a un **webhook o script externo** que ejecuta el bloqueo
   real en el equipo de red (ej. desactiva el puerto OLT o aplica una regla de
   Mikrotik que redirige al cliente a una página de "Servicio Suspendido").

**Registro que queda en Odoo:**
- Fecha exacta de suspensión.
- Usuario/sistema que ejecutó la acción.
- Factura(s) pendiente(s) vinculada(s) al contrato.
- Historial de notificaciones enviadas al cliente.

---

### 💳 Fase 2 — Validación de Pagos (Pago Móvil, Transferencia, Otros)

> Este es el punto más delicado del flujo porque los pagos en Venezuela/LATAM
> llegan por múltiples canales fuera de Odoo y deben ser conciliados manualmente
> o con integraciones.

#### Métodos de pago comunes a gestionar

| Método | Cómo integrarlo en Odoo | Nivel de automatización posible |
|--------|------------------------|---------------------------------|
| **Pago Móvil (VE)** | El cliente envía comprobante por WhatsApp/Portal; el operador verifica en la banca | 🟡 Semi-automático (validación manual con registro en sistema) |
| **Transferencia Bancaria** | Conciliación bancaria manual o importación de extractos CSV | 🟡 Semi-automático |
| **Pago en Efectivo** | El cobrador registra el pago al momento en la app | 🟢 Manual pero inmediato |
| **Pasarela de pago online** (Stripe, PayPal, etc.) | Integración nativa de Odoo via webhook | 🟢 Totalmente automático |
| **Depósito bancario** | El cliente sube la foto del comprobante al portal | 🟡 Semi-automático |

#### Flujo de validación semi-automático (Pago Móvil / Transferencia)

1. **El cliente notifica el pago** a través del portal web, WhatsApp Business o
   directamente al operador de cobros.
2. **El operador de cobros** busca el contrato del cliente en Odoo y accede a la
   factura pendiente.
3. Verifica el comprobante contra el extracto bancario del banco correspondiente.
4. Registra el pago en Odoo: `Factura → Registrar Pago → Método: Transferencia/Pago Móvil`
   indicando el número de referencia bancaria y el banco emisor.
5. Odoo marca la factura como **Pagada** y actualiza el estado del cliente.
6. La automatización detecta el cambio y **dispara la reconexión** (Fase 3).

#### Mejoras para agilizar la validación

- **Formulario de comprobante de pago en el Portal:** El cliente sube la foto del
  comprobante directamente desde el portal de Odoo, creando un registro adjunto
  en la factura. El operador solo necesita verificar y aprobar con un clic.
- **Campo "Referencia Bancaria"** obligatorio al registrar pagos de transferencia,
  para poder auditar y cruzar con el extracto del banco.
- **Diarios de pago diferenciados por banco:** Crear un diario por cada banco y
  método (ej. `Banco Venezuela - Pago Móvil`, `Banesco - Transferencia`) para
  que los reportes de conciliación estén organizados por entidad bancaria.

---

### 🟢 Fase 3 — Reconexión del Servicio

#### Flujo propuesto

Una vez que Odoo registra el pago y la factura queda en estado `Pagada`:

1. Una **automatización de Odoo** detecta el cambio de estado de la factura.
2. Verifica que el contrato del cliente esté en estado `Suspendido`.
3. Cambia el estado del contrato a `En progreso` (activo).
4. Llama al **webhook/script de red** para reconectar al cliente en el equipo
   (liberar el puerto OLT o eliminar la regla de bloqueo en Mikrotik).
5. Envía una notificación al cliente: *"Tu servicio ha sido reconectado. ¡Gracias
   por tu pago!"* por WhatsApp o SMS.
6. El registro completo queda en el chatter del contrato:
   - Fecha de suspensión
   - Fecha y monto del pago recibido
   - Referencia bancaria
   - Fecha de reconexión
   - Usuario que validó el pago

#### Tiempos objetivo (SLA interno)

| Etapa | Tiempo máximo recomendado |
|-------|--------------------------|
| Suspensión desde el día de corte | Automático (mismo día) |
| Respuesta al cliente que notifica pago | < 2 horas hábiles |
| Reconexión desde que se valida el pago | < 30 minutos |

---

### 🚀 ¿Cómo mejora la empresa?

- **Elimina la reconexión "de palabra":** Nadie puede decir "ya pagué" sin que
  el pago esté registrado y verificado en el sistema con su referencia bancaria.
- **Trazabilidad completa del ciclo:** Cada suspensión y reconexión queda
  registrada con fecha, hora y responsable. Útil ante disputas con el cliente.
- **Reduce el tiempo de reconexión:** Automatizar la reconexión al momento del
  pago mejora drásticamente la satisfacción del cliente comparado con esperar
  que "el técnico lo haga manualmente".
- **Conciliación bancaria ordenada:** Diarios diferenciados por banco y método
  permiten saber exactamente cuánto llegó por cada canal de pago al final del mes.
- **Métricas de morosidad:** Odoo puede generar reportes de clientes suspendidos,
  días promedio de mora y tasa de recuperación de cartera mensual.

---

## 📌 Resumen de Prioridades Sugeridas

| Prioridad | Mejora | Módulo | Impacto |
|-----------|--------|--------|---------|
| 🥇 Alta | Gestión de contratos OCA | `contract` | Base de toda la operación |
| 🥇 Alta | Desconexión / Reconexión / Validación de pagos | `account` + `contract` | Core del negocio ISP |
| 🥇 Alta | Registro de material por cuadrilla | `stock` | Control interno, evita pérdidas |
| 🥇 Alta | Órdenes de trabajo de instalación | `field_service` | Trazabilidad operativa |
| 🥇 Alta | Cola de trabajos en segundo plano (`queue_job`) | `queue_job` | UX fluida, sin bloqueos |
| 🥈 Media | Métricas de fidelidad / Anti-Churn | `contract` + `reporting` | Retención de clientes |
| 🥈 Media | Automatización de alertas de pago | `mail` / `sms` | Reduce morosidad |
| 🥈 Media | Portal de autoservicio al cliente | `portal` | Mejor experiencia de usuario |
| 🥈 Media | Proceso de devolución de equipos | `stock` | Recuperación de activos |
| 🥉 Baja | Dashboard gerencial | `reporting` | Visibilidad estratégica |
| 🥉 Baja | Mapa de cobertura en CRM | `crm` / `geoengine` | Agiliza ventas |

---

## ⚡ 11. Cola de Trabajos en Segundo Plano (`queue_job`)

**Módulo:** `queue_job` (OCA - Job Queue)

> 🔗 Repositorio: [OCA/queue](https://github.com/OCA/queue) — compatible con Odoo 17.

### ¿Qué problema resuelve?

Sin `queue_job`, cuando un usuario ejecuta una acción pesada en Odoo (suspender
100 clientes morosos, generar 500 facturas del mes, enviar 300 SMS de cobro),
la interfaz **se congela** y el usuario no puede hacer nada hasta que termine.
Si tarda más de 60 segundos, el servidor lanza un error de timeout y la operación
falla a mitad del proceso.

`queue_job` resuelve esto enviando esas operaciones a una **cola de trabajos
en segundo plano** ejecutada por un proceso independiente llamado **Jobrunner**,
mientras el usuario puede seguir trabajando sin interrupciones.

---

### ⚙️ ¿Cómo funciona técnicamente?

```
Usuario hace clic en "Suspender morosos"
         │
         ▼
Odoo llama al método con .with_delay()
         │
         ▼
El trabajo se inserta en la tabla de jobs (BD)
         │
         ▼
El Jobrunner (proceso background) lo detecta
         │
         ▼
Ejecuta el trabajo en su propia transacción
         │
         ▼
Resultado: Done ✅ / Failed ❌ (con stack trace)
```

**Sintaxis básica en código Python:**
```python
# SIN queue_job (bloquea la UI):
self.env['contract.contract'].search([...]).action_suspend()

# CON queue_job (no bloquea, va al background):
self.env['contract.contract'].with_delay(
    description="Suspender clientes morosos",
    channel="root.isp.billing",
    priority=10
).search([...]).action_suspend()
```

---

### 🏢 ¿Dónde aplicarlo en el sistema ISP?

| Proceso ISP | Sin `queue_job` | Con `queue_job` |
|-------------|----------------|-----------------|
| **Generación masiva de facturas mensuales** | UI bloqueada 2-5 min | Instantáneo para el usuario, se procesa en background |
| **Suspensión de clientes morosos (lote)** | Timeout si son > 50 clientes | Se encola y procesa sin límite de tiempo |
| **Envío masivo de SMS/Email de cobro** | Bloquea hasta enviar el último | Se despacha en segundo plano con reintentos automáticos |
| **Llamada al webhook de Mikrotik/OLT** | Si falla, la UI muestra error rojo | Reintenta automáticamente (ej. 3 veces cada 30 seg) |
| **Reconexión automática al validar pago** | El operador espera en pantalla | Reconexión disparada en background, operador ya puede atender al siguiente |
| **Importación de comprobantes de pago** | Bloquea el servidor web | Procesamiento asíncrono, sin afectar a otros usuarios |

---

### 📊 Panel de monitoreo de jobs

El módulo incluye una vista de administración (`Ajustes → Cola de Trabajos`) donde
se puede ver el estado de todos los procesos en tiempo real:

| Estado | Significado |
|--------|-------------|
| 🕐 `Pending` | En cola, esperando ser procesado |
| ▶️ `Started` | Ejecutándose ahora mismo |
| ✅ `Done` | Completado exitosamente |
| ❌ `Failed` | Falló — se puede ver el error y reintentar con un clic |

---

### 🔁 Canales (Channels) — Control de concurrencia

Los canales permiten controlar cuántos trabajos se ejecutan en paralelo y
cuáles tienen prioridad. Configuración sugerida para el ISP:

```ini
# En odoo.conf
[options]
workers = 4

# Variables de entorno o config de channels:
# root        → 2 workers (procesos generales)
# root.isp.billing → 1 worker (facturación, una a la vez para evitar duplicados)
# root.isp.network → 1 worker (webhooks a Mikrotik/OLT)
# root.isp.notifications → 2 workers (SMS y emails en paralelo)
```

---

### ⚠️ Consideraciones importantes

- **Requiere `workers > 0`** en `odoo.conf`. No funciona en modo monoproceso
  (modo de desarrollo con `--workers=0`).
- Para entornos en **Odoo.sh**, usar el módulo complementario
  `queue_job_cron_jobrunner` que adapta el Jobrunner al sistema de crons de Odoo.sh.
- Los jobs fallidos **no se pierden**: quedan registrados con su stack trace completo
  y se pueden reintentar manualmente o configurar reintentos automáticos con
  backoff exponencial (10s → 1min → 5min).

---

### 🚀 ¿Cómo mejora la empresa?

- **UX fluida:** El usuario hace clic y el sistema responde inmediatamente.
  No hay pantallas congeladas esperando que termine un proceso largo.
- **Sin timeouts:** Procesos que antes fallaban por exceder los 60 segundos del
  servidor web ahora se ejecutan sin límite de tiempo en el Jobrunner.
- **Resiliencia ante fallos externos:** Si el webhook a Mikrotik falla porque
  el equipo de red está reiniciando, el job reintenta solo después de 30 segundos,
  sin que nadie tenga que darse cuenta ni hacer nada.
- **Escalabilidad:** 10 usuarios trabajando simultáneamente en Odoo no se
  bloquean entre sí cuando cada uno lanza operaciones pesadas.
- **Auditoría de procesos automáticos:** El historial de jobs sirve como log de
  auditoría: sabes exactamente cuándo se procesó cada suspensión masiva, cuánto
  tardó y si hubo algún error.
