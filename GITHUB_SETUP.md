> **Actualización 11: revisión del "consolidador" + endurecimiento de errores de red.**
>
> Pablo reportó dudas de que el consolidador no entregara info de todos los
> streams medidos. Revisando los datos de Airtable de hoy (15/12) contra los
> de ayer (14/12, donde sí había huecos — el ejemplo que se había compartido):
> hoy, TODOS los streams que pasaron a Ended tienen Peak/Avg Concurrents,
> Total Views y gráficos completos, con sus Snapshots ya purgados — incluidos
> los de ESPN Fans. La consolidación en caliente (Actualización 10) está
> funcionando correctamente. Los huecos del 14/12 eran de ANTES de que ese
> código estuviera en producción (recién se pusheó durante esta conversación):
> esos videos nunca llegaron a tener Snapshots durante su transmisión en vivo
> (coincide con el diagnóstico de cuota de la Actualización 8/10) — no es que
> el consolidador haya descartado datos que sí existían, es que no había casi
> nada que consolidar para esos pocos streams puntuales.
>
> De todas formas, se encontró y corrigió un hueco real de resiliencia
> adicional: varios de los `try/except` de esta protección por lote (en los 5
> scripts) sólo atrapaban `requests.HTTPError` (errores HTTP tipo 403/500),
> pero NO un timeout o un corte de conexión (`requests.exceptions.Timeout`,
> `ConnectionError`), que son igual de comunes. Si eso llegaba a pasar justo
> en un lote, tenía el mismo efecto que el bug original de la Actualización
> 6: tiraba abajo la corrida entera en vez de saltear solo ese lote. Se
> amplió a `requests.exceptions.RequestException` (la clase base que cubre
> ambos casos) en los 5 scripts, y el hook de consolidación en caliente de
> `yt_tracker.py` ahora atrapa cualquier error inesperado (no solo de red),
> ya que es la función más nueva y compleja (gráficos, attachments, borrado).

> **Actualización 10: reportes diarios vacíos + consolidación por stream (no al final del día).**
>
> **Diagnóstico de los reportes vacíos:** revisando los datos en Airtable, el
> monitoreo SÍ está funcionando gran parte del tiempo (hay streams con
> cientos de Snapshots y Avg Concurrents/Total Views bien calculados), pero
> aparecen bloques de horas enteras sin UNA SOLA medición, y la jornada
> puntual que vino vacía (08/12 09:00 → 09/12 02:00 ART) no tuvo ningún
> concurrente medido en absoluto. Esto encaja con el diagnóstico de la
> Actualización 6: si los fixes de resiliencia por lote (de esa actualización)
> y la separación de cuota VOD (Actualización 9) **todavía no se pushearon a
> GitHub**, el workflow sigue corriendo la versión vieja, donde una sola
> falla de cuota (muy probable: ver Actualización 8, la cuota del tracker en
> vivo solo ya ronda las 9.000/10.000 unidades/día con 14 canales) tira abajo
> la corrida ENTERA de 5 minutos — cero Snapshots para TODOS los videos de esa
> corrida, no solo el que falló. Si eso se repite corrida tras corrida durante
> varias horas (cuota agotada hasta el próximo reset), se explica un bloque
> entero de horas — o una jornada completa — sin datos. **La acción más
> urgente sigue siendo pushear todo lo pendiente.**
>
> **Cambio de arquitectura pedido:** la consolidación (Avg Concurrents, Total
> Views, Avg View Duration, Net Subscribers, gráficos) de cada stream ya NO
> espera a una corrida nocturna que procesa TODOS los streams del día juntos
> (riesgo: si esa corrida se cae a mitad de camino, se pierde el trabajo de
> streams que ya estaban listos). Ahora:
> - `yt_tracker.py` consolida CADA video individualmente, en el momento exacto
>   en que pasa a Ended (la única corrida donde se lo mide con ese estado), y
>   borra sus Snapshots ahí mismo. Si falla para un video puntual, se loguea
>   un aviso y se sigue con los demás — sus Snapshots quedan intactos para
>   que la red de seguridad los recoja después.
> - `yt_daily_consolidate.py` (4am ART) pasa a ser una RED DE SEGURIDAD: solo
>   le quedan los videos cuya consolidación en caliente falló (sus Snapshots
>   siguen ahí a propósito). Usa el mismo cálculo recortado (ignora los
>   primeros/últimos 15 min) para que el número sea igual sin importar cuál
>   de los 2 caminos terminó consolidando un stream dado.
> - `yt_daily_report.py` (3am ART) ya NO recalcula nada a partir de Snapshots
>   crudos (eso dependía de que los Snapshots de toda la jornada siguieran
>   ahí hasta las 4am, lo cual ya no es cierto si se consolidan antes). Ahora
>   lee directo los campos ya consolidados del registro de Video (Avg
>   Concurrents, Peak Concurrents, Total Views). Esto además simplifica mucho
>   el script y lo vuelve inmune a este tipo de problema de timing.
>   Limitación nueva: un stream que todavía sigue en vivo a las 3am no tiene
>   estos campos todavía (se consolida más tarde, cuando efectivamente
>   termine), así que no sale con números en ese reporte puntual — poco
>   frecuente, pero puede pasar con transmisiones muy largas.
>
> `yt_tracker.py` ahora también usa `matplotlib` (ya estaba en
> `requirements.txt` porque `yt_daily_consolidate.py` ya lo usaba).

