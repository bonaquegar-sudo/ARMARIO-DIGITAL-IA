<div align="center">

<img src="icon.svg" width="96" alt="Armario Digital">

# Armario Digital

**Tu armario, en blanco y negro.**

Haz una foto a una prenda y la IA la convierte en una foto de catálogo, la recorta y la clasifica.<br>
Combina tus prendas en un maniquí, guarda outfits y pide consejo a un estilista que mira el tiempo por ti.

[![iPad (IPA)](https://github.com/bonaquegar-sudo/ARMARIO-DIGITAL-IA/actions/workflows/ios.yml/badge.svg)](https://github.com/bonaquegar-sudo/ARMARIO-DIGITAL-IA/actions/workflows/ios.yml)
![Windows](https://img.shields.io/badge/Windows-Tauri%202%20·%20Rust-000?style=flat-square)
![iPad](https://img.shields.io/badge/iPad-IPA-000?style=flat-square)
![Local](https://img.shields.io/badge/datos-100%25%20locales-fff?style=flat-square&labelColor=000)
![Sin dependencias](https://img.shields.io/badge/JS-sin%20dependencias-fff?style=flat-square&labelColor=000)

[**⬇ Descargar para iPad**](https://github.com/bonaquegar-sudo/ARMARIO-DIGITAL-IA/releases/download/ultima/ArmarioDigital.ipa) &nbsp;·&nbsp; [**🖥️ Compilar para Windows**](#️-windows)

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/armario-oscuro.jpg">
  <img src="docs/img/armario.jpg" width="880" alt="Vista Armario: prendas recortadas en una cuadrícula con filtros por categoría">
</picture>

<table>
  <tr>
    <td align="center"><img src="docs/img/probador.jpg" width="270" alt="Probador: maniquí con gorra, reloj, camiseta, chaqueta, vaquero y zapatillas"><br><sub><b>Probador</b> · cambia cada zona con ‹ ›</sub></td>
    <td align="center"><img src="docs/img/outfits.jpg" width="270" alt="Outfits guardados"><br><sub><b>Outfits</b> · tus combinaciones guardadas</sub></td>
    <td align="center"><img src="docs/img/chat.jpg" width="270" alt="Chat con el estilista"><br><sub><b>Chat</b> · un estilista que conoce tu ropa</sub></td>
  </tr>
</table>

<sub>Capturas con prendas de ejemplo; en la app verás las fotos de catálogo de tu propia ropa.</sub>

</div>

---

## ✨ Qué hace

| | |
|---|---|
| **📸 Añadir prenda** | Haces una foto (aunque sea en la cama, mal iluminada) y Flux genera una foto de estudio tipo Zara o Bershka. La app quita el fondo **en el propio dispositivo** y guarda la prenda como PNG transparente. Puedes añadir varias a la vez. |
| **🏷️ Autoetiquetado** | Qwen mira la prenda y rellena categoría, tipo, color, estilo, temporada y una descripción. Puedes corregirlo todo. |
| **🧍 Probador** | Un maniquí digital: gorra arriba, accesorio a un lado, parte de arriba con la chaqueta al lado, pantalón y zapatos abajo. Cambias cada prenda con las flechas **‹ ›** o deslizando el dedo. |
| **🗂️ Outfits** | Guarda combinaciones y vuelve a probártelas o editarlas con un toque. |
| **💬 Chat estilista** | *«Estoy en Málaga, hazme un outfit para mañana»*: consulta el tiempo, elige prendas de **tu** armario, guarda el outfit y te explica por qué. |
| **🔁 Copia de seguridad** | Exporta todo el armario a un archivo `.armario` y ábrelo en el otro dispositivo. |

Diseño minimalista, solo blanco y negro, con modo claro y oscuro automático.

## 🔄 Cómo funciona

```mermaid
flowchart LR
    A[📷 Foto de la prenda] --> B[Flux<br/>foto de catálogo<br/>sobre fondo croma]
    B --> C[Recorte croma<br/>en el dispositivo]
    C --> D[Qwen<br/>etiqueta la prenda]
    D --> E[(IndexedDB<br/>tu armario)]
    E --> F[🧍 Probador]
    E --> G[💬 Estilista DeepSeek]
    H[☁️ Open-Meteo] --> G
    G -->|guardar_outfit| I[🗂️ Outfits]
```

El estilista no se inventa ropa: recibe la lista de **tus** prendas y tiene dos herramientas, `consultar_tiempo` (previsión de Open-Meteo para la ciudad que digas) y `guardar_outfit`, que comprueba que cada prenda vaya en su zona antes de guardar.

## 🔒 Privacidad: todo es local

- Sin cuentas, sin servidor y sin nube propia. Tus prendas, fotos y outfits viven **solo en tu dispositivo** (IndexedDB).
- Lo único que sale a internet son las llamadas a la IA (OpenRouter) con tu propia clave y la consulta del tiempo (Open-Meteo, sin clave).
- La clave de OpenRouter se guarda en el dispositivo y **nunca** se incluye en las copias de seguridad.

## 🤖 Modelos de IA

Todos a través de [OpenRouter](https://openrouter.ai). Se pueden cambiar en **Ajustes**.

| Uso | Modelo | Coste aprox. |
|---|---|---|
| Foto de catálogo | `black-forest-labs/flux-3-image-klein` | ~0,01 $ por prenda |
| Etiquetado | `qwen/qwen3.6-35b-a3b` | céntimos de céntimo |
| Chat | `deepseek/deepseek-v4.1-flash` | céntimos de céntimo |

Un armario de 50 prendas cuesta alrededor de **medio dólar** en total.

<details>
<summary><b>¿Cómo se recorta la prenda sin otro modelo de IA?</b></summary>

<br>

Flux pinta la prenda sobre un fondo **verde croma** (o **magenta** si la prenda es verde), igual que en un plató de cine. La app detecta ese color en los bordes y lo elimina de toda la imagen, incluidos los huecos (el interior de un collar, el asa de un bolso). Después quita el reflejo verde de los bordes y convierte las sombras en sombras suaves. Funciona con ropa blanca y negra y tarda unos 60 ms.

</details>

## 🚀 Instalar

### 📱 iPad

Cada cambio en `main` compila automáticamente la app en un Mac en la nube ([GitHub Actions](.github/workflows/ios.yml)) y publica la `.ipa` en un enlace fijo:

**[⬇ ArmarioDigital.ipa](https://github.com/bonaquegar-sudo/ARMARIO-DIGITAL-IA/releases/download/ultima/ArmarioDigital.ipa)**

La `.ipa` va sin firmar; la firma [SideStore](https://sidestore.io) (gratis) con tu Apple ID:

1. Instala SideStore en el iPad siguiendo [su guía](https://docs.sidestore.io) (se hace una vez, con el cable y el PC).
2. En el iPad, activa **Ajustes → Privacidad y seguridad → Modo desarrollador**.
3. Descarga la `.ipa` desde el enlace de arriba (o déjala en iCloud Drive) y ábrela con **SideStore**.
4. Con un Apple ID gratuito la firma dura **7 días**: renueva desde SideStore con un toque. Si caduca, la app no abre hasta renovarla, pero **tus datos no se borran**.

> ¿Prefieres hacerlo desde Windows? [Sideloadly](https://sideloadly.io) instala la `.ipa` por cable o Wi-Fi.

### 🖥️ Windows

Compila el instalador (necesitas [Rust](https://rustup.rs) y [Node.js](https://nodejs.org)):

```powershell
git clone https://github.com/bonaquegar-sudo/ARMARIO-DIGITAL-IA.git
cd ARMARIO-DIGITAL-IA
npm install
npm run build
```

El instalador queda en `src-tauri/target/release/bundle/nsis/`.

### Primer uso

Abre **Ajustes** y pega tu clave de OpenRouter (`sk-or-…`). Listo: pulsa **Añadir** y haz una foto.

## 🔁 Pasar el armario entre el PC y el iPad

**Ajustes → Copia de seguridad → Exportar**

- En **Windows** el archivo se guarda directamente en **iCloud Drive** (si tienes iCloud para Windows) o en Documentos.
- En el **iPad** se guarda en **Archivos → En mi iPad → Armario Digital**.

En el otro dispositivo pulsa **Importar** y elige el archivo. Importar sustituye el armario de ese dispositivo.

## ❓ Problemas frecuentes

| Problema | Solución |
|---|---|
| La app del iPad no abre | La firma de 7 días ha caducado: abre SideStore y renueva. Tus datos siguen ahí. |
| «Falta la clave de OpenRouter» | Pega tu clave `sk-or-…` en **Ajustes**. |
| Quieres el armario en otro dispositivo | **Ajustes → Copia de seguridad → Exportar** y luego **Importar** en el otro. |

## 🛠️ Desarrollo

```
src/                 la app (HTML + CSS + JS, sin frameworks ni compilación)
├─ app.js            navegación, armario, añadir prenda, ajustes
├─ ai.js             OpenRouter: foto de catálogo, etiquetado y chat
├─ imagen.js         recorte croma local → PNG transparente
├─ probador.js       maniquí con zonas y flechas
├─ outfits.js        outfits guardados
├─ chat.js           estilista con herramientas (tiempo, guardar outfit)
├─ tiempo.js         previsión de Open-Meteo
├─ db.js             IndexedDB + copias .armario
└─ ui.js             diálogos propios (aviso, confirmar, pedir)
src-tauri/           envoltorio Tauri 2 (Rust) para Windows e iOS
```

```powershell
npm run dev        # app de escritorio con recarga
npm run build      # instalador de Windows
npm run icon       # regenera los iconos desde icon.svg
```

Para probar solo la interfaz en el navegador, sin Tauri: `python .claude/devserver.py 5178` y abre `http://127.0.0.1:5178`.

---

<div align="center"><sub>Hecho por <a href="https://github.com/bonaquegar-sudo">Christian Bonaque</a> con Tauri 2 · Rust · JavaScript sin dependencias</sub></div>
