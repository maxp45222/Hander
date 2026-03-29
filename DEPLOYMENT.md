# 🚀 Guía de Despliegue – Hander

## Opción 1: GitHub Pages (RECOMENDADO – GRATIS)

### Paso a paso

1. **Sube el proyecto a GitHub**
   ```bash
   git init
   git add .
   git commit -m "feat: initial Hander app"
   git remote add origin https://github.com/TU_USUARIO/hander.git
   git push -u origin main
   ```

2. **Activa GitHub Pages**
   - Ve a tu repositorio en GitHub
   - Settings → Pages
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)`
   - Guarda

3. **Tu URL será:**
   ```
   https://TU_USUARIO.github.io/hander/
   ```

4. **Instala en Android**
   - Abre Chrome en tu Android
   - Navega a la URL de arriba
   - Aparece el banner de instalación automáticamente
   - O: menú (⋮) → "Añadir a pantalla de inicio"

---

## Opción 2: Netlify Drop (Sin cuenta necesaria)

1. Ve a [app.netlify.com/drop](https://app.netlify.com/drop)
2. Arrastra la carpeta `hander/` completa
3. Obtienes una URL inmediatamente
4. Instala en Android desde esa URL

---

## Opción 3: Servidor propio con NGINX

```nginx
server {
    listen 443 ssl;
    server_name tu-dominio.cl;

    ssl_certificate /path/to/cert.pem;
    ssl_certificate_key /path/to/key.pem;

    root /var/www/hander;
    index index.html;

    # Headers PWA
    add_header Cache-Control "public, max-age=31536000" always;
    location /sw.js {
        add_header Cache-Control "no-cache";
    }

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

---

## ⚠️ Requisitos para PWA completa

| Requisito | Por qué |
|-----------|---------|
| HTTPS | Service Worker solo funciona en HTTPS |
| manifest.json | Necesario para "Añadir a inicio" |
| Ícono 192px | Requerido por Chrome |
| sw.js | Para funcionalidad offline |

---

## 📲 Generar APK nativa (Avanzado)

Si necesitas un `.apk` real para distribuir en Play Store:

### Con Capacitor (Ionic)

```bash
# Instalar dependencias
npm install @capacitor/core @capacitor/cli @capacitor/android

# Inicializar
npx cap init Hander com.hander.app

# Copiar web app
npx cap add android
npx cap copy

# Abrir en Android Studio
npx cap open android
```

Luego en Android Studio: **Build → Build Bundle(s)/APK(s) → Build APK(s)**

### Con PWABuilder (Sin código)

1. Ve a [pwabuilder.com](https://www.pwabuilder.com)
2. Ingresa la URL de tu app (necesita estar publicada con HTTPS)
3. Selecciona **Android**
4. Descarga el `.apk` generado automáticamente
5. Instala con `adb install hander.apk` o transfiere al teléfono

---

## 🔔 Activar Push Notifications en producción

Para notificaciones push reales necesitas:

1. Generar claves VAPID:
   ```bash
   npx web-push generate-vapid-keys
   ```

2. Configurar un servidor backend (Node.js ejemplo):
   ```javascript
   const webpush = require('web-push');
   webpush.setVapidDetails(
     'mailto:tu@email.com',
     PUBLIC_KEY,
     PRIVATE_KEY
   );
   ```

3. Guardar la suscripción del usuario y enviar notificaciones desde el backend.

---

*Documentación Hander v1.0.0*