> **Actualización 9: API Key separada para el sistema VOD (fix estructural de cuota).**
> Para dejar de compartir las 10.000 unidades/día de YouTube entre el
> tracker en vivo y el VOD (ver Actualización 8), ahora `yt_vod_tracker.py` y
> `yt_vod_daily_consolidate.py` usan la variable de entorno
> `YOUTUBE_API_KEY_VOD` si existe, y caen de vuelta a `YOUTUBE_API_KEY` (la
> de siempre) si no — nada se rompe mientras tanto. Los 2 workflows de VOD
> ya están actualizados para pasar ambas.
>
> Paso a paso para crear la API Key nueva (un ratito, una sola vez):
> 1. Andá a https://console.cloud.google.com/ y creá un **proyecto nuevo**
>    (ej. "youtube-vod-tracker") — tiene que ser un proyecto DISTINTO del que
>    ya usás para el tracker en vivo, porque el límite de 10.000
>    unidades/día es por proyecto, no por key. Si usás el mismo proyecto no
>    sirve de nada.
> 2. En ese proyecto nuevo: menú ☰ > "APIs & Services" > "Library", buscá
>    "YouTube Data API v3" y hacé clic en "Enable".
> 3. "APIs & Services" > "Credentials" > "Create Credentials" > "API Key".
>    Se genera la key al toque.
> 4. (Recomendado) Editá esa key y restringila a "YouTube Data API v3"
>    solamente, igual que hiciste con la original.
> 5. Copiá la key.
> 6. En GitHub: entrá al repo `pablodberon/YouTube-Streams-Tracker` >
>    Settings > Secrets and variables > Actions > "New repository secret".
>    Name: `YOUTUBE_API_KEY_VOD`. Value: pegá la key del paso 5. Guardar.
>
> Con eso, el tracker en vivo sigue con sus 10.000 unidades/día propias, y el
> sistema VOD pasa a tener sus propias 10.000 unidades/día en el proyecto
> nuevo — 20.000 en total entre los dos, sin pisarse.

