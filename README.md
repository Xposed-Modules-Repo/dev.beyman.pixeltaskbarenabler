<div align="center">

[![Latest Release](https://img.shields.io/github/v/release/beymans-code/pixel-taskbar-enabler?style=for-the-badge&color=blue)](https://github.com/beymans-code/pixel-taskbar-enabler/releases/latest)

# Pixel Taskbar Enabler

|**An Xposed module designed to enable the taskbar on Pixel devices.** | **Un módulo Xposed diseñado para habilitar la barra de tareas en dispositivos Pixel**|
|---|---|

<p align="center">
  <img src="https://raw.githubusercontent.com/beymans-code/pixel-taskbar-enabler/main/PXTE%20beyman-dev-NEW.png" alt="Pixel Taskbar Enabler" width="1000" />
</p>


| [![Download](https://img.shields.io/github/v/release/beymans-code/pixel-taskbar-enabler?style=for-the-badge&color=orange&logoColor=orange&label=Download&logo=DocuSign)](https://github.com/beymans-code/pixel-taskbar-enabler/releases/latest) | [![VirusTotal](https://img.shields.io/badge/VirusTotal-0/67_Clean-brightgreen?style=for-the-badge&logo=virustotal)](https://www.virustotal.com/gui/file/bdeb8bcfc73a00e8b96b2afc2a3dae94afe198740767f14bea9bd189d28f77c4?nocache=1) |
|---|---|

| [**GitHub Repo**](https://github.com/beymans-code/pixel-taskbar-enabler) | <a href="https://github.com/beymans-code/pixel-taskbar-enabler/releases"><img src="https://img.shields.io/github/downloads/beymans-code/pixel-taskbar-enabler/total?style=for-the-badge&logo=Bookmeter&label=Downloads&logoColor=yellow&color=yellow" width="100%"></a> | <a href="https://github.com/beymans-code/pixel-taskbar-enabler/stargazers"><img src="https://img.shields.io/github/stars/beymans-code/pixel-taskbar-enabler?style=for-the-badge&logo=github&label=Stars&color=yellow" width="100%"></a> |
|---|---|---|
| [**Xposed Repo**](https://github.com/Xposed-Modules-Repo/dev.beyman.pixeltaskbarenabler) | <a href="https://github.com/Xposed-Modules-Repo/dev.beyman.pixeltaskbarenabler/releases"><img src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/dev.beyman.pixeltaskbarenabler/total?style=for-the-badge&logo=Bookmeter&label=Downloads&logoColor=yellow&color=yellow" width="100%"></a> | <a href="https://github.com/Xposed-Modules-Repo/dev.beyman.pixeltaskbarenabler/stargazers"><img src="https://img.shields.io/github/stars/Xposed-Modules-Repo/dev.beyman.pixeltaskbarenabler?style=for-the-badge&logo=github&label=Stars&color=yellow" width="100%"></a> |

</div>

---

### 🌍 Select your language / Selecciona tu idioma

<br>

<details name="language">
<summary>🇪🇸 - 🇨🇴 <b>Versión en Español</b></summary>

### Introducción

Pixel Taskbar Enabler es un **módulo exclusivo de Xposed / LSPosed / Vector** diseñado para forzar la aparición y personalizar la barra de tareas (Taskbar) en el Pixel Launcher nativo de los dispositivos Google Pixel. Trae la experiencia de tabletas a tu dispositivo sin necesidad de modificar el DPI del sistema.

Gracias a que utiliza Xposed, los cambios se aplican en la memoria, haciéndolos no destructivos y fácilmente reversibles con solo deshabilitar el módulo y reiniciar el dispositivo.

> *Espero que en algún momento Google decida incorporar oficialmente estas opciones de personalización en el Pixel Launcher nativo. Mientras tanto, este proyecto seguirá vivo en la medida de lo posible, siempre y cuando a Google no le dé por convertir a Android en un sistema completamente cerrado.*

---

### Características

* **Interruptor Maestro (Activar Módulo):** Habilita o deshabilita globalmente todos los hooks del módulo en Pixel Launcher y System UI.
* **Barra de Tareas (Taskbar):** Activa la barra de tareas en tu móvil sin alterar el DPI global, ajusta su escala general, define la cantidad de aplicaciones fijadas en el dock y elige si el botón de aplicaciones (junto con su separador) va a la izquierda o a la derecha.
* **Recientes:** Alterna entre el estilo clásico móvil y la cuadrícula de tablet, con controles independientes de escala para los encabezados en ambas vistas.
* **Burbujas:**
  * **Diseño Inferior (Bubble Bottom Layout):** Coloca las burbujas flotantes en la parte inferior para un uso cómodo a una mano.
  * **Posición de Cerrar (Dismiss Target):** Configura dónde aparece el área de cierre (arriba, abajo, izquierda, derecha o centro) con animaciones direccionales, sombras y padding en bordes, sin afectar ventanas PiP.
  * **Fondo y Blur:** Controla la opacidad, activa el desenfoque (`SurfaceControl` blur) con intensidad ajustable y personaliza el color mediante un selector HSV/RGB/HEX con roles dinámicos de Material You y muestras guardadas.
* **Bubble Launcher:** Reemplaza las burbujas recientes por un lanzador de aplicaciones con buscador, tipografía Google Sans, blur esmerilado, colores personalizados de fondo/texto y selector de posición (izquierda o derecha) en la fila de burbujas.
* **Interfaz Material 3 por Categorías:** Pantalla principal limpia con 4 categorías base, subpáginas dedicadas con animación de gesto predictivo atrás (*Predictive Back*) estilo tarjeta de sistema, selectores `BottomSheet`, historial compartido de **Deshacer/Rehacer**, menú `⋮` superior para reiniciar servicios o restablecer configuraciones (con confirmación estilo BottomSheet), registros y cambio de idioma/icono.
* **Actualizaciones y Novedades desde GitHub:** Verifica nuevas versiones, descarga e instala actualizaciones automáticamente y muestra la línea de tiempo de *commits* en vivo.

---

### Compatibilidad

Este módulo está diseñado y probado exclusivamente para el **Pixel Launcher** en firmware oficial de Google Pixel.

Compatible con **Android 17**.

> [!WARNING]
> No se garantiza su funcionamiento en ROMs personalizadas (LineageOS, Pixel Experience, etc.) ni en launchers de terceros (Nova, Lawnchair, etc.).

> [!TIP]
> Este módulo requiere una instalación de Magisk o KernelSU y un entorno de Xposed, LSPosed o Vector con Zygisk activado.

---

### 🛡️ Seguridad y Aviso de Play Protect

Dado que esta aplicación solicita permisos especiales para modificar funciones internas del sistema a través de Xposed, es muy común que **Google Play Protect** la marque como "App desconocida" o la bloquee al intentar instalarla. Esto es un falso positivo estándar para módulos root fuera de la Play Store.

✅ **Esta aplicación es 100% segura y de código abierto.**
- No recopila datos ni telemetría; solo consulta la API pública de GitHub cuando comprueba actualizaciones o carga la sección «Novedades en GitHub», y todo el código está disponible públicamente aquí para su revisión.
- Puedes verificar el análisis del APK en **[VirusTotal (0 Detecciones)](https://www.virustotal.com/gui/file/bdeb8bcfc73a00e8b96b2afc2a3dae94afe198740767f14bea9bd189d28f77c4?nocache=1)** (o subir y analizar cualquier versión por tu cuenta en VirusTotal para mayor seguridad).
- Si prefieres mayor seguridad, puedes analizar cualquier versión tú mismo:
  1. Descarga el archivo `.apk` de la versión que quieras desde **[GitHub Releases](https://github.com/beymans-code/pixel-taskbar-enabler/releases)**.
  2. Entra en **[virustotal.com](https://www.virustotal.com/)** y pulsa **Choose file**.
  3. Selecciona el `.apk` descargado para ver el análisis completo de todos los motores antivirus.

> Si Play Protect bloquea la instalación, pulsa en **"Más detalles" (Learn more)** y luego en **"Instalar de todas formas" (Install anyway)**.

---

### Instalación

1. Descarga el último **APK** desde la página de Releases (Lanzamientos).
2. Instala el módulo en tu dispositivo.
3. Abre tu **Xposed Manager** (LSPosed, Vector, etc.).
4. Ve a la pestaña de "Módulos" y activa **Pixel Taskbar Enabler**.
5. Asegúrate de que **Pixel Launcher** y **System UI** estén marcados en la lista de aplicaciones objetivo (este último es necesario para las opciones de burbujas y Bubble Launcher).
6. Ve a tu gestor de root (como **KernelSU**, **Magisk** o **APatch**) y concédele permisos de superusuario a **Pixel Taskbar Enabler**. Esto permite que la app reinicie Pixel Launcher y System UI automáticamente cada vez que apliques cambios *(de lo contrario, tendrás que forzar la detención manualmente desde los Ajustes del sistema)*.
7. Abre Pixel Taskbar Enabler, activa **Activar módulo**, explora las 4 categorías (**Barra de tareas**, **Recientes**, **Burbujas** y **Bubble Launcher**) y pulsa el botón flotante **+** → **Guardar** para aplicar los cambios.
8. Usa el menú **⋮** superior derecho cuando necesites reiniciar System UI y Pixel Launcher manualmente o restablecer todas las configuraciones a sus valores de fábrica.

---

### Descargas

| Canal | Fuente |
| :--- | :--- |
| **Versiones Estables** | [GitHub Releases](https://github.com/beymans-code/pixel-taskbar-enabler/releases) |

---

### Problemas y Reportes de Errores (Issues)

Si experimentas algún problema, encuentras un error o tienes sugerencias para nuevas funciones, por favor repórtalos en el repositorio original:

| Acción | Enlace |
| :--- | :--- |
| **Reportar un Error o Sugerir Función** | [Sección de Issues en GitHub](https://github.com/beymans-code/pixel-taskbar-enabler/issues) |

---

### Créditos y Agradecimientos

Este proyecto es posible gracias a las siguientes contribuciones de código abierto y equipos:

* [PixelXpert / AOSPMods](https://github.com/siavash79/PixelXpert): Equipo original (@siavash79 & @ElTifo) de donde se tomó inspiración y código base.
* [XposedBridge](https://github.com/rovo89/XposedBridge): La creación original de Xposed por @rovo89.
* [LSPosed](https://github.com/LSPosed/LSPosed): El equipo LSPosed por mantener el entorno vivo.
* [Vector](https://github.com/JingMatrix/Vector): El equipo Vector por mantener el entorno vivo.
* **Google & Android:** El sistema operativo Android y el equipo de Google.

---

### Licencia

Pixel Taskbar Enabler está licenciado bajo la [GNU General Public License v3](http://www.gnu.org/copyleft/gpl.html).

</details>

<br>
<br>

<details name="language">
<summary>🇬🇧 - 🇺🇸 <b>English Version</b></summary>

### Introduction

Pixel Taskbar Enabler is an **exclusive Xposed / LSPosed / Vector module** designed to force the appearance and customize the taskbar in the native Pixel Launcher of Google Pixel devices. It brings the tablet experience to your device without needing to modify the system DPI.

Because it uses Xposed, changes are applied in memory, making them non-destructive and easily reversible just by disabling the module and restarting the device.

> *I hope that at some point Google decides to officially incorporate these customization options into the native Pixel Launcher. In the meantime, this project will remain alive as long as possible—provided Google doesn't decide to turn Android into a completely closed system.*

---

### Features

* **Master Switch (Enable Module):** Globally enables or disables all module hooks across Pixel Launcher and System UI.
* **Taskbar:** Forces the Pixel Launcher taskbar on your phone without changing the global DPI, adjusts its overall scale, sets the number of pinned apps in the dock, and lets you place the All-Apps button (together with its divider) on the left or right.
* **Recents:** Switch between tablet grid and classic mobile Recents with independent header scaling controls for both layouts.
* **Bubbles:**
  * **Bottom Bubbles:** Moves floating bubbles to the bottom of the screen for comfortable one-handed reach.
  * **Dismiss Target:** Customize where the dismiss button appears (top, bottom, left, right, or center) with directional animations, drop shadows, and edge padding while leaving PiP windows untouched.
  * **Backdrop & Blur:** Adjust backdrop opacity, enable `SurfaceControl` blur with configurable radius, and customize colors via a modern HSV/RGB/HEX picker with Material You dynamic theme roles and saved swatches.
* **Bubble Launcher:** Replaces recent bubbles with a searchable app launcher styled with Google Sans typography, frosted blur, custom background and text colors, and a left/right position selector for the bubbles row.
* **Categorized Material 3 UI:** Clean home screen with 4 base categories, dedicated detail sub-pages with system-style card Predictive Back gesture animations, Material 3 `BottomSheet` selectors, shared Undo/Redo history, a top-right `⋮` menu to restart services or reset settings (with confirmation bottom sheets), logs, and app language/icon options.
* **GitHub Updates & What's New:** Checks GitHub Releases for updates, downloads and installs new APKs in-app, and shows a live commit timeline.

---

### Compatibility

This module is designed and tested exclusively for the **Pixel Launcher** on official Google Pixel firmware.

Compatible with **Android 17**.

> [!WARNING]
> Its functionality is not guaranteed on custom ROMs (LineageOS, Pixel Experience, etc.) or third-party launchers (Nova, Lawnchair, etc.).

> [!TIP]
> This module requires an installation of Magisk or KernelSU and an Xposed, LSPosed or Vector environment with Zygisk enabled.

---

### 🛡️ Security and Play Protect Warning

Since this application requests special permissions to modify internal system functions via Xposed, it is very common for **Google Play Protect** to flag it as an "Unknown app" or block it when trying to install. This is a standard false positive for root modules outside the Play Store.

✅ **This application is 100% safe and open source.**
- It does not collect data or telemetry; it only queries the public GitHub API when checking for updates or loading the "What's new on GitHub" section, and all code is publicly available here for review.
- You can verify the APK analysis on **[VirusTotal (0 Detections)](https://www.virustotal.com/gui/file/bdeb8bcfc73a00e8b96b2afc2a3dae94afe198740767f14bea9bd189d28f77c4?nocache=1)** (or upload and scan any release yourself on VirusTotal for extra peace of mind).
- For extra peace of mind, you can scan any release yourself:
  1. Download the `.apk` file for the version you want from **[GitHub Releases](https://github.com/beymans-code/pixel-taskbar-enabler/releases)**.
  2. Go to **[virustotal.com](https://www.virustotal.com/)** and click **Choose file**.
  3. Select the downloaded `.apk` to view the full scan results across all antivirus engines.

> If Play Protect blocks the installation, click on **"Learn more"** and then **"Install anyway"**.

---

### Installation

1. Download the latest **APK** from the [Releases](https://github.com/beymans-code/pixel-taskbar-enabler/releases) page.
2. Install the module on your device.
3. Open your **Xposed Manager** (LSPosed, Vector, etc.).
4. Go to the "Modules" tab and enable **Pixel Taskbar Enabler**.
5. Ensure that both **Pixel Launcher** and **System UI** are checked in the target applications list (the latter is required for the bubble features and Bubble Launcher).
6. Open your root manager (such as **KernelSU**, **Magisk**, or **APatch**) and grant superuser permissions to **Pixel Taskbar Enabler**. This allows the app to restart Pixel Launcher and System UI automatically whenever you apply changes *(otherwise, you will have to manually force stop them via System Settings)*.
7. Open Pixel Taskbar Enabler, turn on **Enable Module**, explore the 4 categories (**Taskbar**, **Recents**, **Bubbles**, and **Bubble Launcher**), and tap the floating **+** → **Save** button to apply changes.
8. Use the top-right **⋮** menu whenever you want to manually restart System UI & Pixel Launcher or reset all settings to defaults.

---

### Downloads

| Channel | Source |
| :--- | :--- |
| **Stable Versions** | [GitHub Releases](https://github.com/beymans-code/pixel-taskbar-enabler/releases) |

---

### Issues and Bug Reports

If you experience any issues, find a bug, or have suggestions for new features, please report them in the original repository:

| Action | Link |
| :--- | :--- |
| **Report a Bug or Request a Feature** | [GitHub Issues Section](https://github.com/beymans-code/pixel-taskbar-enabler/issues) |

---

### Credits and Acknowledgements

This project is possible thanks to the following open-source contributions and teams:

* [PixelXpert / AOSPMods](https://github.com/siavash79/PixelXpert): Original team (@siavash79 & @ElTifo) from where inspiration and base code were taken.
* [XposedBridge](https://github.com/rovo89/XposedBridge): The original creation of Xposed by @rovo89.
* [LSPosed](https://github.com/LSPosed/LSPosed): The LSPosed team for keeping the environment alive.
* [Vector](https://github.com/JingMatrix/Vector): The Vector team for keeping the environment alive.
* **Google & Android:** The Android operating system and the Google team.

---

### Release & Deploy Checklist

When deploying or creating a new release:
1. Update `AppChangelog.md`, `app/src/main/res/values/strings.xml` (`changelog_text`, `feature_*`, `instruction_*`), `app/src/main/res/values-es/strings.xml` (`changelog_text`, `feature_*`, `instruction_*`), and `README.md` (features).
2. Update `versionCode` and `versionName` in `app/build.gradle.kts`.
3. Commit all release changes, create/push tag `<versionCode>-<versionName>` (e.g. `11-2.0.1`) to trigger `.github/workflows/release.yml`, and run `graphify update .`.
4. After deploying the tag, ask the user for the VirusTotal scan URL of the newly built GitHub Release APK (giving them time to download and scan it).
5. Once the user provides the VirusTotal URL, update all VirusTotal links in `README.md`, commit/push `README.md`, run `graphify update .`, and output the updated bilingual GitHub Release Notes (`<details name="changelog">` ES/EN) based on the latest release notes format with the new changes and VirusTotal link.

---

### License

Pixel Taskbar Enabler is licensed under the [GNU General Public License v3](http://www.gnu.org/copyleft/gpl.html).

<br>

</details>
