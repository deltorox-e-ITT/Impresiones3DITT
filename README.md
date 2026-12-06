# Lalocura Impresiones 3Ds — Página web

> *"La locura de crear lo que imaginas"*

Página web de **Lalocura Impresiones 3Ds**, mi servicio de impresión 3D bajo pedido en Tijuana, B.C. La página explica cómo funciona la impresión 3D, cómo se cotiza cada trabajo y deja que el cliente pida su cotización directo por WhatsApp.

🔗 **Ver la página:** https://deltorox-e-itt.github.io/Impresiones3DITT/

---

## ¿Qué hace la página?

El objetivo es que alguien que nunca ha impreso en 3D entienda el proceso y pueda cotizar sin tener que preguntar todo por mensaje.

| Sección | Contenido |
|---|---|
| **Cómo funciona** | Explica la impresión FDM en tres pasos: archivo → laminado → impresión. |
| **Impresora** | Ficha técnica de la Bambu Lab A1 (área de 256 × 256 × 256 mm, capas de 0.08–0.28 mm). |
| **Precio** | Cómo se cobra (por gramos de filamento) y qué hace que una pieza cueste más o menos. |
| **Material** | Propiedades del PLA, incluyendo hasta qué temperatura aguanta una pieza. |
| **Trabajos** | Galería de piezas impresas: carcasas, llaveros, figuras, regalos y maquetas arquitectónicas. |
| **Contacto** | Botón de cotización por WhatsApp con mensaje prellenado e Instagram del negocio. |

## Elementos interactivos

- **Simulador capa por capa:** un control deslizante arma una pieza en SVG capa por capa, igual que lo hace la impresora.
- **Simulador de temperatura del PLA:** muestra qué le pasa a una pieza de PLA según el calor al que se exponga.
- **Galería con visor (lightbox):** las fotos se abren en grande y se navega entre ellas.
- **Animaciones al hacer scroll:** las secciones aparecen al llegar a ellas y el menú marca en cuál vas.
- **Accesibilidad:** respeta la opción del sistema `prefers-reduced-motion` y desactiva las animaciones para quien la tenga activada.

## Tecnologías

- **HTML5, CSS3 y JavaScript puro** (sin frameworks ni librerías).
- **SVG animado** para las ilustraciones de la impresora y las capas.
- **IntersectionObserver** para las animaciones de scroll y el menú activo.
- Imágenes embebidas en el mismo archivo, así que **toda la página es un solo `index.html`** que funciona sin servidor.
- Diseño **responsive**, pensado primero para celular, porque la mayoría de los clientes llegan desde Instagram.
- Publicada con **GitHub Pages**.

## Cómo verla en tu computadora

No necesita instalar nada:

```bash
git clone https://github.com/deltorox-e-ITT/Impresiones3DITT.git
cd Impresiones3DITT
# Abre index.html en cualquier navegador
```

## Cambiar el número de WhatsApp

El número está en una sola constante al inicio del `<script>` en `index.html`:

```js
const WHATSAPP = "52XXXXXXXXXX"; // código de país + número
```

Todos los botones de "Cotizar" toman el enlace de ahí.

## Sobre el negocio

- **Impresoras:** Bambu Lab A1 y Creality Ender-3 V3 KE
- **Material:** PLA
- **Servicio:** el cliente trae el modelo (.stl / .3mf, por ejemplo de MakerWorld) y yo lo imprimo. Cada trabajo se cotiza según los gramos de filamento.
- **Instagram:** [@lalocura_impresiones_3ds](https://www.instagram.com/lalocura_impresiones_3ds/)

---

**Autor:** Eduardo Del Toro Nuñez — Estudiante de Ingeniería Biomédica, Instituto Tecnológico de Tijuana (TecNM)