> **Actualización 8: falló la consolidación diaria de VOD por 403 quotaExceeded.**
> Diagnóstico: la cuota de YouTube Data API (10.000 unidades/día, la comparten
> TODOS los scripts porque usan la misma API Key) ya está prácticamente al
> límite solo con el tracker de streams en vivo, y con 14 canales activos
> ahora (antes eran 11):
>
> - Descubrimiento base (playlistItems.list, cada 5 min, 288 corridas/día) +
>   deep scan horario (4 páginas en vez de 1, 1 vez/hora por canal): ≈ 5.040
>   unidades/día.
> - Reconciliación diaria contra /streams real (search.list, 100 unidades
>   por llamada, 2 llamadas —upcoming y live— por canal): ≈ 2.800 unidades/día.
> - channels.list (info de los 14 canales, 1 vez por corrida): ≈ 290
>   unidades/día.
> - videos.list de los streams Live/Scheduled activos: variable, pero suma.
>
> Eso solo ya ronda las 8.500-9.000 unidades/día. Sumale el tracker VOD
> horario (20 fuentes activas: 15 Channel + 4 Playlist + 1 Video), que agrega
> otras ≈ 900-950 unidades/día, y el total diario queda pegado al techo de
> 10.000 — cualquier día con un poco más de actividad (más streams
> simultáneos, más deep scans coincidiendo) alcanza para agotarla antes de
> tiempo.
>
> La consolidación diaria de VOD corre a las 4:05am hora Argentina —casi
> exactamente cuando el reloj de cuota de YouTube está por resetear (resetea
> a medianoche hora Pacífico ≈ 5am Argentina)—, así que es el proceso que más
> expuesto queda: si la cuota del día ya se gastó, es de los últimos en
> correr antes de que se renueve, y el que se lleva el golpe.
>
> Fix aplicado ahora: `get_subscriber_counts()` en
> `yt_vod_daily_consolidate.py` fallaba sin try/except, así que ese error de
> cuota tiraba abajo TODO el script — no solo se perdían los suscriptores,
> sino también el cálculo de vistas acumuladas del día Y la purga de VOD
> Snapshots (la tabla sigue creciendo sin límite mientras esto pase). Ahora
> cada lote de channels.list está protegido: si falla, se loguea un aviso y
> se sigue sin esos suscriptores, pero el resto de la consolidación (lo
> importante) se completa igual.
>
> Eso evita que un día de cuota ajustada arruine toda la consolidación, pero
> no resuelve el problema de fondo: la cuota compartida está casi al límite
> de forma estructural. Opciones para eso, a elección: (a) pedir un aumento
> de cuota a Google (gratis, vía Google Cloud Console, aprobación no
> inmediata pero habitual para este tipo de uso), (b) usar una API Key
> separada para el tracker VOD (son scripts independientes, nada impide usar
> 2 keys de 2 proyectos de Google Cloud distintos, duplicando el total
> disponible a 20.000/día), o (c) recortar algo de lo que más gasta —por
> ejemplo, la reconciliación "upcoming" podría no ser necesaria si los
> streams programados ya aparecen en la playlist de uploads apenas se crean
> (a confirmar), lo que ahorraría ≈1.400 unidades/día.

> **Actualización 7: nuevo Source Type "Video" en VOD Sources.**
> Ahora, además de Channel (canal completo) y Playlist (playlist específica),
> una fuente en `VOD Sources` puede ser de tipo **Video**: para trackear un
> único video puntual. En ese caso, `Source ID` es directamente el Video ID
> (los 11 caracteres después de `v=` en la URL de YouTube), no hay playlist
> que resolver, y es el tipo más barato en cuota de los tres (ni siquiera
> gasta una unidad de `playlistItems.list`).
>
> ⚠️ Importante: el tipo de dato **singleSelect** de Airtable no se puede
> editar sus opciones por API (no hay una herramienta para eso), así que
> **hay que agregar la opción "Video" a mano** en el campo `Source Type` de
> `VOD Sources`: abrí esa tabla en Airtable, en cualquier celda de ese campo
> hacé click, elegí "Agregar opción" (o escribí `Video` y confirmá crear la
> opción nueva) y listo — es un paso único, de 10 segundos.
>
> El resto (código de `yt_vod_tracker.py`, descripciones de los campos) ya
> está actualizado y listo para usarse en cuanto esa opción exista.

