# Candle Modificado Original — PLR (CNC 3018 Pro Ultra)

Versión modificada del código fuente original de **[Denvi/Candle v1.1.8](https://github.com/Denvi/Candle)** (C++ / Qt 5.15.2, 64-bit) con **Sistema de Recuperación ante Cortes de Energía (Power-Loss Recovery / PLR)**, cero persistente en EEPROM, detección de fallas en laptop y mejoras de Mapa de Alturas (*Heightmap*) diseñadas para **CNC 3018 Pro Ultra** con finales de carrera (`$22=1`).

> **Descarga lista para usar (Windows 64-bit):** Ve a la sección [**Releases**](../../releases) y descarga `Candle-Modificado-Original-PLR-v1.1.8-win64-portable.zip` (incluye `Candle.exe` + todas las librerías Qt5 + traducciones + manual ilustrado en PDF) o directamente `Candle.exe`.

---

## Mejoras agregadas sobre Candle v1.1.8 original

1. **Cero de trabajo persistente en EEPROM (`G10 L20 P1`):**
   - Los botones **Zero XY** (`G10 L20 P1 X0 Y0`) y **Zero Z** (`G10 L20 P1 Z0`) guardan el origen en `G54` dentro de la EEPROM de GRBL en lugar del `G92` volátil, por lo que **el cero de la placa sobrevive a un corte de luz**.
2. **Checkpoints atómicos en disco (`recovery_state.json`):**
   - Durante el fresado guarda atómicamente (`QSaveFile`, cada ~400 ms) el archivo G-code, la última línea confirmada, velocidad del husillo y el **Heightmap** activo (conservando tu `.map` original o creando un respaldo `heightmap_active.map` si no se había guardado).
   - Se limpia automáticamente al terminar el trabajo correctamente o al pulsar **Abortar**.
3. **Detección automática de cortes de energía, desconexión USB y alarmas:**
   - **Corte AC en laptop Windows (`GetSystemPowerStatus`):** si la laptop pasa de corriente alterna a batería mientras fresa, envía `!` (Feed Hold), detiene el envío y preserva `recovery_state.json`.
   - **Caída / desconexión USB:** detecta errores de `QSerialPort` y silencios >4.5 s sin respuesta (ignorando el tiempo de `$H`).
   - **Alarma o reinicio inesperado de GRBL:** detiene el envío y conserva el progreso.
4. **Asistente de reanudación segura en 2 fases (`$H` + Z al máximo):**
   - Se abre automáticamente al iniciar si quedó un trabajo interrumpido (recargando el G-code en pantalla) o manualmente desde **Servicio → Recuperar trabajo interrumpido (PLR)...** y el menú desplegable del botón **Enviar**.
   - Permite activar/desactivar **`$H` Homing**, usar el **Heightmap** guardado o **elegir otro `.map`**.
   - **Secuencia segura para librar prensas y topes altos:**
     1. **Fase 1:** Envía solo `$H` (sube Z al tope máximo y hace homing X/Y) y espera confirmación `ok` de GRBL.
     2. **Fase 2:** Restaura `G21 G17 G90 G54` → enciende husillo arriba (`M3 S...` + `G4 P2.0`) → viaja en **XY con Z al tope máximo** al punto exacto de la línea guardada → baja Z seguro y entra suave (`G1 Z... F80`) a la altura compensada por el Heightmap → continúa fresando.
5. **Heightmap automático y compatibilidad Qt 5.15:**
   - Al pulsar **Crear** en *Mapa de alturas*, `X`, `Y`, `W` y `H` se ajustan automáticamente al tamaño del G-code cargado (editables después).
   - Colores y parámetros oficiales de Candle precargados por defecto (fondo blanco, trazos negros, fresa naranja, `115200` baudios).
   - Corrección de compatibilidad con Qt 5.15 (`resizeEvent` en `setupUi()` y punteros nulos en `ScrollArea`).

---

## Manual ilustrado

Consulta el manual ilustrado de 5 páginas incluido en el repositorio:
- [`docs/Manual_Candle_Modificado_Heightmap_y_PLR.pdf`](docs/Manual_Candle_Modificado_Heightmap_y_PLR.pdf)

---

## Compilación (Windows 64-bit)

- **Requisitos:** Qt 5.15.2 (`win64_msvc2019_64` con módulos `core`, `gui`, `widgets`, `opengl`, `serialport`, `winextras`) y Visual Studio Build Tools (MSVC x64).
- Desde un entorno `vcvars64.bat` con Qt5 en `PATH`:
  ```bat
  qmake.exe CONFIG+=release src/candle.pro
  nmake /NOLOGO
  windeployqt.exe --release release\Candle.exe
  ```

---

## Licencia

Basado en [Denvi/Candle](https://github.com/Denvi/Candle) bajo licencia **GPLv3** (ver `LICENSE`).
