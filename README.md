# Charla: IA Local — landing + presentación

Página web única que cumple dos funciones:

1. **Landing pública**: qué es la charla, por qué IA local, temario, requisitos de hardware
   (con torre 3D interactiva y la card del homelab del ponente) y ponente.
2. **Modo presentación**: 6 decks de 10 slides cada uno, pensados para proyectores.

## Archivos

| Archivo | Qué es |
|---|---|
| `index.html` | Toda la web: HTML + CSS + JS en un solo archivo |
| `avatar.PNG` | Foto del ponente (Héctor Narbona Márquez) |
| `adobe-express-qr-code.png` | QR al LinkedIn → linkedin.com/in/hectornarbona |
| `logo-link-crop.png` | Logo de LinkedIn recortado al contenido (el que usa la página) |
| `logo-link.png` | Logo original sin recortar (respaldo) |
| `rapero-gpu.png` | Imagen del banner "¿Qué cotiza más: el oro o la VRAM?" (sección hardware) |
| `qr-github.png` | QR al repositorio GitHub de la charla (pantalla completa, tecla Q) |

## Uso

Publicado en **https://amigache.github.io/charla-ia-local/** (GitHub Pages, repo `Amigache/charla-ia-local`).

En local: abrir `index.html` en cualquier navegador (doble clic). No requiere servidor.
Las fuentes y el visualizador 3D (three.js) se cargan de CDN: sin conexión la página
funciona igual, solo se desactiva la vista 3D (avisa en su pie).

En el temario hay un selector de versión: **Larga** (10 slides por parte, 60 en total) o
**Corta** (5 por parte, 30 en total — la mitad, con portadas que funden título y gancho).
Los botones **▶ Presentar** abren siempre la versión activa.

## Atajos del modo presentación

Botón **▶ Presentar** en cada parte del temario:

- `←` / `→` (o espacio, o swipe táctil): navegar slides. **Navegación continua**: al final de una
  parte, `→` salta a la primera slide de la siguiente y `←` vuelve a la última de la anterior
- `F`: pantalla completa
- `Q`: QR a pantalla completa (ideal para proyectores): LinkedIn del ponente y repositorio GitHub
  de la charla (`github.com/Amigache/charla-ia-local`). El mismo panel está disponible en la landing
  con el botón de QR de la barra de navegación (junto al cambio de tema); se cierra con `Q`, `ESC`
  o clic fuera
- Botones flotantes **A− / 100% / A+** (lado derecho, entre la barra superior y el footer) o teclas `+` / `-`: aumentar / reducir el tamaño del contenido de las slides; clic en el porcentaje o tecla `0` lo restablece al 100%
- Las slides se **auto-ajutan** a la pantalla: si el contenido supera la altura útil se escala
  automáticamente (mín. 70%); en pantallas muy pequeñas (móvil) lo que no quepa se desplaza con
  rueda/táctil, y las tablas anchas aceptan scroll horizontal
- `Home` / `End`: primera / última slide
- `ESC`: cerrar el QR / salir de la presentación

## El temario (6 partes × 10 slides)

1. El ecosistema de la IA local
2. Herramientas: de Ollama a Strata y Basalt
3. Modelos, cuantización y VRAM
4. RAG: tus documentos, tus respuestas
5. Agentes y automatización local
6. Cierre: resumen, consejos y próximos pasos