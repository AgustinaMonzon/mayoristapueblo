# 🛒 Tienda Pueblo

[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-000000?style=flat-square&logo=vercel)](https://tiendapueblo.com.ar)
[![PWA](https://img.shields.io/badge/PWA-Enabled-00A8E8?style=flat-square)](https://tiendapueblo.com.ar)
[![JavaScript](https://img.shields.io/badge/JavaScript-Vanilla-yellow?style=flat-square&logo=javascript)](https://developer.mozilla.org/es/docs/Web/JavaScript)

> **Plataforma de comercio electrónico minorista y mayorista con catálogo dinámico, gestión de productos y pedidos mediante WhatsApp.**

Tienda Pueblo es un proyecto de desarrollo web realizado para un comercio de tecnología, hogar, belleza y accesorios, ubicado en Rosario, Santa Fe, Argentina.

La plataforma permite consultar productos, explorar categorías, gestionar favoritos y preparar pedidos mediante WhatsApp. También incorpora un panel de administración independiente para facilitar la gestión y actualización del catálogo.

🌐 **Sitio en producción:** [tiendapueblo.com.ar](https://tiendapueblo.com.ar)

![Tienda Pueblo en escritorio](fotos/tienda-desktop.png)
---
<p align="center">
  <img src="fotos/tienda-mobile.jpeg" alt="Tienda Pueblo en dispositivos móviles" width="220">
</p>

## 📋 Tabla de contenidos

- [✨ Características](#-características)
- [🔧 Panel de administración](#-panel-de-administración)
- [🛠️ Tecnologías](#️-tecnologías)
- [📁 Estructura del proyecto](#-estructura-del-proyecto)
- [🚀 Instalación y uso](#-instalación-y-uso)
- [📱 PWA - Aplicación instalable](#-pwa---aplicación-instalable)
- [🔍 SEO y posicionamiento](#-seo-y-posicionamiento)
- [📦 Estructura del catálogo](#-estructura-del-catálogo)
- [🔧 Configuración](#-configuración)
- [📞 Contacto](#-contacto)
- [📄 Derechos de uso](#-derechos-de-uso)
- [🚀 Próximas mejoras](#-próximas-mejoras)

---

## ✨ Características

### 🛒 Catálogo y funcionalidades comerciales

- Catálogo dinámico de **320 productos**, organizados por categorías.
- Búsqueda en tiempo real con normalización de texto.
- Filtros por categoría con navegación adaptada a dispositivos móviles.
- Ordenamiento de productos por precio.
- Sistema de favoritos con persistencia en `localStorage`.
- Carrito de compras con persistencia entre sesiones.
- Selector de cantidades por producto.
- Vista ampliada de productos con descripciones.
- Identificación visual de ofertas.
- Control de disponibilidad de stock.
- Productos con precio a consultar.

### 📱 Experiencia de usuario

- Diseño responsive para dispositivos móviles, tablets y computadoras.
- Navegación adaptada a pantallas pequeñas.
- Carrito flotante en dispositivos móviles.
- Indicadores visuales de cantidades.
- Animaciones y microinteracciones.
- Carga visual con identidad de marca.
- Navegación con scroll suave.
- Estados de foco visibles para mejorar la accesibilidad.

### 💬 Pedidos por WhatsApp

- Integración mediante enlaces de WhatsApp.
- Generación automática del mensaje del pedido.
- Identificación de productos mediante código.
- Detalle de cantidades, nombres y precios.
- Subtotales por producto y total general.
- Fecha del pedido.
- Mensaje de confirmación de precios y disponibilidad.

### ⚙️ Características técnicas

- Progressive Web App (PWA).
- Service Worker para gestión de recursos y funcionamiento offline de los recursos almacenados en caché.
- Estrategia de caché versionada.
- Manifest para instalación de la aplicación.
- SEO mediante metadatos y datos estructurados.
- Open Graph y Twitter Cards.
- Optimización de imágenes mediante formato WebP.
- Precarga de recursos críticos.

---

## 🔧 Panel de administración

El proyecto incorpora un panel independiente (`admin.html`) desarrollado para facilitar la gestión cotidiana del catálogo sin necesidad de editar manualmente el código fuente.

Su objetivo es permitir que el propietario del comercio pueda adelantar las tareas de actualización de productos, mientras la publicación definitiva permanece bajo supervisión de la desarrolladora.

![Panel de administración](fotos/admin-panel.png)

### Funcionalidades

- Importación del catálogo desde `productos.js`.
- Alta de nuevos productos.
- Edición y eliminación de productos existentes.
- Modificación de nombres, categorías y descripciones.
- Administración de precios enteros y decimales.
- Gestión de precios anteriores y ofertas.
- Actualización de disponibilidad de stock.
- Administración de atributos adicionales.
- Selección y gestión de fotografías.
- Exportación del catálogo actualizado a un nuevo archivo `productos.js`.
- Conservación de información y campos existentes durante la edición.

### Flujo de actualización

1. **Importación:** cargar el archivo `productos.js` correspondiente al catálogo actual.
2. **Edición:** realizar altas, modificaciones o eliminaciones de productos.
3. **Exportación:** generar un nuevo archivo con el catálogo actualizado.
4. **Revisión:** verificar los cambios antes de incorporarlos a producción.
5. **Publicación:** reemplazar el archivo del catálogo y desplegar la actualización mediante GitHub y Vercel.

### Decisión de arquitectura

El panel funciona del lado del cliente, utiliza JavaScript y almacena los cambios de trabajo en `localStorage`. No requiere una base de datos ni un backend propio.

La herramienta no publica cambios directamente en producción. La exportación genera un archivo independiente que debe ser revisado e incorporado al proyecto por la desarrolladora.

Este enfoque permite delegar las tareas operativas de gestión del catálogo sin delegar el control de las publicaciones.

**Consideración:** el panel no implementa autenticación de usuarios. Su función es la preparación y exportación del catálogo, no la administración de permisos ni el acceso a información privada.

---

## 🛠️ Tecnologías

| Tecnología | Aplicación |
|---|---|
| HTML5 | Estructura de las páginas |
| CSS3 | Estilos y diseño responsive |
| Tailwind CSS | Utilidades de diseño |
| JavaScript Vanilla | Lógica e interactividad |
| WebP | Optimización de imágenes |
| localStorage | Persistencia local de datos |
| Service Worker API | Gestión de caché y PWA |
| WhatsApp | Canal de recepción de pedidos |
| Vercel | Hosting y despliegue |
| GitHub | Control de versiones |

---

## 📁 Estructura del proyecto

```text
mayoristapueblo/
│
├── index.html              # Tienda principal
├── producto.html           # Vista de producto
├── admin.html              # Panel de administración
├── style.css               # Estilos personalizados
├── productos.js            # Catálogo de productos
│
├── fotos/                  # Imágenes de productos
│   ├── AURICULARES/
│   ├── BELLEZA/
│   ├── CARGADORES/
│   ├── CELULARES/
│   ├── DECO/
│   ├── DEPORTIVO/
│   ├── HOGAR/
│   ├── JUGUETES/
│   ├── LIBRERIA/
│   ├── MICROFONOS/
│   ├── PARLANTES/
│   ├── PROYECTORES/
│   └── ...
│
├── logo.webp               # Identidad visual
├── og-image.jpg            # Imagen para compartir
├── manifest.json           # Configuración PWA
├── service-worker.js       # Gestión de caché
├── robots.txt              # Directivas para buscadores
├── sitemap.xml             # Mapa del sitio
├── privacidad.html         # Política de privacidad
├── terminos.html           # Términos y condiciones
├── googleeecae2b3621d9277.html # Verificación de Google
├── .gitignore              # Archivos ignorados por Git
├── .vscode/                # Configuración del entorno
└── README.md               # Documentación
```

---

## 🚀 Instalación y uso

### Requisitos

- Git.
- Navegador web moderno.
- Editor de código (recomendado: Visual Studio Code).
- Servidor local para probar las funcionalidades de la aplicación.

### Instalación local

Clonar el repositorio:

```bash
git clone https://github.com/AgustinaMonzon/mayoristapueblo.git

cd mayoristapueblo
```

Iniciar un servidor local:

```bash
npx serve .
```

También se puede utilizar la extensión Live Server de Visual Studio Code.

Acceder a la dirección local que proporciona el servidor.

### Despliegue en producción

El proyecto está conectado a Vercel mediante GitHub.

Las actualizaciones incorporadas a la rama principal `main` generan un nuevo despliegue automático.

```bash
git add .
git commit -m "Descripción de los cambios"
git push origin main
```

Vercel se encarga de construir y publicar la nueva versión.

**Sitio en producción:** https://tiendapueblo.com.ar

---

## 📱 PWA - Aplicación instalable

La tienda puede instalarse como una aplicación web progresiva en dispositivos compatibles.

### Android (Chrome)

1. Abrir [tiendapueblo.com.ar](https://tiendapueblo.com.ar).
2. Abrir el menú del navegador.
3. Seleccionar "Instalar aplicación" o "Agregar a la pantalla de inicio".
4. Confirmar la instalación.

### iOS (Safari)

1. Abrir [tiendapueblo.com.ar](https://tiendapueblo.com.ar).
2. Seleccionar el botón Compartir.
3. Elegir "Agregar a pantalla de inicio".
4. Confirmar.

### Características

- Icono personalizado.
- Experiencia de navegación similar a una aplicación.
- Acceso desde la pantalla de inicio.
- Recursos almacenados en caché para mejorar la disponibilidad.
- Actualización de recursos mediante control de versiones de caché.

---

## 🔍 SEO y posicionamiento

El proyecto incorpora diferentes técnicas para mejorar su indexación y presentación en buscadores y plataformas sociales.

### Metadatos

- Título y descripción de la página.
- Palabras clave.
- URL canónica.
- Configuración para motores de búsqueda.

### Redes sociales

Implementación de Open Graph y Twitter Cards para personalizar la presentación de los enlaces compartidos.

### Datos estructurados

Uso de Schema.org para proporcionar información estructurada sobre el comercio.

### Herramientas

- [Google Search Console](https://search.google.com/search-console)
- [Rich Results Test](https://search.google.com/test/rich-results)
- Lighthouse, disponible desde las herramientas de desarrollo del navegador.

---

## 📦 Estructura del catálogo

Los productos se almacenan en `productos.js` mediante un array de objetos JavaScript.

### Ejemplo de producto

```javascript
{
  id: 'COD01',
  nombre: 'NOMBRE DEL PRODUCTO',
  precio: 25000,
  precioAnterior: 35000,
  cat: 'CATEGORIA',
  foto: 'fotos/CATEGORIA/1.webp',
  oferta: true,
  stock: true,
  descripcion: 'Descripción del producto'
}
```

### Principales propiedades

| Propiedad | Descripción |
|---|---|
| `id` | Identificador único |
| `nombre` | Nombre visible del producto |
| `precio` | Precio actual |
| `precioAnterior` | Precio anterior, cuando corresponde |
| `cat` | Categoría del producto |
| `foto` | Ruta de la imagen |
| `oferta` | Indica si el producto está en promoción |
| `stock` | Disponibilidad del producto |
| `descripcion` | Información adicional |
| `precioConsultar` | Indica si el precio debe consultarse |

El catálogo admite otros atributos utilizados por las funcionalidades de la tienda.

### Recomendaciones para las imágenes

- Utilizar formato WebP.
- Mantener una estructura de carpetas organizada por categorías.
- Respetar las rutas de imágenes utilizadas en el catálogo.
- Optimizar el peso de los archivos para mejorar los tiempos de carga.

---

## 🔧 Configuración

### Identidad visual

Los estilos personalizados se encuentran en `style.css`.

La paleta de colores utiliza como referencia:

| Variable | Función |
|---|---|
| `--verde-pueblo` | Color principal |
| `--verde-hover` | Estado hover |
| `--whatsapp` | Identidad de WhatsApp |
| `--oferta` | Identificación de promociones |
| `--borde-suave` | Bordes y separadores |
| `--bg-placeholder` | Fondos secundarios |

### WhatsApp

La tienda utiliza enlaces de WhatsApp para facilitar el envío de pedidos.

El número de contacto configurado para el comercio es:

`+54 341 326-1010`

### Dominio y hosting

- **Dominio:** tiendapueblo.com.ar
- **Hosting:** Vercel
- **DNS:** gestionado mediante Vercel
- **Certificado SSL:** gestionado automáticamente por la plataforma.

---

## 📞 Contacto

- **WhatsApp:** [+54 341 326-1010](https://wa.me/543413261010)
- **Instagram:** [@mayoristapueblo](https://www.instagram.com/mayoristapueblo/)
- **Facebook:** [Mayorista Pueblo](https://www.facebook.com/profile.php?id=61587995854029)
- **Ubicación:** Rosario, Santa Fe, Argentina.

---

## 📄 Derechos de uso

© 2026 **Tienda Pueblo**. Todos los derechos reservados.

El proyecto y sus recursos se encuentran sujetos a los derechos de sus respectivos titulares. No se autoriza su reproducción, distribución o utilización comercial sin el consentimiento correspondiente.

---

## 🚀 Próximas mejoras

Posibles evoluciones del proyecto:

- Integración con Mercado Pago.
- Seguimiento de pedidos.
- Notificaciones de promociones.
- Reseñas y calificaciones de productos.
- Búsqueda con autocompletado.
- Filtros avanzados.
- Galería de imágenes múltiples por producto.
- Compartir productos en redes sociales.
- Integración de herramientas de analítica.
- Mejoras en la gestión y seguridad del panel administrativo.

---

> 💚 **Desarrollado por Agustina Monzón.**

Gracias por visitar Tienda Pueblo.