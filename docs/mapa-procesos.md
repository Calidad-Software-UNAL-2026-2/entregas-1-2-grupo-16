# Mapa de Procesos y Modelo de Ciclo de Vida — Screen Reader

> Generado con el workflow de flujo único. La definición formal del
> modelo de ciclo de vida (justificación, orden, relación entre
> procesos) se documenta en la wiki, página `04c-Modelo-Ciclo-Vida`,
> no en este archivo.

## Proceso: Definición de Necesidades y Requisitos de los Interesados

- **Entradas:** Documento de Visión; perfiles de usuario final, administrador e instituciones aliadas.
- **Actividades:** Elicitar expectativas mediante entrevistas o encuestas; priorizar necesidades de autonomía, navegación y soporte.
- **Salidas:** Catálogo de necesidades de los interesados; perfiles de usuario y escenarios de uso.
- **Recursos:** Usuarios con discapacidad visual, ONG, educadores, técnicas de elicitación (BABOK v3).

## Proceso: Definición de Requisitos del Sistema/Software

- **Entradas:** Necesidades de los interesados; restricciones tecnológicas y de calidad.
- **Actividades:** Redactar requisitos funcionales (carga PDF/Word/HTML, lectura, Braille, IA) y no funcionales; validar trazabilidad y criterios de aceptación.
- **Salidas:** Especificación de Requisitos de Software (SRS); matriz de trazabilidad.
- **Recursos:** Herramientas de gestión de requisitos, estándares BABOK v3 / IEEE 29148, analistas.

## Proceso: Definición de la Arquitectura

- **Entradas:** SRS; requisitos de compatibilidad multiplataforma, escalabilidad y seguridad.
- **Actividades:** Diseñar la arquitectura modular; seleccionar stack (Python, motores TTS/NLP, protocolos USB/Bluetooth); definir interfaces externas.
- **Salidas:** Documento de Arquitectura de Software; diagramas de componentes y despliegue.
- **Recursos:** Herramientas de modelado (UML/C4), arquitecto de software.

## Proceso: Definición del Diseño

- **Entradas:** Documento de Arquitectura; requisitos de usabilidad y accesibilidad.
- **Actividades:** Diseñar la interfaz intuitiva y botones accesibles; especificar flujos de comandos de voz, estructuras de datos y manejo de errores.
- **Salidas:** Prototipos de interfaz accesibles; especificaciones de diseño detallado de módulos.
- **Recursos:** Herramientas de diseño UX/UI (Figma), guías de diseño accesible, diseñadores.

## Proceso: Implementación

- **Entradas:** Diseño detallado; SRS; estándares de codificación.
- **Actividades:** Programar módulos en Python; integrar algoritmos de reconocimiento de texto, NLP y síntesis de voz; aplicar encriptación y autenticación.
- **Salidas:** Código fuente ejecutable; pruebas unitarias; documentación técnica del código.
- **Recursos:** IDEs, librerías Python/IA, repositorios de código, desarrolladores.

## Proceso: Integración

- **Entradas:** Módulos de software implementados; drivers de líneas Braille; APIs externas.
- **Actividades:** Ensamblar el lector de archivos, motor TTS, comandos de voz, IA de contextualización y hardware Braille; ejecutar pruebas de integración.
- **Salidas:** Sistema integrado funcional; reportes de pruebas de integración.
- **Recursos:** Entornos de integración continua, dispositivos físicos y periféricos Braille, desarrolladores.

## Proceso: Verificación

- **Entradas:** Sistema integrado; SRS; criterios de calidad.
- **Actividades:** Ejecutar pruebas funcionales, de seguridad, de compatibilidad multiplataforma y de estrés (respuesta < 2 s, sin bloqueos).
- **Salidas:** Informes de verificación; registro de defectos corregidos; evidencia de cumplimiento técnico.
- **Recursos:** Suites de pruebas automatizadas, herramientas de pruebas de estrés (JMeter/Locust), equipo QA.

## Proceso: Transición

- **Entradas:** Sistema verificado; planes de despliegue; guías de usuario accesibles.
- **Actividades:** Instalar la aplicación en los entornos objetivo (web, móvil, PC); configurar cuentas de administrador; preparar documentación de uso.
- **Salidas:** Aplicación desplegada en producción; manuales de usuario y administrador en formato accesible.
- **Recursos:** Tiendas de aplicaciones/servidores, personal de despliegue, instituciones piloto.

## Proceso: Validación

- **Entradas:** Sistema desplegado; necesidades de los interesados; metas de satisfacción.
- **Actividades:** Conducir sesiones de pruebas de usabilidad con usuarios reales con discapacidad visual; aplicar encuesta SUS (> 68) y medir satisfacción (> 85%).
- **Salidas:** Informe de validación de usuario; resultados SUS; acta de aceptación de la solución.
- **Recursos:** Grupo focal de usuarios con discapacidad visual, formularios accesibles, analista UX/QA.

## Proceso: Mantenimiento

- **Entradas:** Sistema en operación; feedback de usuarios; reportes de soporte técnico.
- **Actividades:** Recopilar y categorizar sugerencias; desarrollar parches y nuevas funcionalidades; desplegar actualizaciones en segundo plano sin interrumpir el servicio.
- **Salidas:** Nuevas versiones del software; historial de actualizaciones; tickets de soporte resueltos.
- **Recursos:** Panel de administración, sistema de feedback, pipeline de despliegue continuo, equipo de soporte y desarrollo.

