# Changelog

## [Unreleased]

### Cambiado

- El perfil deja de modificar `sv_alltalk`, `sv_voiceenable`, `sv_log_onefile`, `sv_logbans` y `sv_allow_lobby_connect_only`. Configura estos valores en el `autoexec.cfg` o `server.cfg` del servidor.

- El modo respeta los valores del servidor para `coinflip_delay` y `teamflip_delay`. Ambos plugins usan `-1` por defecto, sin tiempo de espera.

- ReadyUp usa los valores del servidor para `l4d_ready_delay`, `l4d_ready_enable_sound` y `l4d_ready_chuckle`. El perfil mantiene `l4d_ready_survivor_freeze 0`.

- Confogl gestiona `l4d_ready_enabled 1` y el nombre del perfil (`l4d_ready_cfg_name`) durante la partida y restaura ambos valores al finalizar.

- El modo deja de iniciar y reiniciar los controles de cliente. Refined los mantiene activos con `anticheat/l4d2_cvar_tracking.smx`.

- El modo usa Player Skills y Player Stats desde la configuración compartida de Refined. Se retiraron las cargas y variables de estadísticas anteriores.
- La configuración adopta las reglas de mapas, armas y validación de
  clientes de ZoneMod 4v4 v2.9.2b y conserva las reglas propias de T1.
  El modo prescinde de la pausa automática.
- La instalación requiere la configuración de validación de clientes
  y Plugin Manager de L4D2-Competitive-Rework.

- El ZIP instalable contiene la configuración de `t1_zm` para copiarla
  sobre una instalación de L4D2-Competitive-Rework.

### Desarrollo

- Make y GitHub Actions generan y validan el ZIP de configuración sin SDK.
