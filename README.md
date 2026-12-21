<div align="center">

# TwiceAPP
**Cliente ligero y rápido para jugar HaxBall · By Lyn**

![Versión](https://img.shields.io/badge/BETA-v0.2.8-FF5FA2?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011-181B25?style=for-the-badge)
![Formato](https://img.shields.io/badge/Portable-Sin%20instalación-FCC89B?style=for-the-badge)

</div>

---

## Cómo obtenerla

> **Este repositorio es solo informativo** (novedades y próximas funciones). Aquí no se suben archivos descargables.
>
> **Para pedir la app, escríbeme a Discord:** `@imalwaysnayeon`

# TwiceAPP — BETA v0.2.9

Actualización enfocada en fluidez real, reducción de latencia de entrada y corrección de bugs visuales reportados en `v0.2.8`.

---

## Rendimiento, FPS reales y baja latencia

- **Nuevo Frame Pacer sin límite de 4 ms (Zero-GC):** se reemplazó el temporizador por `setTimeout` por un *pacer* montado sobre `requestAnimationFrame` desbloqueado, eliminando el tope artificial de ~170–200 FPS y el *frame pacing* irregular.
- **Desbloqueo real en WebView2:** se añadieron los argumentos `--disable-frame-rate-limit`, `--disable-gpu-vsync` y `--use-angle=d3d11` para destrabar el compositor de Chromium y mejorar la consistencia en GPUs dedicadas.
- **Multiplicadores fieles a los Hz del monitor (`1× / 2× / 3× / Libre`):** detección precisa de la tasa de refresco mediante Win32 (`MonitorFromWindow` + `EnumDisplaySettings`), con actualización automática al mover la ventana entre monitores o cambiar la configuración de pantalla (p. ej. 100 / 200 / 300 FPS en 100 Hz, y hasta 600 FPS en `Libre`).
- **Cero spam de IPC al jugar:** las teclas de movimiento (`WASD`, flechas) y patada ya no envían mensajes a C#; el puente JS ↔ C# se activa únicamente con los atajos configurados.
- **Tráfico de HaxBall sin interceptar:** los filtros de red (`WebResourceRequested`) se limitaron exclusivamente a dominios publicitarios, evitando pausar peticiones del juego y protegiendo reCAPTCHA al crear salas.
- **Anti-EcoQoS en primer plano:** desactivación del Modo Eficiencia de Windows activa tanto en modo ventana como en `F11` mientras la app tiene foco, manteniendo la **Prioridad Alta** exclusiva para pantalla completa (`F11`).

---

## Correcciones visuales y Canvas 2D

- **Modo Espejo (`F4`) — Avatares y controles:**
  - Los avatares dentro de las chapas ahora se muestran orientados al derecho y con el relleno/camiseta intacto en todas las calidades.
  - Se permite patear con `Ctrl Izquierdo` en Modo Espejo sin alterar el movimiento horizontal.
- **Calidad Baja sin avatares:** ahora oculta correctamente los avatares dentro de las chapas sin borrar nicks (incluidos nombres cortos), pelota ni postes.
- **Anillo TwiceAPP universal:** el cambio de magenta a durazno al patear funciona en cualquier PC y con cualquier tecla asignada, leyendo los controles de HaxBall desde `localStorage` y detectando visualmente el borde blanco de la chapa local.
- **Zoom alejado (`< 1.00×`):** corregida la limpieza de fondo en pantallas con escalado DPI de Windows (sin bordes negros ni estelas).
- **Coherencia con Modo Puro:** activar cualquier ajuste visual de cancha desactiva automáticamente el Modo Puro.

---

## Interfaz, Chat y Bloqueo de Anuncios

- **Bloqueo de anuncios sin recortes de UI:** lista ampliada de redes publicitarias (Google Ads, Playwire/Intergi, AdinPlay, NitroPay, Venatus, entre otras) y expansión limpia del `iframe` del juego a `100vw × 100vh` sin dejar franjas vacías ni pantalla negra.
- **Transparencia del chat funcional:** detección dinámica del contenedor real del chat en sala; aplica la opacidad en vivo y vuelve al `100%` automáticamente al hacer clic para escribir.
- **Limpieza y atajos reasignables:**
  - Se eliminó la opción redundante **Ocultar chat (`F3`)** (HaxBall ya incluye su propio botón nativo).
  - Sincronización exacta de atajos personalizados entre WPF y JS (incluyendo letras y teclado numérico) sin interferir al escribir en el chat.

---

## Próxima actualización — `BETA v0.3.0`

- [ ] **Lobby propio de TwiceAPP:** Pestañas (*Todas*, *Favoritas* y *Recientes*), buscador, panel de novedades y filtros rápidos (ocultar llenas, con contraseña o con mucho ping).
- [ ] **Nuevo menú de ajustes:** Rediseño completo más ordenado y fácil de usar.
- [ ] **Volumen separado por sonido:** Barras independientes para **pelota**, **gol**, **público**, **chat** y **menciones** (con alerta si te nombran estando de espectador).
- [ ] **Gráfico clásico de Ping y FPS:** Personalizable y movible a cualquiera de las 4 esquinas.
- [ ] **Zoom exacto con números:** Guarda perfiles listos para *Futsal*, *Big* o *1v1*.
- [ ] **Extras:** Selector rápido de `/avatar`, compartir tu configuración con amigos mediante un código y privacidad del nombre de sala en Discord.

---

## Más adelante — `BETA v0.4.0`

- [ ] **Clips y Replays:** Guardado rápido de jugadas en video (MP4) y organizador automático de replays.

---

<div align="center">
<sub>Desarrollado por <b>Lyn</b> · TwiceAPP</sub>
</div>
