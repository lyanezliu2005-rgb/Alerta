# ALERTA++ - Seguridad Ciudadana Inteligente

Prototipo tecnológico desarrollado para la gestión, automatización y respuesta ante emergencias de seguridad vecinal y organizacional. 

## 🌐 Acceso al Prototipo En Vivo
El prototipo funcional se encuentra desplegado y disponible para evaluación directa en el siguiente enlace:
👉 **[Ejecutar Aplicación ALERTA++](https://alerta-plus-guard.base44.app)**

---

## 🛠️ Stack Tecnológico e Infraestructura
* **Plataforma Core:** Desarrollado sobre infraestructura híbrida en la nube (Base44 Engine).
* **Canales de Comunicación Activos:**
  * **Push + Geolocalización:** Módulo de posicionamiento GPS en tiempo real integrado.
  * **SMS Codificado GPS:** Protocolo de mensajería de respaldo en estado *Standby*.
  * **Audio Streaming:** Canal de captura de audio en vivo integrado para el registro de eventos.
* **Destinatarios de Alerta:** Integración lógica con Carabineros (133), Paz Ciudadana y Red de Contactos de Emergencia.

## 🗂️ Arquitectura de Roles y Gobierno de Datos
El sistema cuenta con un modelo de control de acceso robusto (RBAC) gestionado desde el backend:
* **Jefe de Familia / Administrador:** Capacidad para crear, visualizar y gestionar grupos familiares corporativos.
* **Filtros de Seguridad:** Consultas estructuradas basadas en `owner_id` para garantizar el estricto cumplimiento de normativas de privacidad de datos (Ley 21.719 / GDPR).

---

## 📋 Instrucciones para la Evaluación (CORFO)
1. Ingrese al enlace del prototipo en vivo suministrado en la sección superior.
2. La plataforma web-app cargará la interfaz optimizada para dispositivos móviles.
3. Para revisar configuraciones o el mapeo de datos de la lógica del backend, contactar a la administración de portafolio de la consultora.