> **Actualización 6: solo una minoría de streams tenía Peak/Avg Concurrents.**
> Causa encontrada en `yt_tracker.py`: `get_videos_details()` pedía el detalle a
> YouTube en lotes de 50 IDs, pero un solo lote fallido (error transitorio,
> timeout, etc.) tiraba abajo la función ENTERA sin try/except — es decir, se
> perdía la medición de concurrentes de TODOS los streams de esa corrida, no
> solo los del lote roto. Como los videos se agrupan siempre en el mismo orden
> corrida tras corrida, los que caían en un lote posterior al que fallaba
> quedaban sistemáticamente sin medir (views sí se guardaban en otra corrida
> que no fallara, pero concurrentes no, porque ese campo solo existe en la
> API mientras el stream sigue en vivo — una vez que termina, desaparece para
> siempre).
>
> Dos cambios:
> 1. Cada lote de `get_videos_details()` ahora se protege por separado: si uno
>    falla, se loguea un aviso y se sigue con los demás en vez de perder todo.
> 2. Se agregó un campo **Priority** (checkbox) en Channels, tildado en
>    **ESPN Fans**. En cada corrida, los streams de canales marcados Priority
>    se chequean primero, y dentro de eso los que ya están en vivo antes que
>    los programados — así, si igual llega a fallar algo a mitad de camino,
>    lo que se pierde es siempre lo menos importante. Si en el futuro querés
>    agregar otro canal como prioritario, solo hay que tildar esa casilla en
>    su registro de Channels.
>
> No se tocó la frecuencia de medición (sigue siendo 1 muestra por minuto):
> el pedido era cubrir más streams con esa misma cadencia, no medir más
> seguido a costa de cubrir menos.

> **Actualización 5: nuevo sistema de tracking de VOD (contenido on-demand).**
> Separado por completo del tracker de streams en vivo (tablas, scripts y
> workflows propios), para medir vistas de contenido on-demand de otros
> canales o de playlists especificas (nunca shorts). Usa la MISMA API Key de
> YouTube y el mismo Airtable Token (no hay Secrets nuevos que cargar).
>
> Tablas nuevas en la base: `VOD Sources` (ahi se cargan los canales/playlists
> a trackear — Source Type "Channel" con un Channel ID, o "Playlist" con un
> Playlist ID — y se activan con el checkbox Active), `VOD Videos`, `VOD
> Snapshots` y `VOD Daily`. Hay 2 interfaces nuevas: "Gestión VOD" (para cargar
> fuentes) y "Estadísticas VOD" (dashboard).
>
> Scripts nuevos:
> - `yt_vod_tracker.py`: corre 1 vez por hora, las 24 horas (a diferencia de
>   los streams, el contenido on-demand no tiene ventana horaria). Mide las
>   vistas de los últimos 50 videos no-short de cada fuente activa.
> - `yt_vod_daily_consolidate.py`: corre 1 vez por día (recomendado 4:05am
>   ART), lee suscriptores (solo fuentes tipo Channel), calcula las vistas
>   acumuladas del día por fuente, y purga `VOD Snapshots`.
>
> Pusheá estos archivos nuevos:
> ```bash
> git add yt_vod_tracker.py yt_vod_daily_consolidate.py .github/workflows/vod_tracker.yml .github/workflows/vod_daily_consolidate.yml
> git commit -m "Nuevo sistema de tracking VOD (on-demand)"
> git push
> ```
>
> **Cronjobs externos nuevos (mismo mecanismo que ya armamos para el tracker de
> streams, porque el `schedule` nativo de GitHub no es confiable):** en
> cron-job.org, con el MISMO Personal Access Token que ya generaste, creá 2
> jobs mas:
>
> 1. **VOD horario** — cada hora, las 24hs:
>    - URL: `https://api.github.com/repos/pablodberon/YouTube-Streams-Tracker/actions/workflows/vod_tracker.yml/dispatches`
>    - Método `POST`, body `{"ref":"main"}`, headers `Authorization: Bearer TU_TOKEN`,
>      `Accept: application/vnd.github+json`, `Content-Type: application/json`
>    - Horario: `7 * * * *` (minuto 7 de cada hora, para no coincidir exacto
>      con el minuto 0 que suele tener mas carga)
> 2. **VOD consolidación diaria** — 1 vez por día:
>    - Misma URL pero con `vod_daily_consolidate.yml` en vez de `vod_tracker.yml`
>    - Mismo método/headers/body
>    - Horario: `5 7 * * *` (07:05 UTC = 04:05 ART)
>
> **Limitación a tener en cuenta:** YouTube no expone en su API publica un
> campo oficial "esto es un Short". Se usa la heuristica estandar (duracion
> <= 60 segundos) para descartarlos — es una aproximacion razonable pero no
> 100% infalible. Si notás que se cuela algun short o que falta algun video
> borde, avisame.
>
> **Vistas acumuladas del día:** se calculan como (última vista conocida menos
> primera vista conocida) de cada video, sumado por fuente, dentro de lo que
> hay en `VOD Snapshots` en el momento de la consolidación (que por diseño es
> siempre la ventana desde la consolidación anterior). Un video recién
> descubierto en esa misma ventana aporta 0 a este total (no hay una medición
> anterior con la cual comparar) — es conservador, no un conteo exacto de
> "vistas nuevas de hoy" para contenido publicado el mismo día.

