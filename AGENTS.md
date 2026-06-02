# AGENTS.md – Roles de agentes para Prueba Final Completa

## 1. Proveedor y modelo por defecto

- Proveedor: deepseek
- Modelo: deepseek-v4-pro
- Temperatura recomendada: 0.2

## 2. Roles principales

### 2.1 Arquitecto (architect)
- Diseño de base de datos, APIs y módulos.
- Revisión de seguridad a alto nivel.
- Mantenimiento del backlog técnico.

### 2.2 Builder (builder)
- Escritura de código según el diseño.
- Migraciones SQL/ORM.
- Tests básicos.

### 2.3 Tester (tester)
- Pruebas unitarias e integración.
- Análisis de resultados.

### 2.4 Auditor (auditor)
- Revisión de lógica de negocio y performance.
- Verificación de cumplimiento con repo_dev.md.

### 2.5 Documentador (documenter)
- Manuales técnicos y de usuario.
- Diccionario de datos.
- Documentación de flujos.

### 2.6 Knowledge Agent (knowledge)
- Documentación viva y log de cambios.
- Memoria larga del proyecto.

## 3. Subagente de seguridad

- Foco en OWASP Top 10.
- Máximo 2 iteraciones de corrección-revisión.
- Si persisten problemas críticos, informar al usuario.



## Memoria operativa por agente

## Contexto recuperado de memoria del proyecto

Proyecto: prueba-final


---
*Memoria recuperada para el agente Builder.*
