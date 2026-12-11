# Práctica 3: aplicaciones nativas (iOS con macOS en Docker y Android)

[Español](#español) · [English](#english)

**Unidad de aprendizaje:** Desarrollo de Aplicaciones Móviles Nativas · ESCOM · Grupo 7CV4 · Profesor: Hurtado Avilés Gabriel
**Integrantes:** Caballero Pérez Julio César (2023630158) · Velázquez Beltrán Brandon (2023630925)
**Repositorio fuente:** [BrandonVel47/Practica-3](https://github.com/BrandonVel47/Practica-3). Su README es el informe técnico completo.

Este README refleja el estado del informe del repositorio. Ejercicio 1 completo; ejercicio 2 con su base funcional; ejercicio 3 parcial; ejercicio 4 en desarrollo; ejercicio 5 completo en Android y con la compilación de iOS en progreso.

## Español

### Ejercicios y estado

| Ejercicio | Carpeta | Responsable | Estado | Qué contiene |
|---|---|---|---|---|
| 1 | `Ejercicio1-MacOS-Docker/` | Brandon | Completo (falta la captura de Homebrew, CocoaPods y SPM) | macOS Ventura en Docker sobre Ubuntu en WSL; Xcode con el simulador de iPhone 15 Pro (iOS 17.2); proyecto de prueba ejecutado |
| 2 | `Ejercicio2-GestorArchivos/` | Brandon | Base completa | Listado de `Documents`, importación con `UIDocumentPickerViewController`, vista previa con `QLPreviewController`, compartir con `UIActivityViewController`, eliminar con gesto, temas Guinda y Azul con modo claro y oscuro |
| 3 | `Ejercicio3-CamaraMicrofono/` | Brandon | Parcial | Foto desde la fototeca con `PhotosPicker` (el simulador no tiene cámara), guardado en `Documents` e historial con JSON en `UserDefaults`. Pendientes: `AVCaptureSession` y grabación de audio con `AVAudioRecorder`; hoy el botón de audio solo registra una entrada |
| 4 | `Ejercicio4-Flutter/` | Brandon | En desarrollo | Proyecto base con Clean Architecture, Provider y temas Guinda y Azul. Faltan funcionalidades, plugins, capturas en Android e iOS y binarios |
| 5 | `Ejercicio5-KMP/GestorKMP/` | Julio | Android completo; iOS en compilación | Gestor de archivos con Compose Multiplatform, `expect/actual` y APK release (≈9.3 MB) |

### Tecnología y plataformas

- **Ejercicios 1 a 3:** Swift y SwiftUI en Xcode 15.2, dentro de macOS Ventura 13.7.8 virtualizado en Docker. El simulador es iPhone 15 Pro con iOS 17.2.
- **Ejercicio 4:** Flutter 3.29.3, porque la versión 3.47 requiere macOS 14.
- **Ejercicio 5:** Kotlin 2.4.20, Compose Multiplatform 1.12.1, `minSdk` 24 y `compileSdk` 37.
- **Equipo:** PC con Windows 11, Ryzen 7 5700G y 32 GB de RAM. La máquina virtual usa 16 GB, 6 núcleos y 8 hilos.

### Cómo compilar y ejecutar

1. Clonar [BrandonVel47/Practica-3](https://github.com/BrandonVel47/Practica-3).
2. Ejercicios 2 y 3: abrir el `.xcodeproj` correspondiente en Xcode dentro de macOS, elegir el simulador de iPhone 15 Pro y ejecutar con ⌘R.
3. Ejercicio 4: dentro de `Ejercicio4-Flutter/`, ejecutar `flutter pub get` y luego `flutter run`.
4. Ejercicio 5: dentro de `Ejercicio5-KMP/GestorKMP/`, ejecutar `./gradlew :androidApp:assembleDebug`. El APK release ya compilado está en `androidApp/release/`.

Para arrancar la máquina virtual de Docker, usar `docker start -ai` desde Ubuntu en WSL.

### Pruebas y límites

El informe registra 12 pruebas, todas aprobadas: arranque de macOS en Docker, acceso a Internet en la máquina virtual, compilación del proyecto de prueba, cambio de tema, importación, vista previa, compartir y eliminar en el ejercicio 2, interfaz de cámara y micrófono y guardado de una foto en el ejercicio 3, APK release del ejercicio 5 y funcionamiento sin conexión. Ninguna prueba cubre el ejercicio 4.

Límites:

- Ejercicio 3: no usa la cámara real y la grabación de audio está pendiente.
- Ejercicio 4: en desarrollo.
- Ejercicio 5: falta completar la compilación para iOS.
- Flutter 3.29.3, por la versión de macOS de la máquina virtual.

### Créditos

Ejercicios 1 a 4 (entorno macOS, iOS y Flutter): Brandon. Ejercicio 5 (Kotlin Multiplatform): Julio César Caballero Pérez.

### Evidencia

Capturas copiadas del repositorio en `docs/img/`:

![Especificaciones de la PC 1](docs/img/ej1-pc1-especificaciones.png)
*Ejercicio 1: especificaciones de la PC seleccionada.*

![Hola mundo en el simulador de iPhone 15 Pro](docs/img/ej1-hola-mundo-simulador.png)
*Ejercicio 1: proyecto de prueba ejecutado en el simulador.*

![Tema Guinda en modo claro](docs/img/ej2-tema-guinda-claro.png)
*Ejercicio 2: tema Guinda en modo claro.*

![Tema Azul en modo oscuro](docs/img/ej2-tema-azul-oscuro.png)
*Ejercicio 2: tema Azul en modo oscuro.*

![Importación de un PDF](docs/img/ej2-importacion-pdf.png)
*Ejercicio 2: archivo importado al sandbox.*

![Vista previa con Quick Look](docs/img/ej2-quicklook-pdf.png)
*Ejercicio 2: vista previa del PDF.*

![Hoja de compartir](docs/img/ej2-compartir-pdf.png)
*Ejercicio 2: hoja de compartir nativa.*

![Interfaz de cámara y micrófono](docs/img/ej3-interfaz.png)
*Ejercicio 3: interfaz por secciones.*

![Foto guardada e historial local](docs/img/ej3-historial.png)
*Ejercicio 3: foto guardada en `Documents` y registrada en el historial.*

Las capturas de instalación de macOS están en `Ejercicio1-MacOS-Docker/Imagenes/` del repositorio.

### Documentación de IA

[README for IAS](docs/README-for-IAS.md). Herramienta de IA usada: Claude (Anthropic), como asistente. Verifiqué los datos de este README contra el informe y el repositorio de la práctica. Las capturas, pruebas y ejecuciones son del autor en su propio equipo.

---

## English

### Purpose and status

Native app development for iOS (Swift/SwiftUI, with macOS virtualized in Docker) and cross-platform apps (Flutter and Kotlin Multiplatform). Status per exercise:

- **1:** complete. **2:** functional base complete. **3:** partial (no real camera, audio pending). **4:** in development. **5:** complete on Android, iOS build in progress.

Responsibilities: Brandon did exercises 1 to 4 (macOS environment, iOS and Flutter). Julio did exercise 5 (Kotlin Multiplatform).

### Stack and tested platforms

- **Exercises 1 to 3:** Xcode 15.2 on macOS Ventura 13.7.8 virtualized in Docker, on Windows 11 with WSL (Ubuntu). iPhone 15 Pro simulator, iOS 17.2.
- **Exercise 4:** Flutter 3.29.3.
- **Exercise 5:** Kotlin 2.4.20, Compose Multiplatform 1.12.1.

### Build and run

1. Clone the repository.
2. Exercises 2 and 3: open the `.xcodeproj` in Xcode on macOS, pick the iPhone 15 Pro simulator, run with ⌘R.
3. Exercise 4: `flutter pub get` and `flutter run` inside `Ejercicio4-Flutter/`.
4. Exercise 5: `./gradlew :androidApp:assembleDebug` inside `Ejercicio5-KMP/GestorKMP/`.

### Tests and limits

The report records 12 passing tests, none covering exercise 4. Limits: exercise 3 has no real camera and no audio recording yet; exercise 4 is in development; exercise 5 iOS build is pending.

### Evidence

Screenshots are in `docs/img/` (see the Spanish section for the list). Installation screenshots are in the repository at `Ejercicio1-MacOS-Docker/Imagenes/`.

### AI disclosure

[README for IAS](docs/README-for-IAS.md). AI tool used: Claude (Anthropic), as an assistant. I verified this README's data against the practice report and repository. Screenshots, tests and runs were done by the author on his own equipment.
