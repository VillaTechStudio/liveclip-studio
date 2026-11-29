# Requisitos del Sistema e Integridad del Instalador

---

## 1. Requisitos del Sistema (Windows x64)

| Componente | Mínimo compatible | Recomendado para fluidez óptima |
|---|---|---|
| **Sistema Operativo** | Windows 10 (64-bit) actualizado | Windows 11 (64-bit) |
| **Procesador (CPU)** | 6 núcleos / 12 hilos modernos | AMD Ryzen 5 / 7 o Intel Core i5 / i7 (8+ núcleos) |
| **Memoria RAM** | 16 GB RAM | 16 GB – 32 GB RAM |
| **Tarjeta Gráfica (GPU)** | Gráfica dedicada de 4 GB VRAM o integrada reciente | NVIDIA GTX 1060 6 GB / RTX o equivalente superior |
| **Almacenamiento Libre** | 6 GB libres en disco (3.1 GB programa + espacio para tus clips) | SSD NVMe con 25+ GB libres para emisiones largas |
| **Conexión a Internet** | Requerida para activar licencia online o capturar directos web | Opcional en modo Offline con archivos locales |

> **Todo Incluido en un Único Instalador:** no necesitas instalar manualmente compiladores, entornos de programación, paquetes de vídeo ni herramientas externas. Si tu Windows no cuenta aún con Microsoft Edge WebView2 Runtime, el propio asistente de instalación se encarga de prepararlo automáticamente.

---

## 2. Verificación Criptográfica del Instalador (`SHA-256`)

Antes de ejecutar `LiveClip_Studio_Setup_v2.0.5.exe`, puedes confirmar en 3 segundos que tu descarga coincide exactamente bit a bit con el lanzamiento oficial publicado en **GitHub Releases**:

1. Descarga tanto `LiveClip_Studio_Setup_v2.0.5.exe` como `LiveClip_Studio_Setup_v2.0.5.sha256` en la misma carpeta (por ejemplo `Descargas`).
2. Abre **PowerShell** en esa carpeta y ejecuta:

```powershell
Get-FileHash .\LiveClip_Studio_Setup_v2.0.5.exe -Algorithm SHA256
Get-Content .\LiveClip_Studio_Setup_v2.0.5.sha256
```

3. Comprueba que ambas cadenas hexadecimales sean **100 % idénticas** antes de iniciar la instalación. También puedes consultar [SHA256SUMS.txt](../SHA256SUMS.txt).

---

## 3. Aviso de Windows SmartScreen (Instaladores Independientes)

En versiones nuevas publicadas directamente por estudios independientes, Windows Defender SmartScreen puede mostrar la advertencia preventiva *"Windows protegió su PC"* al abrir por primera vez el archivo descargado:

1. Haz clic en **Más información** debajo del texto del aviso.
2. Verifica que el hash SHA-256 coincide con [SHA256SUMS.txt](../SHA256SUMS.txt).
3. Pulsa **Ejecutar de todas formas** para abrir el asistente oficial de instalación de **Villa Tech Studio**.

---

## 4. ¿Dónde se instala y dónde se guardan tus proyectos?

- **Programa principal:** por defecto en `%LOCALAPPDATA%\Programs\Villa Tech Studio\LiveClip Studio` (no requiere permisos de administrador ni altera carpetas críticas de otros usuarios).
- **Tus clips, proyectos y sesión:** se almacenan en `%LOCALAPPDATA%\VillaTech\LiveClip`.
- **Desinstalación segura:** al ejecutar **Desinstalar LiveClip Studio**, la opción de borrar tus clips exportados y proyectos aparece **desactivada por defecto** para proteger tu material salvo que decidas marcarla expresamente.
