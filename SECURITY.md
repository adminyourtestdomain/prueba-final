# SECURITY.md – Lineamientos de seguridad para Prueba Final Completa

## 1. Contexto

Este proyecto (web_fullstack, fastapi) maneja información que debe protegerse según buenas prácticas.

## 2. Credenciales y secretos

- Usar `.env` para todas las credenciales.
- `.env` nunca se versiona en Git.
- No hardcodear tokens, passwords ni API keys.

## 3. OWASP Top 10

- Minimizar exposición de endpoints.
- Validar y sanitizar inputs.
- Proteger contra inyección SQL, XSS, CSRF.
- Configurar CORS adecuadamente.
- Manejar errores sin revelar detalles internos.

## 4. SSH y FTP

- Restringir operaciones a las rutas permitidas.
- Usar workflows de GitHub Actions para deploy.

## 5. Revisión periódica

- El subagente de seguridad revisa el código en cada iteración mayor.
- Atender riesgos de severidad alta antes de producción.
