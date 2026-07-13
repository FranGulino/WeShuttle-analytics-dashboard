# WeShuttle — Analytics Dashboard 📊

### 🏢 Central Inteligente de Monitoreo Consolidado y Business Intelligence

**WeShuttle Analytics Dashboard** es el centro de control operativo y analítico del ecosistema WeShuttle. Actúa como una plataforma unificada encargada de recopilar, cruzar y visualizar en tiempo real métricas críticas de reputación, demanda y finanzas provenientes de las cuatro aplicaciones satélites del ecosistema: **Rider App**, **Driver App**, **Payments App** y **Feedback App**.

Desarrollada bajo una filosofía **stateless (sin persistencia propia)**, la aplicación garantiza consistencia absoluta de los datos mediante agregación en tiempo real y comunicación segura de servidor a servidor.

---

## 🚀 Despliegue y Acceso Corporativo

* **🔗 URL de Producción:** [https://etapa-3-analytics-dashboard-weshutt.vercel.app](https://etapa-3-analytics-dashboard-weshutt.vercel.app)
* **🔒 Restricción perimetral:** La plataforma está restringida exclusivamente para operadores con rol de **Administrador**. Cualquier intento de ingreso por parte de usuarios finales (Pasajeros o Conductores) es interceptado por las políticas de control de Clerk y redireccionado automáticamente al módulo de accesos no autorizados (`/unauthorized`).

### 🔑 Credenciales de Auditoría para Pruebas:

| Perfil | Email de Prueba | Contraseña | Nivel de Acceso |
| :--- | :--- | :--- | :--- |
| **Administrador** | `admin+clerk_test@iaw.com` | `iawuser#` | **Acceso Completo** (Dashboard, Payments, Ratings, Riders, Drivers, Settings) |

---

## 📸 Recorrido Visual de las Secciones

### Paneles Operativos Principales
Aquí se consolidan las métricas clave de salud financiera, flujos de caja distribuidos y auditoría reactiva de comentarios críticos.

| Dashboard Consolidado (Demanda) | Módulo de Finanzas (Payments) | Auditoría de Reputación (Ratings) |
| :---: | :---: | :---: |
| <img src="https://github.com/user-attachments/assets/6b58d692-c76f-4358-81a9-1cebc74dc5ae" width="100%" alt="Dashboard Demanda" /> | <img src="https://github.com/user-attachments/assets/9cfb1b43-2002-4c70-8541-e0239beb39f2" width="100%" alt="Módulo Payments" /> | <img src="https://github.com/user-attachments/assets/628095a6-2264-475e-9515-82a80953f49e" width="100%" alt="Auditoría Ratings" /> |

### Segmentación, Gestión de Flota y Configuración
Paneles dedicados al análisis granular de usuarios, choferes y personalización de la interfaz operativa.

| Métricas de Pasajeros (Riders VIP) | Análisis de Reputación de Choferes (Drivers) |
| :---: | :---: |
| <img src="https://github.com/user-attachments/assets/00db546a-f8d5-411b-85f2-470adaf1f64c" width="100%" alt="Métricas Riders" /> | <img src="https://github.com/user-attachments/assets/6a929d34-c3ec-4418-b6d8-767148ecf571" width="100%" alt="Reputación Drivers" /> |

| Panel de Configuración (Settings / Control de Contraste) |
| :---: |
| <img src="https://github.com/user-attachments/assets/f0a0639f-1541-48f0-8dca-56222348f57a" width="100%" alt="Settings Mode" /> |

---

## 🛠️ Tech Stack (Ecosistema Tecnológico)

* **Framework:** Next.js 15 (App Router) con TypeScript para asegurar la robustez de los contratos de interfaces.
* **Visualización de Datos:** **Recharts** (Gráficos dinámicos SVG con aceleración por hardware en tooltips y cursores).
* **Autenticación & RBAC:** **Clerk Auth** para el Control de Acceso Basado en Roles (Role-Based Access Control).
* **Estilos:** Tailwind CSS con arquitectura de tokens de diseño adaptativos.
* **Despliegue:** Vercel Pro.

---

## 🧠 Decisiones de Diseño & Desafíos Técnicos Resueltos

### 1. Arquitectura de Agregación Real-Time y Stateless
Por motivos de optimización de infraestructura, consistencia de datos y reducción de costos, se tomó la decisión de **prescindir de una base de datos independiente** para el dashboard. 
* **El desafío:** Consolidar datos de 4 microservicios distintos sin generar desfasajes de información o redundancias.
* **La solución:** Implementar un modelo de agregación en caliente. El dashboard funciona como un orquestador que realiza peticiones directas vía API a las apps satélites al momento de la carga de la vista, eliminando la necesidad de procesos complejos de sincronización o tareas en segundo plano (*cron jobs*).

### 2. Resiliencia Perimetral y Tolerancia a Fallos (Tolerance Failover)
En un ecosistema distribuido, la caída de un servicio no puede derribar toda la plataforma de analítica. El dashboard cuenta con un sistema reactivo de monitoreo de estado de red.
* Si un microservicio externo experimenta latencia o se encuentra caído, el sistema lo detecta asíncronamente a nivel de servidor.
* En lugar de lanzar un error crítico (*Crash*), la interfaz renderiza indicadores visuales de **Offline** en la cabecera de la aplicación y continúa operando de forma resiliente con los datos de los servicios disponibles.

### 3. Integración Segura Server-to-Server
Toda la extracción de métricas sensibles y transaccionales está protegida de extremo a extremo. Las llamadas a las APIs externas se realizan exclusivamente del lado del servidor (*Server-Side*) inyectando cabeceras de autorización firmadas (`Authorization: Bearer <Secret_Key>`), impidiendo que los tokens queden expuestos en el navegador del cliente.

---

## 🗂️ Módulos Clave del Sistema

1. **Dashboard Central:** Muestra el volumen total de reservas y tendencias dinámicas de demanda horaria y geográfica a nivel global.
2. **Payments & Finanzas:** Monitoreo analítico de ingresos brutos, estados de transacción de pasarelas de pago externas y flujos de caja.
3. **Ratings (Auditoría de Calidad):** Alerta en tiempo real sobre comentarios críticos (1 y 2 estrellas) ingresados en la *Feedback App*, permitiendo una rápida acción ante contingencias en el servicio.
4. **Riders (Pasajeros):** Análisis de conversión de destinos corporativos más elegidos y algoritmos de segmentación de usuarios de riesgo o cuentas VIP.
5. **Drivers (Choferes):** Matriz de control de rendimiento de la flota de conductores, tasas de aceptación de pools y reputación generalizada.
6. **Settings:** Capa de configuración visual global para alternar dinámicamente entre los modos de contraste **Light / Dark Mode** optimizando la visualización en entornos de operaciones 24/7.
