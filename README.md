# CogniScan 📄🔊

**Gestor inteligente de captura documental** · Proyecto final de Programación Móvil · IPN UPIICSA

Le tomas foto a una hoja (libro, apuntes, pizarrón o receta) y CogniScan:

- **Saca el texto en el teléfono** (ML Kit, funciona sin internet) y lo muestra como hoja de cuaderno. En la vista **Página** cada renglón queda en el mismo lugar que en la foto.
- **Corrige con una segunda foto**: si una palabra salió mal o tapada, tomas otra foto de la misma hoja y se combinan las dos lecturas. Las palabras corregidas se marcan con resaltador.
- **Detecta fechas** de tareas, exámenes y citas, y avisa **24 h antes**.
- **Lee recetas** ("Paracetamol 500 mg cada 8 horas por 5 días") y programa **una alarma por cada toma**.
- **Lee en voz alta** cualquier documento y cada recordatorio, con modo **alto contraste** y letra grande.
- **Clasifica solo** cada documento en Escuela, Médico u Otros.
- **Formato inteligente**: quita barras del navegador, códigos sueltos (salvo con etiqueta, p. ej. "código: 1234"), firmas y sellos.
- **Modo fácil** para personas mayores: letra grande y botones enormes.
- **Avisos con la app cerrada**: pide permiso de notificaciones y de segundo plano; el aviso suena y se lee en voz alta.
- **Offline-first**: guarda todo en Room y lo sube a la nube cuando hay conexión (WorkManager).

## Equipo

- Hernández González Alma Sofía
- Isaís Ramírez Norberto Ángel
- Kimachang Luna José Miguel

## Código fuente y APK

El proyecto completo de Android Studio (`CogniScan_codigo_fuente.zip`), el APK instalable (`CogniScan_APK.zip`) y el documento técnico están en la entrega del proyecto final en Teams.

## Tecnologías

Kotlin · Jetpack Compose (Material 3) · MVVM + Repository · Hilt · Room · DataStore · CameraX · ML Kit Text Recognition · AlarmManager · TextToSpeech · WorkManager · JUnit

minSdk 26 · targetSdk 35 · AGP 9.3.0 · Gradle 9.6

## Cómo abrirlo

1. En Android Studio: **File → Open** y elige la carpeta que contiene `settings.gradle.kts`.
2. Espera a que termine la sincronización de Gradle.
3. Conecta un teléfono con depuración USB y dale **Run ▶**.

## Pruebas

Clic derecho en `app/src/test` → **Run Tests**. Son 39 pruebas unitarias de la lógica: corrección OCR, fusión de dos fotos, detección de fechas, lectura de posología, clasificación Escuela/Médico/Otros y formato inteligente.

## Estructura

```
app/src/main/java/com/example/proyecto/
├── presentation/ui         Pantallas Compose (Inicio, Cámara, Documento, Documentos, Avisos, Ajustes)
├── presentation/viewmodel  ViewModels (estado con StateFlow)
├── presentation/theme      Tema "tinta y papel", oscuro y alto contraste
├── domain                  Interfaces de repositorio y modelo OcrPage
├── data                    Room, ML Kit, recordatorios, voz, DataStore, red, sincronización
├── util                    Lógica pura con pruebas: OCR, fechas, posología, clasificador, filtro de ruido
└── di                      Módulos de Hilt
```