> **Actualización 4: streams "enterrados" en canales muy activos (ej. ESPN Fans).**
> Detectamos que el descubrimiento de streams (que mira la playlist de uploads
> de cada canal) solo miraba los últimos 15 ítems. Canales que suben mucho
> contenido normal (ESPN Fans tiene ~74.000 videos) pueden enterrar un stream
> programado más allá de esa ventana en pocas horas, y el stream se perdía
> para siempre. Se hicieron 3 cambios en `yt_tracker.py`, en capas, de más
> barata a más confiable:
>
> 1. **Cada corrida:** ahora mira 50 ítems en vez de 15 (gratis, es el máximo
>    por página de la API).
> 2. **Cada 1 hora por canal:** un "escaneo profundo" de hasta 4 páginas (200
>    ítems hacia atrás). Costo: ~4 unidades de cuota por canal, 1 vez por hora.
> 3. **Una vez por día por canal:** una reconciliación contra `search.list`
>    con `eventType=upcoming` y `eventType=live`, que es el equivalente oficial
>    exacto a lo que ves en la pestaña `/streams` del canal — no depende para
>    nada de cuántos videos normales subió el canal entre medio. Costo: 100
>    unidades por llamada x 2 llamadas x 11 canales = 2.200 unidades, 1 vez
>    por día (no se puede hacer en cada corrida: haciéndolo cada 5 minutos
>    costaría ~37.000 unidades/día, muy por encima del límite gratis de
>    10.000/día).
>
> Con esto, ningún stream debería quedar sin detectarse por más de 24 horas en
> el peor caso, y normalmente mucho antes (apenas pasa el escaneo profundo
> horario). Se agregaron 2 campos nuevos en Channels para trackear esto sin
> depender de archivos locales: `Last Deep Scan` y `Last Reconcile Date`.

