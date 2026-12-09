# 📊 Apex Contabilidad & Finanzas — Modern Fintech Landing Page

Una landing page moderna, minimalista y de alta conversión diseñada para firmas de contadores, despachos fiscales y consultoras de CFO fraccional. Inspirada en la estética UI de plataformas Fintech líderes como **Stripe**, **Mercury** y **Linear**.

Incluye un **CMS Visual integrado en el navegador** que permite personalizar en tiempo real el branding, paleta de colores, modo oscuro y textos principales sin tocar una sola línea de código.

---

## ✨ Características Principales

- **🎨 Personalizador Visual en Tiempo Real (Drawer):**
  - Edición en vivo del nombre de la firma, correo, teléfono/WhatsApp, dirección y textos principales del Hero.
  - Selector dinámico de **Color de Acento** (Esmeralda, Azul Corporativo, Índigo Fintech, Ámbar Ejecutivo).
  - Interruptor de **Modo Claro / Modo Oscuro**.
  - Exportación de la configuración personalizada en formato `.json`.
- **💳 Sección de Planes y Tarifas Interactiva:**
  - Diseño de alto contraste sobre fondo azul marino profundo (`#0F172A`).
  - Interruptor funcional entre **Pago Mensual** y **Pago Anual (-15% de descuento)**.
- **📈 Dashboard UI Simulado (Hero Section):**
  - Tarjeta flotante con efecto *glassmorphism*, indicadores clave de ahorro fiscal y gráfico de barras de flujo de caja.
- **⚡ Arquitectura Cero Dependencias:**
  - Construido en un único archivo `index.html` autocontenido para despliegue instantáneo.

---

## 🛠️ Tecnologías Utilizadas

- **HTML5 Semántico**
- **Tailwind CSS** (vía CDN con configuración de fuentes y modo oscuro `class`)
- **JavaScript Vanilla (ES6+)** para la reactividad del personalizador, modales y cambio de tarifas.
- **Lucide Icons** para iconografía geométrica de trazo fino.
- **Google Fonts:** *Plus Jakarta Sans* (títulos) e *Inter* (cuerpo de texto).

---

## 📁 Estructura del Repositorio

```text
├── index.html                  # Landing page completa con personalizador visual integrado
├── prompt_lovable_contadores.md # Prompt maestro optimizado para generar/iterar en Lovable
└── README.md                   # Documentación del proyecto
```

---

## 🚀 Cómo Usar o Desplegar

### 1. Vista Local Instantánea
1. Clona este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   ```
2. Abre el archivo `index.html` directamente en cualquier navegador web moderno (Chrome, Edge, Safari, Firefox). No requiere instalación de `node_modules` ni compilación.

### 2. Despliegue Gratuito en GitHub Pages
1. Sube los archivos a tu repositorio en GitHub.
2. Ve a **Settings** > **Pages**.
3. En la sección **Build and deployment**, selecciona la rama `main` y la carpeta `/ (root)`.
4. Haz clic en **Save** y tu landing page estará en línea en menos de un minuto.

### 3. Uso con Lovable (Opcional)
Si deseas convertir este diseño en una aplicación React/Vite completa con backend:
1. Abre [Lovable](https://lovable.dev).
2. Copia el contenido de `prompt_lovable_contadores.md` y pégalo en el chat del proyecto.

---

## 🎨 Guía Rápida de Personalización

1. Abre la página en tu navegador.
2. Haz clic en el botón flotante **"Personalizar Página"** ubicado en la esquina inferior izquierda.
3. Ajusta los colores, textos y datos de contacto desde el panel lateral.
4. Haz clic en **"Exportar JSON"** para guardar una copia de tu configuración.

---

## 📄 Licencia

Este proyecto está bajo la Licencia MIT. Siéntete libre de usarlo, modificarlo y adaptarlo para tus proyectos comerciales o personales.