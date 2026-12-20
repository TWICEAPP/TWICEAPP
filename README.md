<div align="center">

# TWICEAPP
**Cliente competitivo de baja latencia para HaxBall · By Lyn**

![Versión](https://img.shields.io/badge/versión-v0.2.6-FF5FA2?style=for-the-badge)
![Plataforma](https://img.shields.io/badge/Windows-10%20%2F%2011%20(x64)-181B25?style=for-the-badge)
![Formato](https://img.shields.io/badge/Portable-Sin%20instalación-FCC89B?style=for-the-badge)

</div>

---

## Cómo obtener la app

> **Este repositorio es únicamente informativo** (novedades, historial de cambios y hoja de ruta). No se alojan archivos `.exe` aquí.
>
> **Para solicitar la app, escribir a mi Discord:** `@imalwaysnayeon`

---

## ¿Qué es TWICEAPP?

**TWICEAPP** es un cliente portable de escritorio pensado para jugar HaxBall con el menor *input lag* posible, estabilidad en pantalla completa y herramientas prácticas integradas, sin instalar extensiones ni modificar permanentemente tu PC.

### Funciones actuales (`v0.2.6`)

* **Motor D3D11 de baja latencia:** Elimina la cola de V-Sync con renderizado limpio y optimizado para Windows 11.
* **4 perfiles de FPS adaptativos (en vivo, sin reiniciar):**
  * `1× Hz` — Base (igual a tu monitor, consumo mínimo).
  * `2× Hz` — Competitivo recomendado (menor *input lag* real sin saturar GPU).
  * `3× Hz` — Turbo (hasta 300 FPS).
  * `Libre` — Motor C++ puro experimental hasta 600 FPS.
* **Optimización de Canvas 2D en vivo:** Escala de resolución independiente para la cancha (`100%`, `85%`, `75%`, `60%`) manteniendo el chat nítido, más **Canvas Opaco y Ligero** (`alpha: false`, sin `shadowBlur` costoso y corrección del bug `desynchronized`).
* **Ahorro inteligente automático:** Limita el consumo en el Lobby, baja a 30 FPS y recorta RAM al minimizar, y protege el chat para tipear con **0 ms de delay**.
* **Optimizador nativo reversible:** Prioridad `AboveNormal`, Anti-EcoQoS en Windows 11, bloqueo de suspensión en partido y pantalla completa `F11` Win32 con barra superior opcional.
* **Limpieza y comodidad:** Bloqueo integrado de anuncios y barra web, atajos 100% remapeables (incluye botones laterales del mouse), seguro anti-cierre en sala y copiado automático de link (`Ctrl + Shift + C` o botón `🔗`).
* **Discord Rich Presence:** Muestra tu estado en tiempo real (*En el Lobby* / *En partida*) con el logo oficial de **TWICEAPP**.

---

## Novedades de la `v0.2.6`

* **Discord Rich Presence integrado** con estado dinámico y enlace directo a novedades.
* **Corrección de portapapeles:** Ahora copiar el link de la sala funciona tanto desde el botón `Copy` nativo como con `Ctrl + Shift + C` o el botón `🔗` de la barra superior.
* **Barra superior visible en `F11`:** Acceso directo al contador de FPS, audio, link y ajustes en pantalla completa (opcional desde `F9`).

---

## Próximas versiones (Roadmap)

- [ ] **`v0.2.7` — Visuales de Cancha:** Resolución estirada por razón de aspecto (`16:10`, `4:3`, `5:4`), **Modo Espejo** (siempre jugar como Red con textos derechos e inversión de controles), zoom de cámara, líneas delgadas y botón **Modo Puro**.
- [ ] **`v0.3` — Lobby TWICEAPP & Telemetría:** Lobby personalizado (Todas / Favoritas / Últimas visitadas + panel de novedades) y reemplazo de la barra de FPS por el gráfico clásico de