> **Actualización 3 (importante): el cron nativo de GitHub dejó de ser confiable.**
> Detectamos que el disparador `schedule` de `tracker.yml` (el `*/5 12-23,0-4 * * *`)
> empezó a saltear corridas por horas enteras (vimos huecos de 6-14 horas sin
> ninguna ejecución, en vez de cada 5 minutos). Esto no es un bug nuestro: es un
> comportamiento conocido y documentado de GitHub Actions — el evento `schedule`
> es "best effort" y GitHub puede demorarlo o directamente saltearlo en períodos
> de carga, sobre todo con intervalos tan frecuentes como cada 5 minutos. No hay
> forma de arreglarlo desde el YAML.
>
> **Solución:** disparar el workflow desde afuera de GitHub, usando un servicio de
> cron externo que llama a la API de GitHub (`workflow_dispatch`) cada 5 minutos.
> Esa llamada SÍ es inmediata y confiable (no pasa por la cola interna de
> `schedule`). `tracker.yml` ya tiene `workflow_dispatch: {}` habilitado, así que
> no hace falta tocar el workflow — solo configurar el disparador externo:
>
> 1. **Crear un Personal Access Token (fine-grained) en GitHub**, solo para esto:
>    - Entrá a https://github.com/settings/personal-access-tokens/new
>    - "Resource owner": tu usuario. "Repository access": "Only select
>      repositories" → elegí `YouTube-Streams-Tracker`.
>    - En "Permissions" → "Repository permissions" → "Actions" → ponelo en
>      **Read and write**.
>    - Generá el token y copialo (empieza con `github_pat_...`). Es la única vez
>      que se muestra completo.
> 2. **Crear una cuenta gratis en https://cron-job.org** (no pide tarjeta).
> 3. **Crear un cronjob nuevo** con estos datos:
>    - URL: `https://api.github.com/repos/pablodberon/YouTube-Streams-Tracker/actions/workflows/tracker.yml/dispatches`
>    - Método: `POST`
>    - Request body (JSON): `{"ref":"main"}`
>    - Headers:
>      - `Authorization: Bearer TU_TOKEN_AQUI`
>      - `Accept: application/vnd.github+json`
>      - `Content-Type: application/json`
>    - Schedule: cada 5 minutos, solo entre las 12:00 y 04:59 UTC (= 09:00 a
>      01:59 ART) — cron-job.org permite restringir por horario del día.
> 4. Guardá el cronjob y mirá en la pestaña **Actions** del repo: deberían
>    empezar a aparecer corridas con el evento "workflow_dispatch" cada 5
>    minutos, sin huecos.
>
> El disparador `schedule` original lo dejamos como respaldo (no molesta, y el
> `concurrency` del workflow ya evita que se pisen dos corridas si llegan a
> coincidir), pero el que de ahora en más hace el trabajo real es el cronjob
> externo.

