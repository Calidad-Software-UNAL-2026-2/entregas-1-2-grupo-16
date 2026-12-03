# Mapa de Procesos — Screen Reader

> Generado automáticamente mediante el workflow de flujo único (Paso 3).
> La caracterización completa (incluyendo procesos estratégicos, de apoyo y
> justificación de *tailoring*) se encuentra en la wiki, página
> `03a-Mapa-Procesos-Caracterizacion`. La definición formal del modelo de
> ciclo de vida se documenta en `04c-Modelo-Ciclo-Vida`.

## Proceso: Definición de Necesidades y Requisitos de los Interesados

- **Entradas:** Modelo verbal extendido (compatibilidad con líneas Braille y generación automática de contextualización previa); necesidades de negocio (mitigación de barreras de acceso, infraestructura inclusiva para entidades y optimización de la interacción digital); perfiles de actores (usuarios con discapacidad visual y sordoceguera, administrador del sistema, ONG, educadores, bibliotecas y desarrolladores).
- **Actividades:** Elicitar expectativas de autonomía, privacidad y navegación multiplataforma (smartphones, tabletas y PC); identificar necesidades de administración de cuentas, verificación de accesibilidad documental, soporte técnico y canales de retroalimentación con instituciones aliadas; priorizar necesidades por actor.
- **Salidas:** Catálogo de actores y necesidades de los interesados (`02b-Actores`, `02c-Necesidades-Negocio`, `02d-Necesidades-Interesados`); escenarios de uso para lectura auditiva y táctil.
- **Recursos:** Marco **BABOK v3**, usuarios con discapacidad visual, representantes de ONG, educadores, bibliotecas y analistas de negocio.

## Proceso: Definición de Requisitos del Sistema/Software

- **Entradas:** Catálogo de necesidades de los interesados; restricciones tecnológicas (multiplataforma, hardware Braille, APIs de IA) y umbrales de calidad del proyecto.
- **Actividades:** Desglosar requisitos funcionales atómicos y verificables en los 7 módulos del sistema (Carga de documentos PDF/Word/HTML, Lectura en tiempo real, Controles de navegación, Gestión de usuarios, Actualización del sistema, Compatibilidad con líneas Braille y Generación automática de contextualización); especificar requisitos no funcionales (rendimiento <= 2 s en carga/Braille y < 3 s en IA, disponibilidad 99.5%, SUS > 68, encriptación y autenticación) y requisitos de interfaz externa; validar trazabilidad y criterios de aceptación.
- **Salidas:** Especificación de Requisitos de Software (SRS) gestionada en **GitHub Issues** (módulos padre y sub-issues RF/RNF) y Wiki (`02e-Requisitos-Interfaz`); matriz de trazabilidad.
- **Recursos:** Estándares **BABOK v3** e **IEEE 29148**, **GitHub Issues** y **Projects** (vista Registro de Requisitos), analistas de requisitos.

## Proceso: Definición de la Arquitectura

- **Entradas:** Especificación de Requisitos de Software (RF, RNF y requisitos de interfaz); requisitos de escalabilidad modular, disponibilidad (99.5%) y seguridad.
- **Actividades:** Diseñar una arquitectura modular y escalable multiplataforma (smartphones, tabletas y PC); definir la integración del stack en Python (`pypdf`/`pdfplumber`, `python-docx`, `BeautifulSoup`), servicios de NLP (`spaCy`, `Hugging Face` o APIs como OpenAI, Google AI Studio y Anthropic), motores TTS (Amazon Polly / OpenAI Audio) y la capa de traducción/control Braille (`Liblouis`/`louis` y controlador `BRLTTY` vía USB/Bluetooth); especificar políticas de encriptación en almacenamiento temporal y tránsito, así como el despliegue de actualizaciones en segundo plano.
- **Salidas:** Documento de Arquitectura de Software; diagramas de componentes, despliegue e interfaces externas; decisiones arquitectónicas justificadas.
- **Recursos:** Herramientas de modelado (UML/C4), documentación técnica de APIs (NLP/TTS) y `BRLTTY`, arquitecto de software.

## Proceso: Definición del Diseño

- **Entradas:** Documento de Arquitectura de Software; requisitos de usabilidad y accesibilidad (SUS > 68, navegación intuitiva y retroalimentación audible diferenciada).
- **Actividades:** Diseñar la interfaz gráfica accesible y los botones de navegación para smartphones, tabletas y PC; especificar flujos de interacción por comandos de voz, navegación secuencial de archivos y pulsaciones físicas de líneas Braille; definir el catálogo de audios pregrabados para eventos críticos (carga, errores, hipervínculos, conexión/desconexión Braille) con tono o efecto distinguible del texto narrado; diseñar el panel administrativo (usuarios, accesibilidad documental, soporte, feedback e historial de versiones) y el mecanismo de persistencia de posición exacta de lectura.
- **Salidas:** Prototipos de interfaz accesible; especificación de diseño detallado de módulos, estructuras de datos, flujos de voz y manejo limpio de errores sin cierre forzado.
- **Recursos:** Herramientas UX/UI (Figma), pautas de accesibilidad (**WCAG**), diseñadores UX/UI y arquitectos de software.

## Proceso: Implementación

