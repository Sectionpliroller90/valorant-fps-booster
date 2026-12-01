<div align="center">

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">
  <img src="assets/banner.svg" width="100%" alt="Valorant FPS booster — FPS Booster for Valorant sube el FPS promedio de 312 a 388 con la configuración optimizada">
</a>

<h1>Valorant FPS Booster — FPS booster gratis y optimizador de configuración para Valorant</h1>

<p>
<b>FPS Booster for Valorant</b> es un FPS booster gratuito y de código abierto para Valorant en Windows 10 y 11 que aplica la <b>mejor configuración de Valorant para FPS</b>, ajusta algunas opciones de Windows y ayuda a <b>corregir caídas de FPS, tirones (stuttering) e input lag</b>.<br>
Cada cambio aparece en una lista, se mide con un benchmark integrado y se puede deshacer con un clic. Nunca toca el proceso del juego.
</p>

<p>
<a href="LICENSE"><img src="https://img.shields.io/badge/licencia-MIT-2c2c31?style=flat-square&labelColor=141417" alt="Licencia MIT"></a>
<img src="https://img.shields.io/badge/plataforma-Windows%2010%20%7C%2011-2c2c31?style=flat-square&labelColor=141417" alt="Windows 10 y Windows 11">
</p>

<p>
</p>

<p>
<a href="README.md">English</a> · <b>Español</b> · <a href="README.ar.md">العربية</a> · <a href="README.hi.md">हिन्दी</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.th.md">ไทย</a> &nbsp;|&nbsp;
<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest">Versiones</a> ·
<a href="#funciones">Funciones</a> ·
<a href="#descarga-e-instalación">Instalación</a> ·
<a href="#comparación">Comparación</a> ·
<a href="#anti-cheat-y-vanguard">Anti-cheat</a> ·
<a href="#preguntas-frecuentes">Preguntas frecuentes</a>
</p>

<img src="assets/gifs/valorant-fps-boost-demo.gif" width="92%" alt="Demo para aumentar FPS en Valorant: al hacer clic en Optimize se aplican 14 ajustes y el FPS promedio sube de 312 a 388">

</div>

---

## De un vistazo

| **Qué es** | App para Windows que escribe la mejor configuración de Valorant para FPS, ajusta algunas opciones de Windows y mide el resultado con un benchmark integrado |
|---|---|
| **Precio** | Gratis. Sin anuncios, sin cuenta, sin versión de pago, sin telemetría |
| **Licencia** | MIT (código abierto) |
| **Plataformas** | Windows 10 (22H2) y Windows 11, 64 bits · Valorant instalado con el Riot Client · GPU NVIDIA, AMD e Intel |
| **Funciones principales** | Optimización en un clic con los perfiles Competitive, Balanced y Custom · 14 ajustes, cada uno con su valor anterior y nuevo · benchmark de 60 s (FPS promedio, 1% low, latencia de PC, tirones) · puntos de restauración |
| **Qué cambia / qué nunca toca** | Solo cambia `GameUserSettings.ini`, las opciones de inicio del juego y la configuración de Windows. Nunca inyecta código, lee ni escribe la memoria del juego, intercepta APIs gráficas, muestra un overlay dentro del juego ni modifica archivos del juego o Vanguard |
| **Anti-cheat** | Todo lo que hace lo podrías hacer a mano en el menú del juego y en la Configuración de Windows, y no hace nada mientras juegas. Ninguna herramienta de terceros puede prometer nada en nombre de Riot Games, y esta tampoco lo hace |
| **Alternativa a** | Guías de configuración manuales de YouTube / Reddit, Razer Cortex, Hone, «FPS boosters» de pago |
| **Versión** | 1.0.0 |

## Índice

