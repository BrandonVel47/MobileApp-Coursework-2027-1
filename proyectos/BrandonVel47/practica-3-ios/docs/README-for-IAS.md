# README for IAS: Práctica 3 · aplicaciones nativas

## Español

### Identificación y fuentes

- Responsable: **Brandon Velázquez Beltrán** (boleta 2023630925), ejercicios 1 a 4.
- Compañero: **Julio César Caballero Pérez**, ejercicio 5.
- Corte documental: **10 de diciembre de 2026**.
- [Ficha de la práctica](../README.md).
- Repositorio fuente: [BrandonVel47/Practica-3](https://github.com/BrandonVel47/Practica-3). Su README es el informe técnico del equipo.

### Decisiones técnicas

- **macOS en Docker:** Ventura 13 con `sickcodes/docker-osx` sobre Ubuntu en WSL, en la PC con más RAM del equipo (32 GB; la máquina virtual usa 16 GB y 6 núcleos). La otra PC tiene 8 GB y no cumplía el mínimo de 16 GB.
- **Ejercicios 2 y 3 en Swift y SwiftUI:** el simulador no tiene cámara, así que la captura de imagen usa `PhotosPicker`. El historial se guarda como JSON en `UserDefaults`.
- **Ejercicio 4 en Flutter 3.29.3:** la versión 3.47 requiere macOS 14, que la máquina virtual no tiene.
- **Ejercicio 5 con Kotlin Multiplatform:** Compose Multiplatform en `shared`, con `expect/actual` para el sistema de archivos, el selector de documentos y la hoja de compartir.

### Estado

- Ejercicio 1: completo. Falta la captura de Homebrew, CocoaPods y Swift Package Manager.
- Ejercicio 2: base completa. Pendientes: subcarpetas, crear, copiar, mover, renombrar, búsqueda y orden.
- Ejercicio 3: parcial. Pendientes: `AVCaptureSession` y grabación de audio con `AVAudioRecorder`. El botón de audio solo registra una entrada.
- Ejercicio 4: en desarrollo. Hay un proyecto base con Clean Architecture, Provider y temas Guinda y Azul.
- Ejercicio 5: Android completo. Falta compilar para iOS.

### Uso de IA y verificación

- Herramienta: Claude (Anthropic), como asistente.
- Verifiqué los datos de este documento contra el informe del repositorio.
- Las capturas, pruebas y ejecuciones son del autor en su propio equipo.

## English

### Identification and sources

- Author: **Brandon Velázquez Beltrán** (student ID 2023630925), exercises 1 to 4.
- Teammate: **Julio César Caballero Pérez**, exercise 5.
- Documentation date: **December 10, 2026**.
- [Practice record](../README.md).
- Source repository: [BrandonVel47/Practica-3](https://github.com/BrandonVel47/Practica-3). Its README is the team's technical report.

### Technical decisions

- **macOS in Docker:** Ventura 13 with `sickcodes/docker-osx` on Ubuntu under WSL, on the team's PC with the most RAM (32 GB; the virtual machine uses 16 GB and 6 cores). The other PC has 8 GB and did not meet the 16 GB minimum.
- **Exercises 2 and 3 in Swift and SwiftUI:** the simulator has no camera, so image capture uses `PhotosPicker`. History is stored as JSON in `UserDefaults`.
- **Exercise 4 in Flutter 3.29.3:** version 3.47 requires macOS 14, which the virtual machine does not have.
- **Exercise 5 with Kotlin Multiplatform:** Compose Multiplatform in `shared`, with `expect/actual` for the file system, the document picker and the share sheet.

### Status

- Exercise 1: complete. The Homebrew, CocoaPods and Swift Package Manager capture is missing.
- Exercise 2: functional base complete. Open items: subfolders, create, copy, move, rename, search and sort.
- Exercise 3: partial. Open items: `AVCaptureSession` and audio recording with `AVAudioRecorder`. The audio button only logs an entry.
- Exercise 4: in development. A base project exists with Clean Architecture, Provider and the Guinda and Azul themes.
- Exercise 5: complete on Android. The iOS build is pending.

### AI use and verification

- Tool: Claude (Anthropic), as an assistant.
- I verified this document's data against the repository report.
- Screenshots, tests and runs were produced by the author on his own equipment.
