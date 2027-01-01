# Akari Assistant

**Akari Assistant** es un fork de [Open Ultron](https://github.com/codeWithNitish01/OpenUltron)
para Deneil, con **Akari IA** como cerebro.

- **App:** Akari Assistant (`ai.akari.assistant`) — Android, basada en el HUD de OpenUltron.
- **Cerebro:** puente local compatible con OpenAI en `http://127.0.0.1:8787/v1` (Termux/Debian
  proot en el mismo teléfono), que habla con OpenCode usando la identidad de Akari.
- **Red:** solo localhost y Tailscale privado dentro de la tailnet de Deneil; nunca expuesto a
  Internet abierto.
- **Cambios respecto al original:** nombre/paquete/identidad, proveedor local Akari
  preconfigurado, permiso de tráfico claro solo para el puente local, actualizador del repo
  original desactivado, analítica ya desactivada en el código base y textos de marca
  actualizados. La lógica de voz, HUD, comandos, notificaciones y Pilot se conserva.

## Licencia y créditos

Se conservan intactos `LICENSE` (Apache License 2.0), `NOTICE` y `android/CREDITS.md`.
Open Ultra/Open Ultron fue creado por Nitish y se basa en OpenJarvis (Apache 2.0,
Stanford Hazy Research / Scaling Intelligence Lab) y otros proyectos acreditados en
`NOTICE` y `android/CREDITS.md`. Akari Assistant no está afiliado a OpenJarvis ni a Stanford.