- **Entradas:** Especificaciones de diseño detallado; SRS; estándares de codificación y normas de encriptación del proyecto.
- **Actividades:** Codificar en Python los módulos de extracción de texto (`pypdf`/`pdfplumber`, `python-docx`, `BeautifulSoup`), reconocimiento de jerarquía y metadatos, lectura en tiempo real (TTS), comandos de voz, contextualización previa con IA (omitible y recuperable), traducción Braille (`louis`/`Liblouis`) y persistencia de progreso; implementar el panel de gestión de usuarios, soporte y feedback; programar la reproducción de audios pregrabados, la encriptación de datos sensibles y la autenticación robusta de administradores; escribir pruebas unitarias.
- **Salidas:** Código fuente ejecutable versionado; suite de pruebas unitarias; documentación técnica del código.
- **Recursos:** IDEs, Python y librerías (`pypdf`, `pdfplumber`, `python-docx`, `BeautifulSoup`, `spaCy`, `louis`), SDKs de IA/TTS, Git/GitHub, desarrolladores de software.

## Proceso: Integración

- **Entradas:** Módulos de software implementados y probados unitariamente; APIs externas de NLP y TTS (Amazon Polly, OpenAI/Google AI Studio/Anthropic); controlador `BRLTTY` y líneas físicas Braille.
- **Actividades:** Ensamblar el flujo completo de carga de archivos, contextualización por IA, lectura en voz alta y controles de navegación; integrar la comunicación bidireccional USB/Bluetooth con pantallas Braille mediante `BRLTTY` garantizando sincronización simultánea entre audio y pines táctiles, actualización exclusiva del documento en primer plano y pausa automática con conservación de posición ante conexiones/desconexiones; acoplar el módulo de administración y actualizaciones en segundo plano; ejecutar pruebas de integración.
- **Salidas:** Sistema **Screen Reader** integrado funcional; reportes de pruebas de integración de software, APIs y hardware Braille.
- **Recursos:** Entornos de integración continua (**GitHub Actions**), dispositivos móviles y PC, líneas Braille físicas, controlador `BRLTTY`, desarrolladores.

## Proceso: Verificación

- **Entradas:** Sistema integrado funcional; SRS (requisitos funcionales, no funcionales y criterios de aceptación); Plan de Gestión de la Calidad.
- **Actividades:** Ejecutar pruebas funcionales sobre los 7 módulos y sus criterios de aceptación (errores verbales de carga, alerta de hipervínculos, pregunta verbal al desconectar Braille sin voz activa); ejecutar pruebas de rendimiento y estrés verificando carga/lectura/Braille <= 2 s (99.5% de los casos), contextualización IA < 3 s sin bloqueo y estabilidad ante archivos corruptos o alternancia rápida entre PDF, Word y HTML; verificar compatibilidad multiplataforma, encriptación de datos, autenticación administrativa y disponibilidad del 99.5%.
- **Salidas:** Informes de verificación técnica y de estrés; registro de defectos corregidos; evidencia objetiva de cumplimiento normativo y de calidad.
- **Recursos:** Suites de pruebas automatizadas, herramientas de carga y estrés (JMeter/Locust), dispositivos de prueba (smartphones, tabletas, PC, líneas Braille), equipo QA.

## Proceso: Transición

- **Entradas:** Sistema verificado y aprobado; planes de despliegue multiplataforma; documentación accesible para usuarios y administradores.
- **Actividades:** Desplegar la aplicación en los entornos objetivo (smartphones, tabletas y PC) y en instituciones educativas, bibliotecas y ONG piloto; configurar cuentas iniciales de administrador, canales de soporte y sistema de recepción de feedback; entregar guías de uso y manuales en formatos accesibles (audio/texto estructurado/Braille).
- **Salidas:** Aplicación **Screen Reader** desplegada en entorno operativo; manuales accesibles de usuario y administrador; acta de entrega a entornos piloto.
- **Recursos:** Servidores/tiendas de distribución, instituciones aliadas (bibliotecas, centros educativos, ONG), personal de despliegue y soporte.

## Proceso: Validación

- **Entradas:** Sistema desplegado en entorno operativo; necesidades de negocio y de los interesados; metas de usabilidad y satisfacción (SUS > 68 y satisfacción > 85%).
- **Actividades:** Conducir sesiones de pruebas de usabilidad con usuarios reales con discapacidad visual (incluyendo escenarios de uso con línea Braille y contextualización previa por IA); evaluar claridad de la contextualización, coherencia con el documento original y diferenciación auditiva de alertas; aplicar el cuestionario **System Usability Scale (SUS)** y encuestas de satisfacción junto con instituciones aliadas.
- **Salidas:** Informe de validación de usuario; resultados oficiales del puntaje SUS (> 68) e índice de satisfacción (> 85%); acta de aceptación de la solución.
- **Recursos:** Grupo focal de usuarios con discapacidad visual, educadores y ONG, formularios accesibles de evaluación SUS, analistas UX/QA.

## Proceso: Mantenimiento

- **Entradas:** Sistema en operación; feedback y sugerencias enviadas por usuarios finales e instituciones desde la interfaz accesible; tickets de soporte técnico y reportes de fallos.
- **Actividades:** Consultar, categorizar y priorizar el feedback recibido; gestionar y resolver solicitudes de soporte técnico; desarrollar parches, correcciones de accesibilidad y nuevas funcionalidades; ejecutar la instalación de actualizaciones en segundo plano sin interrumpir sesiones de lectura activas; notificar verbalmente los cambios al usuario en su siguiente acceso y registrar el historial de versiones.
- **Salidas:** Nuevas versiones y parches desplegados sin interrupción del servicio; historial actualizado de versiones; tickets de soporte resueltos y feedback atendido.
- **Recursos:** Panel de administración, canal de feedback accesible, pipeline de despliegue continuo, registro de versiones, equipo de soporte y desarrollo.