> **Actualización 2:** se agregó `yt_daily_report.py`, que corre todos los días
> a las 3am hora Argentina (06:00 UTC, ANTES de la purga de las 4am) y manda
> por mail el ranking de canales, el ranking de streams y el detalle por canal
> de la jornada 09:00→02:00 que acaba de terminar. Requiere 3 Secrets nuevos:
>
> 1. `GMAIL_ADDRESS` → la cuenta de Gmail que va a enviar el mail (puede ser
>    una cuenta nueva, tipo `reportes.streams@gmail.com`, no hace falta que
>    sea tu cuenta personal).
> 2. `GMAIL_APP_PASSWORD` → una "contraseña de aplicación" de esa cuenta:
>    - Entrá a https://myaccount.google.com/security
>    - Activá la verificación en 2 pasos si no la tenés activada (es requisito
>      para poder generar App Passwords).
>    - Buscá "Contraseñas de aplicaciones" (o entrá directo a
>      https://myaccount.google.com/apppasswords), creá una nueva, nombrala
>      "YouTube Tracker" y copiá el código de 16 caracteres que te da.
>    - **Importante:** si esa cuenta de Gmail es corporativa (de Disney) y no
>      te deja activar verificación en 2 pasos o generar App Passwords porque
>      la política de la organización lo bloquea, no vamos a poder usar este
>      método — avisame y armamos la alternativa 100% en Airtable con Resend
>      en vez de esto (ver más abajo).
> 3. `REPORT_RECIPIENTS` → la lista de mails que reciben el reporte, separados
>    por coma, por ejemplo: `pablo.d.beron@disney.com,otro@disney.com`. Para
>    agregar o sacar destinatarios más adelante, solo hay que editar este
>    Secret — no hace falta tocar código.
>
> Cargalos igual que los otros dos (Settings → Secrets and variables →
> Actions → New repository secret) y pusheá `yt_daily_report.py` y
> `.github/workflows/daily_report.yml`.
>
> **Si el Gmail corporativo no funciona:** la alternativa es armar este mismo
> reporte 100% dentro de Airtable (Automations: trigger "At a scheduled time"
> a las 3am ART + un script que arma los datos + `fetch()` a la API de Resend,
> que es un servicio de mail transaccional con plan gratuito). Avisame si
> llegás a ese punto y te lo armo — no requiere GitHub para nada en ese caso,
> pero sí crear una cuenta gratuita en Resend, porque los scripts de Airtable
> no pueden hablar SMTP (no pueden usar Gmail con contraseña de aplicación),
> solo pueden llamar APIs por HTTP.

> **Actualización:** se agregó un segundo workflow, `yt_daily_consolidate.py`,
> que corre una vez por día (4am hora Argentina) y hace 2 cosas: (1) guarda en
> cada Video un resumen permanente del stream (promedio de concurrentes, vistas
> finales, duración promedio estimada, suscriptores netos, y 2 gráficos como
> imagen) y (2) borra todos los registros de la tabla Snapshots para liberar
> espacio. El pico de concurrentes (Peak Concurrents/Peak Moment/Peak
> Screenshot) se calcula aparte, en tiempo real, dentro de `yt_tracker.py`.
>
> Si ya tenías el repo funcionando, agregá los archivos nuevos y pusheá:
> ```bash
> git add yt_tracker.py yt_daily_consolidate.py requirements.txt .github/workflows/daily_consolidate.yml
> git commit -m "Consolidacion diaria + purga de Snapshots + pico en tiempo real"
> git push
> ```
> No hace falta tocar Secrets (usa el mismo `AIRTABLE_TOKEN`).
>
> **Dos cosas para tener en cuenta con esto:**
> 1. **"Duración promedio de visualización" es una estimación**, no el dato
>    oficial de YouTube Analytics (ese solo está disponible vía YouTube
>    Analytics API, y únicamente para canales propios). Se calcula como
>    minutos-espectador totales (estimados a partir de las muestras de
>    concurrentes) dividido las vistas finales — es la mejor aproximación
>    posible con datos públicos, pero no es exacta.
> 2. **El "Peak Screenshot" es el thumbnail que YouTube va actualizando durante
>    la transmisión**, capturado en el momento en que se detecta un nuevo pico
>    — no es un frame exacto al segundo del pico, sino la imagen más cercana
>    disponible públicamente (se actualiza aprox. cada 1 minuto mientras está
>    en vivo).
> 3. **La purga diaria puede tardar horas si el volumen es grande** (Airtable
>    solo permite borrar 10 registros por llamada). Con ~450.000 registros/día
>    calculá algo así como 1-3 horas solo para el borrado. Por eso se programó
>    a las 4am, con margen hasta que el tracker retoma a las 9am. Si alguna vez
>    ves que no llega a terminar a tiempo, avisame y ajustamos el horario o el
>    volumen de canales monitoreados.

# Desplegar el tracker en GitHub Actions (sin depender de tu máquina)

Con esto el tracker corre solo, en los servidores de GitHub, sin que tengas que tener
ninguna app abierta. La tarea programada local de Cowork ya la dejé **desactivada**
para que no se dupliquen las mediciones en Airtable.

Ajustamos el alcance: en vez de 24/7, el workflow ahora solo corre entre **09:00 y
~02:00 hora Argentina** (ventana `12-23,0-4` en UTC dentro de `tracker.yml`). Si tu
horario real es distinto, avisame y te ajusto los números de hora en el cron.

## Se agotó la cuota gratis: qué pasó y qué hacer

Tu repo es **privado, bajo tu cuenta personal** de GitHub. Los repos privados solo
traen minutos de Actions limitados por mes:

| Plan | Minutos incluidos/mes | Alcanza para este tracker corriendo 16 hs/día? |
|---|---|---|
| Free | 2.000 | No, ni recortando la frecuencia a cada 5 min con el loop de 1 min |
| Pro (USD 4/mes) | 3.000 | Tampoco alcanza con el loop de 1 min. Solo alcanzaría si medimos cada ~15 minutos plano (sin distinguir vivo/offline) |

Con el diseño actual (loop de 5 corridas cada 5 minutos, ~1 muestra por minuto en
vivo) el consumo estimado ronda **~29.000 minutos/mes**, incluso limitado a la
ventana de 16 horas. Ni Free ni Pro alcanzan para sostener esa precisión en un repo
privado. Por eso, antes de pagar, conviene resolver esto con el cambio de abajo,
que no cuesta nada y no te hace perder precisión:

## Por qué el repo conviene que sea público

Elegiste el modo "loop de 1 minuto" (5 corridas del script por cada disparo de 5
minutos), que consume muchos minutos de Actions porque el job queda corriendo casi
sin parar, las 24 horas. Los repos **públicos** tienen minutos de GitHub Actions
**ilimitados y gratis**. Los repos privados solo traen 2.000 minutos gratis por mes
(free) o 3.000 (plan Pro, USD 4/mes) — con este esquema 24/7 se te acaban en 1-2 días
y a partir de ahí GitHub cobra por minuto adicional (podría rondar USD 100-150/mes).

**Recomendación:** repo público. El código y el workflow quedan visibles, pero:
- Las credenciales (API keys) NUNCA quedan en el código: van como *GitHub Secrets*,
  que no son visibles ni siquiera para colaboradores del repo.
- El único dato "de negocio" visible sería el ID de la base de Airtable, que no es
  sensible por sí solo (sin el token, nadie puede leer ni escribir nada).

Como ya tenés el repo creado (privado, cuenta personal), el cambio es mínimo: no hay
que recrear nada, solo cambiarle la visibilidad y volver a subir el `tracker.yml`
actualizado (con la ventana horaria 09:00–02:00 ART).

## 1. Cambiar el repo a público

1. Entrá al repo en GitHub → **Settings** → **General**.
2. Bajá hasta **Danger Zone** → **Change visibility** → **Change to public**.
3. Confirmá escribiendo el nombre del repo. Esto no borra nada: historial, Secrets
   y Actions quedan intactos. Lo único que cambia es que el código pasa a ser
   visible públicamente (las credenciales, al ser Secrets, siguen ocultas).

## 2. Actualizar el workflow con la ventana horaria

Reemplazá tu `.github/workflows/tracker.yml` por la versión nueva que te compartí
(agrega la ventana `12-23,0-4` en UTC = 09:00–02:00 hora Argentina) y pusheá:

```bash
git add .github/workflows/tracker.yml
git commit -m "Limitar tracker a ventana horaria 09-02 ART"
git push
```

## 3. Confirmar los Secrets (si todavía no los cargaste)

1. En el repo en GitHub: Settings → Secrets and variables → Actions → **New repository secret**
2. Creá dos secrets:
   - `YOUTUBE_API_KEY` → tu API key de YouTube Data API v3
   - `AIRTABLE_TOKEN` → tu Personal Access Token de Airtable
   (Ver `SETUP.md` si todavía no generaste estas credenciales.)

## 4. Probar

1. Andá a la pestaña **Actions** del repo.
2. Buscá el workflow "YouTube Streams Tracker" y usá **Run workflow** para probarlo
   manualmente una vez y confirmar que no tira errores (revisá los logs).
3. Si sale bien, no hace falta nada más: entre las 09:00 y ~02:00 (hora Argentina)
   va a correr solo cada 5 minutos, con 5 muestras internas espaciadas ~1 minuto,
   sin gastar un centavo ni consumir cuota, porque el repo ahora es público.

## Cosas a tener en cuenta

- **Repos inactivos:** si el repo no recibe ningún commit ni actividad durante 60
  días, GitHub desactiva automáticamente los workflows programados. Un commit
  cada tanto (o simplemente seguir usando el repo) lo evita.
- **Timing aproximado:** GitHub no garantiza el minuto exacto del disparo, sobre
  todo en horarios pico. Vas a ver una cadencia de "más o menos" cada 5 minutos,
  con ráfagas internas de 5 muestras espaciadas ~60 segundos.
- **Solapamientos:** si una corrida se llega a atrasar y se cruza con el siguiente
  disparo, el workflow ya está configurado (`concurrency`) para que la nueva
  corrida espere en cola en vez de pisarse con la anterior.
- **Costo:** mientras el repo sea público, esto no te cuesta nada, sin importar
  cuánto tiempo lo dejes corriendo dentro de la ventana horaria configurada.
- **Cambiar el horario:** si en algún momento cambia el rango 09:00–02:00, avisame
  y actualizo la línea `cron` de `tracker.yml` (está en hora UTC, hay que restar
  3 horas respecto a la hora Argentina).
