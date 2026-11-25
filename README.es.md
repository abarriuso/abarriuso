<div align="center">

# Hola, soy Adrián Barriuso

**Desarrollador web** · Técnico Superior en DAM

Construyo aplicaciones web y las llevo a producción cuidando el rendimiento,
la accesibilidad y el SEO. Despliego y mantengo mi propia infraestructura.

[LinkedIn](https://www.linkedin.com/in/adri%C3%A1n-barriuso/)

[English](README.md) · **Español**

</div>

### Web

- **[Las Brasas de Losar](https://lasbrasasdelosar.com)** · *en producción*: web de restaurante desarrollada y desplegada por mí de extremo a extremo: front y back sin plantillas, en tres idiomas (ES/EN/FR), autoalojada en infraestructura propia (Proxmox + Ubuntu LXC + Nginx + Cloudflare Tunnel) y con despliegue automático mediante CI/CD. **[Visitar →](https://lasbrasasdelosar.com)**
- **[palafoxiana-redesign](https://github.com/abarriuso/palafoxiana-redesign)**: rediseño conceptual de la web de la Biblioteca Palafoxiana: HTML semántico, accesibilidad (ARIA), i18n ES/EN e imágenes responsive AVIF/WebP. Proyecto de portafolio, sin afiliación con la institución. **[Probar →](https://abarriuso.github.io/palafoxiana-redesign/)**

### Apps de escritorio y homelab

- **[NASMirror](https://github.com/abarriuso/nasmirror)**: app para Windows que guarda una copia de tus carpetas en un NAS o en un disco externo con un clic. Enseña qué va a cambiar antes de tocar nada y copia solo lo que ha cambiado. En la prueba de rendimiento, 6.000 archivos pequeños se copian 7× más rápido que arrastrándolos en el Explorador, y volver a copiarlos sin cambios es 35× más rápido. Robocopy, o snapshots cifrados y versionados con restic; Wake-on-LAN y modo desatendido para el Programador de tareas. Tauri 2 + React + Rust, MIT. **[Descargar →](https://github.com/abarriuso/nasmirror/releases/latest)**
- **[netscan](https://github.com/abarriuso/netscan)**: escáner de red, inventario vivo y panel de monitorización para homelabs. Unifica nmap, RustScan, nuclei, scapy y mDNS en un solo panel, con alertas de dispositivo nuevo o caído e integraciones de Proxmox VE, TrueNAS, AdGuard Home y Pi-hole. FastAPI + React, instalación en un comando (Windows, Linux, LXC de Proxmox, Docker). En desarrollo.
- **[bulkhead](https://github.com/abarriuso/bulkhead)**: contenedor Docker para Windows con Claude Code, OpenCode y Open WebUI, conectables a Claude o a un modelo local servido por LM Studio o llama.cpp en la GPU. Un contenedor por proyecto, usuario sin privilegios, cortafuegos de salida que solo deja pasar los dominios permitidos y volúmenes persistentes.

### Ciencia y machine learning

- **[Filum](https://filvm.pages.dev)**: convierte cualquier imagen o vídeo en una sola línea continua y la vuelve a dibujar con epiciclos de Fourier, círculos que giran sobre círculos. Cada etapa muestra su fórmula y su error medido; la portada explica la matemática en ocho pasos animados, y los vídeos se dibujan fotograma a fotograma, a hasta 120 vueltas por segundo. Todo ocurre en el navegador: una Content-Security-Policy bloquea cualquier conexión, así que las imágenes no salen de él. Tres librerías JavaScript sin dependencias; en español e inglés. Se prueba en un navegador real en cada push y solo se publica si pasan los tests. **[Probar →](https://filvm.pages.dev)**
- **[melanoma-detection](https://github.com/abarriuso/melanoma-detection)**: clasificación binaria de imágenes dermatoscópicas (benigno / maligno) con transfer learning: VGG16, ResNet50V2 y EfficientNetV2S comparados con el mismo protocolo, con Grad-CAM. La demo ejecuta los tres modelos en el navegador con TensorFlow.js. No es una herramienta médica. **[Probar →](https://abarriuso.github.io/melanoma-detection/)**
- **[Analemas](https://github.com/abarriuso/Analemas)**: la ecuación del tiempo, el analema solar, los bucles retrógrados de los planetas y el pentagrama de Venus, calculados con un motor de efemérides propio (precesión y nutación IAU) validado con NASA/JPL Horizons. Canvas 2D, JavaScript sin dependencias. Idea y primer prototipo de Sandra Fernández Domínguez. **[Probar →](https://abarriuso.github.io/Analemas/)**

### Impresión 3D (OpenSCAD)

- **[bay2rack](https://github.com/abarriuso/bay2rack)**: adaptador paramétrico que convierte las bahías de 5,25" de una caja de PC antigua en un mini rack de 6" para un homelab: switches, KVM por IP, blades de Raspberry Pi, patch panel de keystones. Un configurador en el navegador con vista 3D en vivo (OpenSCAD compilado a WebAssembly, three.js) descarga todos los STL y la lista de materiales; el vídeo promocional está renderizado en Blender a partir de los mismos modelos. **[Probar →](https://bay2rack.pages.dev/)**
- **[igneus-v2-et4-4010-led](https://github.com/abarriuso/igneus-v2-et4-4010-led)**: remix del carro de hotend IGNEUS V2 de Locos3D para la Anet ET4: adaptadores para turbinas 4010, soportes de LED que iluminan la boquilla, conductos de una pieza y un adaptador de ventilador 2510 → 30 mm. Impreso y funcionando. La web tiene un visor 3D interactivo y un generador de piezas (OpenSCAD) que crea el STL con tus medidas. CC BY-NC-SA 4.0, como el original. **[Probar →](https://abarriuso.github.io/igneus-v2-et4-4010-led/)**

---

Uso asistentes de IA durante el desarrollo. El diseño, las decisiones técnicas, la validación y la revisión del código son míos.
