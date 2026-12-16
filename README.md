# GatisBank Mobile

Simulador educativo de banca digital, pensado como PWA mobile-first.

## Estructura
- `frontend/`: interfaz web instalable y experiencia local de demostración.
- `backend/`: API Node.js mínima con endpoint de estado.

## Ejecutar frontend
Abre `frontend/index.html` mediante un servidor estático para probar la PWA. Para instalarla, sirve el sitio mediante HTTPS.

## Ejecutar API
Requiere Node.js 20 o superior:
```sh
cd backend
npm start
```
Consulta `/api/health`.

## Seguridad y alcance
Todas las operaciones financieras de la interfaz son simulaciones locales. La API actual solo ofrece un health check. No procesa dinero, no se conecta a bancos, operadores, servicios de pago ni sistemas QR reales. No introduzcas datos bancarios, contraseñas ni información sensible.
