# 🌿 Hander – App de Reserva de Masajes

<div align="center">

![Hander Logo](https://img.shields.io/badge/Hander-Masajes-c9a96e?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZD0iTTEyIDJDNi40NzcgMiAyIDYuNDc3IDIgMTJzNC40NzcgMTAgMTAgMTAgMTAtNC40NzcgMTAtMTBTMTcuNTIzIDIgMTIgMnoiIGZpbGw9IiNjOWE5NmUiLz48L3N2Zz4=)
![Version](https://img.shields.io/badge/version-1.0.0-blue?style=for-the-badge)
![PWA](https://img.shields.io/badge/PWA-Ready-green?style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-purple?style=for-the-badge)

**Reserva tu masaje en minutos. Relájate, nosotros nos encargamos.**

[Ver Demo](#) · [Reportar Bug](../../issues) · [Solicitar Feature](../../issues)

</div>

---

## 📱 Vista Previa

| Inicio | Reservar | Historial |
|--------|----------|-----------|
| ![Home](docs/screenshots/home.png) | ![Book](docs/screenshots/book.png) | ![History](docs/screenshots/history.png) |

---

## ✨ Características

| Feature | Descripción |
|--------|-------------|
| 🌸 **5 tipos de masajes** | Relajante, Deportivo, Terapéutico, Piedras Calientes, Reflexología |
| 📅 **Reserva fácil** | Proceso de 3 pasos: elige, elige fecha/hora, confirma |
| 📋 **Historial** | Todas tus citas pasadas y futuras en un solo lugar |
| 🔔 **Notificaciones** | Recordatorios configurables antes de tu cita |
| 👤 **Perfil** | Guarda tus datos para reservar más rápido |
| 📲 **Instalable** | Funciona como app nativa en Android e iOS |
| 🌐 **Offline** | Funciona sin internet gracias al Service Worker |
| 🎨 **Dark mode** | Diseño oscuro y elegante optimizado para móvil |

---

## 🚀 Instalación en Android

### Método 1: Instalar como PWA (Recomendado)

1. Abre **Google Chrome** en tu Android
2. Navega a la URL de la app
3. Toca el banner **"Instalar Hander"** que aparece automáticamente
4. O ve al menú (⋮) → **"Añadir a pantalla de inicio"**
5. ¡Listo! La app aparece en tu pantalla como cualquier otra app

### Método 2: Instalar con GitHub Pages

1. Haz fork de este repositorio
2. Ve a **Settings → Pages**
3. En "Source" selecciona `main` branch y carpeta `/` (root)
4. La app estará disponible en `https://tu-usuario.github.io/hander/`
5. Abre esa URL en Chrome mobile e instala

### Método 3: Servidor local

```bash
# Clona el repositorio
git clone https://github.com/tu-usuario/hander.git
cd hander

# Opción A: Python
python3 -m http.server 8080

# Opción B: Node.js
npx serve .

# Opción C: PHP
php -S localhost:8080
```

Abre `http://localhost:8080` en tu navegador.

---

## 📂 Estructura del Proyecto

```
hander/
├── index.html          # App principal (HTML + CSS + JS en un archivo)
├── manifest.json       # Configuración PWA
├── sw.js               # Service Worker (offline + notificaciones)
├── icons/              # Iconos para la app
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-192.png    ← Ícono principal
│   ├── icon-384.png
│   └── icon-512.png
├── docs/
│   ├── screenshots/    # Capturas de pantalla
│   └── DEPLOYMENT.md   # Guía de despliegue
└── README.md           # Este archivo
```

---

## 💆 Tipos de Masajes

| Tipo | Duración | Precio | Descripción |
|------|----------|--------|-------------|
| 🌸 Relajante | 60 min | $35.000 | Técnica suave para liberar tensiones y estrés |
| 💪 Deportivo | 75 min | $42.000 | Presión profunda en grupos musculares |
| 🩺 Terapéutico | 60 min | $38.000 | Zonas específicas con dolor o contracturas |
| 🪨 Piedras Calientes | 90 min | $55.000 | Relajación profunda con piedras volcánicas |
| 🦶 Reflexología | 45 min | $28.000 | Puntos de presión en pies y manos |

---

## 🔧 Tecnologías

- **HTML5** – Estructura semántica
- **CSS3** – Variables, Grid, Flexbox, animaciones
- **JavaScript (ES6+)** – Vanilla JS, sin dependencias
- **Service Worker API** – Soporte offline
- **Web App Manifest** – Instalación PWA
- **LocalStorage** – Persistencia de datos local
- **Push API** – Notificaciones push
- **Web Notifications API** – Notificaciones del sistema

---

## 📱 Compatibilidad

| Plataforma | Soporte |
|-----------|---------|
| Android (Chrome) | ✅ Completo – instalable como APK |
| iOS (Safari) | ✅ Añadir a pantalla de inicio |
| Desktop (Chrome/Edge) | ✅ Instalable como app de escritorio |
| Firefox | ⚠️ Funcional sin instalación |
| Samsung Internet | ✅ Instalable |

---

## 🎨 Diseño

- **Paleta**: Oscuro (#0d0d14) con acentos dorados (#c9a96e)
- **Tipografía**: Cormorant Garamond (títulos) + DM Sans (texto)
- **Estilo**: Luxury spa – refinado, elegante, sereno
- **Animaciones**: CSS-only, suaves y no intrusivas

---

## 🔔 Sistema de Notificaciones

La app soporta 3 tipos de notificaciones configurables desde el perfil:

1. **Recordatorio de cita** – 24 horas antes del masaje
2. **Confirmaciones** – Al confirmar una nueva reserva
3. **Promociones** – Ofertas y descuentos especiales

> Las notificaciones push requieren HTTPS para funcionar en producción.

---

## 🗄️ Datos y Privacidad

Todos los datos se almacenan **localmente en el dispositivo** usando `localStorage`. No hay servidor backend ni base de datos externa. Los datos incluyen:

- `hander_bookings` – Historial de reservas
- `hander_profile` – Datos del perfil
- `hander_notifs` – Preferencias de notificaciones

El usuario puede eliminar todos sus datos desde **Perfil → Borrar todos mis datos**.

---

## 🚢 Despliegue en Producción

### GitHub Pages (Gratis)

```yaml
# .github/workflows/deploy.yml
name: Deploy to GitHub Pages
on:
  push:
    branches: [main]
jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
```

### Netlify (Gratis)

1. Conecta tu repositorio en [netlify.com](https://netlify.com)
2. Build command: `(vacío)`
3. Publish directory: `/`
4. ¡Deploy automático!

### Vercel (Gratis)

```bash
npm i -g vercel
vercel --prod
```

---

## 🤝 Contribuir

1. Fork el proyecto
2. Crea tu rama (`git checkout -b feature/nueva-funcionalidad`)
3. Commit (`git commit -m 'feat: agrega nueva funcionalidad'`)
4. Push (`git push origin feature/nueva-funcionalidad`)
5. Abre un Pull Request

---

## 📄 Licencia

Distribuido bajo la licencia MIT. Ver `LICENSE` para más información.

---

## 📞 Contacto

**Hander Masajes** – Tu bienestar, nuestra prioridad.

---

<div align="center">
Hecho con ❤️ para <strong>Hander</strong>
</div>
