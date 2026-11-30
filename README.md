# Sistema Base Limpio — R36H (Placa HL-R36H-V21)

Imagen de sistema operativo restaurada para consolas portátiles **R36H con placa modelo HL-R36H-V21** (chipset Rockchip RK3326).

## ¿Para qué sirve esta imagen?
Si tu consola **R36H (placa HL-R36H-V21)** se quedó en pantalla negra, no arranca tras corromperse la tarjeta MicroSD original o necesitas restaurar el sistema operativo desde cero, esta imagen base limpia te permite recuperar el funcionamiento de fábrica sin complicaciones.

## Características técnicas
* **Compatibilidad exacta:** Configurada y probada específicamente para la revisión de placa **`HL-R36H-V21`**.
* **Sistema limpio (Clean OS):** Se han eliminado todos los juegos y archivos multimedia comerciales; incluye únicamente el entorno base de arranque del sistema.
* **Listo para restaurar:** Archivo comprimido en formato `.zip` que contiene la imagen `.img` lista para grabar en una tarjeta MicroSD nueva o formateada.

## Descarga e integridad del archivo
* **Archivo:** `r36h_hl-r36h-v21_clean-os.zip`
* **Enlace principal (Google Drive):** [google drive](https://drive.google.com/file/d/1zivgS6y022bt_D3TdQCb_Q5UawyUn4YT/view?usp=sharing)
* **Verificación SHA-256:** `Pega aquí el código SHA-256 de tu archivo .zip`

*(Para verificar en Windows que tu descarga no se corrompió, abre CMD o PowerShell en la carpeta de descarga y ejecuta: `certutil -hashfile r36h_hl-r36h-v21_clean-os.zip SHA256`)*

## Requisitos e instalación paso a paso
1. **Verifica tu placa:** Retira la tapa de la batería de tu R36H y confirma que la etiqueta de la placa indique **`HL-R36H-V21`**.
2. **Descarga y descomprime:** Baja el archivo `.zip` desde el enlace superior y extrae el archivo `.img` usando 7-Zip o WinRAR.
3. **Prepara tu tarjeta MicroSD:** Utiliza una memoria de buena calidad (16 GB o superior). *Nota: el flasheo borrará todo el contenido previo de la tarjeta.*
4. **Graba la imagen:** Usa una herramienta oficial como [Rufus](https://rufus.ie/es/) o [balenaEtcher](https://etcher.balena.io/) para escribir el archivo `.img` en la MicroSD.
5. **Primer arranque:** Inserta la MicroSD en la ranura principal de sistema (TF1 / OS) de tu R36H y enciéndela para completar la inicialización.
6. **Expansión de memoria (opcional):** Si usas una memoria de mayor capacidad y deseas aprovechar todo el espacio disponible en la partición de datos, puedes administrarla con [DiskGenius](https://www.diskgenius.com/).

## Video tutorial paso a paso
Mira la guía completa de restauración y configuración en el canal **Rescate Digital**:
* ▶️ **Ver tutorial en YouTube:** [Pega aquí el enlace de tu video cuando lo publiques]

## Soporte y comunidad
* **Canal de YouTube:** [Rescate Digital](https://www.youtube.com/@rescate_digital)
* **Comunidad de soporte técnico en Telegram:** https://t.me/RescateDigital
* **Contacto comercial:** rescate.digital.contacto@gmail.com

---

⚠️ **Aviso legal:** Este repositorio tiene fines exclusivamente educativos y de soporte técnico para la restauración de sistemas operativos y gestión de almacenamiento en hardware propio. El archivo proporcionado **no contiene ROMs, BIOS comerciales ni material protegido por derechos de autor**. Cada usuario es responsable de utilizar sus propias copias de seguridad legítimas.