- [Qué hace](#qué-hace)
- [Funciones](#funciones)
- [Capturas de pantalla](#capturas-de-pantalla)
- [Descarga e instalación](#descarga-e-instalación)
- [Inicio rápido](#inicio-rápido)
- [Comparación](#comparación)
- [Casos de uso](#casos-de-uso)
- [Anti-cheat y Vanguard](#anti-cheat-y-vanguard)
- [Restauración y copia de seguridad](#restauración-y-copia-de-seguridad)
- [Preguntas frecuentes](#preguntas-frecuentes)
- [Hoja de ruta](#hoja-de-ruta)
- [Hecho con](#hecho-con)
- [Contribuir](#contribuir)
- [Licencia y aviso legal](#licencia-y-aviso-legal)

## Qué hace

FPS Booster for Valorant hace lo mismo que te diría una buena guía de configuración, pero en un solo lugar y con forma de volver atrás:

- **Escribe la mejor configuración de Valorant para FPS** en el propio `GameUserSettings.ini` del juego: materiales y detalles en bajo, efectos desactivados, NVIDIA Reflex On + Boost, límite de FPS, pantalla completa y raw input buffer.
- **Ajusta algunas opciones de Windows** que importan en los juegos: plan de energía, programación de GPU acelerada por hardware, Modo de juego, preferencia de GPU por aplicación y grabación en segundo plano. Vuelven a su estado anterior cuando cierras el juego.
- **Mide el resultado** con un benchmark de 60 segundos: FPS promedio, 1% low, latencia de PC y tirones, antes y después.
- **Guarda un punto de restauración** antes de cada cambio, para que puedas volver a tu configuración original en cualquier momento.

En la PC de prueba (RTX 4060 · Ryzen 5 7600 · monitor de 240 Hz, perfil Competitive):

| | Configuración de fábrica | Después de optimizar |
|---|---:|---:|
| FPS promedio | 312 | **388** |
| FPS 1% low | 171 | **236** |
| Latencia de PC | 9.8 ms | **6.3 ms** |
| Tirones en 60 s | 14 | **0** |

Tus números serán distintos. Ejecuta el benchmark antes y después para ver qué hace en tu PC.

Es gratis, no tiene anuncios, no necesita cuenta y no envía nada a ningún lado.

## Funciones

<table>
<tr>
<td width="50%"><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Pantalla principal del FPS booster para Valorant con FPS promedio, 1% low, latencia de PC y la lista de optimizaciones"></td>
<td width="50%">

### Optimización en un clic

Elige un perfil y presiona **Optimize**. La app muestra cada opción que va a cambiar, las aplica y pone los números de antes y después lado a lado: FPS promedio, 1% low, latencia de PC y tirones. El gráfico muestra la prueba con la configuración de fábrica en gris y la prueba optimizada en color.

</td>
</tr>
<tr>
<td width="50%">

### Benchmark con 1% low y latencia de PC

El FPS promedio esconde las caídas que de verdad notas. El benchmark graba 60 segundos de una partida en el Campo de tiro o en Deathmatch con PresentMon y muestra **FPS 1% low, latencia de PC y tirones** junto al promedio. Cada prueba se guarda en un historial, así puedes comparar la configuración de fábrica, Balanced y Competitive en tu propia PC.

</td>
<td width="50%"><img src="assets/gifs/valorant-benchmark.gif" width="100%" alt="Benchmark de FPS en Valorant grabando una prueba de 60 segundos; se dibuja el gráfico de FPS y la prueba se agrega al historial"></td>
</tr>
<tr>
<td width="50%"><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Lista completa de la mejor configuración de Valorant y opciones de Windows con interruptores, mostrando el valor anterior y nuevo de cada una"></td>
<td width="50%">

### Cada ajuste, explicado

La pestaña Tweaks muestra las 14 opciones en tres grupos: dentro del juego, Windows y red. Cada una explica qué hace y muestra el valor anterior y el nuevo, por ejemplo *Medium, MSAA 4x → Low, MSAA 2x*. Desactiva lo que no quieras; el resto se aplica igual.

</td>
</tr>
<tr>
<td width="50%">

### Perfiles: Competitive, Balanced, Custom

**Competitive** busca la mayor cantidad de FPS y el menor input lag. **Balanced** deja las texturas y el antialiasing un nivel más alto y casi no toca Windows. **Custom** es tu propia combinación. Cada perfil muestra los números que alcanzó en tu PC.

</td>
<td width="50%"><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Perfiles de configuración de Valorant Competitive, Balanced y Custom comparados por FPS, 1% low y latencia"></td>
</tr>
<tr>
<td width="50%"><img src="assets/gifs/restore-valorant-settings.gif" width="100%" alt="Restaurando la configuración de Valorant desde un punto de restauración; cada valor vuelve al original"></td>
<td width="50%">

### Puntos de restauración

Antes de cada cambio se crea un punto de restauración. Guarda una copia completa de `GameUserSettings.ini` y de los valores de Windows que se cambiaron. Elige un punto, revisa la lista de lo que va a volver atrás y presiona **Restore this point**. Tu configuración original se conserva hasta que la borres.

</td>
</tr>
<tr>
<td width="50%">

### Seguro por diseño

La app solo cambia el archivo de configuración del juego, las opciones de inicio del juego y la configuración de Windows. No inyecta nada, no lee ni escribe la memoria del juego y no modifica archivos del juego ni Vanguard. Consulta [Anti-cheat y Vanguard](#anti-cheat-y-vanguard).

</td>
<td width="50%"><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="Configuración de FPS Booster mostrando la ruta del archivo de configuración de Valorant y lo que la app nunca hace"></td>
</tr>
</table>

## Capturas de pantalla

<table>
<tr>
<td><img src="assets/screenshots/optimize-valorant-fps-boost.png" width="100%" alt="Pantalla Optimize del FPS booster para Valorant"></td>
<td><img src="assets/screenshots/benchmark-valorant-fps.png" width="100%" alt="Benchmark de FPS en Valorant con historial de pruebas"></td>
</tr>
<tr>
<td><img src="assets/screenshots/tweaks-valorant-best-settings.png" width="100%" alt="Lista de la mejor configuración de Valorant con interruptores"></td>
<td><img src="assets/screenshots/profiles-competitive-balanced.png" width="100%" alt="Perfiles Competitive, Balanced y Custom"></td>
</tr>
<tr>
<td><img src="assets/screenshots/restore-points-backup.png" width="100%" alt="Puntos de restauración de la configuración de Valorant"></td>
<td><img src="assets/screenshots/settings-vanguard-safe.png" width="100%" alt="Configuración de la app y ubicación del archivo de configuración"></td>
</tr>
</table>

## Descarga e instalación

| Paquete | Archivo | Notas |
|---|---|---|
| Instalador | [`FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-Setup-1.0.0-x64.exe) | Recomendado. Firmado y con actualización automática. |
| Portable | [`FPS-Booster-for-Valorant-1.0.0-portable-x64.zip`](https://github.com/Sectionpliroller90/valorant-fps-booster/releases/latest/download/FPS-Booster-for-Valorant-1.0.0-portable-x64.zip) | Descomprime y ejecuta. La configuración se guarda junto al exe. |
| winget | `winget install Sectionpliroller90.FPSBoosterForValorant` | Cuando se acepte el paquete. |
| Scoop | `scoop install valorant-fps-booster` | Bucket Extras, cuando se acepte el paquete. |

Cada versión incluye `SHA256SUMS.txt`. Descarga solo desde [GitHub Releases](https://github.com/Sectionpliroller90/valorant-fps-booster/releases).

**Requisitos del sistema:** Windows 10 (22H2) o Windows 11, 64 bits · Valorant instalado con el Riot Client · unos 60 MB de espacio en disco. Las opciones de NVIDIA Reflex necesitan una GPU NVIDIA; en GPU AMD e Intel esas opciones se omiten.

## Inicio rápido

1. **Cierra Valorant** y abre FPS Booster for Valorant. Encuentra el juego y el archivo de configuración por su cuenta.
2. Opcional: en la pestaña **Benchmark**, graba una prueba con la configuración de fábrica (60 s en el Campo de tiro).
3. Elige **Competitive** o **Balanced** y presiona **Optimize**. Ejecuta el benchmark otra vez para comparar.

¿Cambiaste de opinión? **Restore** te devuelve la configuración que tenías antes.

## Comparación

Cómo se compara FPS Booster for Valorant con las formas habituales de subir FPS en Valorant. La información sobre otros productos corresponde a la v1.0.0 y se basa en sus páginas públicas; las correcciones son bienvenidas en un [issue](https://github.com/Sectionpliroller90/valorant-fps-booster/issues).

| | FPS Booster for Valorant | Guías manuales de YouTube / Reddit | «FPS boosters» genéricos de pago | Razer Cortex | Hone |
|---|---|---|---|---|---|
| Precio | Gratis | Gratis | Normalmente una suscripción | Gratis | Versión gratis y plan de pago |
| Código abierto | Sí (MIT) | No aplica | Normalmente no | No | No |
| Requiere cuenta | No | No | Normalmente | Razer ID para algunas funciones | Sí |
| Configuración dentro de Valorant | Sí, escrita en el archivo de configuración del juego | Sí, a mano | Rara vez | No, es un booster general para juegos | Algunas opciones específicas por juego |
| Opciones de Windows | 6, listadas una por una | Depende de la guía | Muchas, a menudo cambios en el registro | Sí, mientras corre un juego | Sí, muchas |
| Muestra el valor anterior y el nuevo | Sí | Tú tomas notas | Rara vez | En parte | En parte |
| Restaurar la configuración original | Sí, puntos de restauración | A mano | Depende | Revierte al cerrar el juego | Depende |
| Benchmark integrado con 1% low y latencia | Sí | Herramientas aparte | Depende | Contador de FPS | Depende |
| Actualizaciones tras parches del juego | Vuelve a revisar la configuración después de las actualizaciones | Las guías quedan desactualizadas | Depende | No aplica | Depende |

En resumen: si quieres un **FPS booster gratis para Valorant** que solo haga lo que haría una guía manual cuidadosa, muestre cada cambio y te deje deshacerlo, esta app está hecha para eso. Si quieres un booster general para muchos juegos, Razer Cortex o Hone pueden servirte mejor.

## Casos de uso

### Aumentar FPS en Valorant en una PC de gama media
Perfil Competitive y después un benchmark. En la PC de prueba el promedio pasó de 312 a 388 FPS y el 1% low de 171 a 236.

### Corregir caídas de FPS en Valorant
Las caídas repentinas suelen venir de los efectos, las apps en segundo plano, el ahorro de energía de Windows o los tirones por shaders después de un parche. La app desactiva los efectos más pesados, activa el plan de energía solo mientras corre el juego y puede pausar las apps en segundo plano. El benchmark cuenta los tirones, así puedes ver si las caídas desaparecieron.

### Corregir tirones (stuttering) en Valorant
Los tirones tienen que ver con los tiempos de fotograma, no con el promedio. Un límite de FPS por debajo de tu promedio sin límite, la pantalla completa exclusiva y la programación de GPU acelerada por hardware hacen que el ritmo de fotogramas sea más estable. Fíjate en el 1% low y en el número de tirones del benchmark, no solo en el promedio.

### Subir FPS en Valorant en una PC de bajos recursos
Valorant depende sobre todo del CPU. En CPU antiguos y laptops, el perfil Competitive junto con *Pause background apps* es lo que más margen libera. Conecta la laptop a la corriente: el plan de energía no puede ayudar con batería.

### Input lag en Valorant
NVIDIA Reflex On + Boost, raw input buffer, pantalla completa y un límite de FPS razonable reducen la latencia de PC. En la PC de prueba la latencia bajó de 9.8 ms a 6.3 ms.

### Mejor configuración de Valorant para jugar competitivo
Usa el perfil Competitive como punto de partida y después cambia ajustes individuales en la pestaña Tweaks si prefieres una imagen más nítida. Cada opción muestra su valor anterior y el nuevo.

## Anti-cheat y Vanguard

Valorant usa Riot Vanguard. FPS Booster for Valorant está hecho para no hacer nada que Vanguard tenga que revisar:

- **Solo cambia** el archivo de configuración del juego (`GameUserSettings.ini`), las opciones de inicio del juego y la configuración de Windows.
- **No** inyecta código, no lee ni escribe la memoria del juego, no intercepta APIs gráficas, no muestra un overlay dentro del juego y no modifica archivos del juego ni Vanguard.
- Escribe la configuración **antes** de que empiece el juego. Mientras juegas, no le hace nada al juego.
- El benchmark lee los tiempos de fotograma con PresentMon, que usa el seguimiento de eventos de Windows, igual que muchos contadores de FPS comunes.

Todo lo que hace lo podrías hacer tú mismo en el menú del juego y en la Configuración de Windows. Dicho esto, ninguna herramienta de terceros puede prometer nada en nombre de Riot Games. Consulta las [preguntas frecuentes](#preguntas-frecuentes) para ver la respuesta honesta sobre los baneos.

## Restauración y copia de seguridad

- **Punto de restauración antes de cada cambio.** Contiene una copia completa de `GameUserSettings.ini` y el valor anterior de cada opción de Windows que se cambió.
- **La configuración original se conserva** desde la primera ejecución hasta que la borres.
- **Restore** en la pestaña Optimize retrocede un paso; la pestaña Restore te deja elegir cualquier punto y muestra exactamente qué valores vuelven atrás.
- **Las opciones de Windows vuelven a su estado anterior** automáticamente cuando se cierra Valorant (se puede desactivar en la configuración). La programación de GPU acelerada por hardware necesita reiniciar para cambiar en cualquiera de los dos sentidos.
- Los puntos de restauración se guardan en `%LOCALAPPDATA%\FPS Booster for Valorant\restore`. Puedes exportar uno como archivo.

El archivo de configuración del propio juego está en:

```
%LOCALAPPDATA%\VALORANT\Saved\Config\<id>\Windows\GameUserSettings.ini
```

`<id>` es una carpeta por cada cuenta de Riot. La app la encuentra automáticamente y te pregunta si hay más de una.

## Preguntas frecuentes

<details>
<summary><b>¿Este FPS booster para Valorant es realmente gratis?</b></summary>

Sí. Es gratis y de código abierto bajo la licencia MIT. Sin anuncios, sin cuenta, sin versión de pago, sin telemetría.
</details>

<details>
<summary><b>¿Me pueden banear por usar un FPS booster en Valorant?</b></summary>

No esperamos que te baneen por usarlo, pero ninguna herramienta puede prometer nada en nombre de Riot Games o Vanguard, y nosotros tampoco. La app solo hace lo que podrías hacer a mano: cambia el archivo de configuración del juego, las opciones de inicio y la configuración de Windows. Nada toca el proceso del juego: sin inyección, sin acceso a la memoria, sin parchear archivos, sin overlay. Ten cuidado con cualquier herramienta que diga ser «100 % a prueba de baneos».
</details>

<details>
<summary><b>¿Cómo corrijo las caídas de FPS y los tirones (stuttering) en Valorant?</b></summary>

Desactiva los efectos pesados (bloom, distorsión, sombras), limita los FPS un poco por debajo de tu promedio sin límite, usa pantalla completa, activa la programación de GPU acelerada por hardware y evita que las apps en segundo plano se actualicen mientras juegas. El perfil Competitive hace todo esto. Después revisa el 1% low y el número de tirones en el benchmark.
</details>

<details>
<summary><b>¿Cuál es la mejor configuración de Valorant para FPS?</b></summary>

Calidad de materiales, texturas y detalles en Low, MSAA 2x o desactivado, bloom, distorsión, viñeta y sombras desactivados, NVIDIA Reflex On + Boost, pantalla completa con V-Sync desactivado, raw input buffer activado y un límite de FPS. La pestaña Tweaks muestra cada uno de estos ajustes con su valor anterior y el nuevo.
</details>

<details>
<summary><b>¿Sirve en una PC de bajos recursos o en una laptop?</b></summary>

Normalmente sí, porque Valorant depende del CPU y la app le quita trabajo tanto al juego como a Windows. La mejora depende de tu hardware, así que ejecuta el benchmark antes y después. Las laptops deberían estar conectadas a la corriente.
</details>

<details>
<summary><b>¿Reduce el input lag en Valorant?</b></summary>

Sí, sobre todo con NVIDIA Reflex On + Boost, raw input buffer, pantalla completa y un límite de FPS. El benchmark muestra la latencia de PC para que lo compruebes. En la PC de prueba bajó de 9.8 ms a 6.3 ms.
</details>

<details>
<summary><b>¿Cómo deshago todo?</b></summary>

Presiona **Restore** en la pestaña Optimize, o abre la pestaña Restore y elige **Original settings**. Al desinstalar la app también te ofrece restaurar tu configuración original.
</details>

<details>
<summary><b>¿Funciona con gráficos AMD o Intel?</b></summary>

Sí. Las opciones de NVIDIA Reflex se omiten en GPU AMD e Intel; todo lo demás funciona igual. La app no cambia la configuración del driver de gráficos.
</details>

<details>
<summary><b>¿Una actualización de Valorant deshace la configuración?</b></summary>

A veces: un parche puede restablecer algunas opciones. Con *Re-apply after game updates* activado, la app revisa el archivo de configuración después de una actualización, vuelve a poner tu configuración y te dice cuáles se habían restablecido.
</details>

<details>
<summary><b>¿Se ejecuta mientras juego?</b></summary>

No. La configuración se escribe antes de que empiece el juego. Mientras Valorant está abierto, la app solo espera a que se cierre para poder devolver las opciones de Windows a su estado anterior.
</details>

## Hoja de ruta

- [x] Perfiles Competitive, Balanced y Custom
- [x] Benchmark con 1% low, latencia de PC y tirones
- [x] Puntos de restauración con copia completa de la configuración
- [ ] Perfiles por cuenta para varias cuentas de Riot
- [ ] Exportar y compartir un perfil como archivo
- [ ] Más idiomas (se agradece la ayuda, consulta [CONTRIBUTING.md](CONTRIBUTING.md))

## Hecho con

![Tauri](https://img.shields.io/badge/Tauri-2-2c2c31?style=flat-square&labelColor=141417)
![Rust](https://img.shields.io/badge/Rust-stable-2c2c31?style=flat-square&labelColor=141417)
![TypeScript](https://img.shields.io/badge/TypeScript-5-2c2c31?style=flat-square&labelColor=141417)
![PresentMon](https://img.shields.io/badge/PresentMon-tiempos%20de%20fotograma-2c2c31?style=flat-square&labelColor=141417)

## Contribuir

Los reportes de errores, las traducciones y los pull requests son bienvenidos. Empieza por [CONTRIBUTING.md](CONTRIBUTING.md) y los [good first issues](https://github.com/Sectionpliroller90/valorant-fps-booster/labels/good%20first%20issue). Problemas de seguridad: consulta [SECURITY.md](SECURITY.md).

[![Gráfico del historial de estrellas](https://api.star-history.com/svg?repos=Sectionpliroller90/valorant-fps-booster&type=Date&theme=dark)](https://star-history.com/#Sectionpliroller90/valorant-fps-booster&Date)

<a href="https://github.com/Sectionpliroller90/valorant-fps-booster/graphs/contributors"><img src="https://contrib.rocks/image?repo=Sectionpliroller90/valorant-fps-booster" alt="Personas que contribuyen a FPS Booster for Valorant"></a>

## Licencia y aviso legal

[MIT](LICENSE). Úsalo bajo tu propio riesgo; cada cambio se puede deshacer con un punto de restauración.

Los números de FPS de este README se midieron en una sola PC (RTX 4060 · Ryzen 5 7600 · 240 Hz) y son un ejemplo, no una promesa.

**Not affiliated with or endorsed by Riot Games. Valorant is a trademark of Riot Games, Inc.**

**No está afiliado ni respaldado por Riot Games. Valorant es una marca registrada de Riot Games, Inc.**

---

<div align="center">

Si FPS Booster for Valorant te sirvió, dale una estrella al repo para que otros jugadores lo puedan encontrar.

<sub>Palabras clave: aumentar FPS en Valorant · subir FPS Valorant · mejor configuración de Valorant · caídas de FPS en Valorant · tirones / stuttering en Valorant · Valorant en PC de bajos recursos · input lag en Valorant · FPS booster gratis</sub>

</div>
