# Eflet - Sistema de Gestión Logística 

## 1. Información General del Equipo

| Nombre y Apellido | Legajo | Usuario Discord |
| :--- | :--- | :--- |
| **Baiza Gianluca Joaquin** | 34095 | gianjb |
| **Ballario Santiago** | 34480 | santiballario |
| **Hillar Juan Cruz** | 32177 | juanhillar |
| **Stefano Lautaro Diaz** | 34356 | - |

*   **Comisión:** S31
*   **URL del Repositorio:** [https://github.com/HillarJuanCruz/eflet-logistica/](https://github.com/HillarJuanCruz/eflet-logistica/)

---

## 2. Definición del Ámbito y Problemática

*   **Título del Proyecto:** Eflet / Sistema de Control Operativo Logístico.
*   **Ámbito de Aplicación:** Logística de Distribución Farmacéutica.
*   **Descripción del Problema:** 
La empresa tercerizada encargada de la distribución de medicamentos para una droguería opera actualmente con una gestión de flota basada en papel. La falta de un sistema centralizado impide conocer con exactitud el estado de las unidades, el cumplimiento de los tiempos de entrega y el control de gastos operativos vinculados al kilometraje. Esto genera falencias en los tiempos de entrega y falta de previsibilidad en el mantenimiento de los vehículos.

---

## 3. Objetivos del Sistema

### Objetivo General
Digitalizar la gestión operativa de la flota propia para optimizar el despacho y la trazabilidad de las hojas de ruta.

### Objetivos Específicos
*   Sustituir las planillas manuales por hojas de ruta digitales asignables a conductores.
*   Controlar el ciclo de vida de cada viaje (Salida, Llegada, Incidentes básicos).
*   Monitorear el estado legal y mecánico preventivo (VTV y Kilometraje) de los vehículos.
*   Generar un historial de entregas para auditoría interna.

---

## 4. Alcance del Proyecto

### Funcionalidades Principales (En el Alcance)
*   **Gestión de Flota Propia:** Alta, baja y modificación de camionetas, registrando carga máxima y vencimiento de VTV.
*   **Gestión de Hojas de Ruta (Viajes):** Creación de un viaje asociando un vehículo, un conductor y una lista de destinos (direcciones de farmacias).
*   **Gestión de Conductores:** Registro de personal habilitado para el transporte, incluyendo datos personales básicos, estado de disponibilidad y control de vencimiento de la licencia de conducir.
*   **Control de Estados del Envío:** Registro de estados por parte del conductor: *"En Depósito"*, *"En Viaje"*, *"Entregado"* y *"Finalizado"*.
*   **Registro de Auditoría de Vehículo:** Carga obligatoria de kilometraje antes de salir y al regresar, para calcular el uso de la unidad.
*   **Gestión de Incidentes Básicos:** El conductor podrá marcar una entrega como "No entregada" seleccionando un motivo predefinido (Ej: Local cerrado, Dirección incorrecta).

### Exclusiones (Fuera del Alcance)
*   **Gestión de Carga Detallada:** No se registrará el contenido del paquete (ej. nombre del medicamento, lote o temperatura). Se manejará la unidad "Bulto" o "Caja" de forma genérica.
*   **Seguimiento del Envío:** No habrá integración con mapas en tiempo real ni geolocalización activa por hardware.
*   **Gestión de Subcontratación:** El sistema solo funcionará para vehículos y empleados propios de la logística.
*   **Ruteo Automático:** El sistema no calculará la ruta más corta; el orden de las paradas lo define el administrador manualmente.
