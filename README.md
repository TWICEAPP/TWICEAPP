<div align="center">

# TwiceAPP
**Cliente privado, ligero y competitivo para jugar HaxBall · Desarrollado por Lyn**

![Versión](https://img.shields.io/badge/RELEASE-v1.1.0-FF5FA2?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011-181B25?style=for-the-badge)
![Formato](https://img.shields.io/badge/Portable-Sin%20instalación-FCC89B?style=for-the-badge)

</div>

---

## Cómo obtenerla

> **TwiceAPP es una aplicación privada y este repositorio es solo informativo** (novedades y registro de versiones). El acceso se gestiona mediante licencia privada y verificación por equipo.
>
> **Para solicitar acceso o tu clave de activación, escríbeme a Discord:** `@imalwaysnayeon`

---

# TwiceAPP — v1.1.0 (Actualización Mayor)

Nueva versión de **TwiceAPP**, enfocada en comodidad competitiva, personalización de partido, soporte de soundpacks en vivo, mayor estabilidad de *frametimes* y refuerzo de seguridad en licencias.

---

## Novedades de v1.1.0

- **Contraseñas de salas recordadas:** guardado local cifrado con DPAPI, indicador de candado verde en salas conocidas y reintento automático (con limpieza si la clave cambia).
- **Soundpacks personalizados en vivo:** gestión desde **Ajustes (`F2`) → Sonido** con soporte para `.wav`, `.ogg`, `.mp3`, `.m4a`, `.webm` y `.opus` en `kick`, `goal`, `crowd`, `chat`, `mention`, `join` y `leave`, recarga instantánea y respaldo automático al audio original.
- **Chat personalizado y escala de marcador:** diseño oscuro integrado para el chat y escala ajustable del marcador superior (`75%`–`130%`).
- **Carteles vectoriales de partido y detector de goleador:** avisos nítidos en español con detección nativa del autor del gol sin impacto en FPS.
- **Optimización de partido y seguridad:** aislamiento CSS de capas, menor *overhead* del HUD apagado, modo GC de baja latencia dentro de sala, rotación de cifrado del paquete y validación estricta de versión/HWID.

---

## Rendimiento, Fluidez y Baja Latencia

- **Sincronización nativa de frames (`1×` VSync real) y perfiles desbloqueados (`2× / 3× / Libre`):** entrega de frames en fase directa con Windows DWM / DirectComposition para eliminar el *micro-judder* en el balón y las fichas, con detección exacta de los Hz del monitor mediante Win32 (`QueryDisplayConfig`).
- **DirectFlip en pantalla completa (`F11`):** auto-ocultado de la barra superior y silencio de IPC de FPS en partida para reducir latencia de presentación, manteniendo la pestaña rápida (`▼`/`▲`) para mostrar u ocultar la barra cuando quieras.
- **Motor Canvas 2D optimizado (*Zero-GC*):** contexto opaco (`alpha: false`), soporte opcional de baja latencia (`desynchronized`), hooks selectivos sin pausas del recolector de basura, eliminación del *layout reflow* del chat y predicción por frame configurable.
- **Gestión nativa de procesos:** desactivación de EcoQoS / *Power Throttling* en primer plano, resolución de temporizador de 1 ms, modo de GC de baja latencia en partida y prioridad automática sobre los procesos de WebView2 (`Above Normal` en ventana y `High` en `F11`) para mantener la fluidez incluso con otras apps abiertas.
- **Bloqueo total de anuncios y rastreadores:** filtrado directo a nivel de red sin afectar a HaxBall ni a reCAPTCHA, con expansión limpia del juego a pantalla completa.

---

## Lobby Nativo, Replays y Utilidades

- **Lobby propio de TwiceAPP:** buscador en tiempo real, pestañas (*Todas*, *Favoritas* y *Recientes*), filtros rápidos (ocultar llenas, vacías, con contraseña o por región/distancia), entrada directa por link o código de sala, contraseñas recordadas y manejo limpio de desconexiones.
- **Replays `.hbr2` automáticos:** guardado directo y silencioso en `Documentos\TWICEAPP\Replays` con fecha y nombre de sala (sin ventanas de descarga) y botón en el Lobby para abrir tu carpeta en un clic.
- **Menú de ajustes rediseñado (`F2`):** interfaz ordenada por secciones, gestor integrado de clave Auth de HaxBall, selector de región/geo y opción para compartir tu configuración mediante código.
- **Discord Rich Presence:** muestra tu actividad con tres niveles de privacidad (*Público*, *Privado* o *Desactivado*).

---

## Cancha, Controles y Visuales

- **Perfiles de Zoom y Resoluciones Estiradas reales:** zoom exacto con perfiles rápidos (*Futsal*, *Big*, *1v1*) y presets estirados (`16:10`, `4:3`, `5:4`) aplicados directamente sobre el `<canvas>`.
- **Modo Espejo nativo (`F4`) y Modo Puro (`F6`):** inversión de cancha y controles a nivel de sistema manteniendo textos y avatares legibles, más regreso instantáneo al aspecto original de HaxBall.
- **Personalización competitiva:** color y grosor de borde del balón, grosor de borde de jugadores, escala de líneas de cancha, *Cancha limpia*, calidades gráficas (`Alta / Media / Baja`), colores de equipo, visibilidad de avatares y Anillo TwiceAPP reactivo al patear.
- **Atajos y `/avatar` rápido:** captura de teclas al primer toque (con soporte real para teclado en español) y selector flotante de `/avatar` favoritos sin abrir el chat.

---

## Audio Mixer, Chat y Telemetría (HUD)

- **Mezclador de audio y Soundpacks:** control de volumen y silencio separado para **patada**, **gol**, **público**, **chat**, **menciones** y **entradas/salidas**, prueba de sonido integrada y packs de audio personalizados en vivo.
- **Alertas de menciones:** palabras clave personalizadas, aviso en pantalla estando de espectador y parpadeo en la barra de tareas si te nombran con la ventana en segundo plano.
- **HUD de telemetría en vivo:** gráficas de **Ping**, **Jitter**, **Packet Loss** y **FPS**, personalizable en estilo (*Twice* o *Clásico*), modo compacto, opacidad y posición en cualquiera de las 4 esquinas.
- **Chat adaptable:** estilo personalizado TwiceAPP, modo compacto y transparencia dinámica que vuelve automáticamente al `100%` al escribir.

---

## Acceso Privado

- **Activación única por token y HWID:** verificación silenciosa con licencia vinculada al equipo, control de versión mínima (`1.1.0`) y bienvenida personalizada al iniciar por primera vez.

---

*Más novedades próximamente.*

<div align="center">
<sub>Desarrollado por <b>Lyn</b> · TwiceAPP</sub>
</div>
