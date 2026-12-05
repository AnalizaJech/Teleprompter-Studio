<div align="center">

<img src="assets/banner.svg" alt="Teleprompter Studio" width="100%">

### Tu voz marca el ritmo. Tú solo mira a la cámara.

Escribe el guion, elige el encuadre y graba en 16:9 o 9:16 con descarga en MP4.<br>
Todo en tu navegador, sin instalar nada y sin subir tu video a ningún servidor.

[![Demo en vivo](https://img.shields.io/badge/demo-en%20vivo-22d3ee?style=for-the-badge&logo=githubpages&logoColor=white)](https://analizajech.github.io/Teleprompter-Studio/)
[![Portafolio](https://img.shields.io/badge/Portafolio-Analiza%20Jech-8b5cf6?style=for-the-badge&logo=googlechrome&logoColor=white)](https://analizajech.github.io/)
![HTML](https://img.shields.io/badge/HTML-un%20solo%20archivo-e34c26?style=for-the-badge&logo=html5&logoColor=white)
![Sin backend](https://img.shields.io/badge/backend-ninguno-8b5cf6?style=for-the-badge)
![Licencia](https://img.shields.io/badge/licencia-MIT-34d399?style=for-the-badge)

<a href="https://analizajech.github.io/Teleprompter-Studio/"><img src="https://img.shields.io/badge/%E2%96%B6%EF%B8%8F%20Probar%20ahora-22d3ee?style=for-the-badge&logoColor=white" alt="Probar ahora"></a>
<a href="#funciones"><img src="https://img.shields.io/badge/%F0%9F%93%8B%20Funciones-1e293b?style=for-the-badge" alt="Funciones"></a>
<a href="#cómo-se-usa"><img src="https://img.shields.io/badge/%F0%9F%93%96%20C%C3%B3mo%20se%20usa-1e293b?style=for-the-badge" alt="Cómo se usa"></a>
<a href="https://github.com/AnalizaJech/teleprompter/issues"><img src="https://img.shields.io/badge/%F0%9F%90%9B%20Reportar%20un%20problema-ef4444?style=for-the-badge" alt="Reportar un problema"></a>

</div>

---

## Vista previa

| Inicio en dos paneles | Biblioteca de guiones |
|---|---|
| ![Pantalla de inicio](assets/inicio.png) | ![Biblioteca de guiones](assets/guiones.png) |

## Qué es

Teleprompter Studio es un teleprompter web de un solo archivo (`index.html`) pensado para creadores de contenido, estudiantes y cualquiera que necesite grabarse leyendo sin perder el contacto visual con la cámara. Escribes o pegas tu guion, eliges dónde va la cámara, y el texto te sigue mientras hablas.

Creado por **[Analiza Jech](https://analizajech.github.io/)**.

## Funciones

| | |
|---|---|
| **Seguimiento por voz** | El texto avanza palabra por palabra según lo que dices. Si el reconocimiento de voz del equipo no responde (pasa en algunos celulares), cambia solo a un modo que sigue el ritmo de tu voz. |
| **Cámara ajustable** | Fondo completo, esquina, arriba, izquierda, derecha o solo texto. Un control de tamaño permite achicar la cámara para que no choque con el guion. |
| **16:9 y 9:16** | Para YouTube, clases en video, Reels, TikTok o Shorts. En celular gira solo a horizontal. |
| **Grabación a MP4** | Graba directo en MP4 cuando el navegador puede y, si no, lo convierte a MP4 (H.264 + AAC) para que Windows, macOS, Android e iPhone lo abran y lo muevan sin problemas. |
| **Reproductor propio** | Barra de progreso, velocidad, silencio, pantalla completa y atajos de teclado. |
| **Barra de progreso del guion** | A la derecha del texto. Toca o arrastra para saltar a cualquier parte. |
| **Mis guiones** | Todo se gestiona en un panel lateral: crear, elegir, editar (título y contenido), importar, exportar y eliminar guiones, con ventanas de confirmación propias. |
| **Inicio sin desorden** | En laptop, guion a la izquierda y cámara a la derecha, con vista previa del encuadre y sin scroll de página. |
| **Cuenta regresiva** | Sin temporizador o de 3, 5 o 10 segundos, con sonido que puedes silenciar. |
| **Exportar guiones** | Descarga cualquier guion como `.txt` o `.docx` desde **Mis guiones**. |
| **Español e inglés** | El botón **ES / EN** cambia toda la interfaz y el idioma del reconocimiento de voz. |
| **Importar archivos** | Arrastra o elige archivos `.txt`, `.md` o `.docx` y cada uno se convierte en un guion nuevo. |
| **Marcas en el guion** | Pausas y cambios de tamaño de letra escritos dentro del texto (ver más abajo). |
| **Control remoto** | Maneja el teleprompter desde otro celular escaneando un código QR: iniciar, grabar, saltar de párrafo, velocidad y tamaños. |
| **Modo espejo** | Vista de cámara y texto en espejo, para usar con cristal de teleprompter. |
| **Privado** | Nada sale de tu equipo. Tu guion se guarda solo en el almacenamiento local de tu navegador. |

## Cómo se usa

1. Abre la [demo](https://analizajech.github.io/Teleprompter-Studio/) en **Chrome, Edge o Safari** con conexión https.
2. Pega tu guion, o créalo y edítalo desde el botón **Mis guiones** (arriba a la derecha). Luego elige ubicación de la cámara, formato y cuenta regresiva.
3. Toca **Abrir estudio** y permite cámara y micrófono.
4. Ajusta tamaño de letra, velocidad y tamaño de la cámara en el botón de ajustes.
5. Presiona el botón rojo. Tras la cuenta regresiva que elegiste empieza a grabar y a seguirte.
6. Al terminar, revisa el video y toca **Descargar MP4** (o **Compartir** en celular).

### Marcas dentro del guion

Escríbelas entre corchetes o usa los botones con icono bajo el cuadro de texto.

| Marca | Qué hace |
|---|---|
| `[pausa]`, `[pausa 3]` o `[pause 3]` | Detiene el texto 2 segundos (o los que indiques, hasta 30). Con seguimiento por voz solo aparece el aviso y la cuenta regresiva. |
| `[grande]` | Letra más grande desde ese punto |
| `[pequeño]` | Letra más pequeña desde ese punto |
| `[normal]` | Vuelve al tamaño normal |

En inglés puedes usar `[pause]`, `[big]`, `[small]` y `[normal]`.

Ejemplo:

```text
Bienvenidos al canal.
[pausa 2]
[grande]Hoy vamos a hablar de algo importante.[normal]
```

### Control remoto

1. En el estudio abre **Ajustes** y toca **Control remoto desde otro celular**.
2. Escanea el código QR con el otro celular (o copia el enlace).
3. Desde ahí puedes iniciar y pausar, grabar, saltar de párrafo, mover la barra de progreso y ajustar velocidad, letra y cámara.

La conexión es directa entre los dos equipos (WebRTC con [PeerJS](https://peerjs.com/)). Solo se usa un servidor público para que se encuentren, y el video y tus guiones no pasan por él. Cualquiera que tenga el enlace puede controlar tu teleprompter, así que desactívalo con el botón **Desactivar** cuando termines.

### Atajos de teclado

| Tecla | Acción |
|---|---|
| `Espacio` | Reproducir o pausar el guion (o el video, en la pantalla de resultado) |
| `R` | Empezar o detener la grabación |
| `↑` / `↓` | Subir o bajar la velocidad (modo sin voz) |
| `←` / `→` | Retroceder o adelantar 5 s en el video grabado |
| `M` / `F` | Silenciar o pantalla completa en el reproductor |

## Compatibilidad

| Navegador | Cámara y grabación | Seguimiento por voz |
|---|---|---|
| Chrome / Edge (PC) | Sí | Sí |
| Chrome (Android) | Sí | Sí, con respaldo por ritmo de voz |
| Safari (iPhone y Mac) | Sí | Parcial, con respaldo por ritmo de voz |
| Firefox | Sí (convierte a MP4) | No, usa ritmo de voz o desplazamiento automático |

> La cámara solo funciona en **https** o en `localhost`. Si abres el archivo con doble clic, el navegador la bloqueará. Por eso se publica en GitHub Pages.

## Sobre la conversión a MP4

Cuando el navegador graba en un formato poco compatible (WebM, o MP4 con códecs raros), la página descarga una sola vez el conversor [ffmpeg.wasm](https://ffmpegwasm.netlify.app/) (unos 30 MB, queda en caché) y convierte el video en tu propio equipo. Si ya grabó en MP4 con H.264, solo lo reempaqueta en segundos para que tenga duración y se pueda adelantar en cualquier reproductor. Si la conversión falla, siempre puedes descargar el archivo original.

## Publicar tu propia copia

1. Haz un fork de este repositorio.
2. Ve a **Settings > Pages**.
3. En **Source** elige la rama `master` y la carpeta `/ (root)`.
4. En un par de minutos estará en `https://TU-USUARIO.github.io/Teleprompter-Studio/`.

## Tecnologías

HTML, CSS y JavaScript sin framework, con [Tailwind CSS](https://tailwindcss.com/) (CDN), [Lucide](https://lucide.dev/) para los iconos, [GSAP](https://gsap.com/) para las animaciones, la Web Speech API, MediaRecorder, [ffmpeg.wasm](https://ffmpegwasm.netlify.app/), [PeerJS](https://peerjs.com/) para el control remoto y [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) para el QR.

## Autor

**Analiza Jech**, proyecto de Ingeniería de Sistemas y desde San Vicente de Cañete, Perú.

<a href="https://analizajech.github.io/"><img src="https://img.shields.io/badge/Portafolio-analizajech.github.io-8b5cf6?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portafolio"></a>
<a href="https://github.com/AnalizaJech"><img src="https://img.shields.io/badge/GitHub-AnalizaJech-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>

## Licencia

Distribuido bajo la licencia MIT. Úsalo, modifícalo y compártelo.

---

<div align="center">

Hecho por **[Analiza Jech](https://analizajech.github.io/)** · Si te sirvió, deja una estrella al repositorio.

</div>
