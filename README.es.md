# Test-NetCatnection

Herramienta de escritorio para Windows que permite comprobar la conectividad TCP de direcciones IP. Está orientada al diagnóstico de redes y al soporte CCTV, con una interfaz gráfica de estilo pixel art.

**Versión 1.1.0 · Windows · Python y Tkinter · Licencia MIT**

[English](README.md) · [Registro de cambios](CHANGELOG.md) · [Contribuir](CONTRIBUTING.md)

[Descargar para Windows (x64)](https://github.com/xytsource/Test-NetCatnection/releases/latest)

En **Assets**, descarga el ZIP que termina en `windows-x64-release.zip`, extráelo y ejecuta `Test-NetCatnection.exe`. No necesitas instalar Python.

![Vista previa de la interfaz](docs/interface.png)

## Funciones

- Comprueba los puertos TCP 80 (HTTP), 8000 (SDK), 443 (HTTPS) y 554 (RTSP).
- Permite agregar un puerto TCP adicional entre 1 y 65535.
- Incluye los modos FAST, NORMAL y SLOW LINK, con tiempos de espera configurados.
- Ejecuta las pruebas en paralelo y muestra los resultados en un registro de actividad.
- Admite direcciones IPv4 e IPv6.
- No requiere credenciales, SDK de Hikvision ni servicios en la nube.
- Ventana compacta y redimensionable, con indicadores visuales de conexión.

## Ejecución desde el código fuente

Instala Python 3.12 para Windows con Tkinter (incluido en el instalador estándar). Abre una terminal en la carpeta del proyecto y ejecuta:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe Test-NetCatnection.py
```

También puedes iniciar la aplicación con `Iniciar.bat`.

## Uso

Ingresa una dirección IPv4 o IPv6 válida, selecciona un modo y pulsa **TEST**. El campo **EXTRA PORT** es opcional.

| Modo | Espera inicial | Reintento por timeout |
| --- | ---: | ---: |
| FAST | 3 s | No |
| NORMAL | 3 s | 6 s |
| SLOW LINK | 6 s | 15 s |

| Resultado | Significado |
| --- | --- |
| OPEN | Se estableció una conexión TCP. |
| CLOSED | El destino rechazó explícitamente la conexión. |
| TIMEOUT | No se recibió respuesta TCP dentro del tiempo configurado. |
| UNREACHABLE | No se pudo alcanzar la red o el host. |
| ERROR | Se produjo otro error de conexión. |

Una conexión TCP exitosa no autentica el servicio ni confirma que HTTP, RTSP o un SDK esté funcionando correctamente. Un timeout tampoco permite determinar por sí solo la causa del problema.

Utiliza la herramienta únicamente en equipos propios o cuya revisión tengas autorizada. Las direcciones IP y los resultados permanecen en memoria durante la sesión: la aplicación no guarda un historial en disco ni envía telemetría.

## Pruebas

```powershell
.\.venv\Scripts\python.exe -m unittest -v test_netcat
```

## Compilación

Ejecuta `Crear_EXE.bat` en Windows. El proceso instala las dependencias de compilación, ejecuta las pruebas y genera:

`dist/Test-NetCatnection.exe`

Antes de distribuir un ejecutable, sigue la [lista de verificación de publicación](docs/RELEASING.md).

## Licencia y atribución

El código fuente y los recursos originales del proyecto se distribuyen bajo la [licencia MIT](LICENSE), sujetos a las licencias aplicables de terceros. Consulta [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Mantenido por **XYTSOURCE**.
