# Bitácora Ganadera — contexto para Claude Code

Actualizado: 12 de diciembre de 2026. Mantén este archivo al día cuando cambies algo estructural.

## Qué es esto

App single-file (`index.html`) + PWA (`sw.js`, `manifest.webmanifest`) que Luis Miguel usa para
llevar su ganado. Publicada en GitHub Pages: https://lsmiguel91-ui.github.io/Ganaderia/

Dos operaciones distintas conviven en la app:

- **El Quinche** (sierra, Normando): su hato personal. Es un **hobby**, no un negocio — el potrero
  es familiar y no invierte en mejorarlo. Ahí se vende **al ojo**, casi nunca con balanza.
- **Santo Domingo** (trópico): lotes comerciales al 50% con un socio. Ese sí es el negocio, y es
  el mercado al que corresponde el boletín ASOGAN.

Hay una app hermana de Finanzas (repo `lsmiguel91-ui/finanzas`) con la que ésta sincroniza.

## Reglas duras de trabajo (no negociables)

1. **Un reemplazo a la vez, con assert de ocurrencia única.** Nunca reescribir el archivo con
   slicing de strings ni re-tipear contenido salido de una salida de herramienta (puede venir
   truncada). Para editar con emojis UTF-8 multibyte usar Python, nunca `sed`.
2. **Validar el JS después de CADA cambio**: extraer los `<script>` y pasarlos por `vm.Script`
   (no `node --check`: da falsos positivos con `const` repetido en funciones distintas).
3. **Probar en Chromium a 1280 px y a 375 px** antes de publicar, con los datos reales de Drive
   sembrados en `localStorage` bajo la clave `bitacora_ganadera_v3`. Servir el repo con
   `python3 -m http.server` y abrirlo con Playwright/Chromium (si falta, instalarlo con pip o npm).
4. **Al publicar, subir `APP_VERSION` (index.html) y `VERSION` (sw.js) en el MISMO commit, y poner
   `APP_FECHA` = fecha de la publicación.** Sin eso el service worker no entrega la versión nueva.
   Sin números de versión (decisión del usuario, 12-dic-2026): desde la próxima publicación `APP_VERSION` y `VERSION` valen la fecha ISO de publicación (`2026-12-12`, con letra `b`, `c`… si hay otra el mismo día). Nunca decirle «vN» al usuario ni ponerlo en commits. El usuario ve «App actualizada DD-mmm-AAAA»
   (`appActualizadaTxt()`, en la cabecera y en 🗄️ Datos), sacado de `APP_FECHA`.
5. **Canary antes de entregar**: `grep -c "prompt("` = 0 y
   `grep -c "script.google.com/macros/s/AKfy"` = 0 — las URL de los Apps Script NUNCA van en el
   código, el repositorio es público y se piden una vez por dispositivo a `localStorage`.
6. **Nunca presentar y corregir después.** Si falla, corregir, verificar de nuevo, y recién entregar.
7. **Nunca duplicar lógica de cálculo** entre Lotes, Análisis, Finanzas y el banner: se centraliza.
8. **Respaldo = el historial de git de `main`.** No se crean tags (desde el 18-nov-2026; los tags
   v19 y anteriores y las copias de OneDrive `_versiones\ganaderia\` quedan como archivo histórico).
   Nunca pedirle nada de git al usuario.
9. **Al publicar, al usuario solo se le dice:** «verifica que diga App actualizada <fecha de hoy>»
   (p. ej. «App actualizada 18-nov-2026»).

## Dónde se trabaja (corregido 12-dic-2026: principal en la PC, la nube es respaldo)

- **Principal = la PC del usuario, dentro de OFICINA PERSONAL.** OFICINA PERSONAL es el mismo esquema
  que DIRINF DIRECTOR (su oficina de trabajo de la Dirección de Infraestructura), pero para sus temas
  personales: Ganadería, Finanzas y el tablero personal, que nació ahí. Las sesiones de Ganadería se
  abren en la PC, sobre la carpeta `OneDrive\Oficina personal` (su CLAUDE.md, `.claude\agents\` con
  los agentes ganaderia, finanzas, coach, etc., y la subcarpeta `tablero`). El director equivalente
  está en `C:\DIRINF`. En el app de escritorio, el grupo «OFICINA PERSONAL» debe tener sesiones SIN ☁️.
- **Código en la PC (decisión 12-dic-2026):** clon de este repo en `C:\PERSONAL\apps\Ganaderia` (y el de
  Finanzas en `C:\PERSONAL\apps\finanzas`), **fuera de OneDrive** (la sincronización corrompe `.git`).
  El agente ganaderia de Oficina personal edita ahí.
- **GitHub se queda**: es lo que publica la app en GitHub Pages para el celular y el punto de encuentro
  entre la PC y la nube. Los **datos** no van en git: viven en Drive y en el `localStorage` de cada
  dispositivo; lo privado, en el archivo privado de Drive y en `Oficina personal\privado`. Nada de eso
  se copia al clon ni se sube (repo público).
- **La nube (claude.ai/code, app del celular) es solo respaldo** para cuando la PC esté apagada. Una
  sesión en la nube debe avisar al empezar que es la de respaldo y no la principal, y todo lo que haga
  queda en `main` para que la PC lo traiga con `git pull` al volver.
- **Una sola sesión a la vez.** No trabajar Ganadería en la PC y en la nube al mismo tiempo.
- **Al empezar:** `git pull` de `main`. **Al terminar:** todo cambio verificado queda subido a
  `main` (sin tag); nunca dejar trabajo solo en la VM, porque se borra.
- **Datos y referencia en Drive** (conector de Google Drive; si no está disponible en la sesión,
  decirlo al inicio en vez de suponer datos): ver "Dónde están los datos" y "Referencia completa".
- **Publicar solo con aprobación del usuario.** Hallazgos y propuestas en tabla (problema, causa,
  solución, ¿aprueba?).
- **Repo público:** no escribir aquí datos personales nuevos (correo, montos privados, ids de cuentas).

## Antes de analizar o responder cualquier cosa sobre el hato

Este orden es obligatorio y se incumplió varias veces con costo real:

1. Leer el JSON de Drive (abajo).
2. Leer las decisiones ya tomadas (este archivo, la memoria del proyecto y, en Drive, el archivo privado y los
   acuerdos nuevos: ver «Ida y vuelta entre la nube y la PC»).
3. Leer las notas de visita y las fotos que haya mandado.
4. Recién entonces responder o preguntar.

**Preguntar algo que ya está registrado es un error, no una precaución.**

## Dónde están los datos

- **Todo lo de este proyecto vive en la carpeta `Ganadería` de Drive** (desde 18-nov-2026). Los archivos
  nuevos (referencias, respaldos, entregables) se crean **dentro de esa carpeta**, nunca sueltos en la raíz.
  Mover un archivo no cambia su id; el Apps Script busca el JSON por nombre en todo Drive.

- **Ganadería**: Drive `bitacora_ganadera_datos.json` (id en el archivo privado).
  Baja en base64; decodificar con Python, nunca copiar el base64 a mano.
- **Finanzas**: hoja de cálculo "Finanzas personales", carpeta `Finanzas` (id en el archivo privado;
  exportar a CSV; trae JSON embebido).
- El MCP de Drive **lee y crea, pero no reemplaza el contenido** de un archivo existente. Las
  correcciones de datos se hacen con auto-reparación dentro de la app.
- `script.google.com` está **bloqueado** por el proxy de salida: no se puede escribir a Drive
  desde aquí por el Apps Script. Desde v11 el boletín semanal lo carga el usuario con el botón
  **📝 Formulario** de Precios (viene lleno con el boletín anterior y él corrige lo que cambió).
  Solo cuando se atrasa varias semanas manda las capturas y se le entrega un JSON para "Pegar JSON".
  Se quitaron "Importar JSON" (archivo) y "Exportar datos".

## Arquitectura

- **Ícono (30-dic-2026, decisión del usuario):** el ojo dorado con hojas de olivo de su logo personal LÑ, sobre el degradado café→verde, con la cabeza de vaca en un círculo abajo a la derecha. Reemplaza a la vaca con anillo dorado. El de 32 px va sin el círculo.
- Pestañas: Visitas · Ganado LM · Lotes · Análisis · Precios · Hoja de Ruta · Peso & CC · Nutrición.
- **Sincronización = unión por registro** (`sincUnirDatos(local, base, remoto)`), con base acordada
  por dispositivo en `localStorage` (`bitacora_ganadera_v3_base`). Sin base gana Drive; con base
  gana el lado que cambió; un borrado solo se aplica si el otro lado no tocó el registro.
  **Nunca volver a "subir el db local completo" ni a "bajar y reemplazar".**
  Colecciones que se unen por id en `SYNC_COLECCIONES`; `precios` se une por fecha; `config` y
  `hojaRuta` por clave.
- Antes de normalizar o reparar datos hay que **copiar** el remoto (`db = JSON.parse(_js(remoto))`):
  si no, queda compartido por referencia con `db` y la reparación no se sube.
- **Fechas**: todo pasa por `hoy()`, `parseFechaLocal()`, `fechaLocalStr()` y `sumarMeses()`.
  Prohibido `new Date('AAAA-MM-DD')` (corre un día en Ecuador) y `toISOString()` para fechas.
  La fecha de venta estimada de un lote usa **meses de calendario**, igual que Finanzas, y
  Ganadería envía la fecha exacta (`ff`) a Finanzas, que no la recalcula.
- `<main>` **no debe tener `z-index`** y la etiqueta `</main>` no existe en el archivo: los 17
  modales quedan dentro de `main`, así que un `z-index` ahí crea contexto de apilamiento y el nav
  sticky del celular los tapa. Si alguien cierra `</main>` correctamente, eso deja de importar.
- En bloques `if`/`switch` usar `const f = () => …`, nunca `function f(){}`: Samsung Browser en
  modo estricto los rechaza.
- Guardado = `guardarLocal()` / `save()`, nunca `saveDB()` (no existe).
- Toda función de guardar en edición **fusiona** con el registro existente (`{...existente, ...nuevo}`).

## Motor MKT (fuente única de todo cálculo de mercado)

Objeto global `MKT`, declarado justo después de `getCatIndex`. Lotes, Análisis, Tabla General, el
banner y `calcSenalAsogan` lo consultan; **nunca reimplementar una fórmula fuera de MKT**.

- Tendencia = promedio móvil de 12 meses calendario por fecha real, no por índice de fila.
- Estacionalidad con umbral de confianza (≥3 años, efecto ≥ max(1,5%, 0,6×ruido), consistencia ≥75%).
  Si no es confiable, no se aplica.
- Señal por precio vs tendencia, umbral 3%.
- Offsets por categoría: `b = 1 + catIdx*4` → exc, max, prom, min. catIdx: 0 torete · 1 toro ·
  2 novilloGordo · 3 vacona · 4 vaca · 5 cerdoEngorde.
- "Mes actual" exige **mes Y año**.
- `MKT.backtest` existe pero **no tiene UI**: la compra se decide hacia adelante, no con histórico.

**Piso de venta por lote** (v21): `pisoVentaItem(lote, itIdx)` calcula equilibrio (`precioIndif`, debajo
pierde capital), objetivo (`precioMinConsLb`, CPN 6,5% con su 50%) y `capitalYaRecuperado`;
`senalVentaLote(lote, itIdx)` arma la señal: «No aceptes menos de» = máx(mercado, equilibrio), y antes de
`fechaVentaEstLote(lote)` dice «En engorde», no «VENDE». La usan el semáforo de Lotes, el análisis y
`calcSenalAsogan` (también su respaldo), así Finanzas recibe siempre `precioEquilibrio`, `precioObjetivo`
y `capitalRecuperado` en `senal`. El precio normal del mercado nunca es el piso por sí solo.

**Veredicto único** (una sola función para banner, Análisis, Lotes y Finanzas): compara el precio
de hoy contra lo normal del mes y el rendimiento anual de la parte del usuario contra su referencia
y contra el plazo fijo CPN (6,5%). Verde = rinde la referencia y el precio está ≤2% sobre lo normal.
Amarillo = rinde pero caro, o rinde menos que la referencia. **Rojo = solo si no supera el CPN.**

## Reglas de negocio

- **Gastos de lote pagados por LM → Finanzas** (v23): además de sumar al capital del lote (`cap`), cada gasto
  con `pagadoPor` 'lm' desde `GASTO_LOTE_LM_DESDE` (11-nov-2026) va en `syncEgresosAnimalesLM` como egreso
  `gll_<lote>_<i>`, categoría **Reinversión** y `flujoInv: true` (decisión del usuario: es dinero de inversión que
  recupera). Los del 10-nov del lote toretes no van: ya están en el egreso manual de Reinversión de la compra.
  Guardar/borrar un gasto o un lote dispara también `syncEgresosAnimalesLM`.
- **«A tiempo» en sanidad (decisión del usuario, 12-dic-2026):** una tarea sanitaria (vacuna, paso de protocolo, planilla) está a tiempo si se aplica hasta **7 días** después de lo programado; antes también vale. Pasado ese margen cuenta como atrasada (lo usa el nivel del Hato del tablero de la oficina). **Registrar el mismo día que se aplica:** la app guarda la fecha en que se marca «cumplido»; si se marca otro día, corregir la fecha de aplicación.
- **Sanidad de los lotes de Santo Domingo = del socio/ganadero, no del usuario** (8-dic-2026). No darle
  consejos de vacunas ni manejo de esos lotes: él solo registra los gastos (quién pagó) para que se descuenten
  de la utilidad. La muerte de un torete del lote toretes (dic-2026) no fue por falta de vacuna.
- **Aparcería**: Luis Miguel pone el 100% del capital, lo recupera entero y recibe el 50% de la
  utilidad neta. El trabajo del socio ES su 50%. `capitalLM` excluye los gastos del socio; el
  Análisis de Mercado sí los suma (son métricas distintas, nunca unificarlas).
- Desde v7 **todo porcentaje se calcula sobre compra + gastos**, no solo sobre la compra.
- El **rendimiento de referencia** sale del historial real de lotes liquidados (`rendRealLotes`; valor actual en el archivo privado); el 15% fijo solo aplica mientras no haya ninguno. El usuario puede
  escribir el suyo y manda sobre ambos.
- La **GDP** del simulador sale de los lotes cerrados (`gdpLotesCerrados`, hoy 0,53 kg/día).
- **ASOGAN no aplica a Ganado LM.** Es el mercado de Santo Domingo. En El Quinche pagan alrededor
  del 54% del precio ASOGAN de torete (venta real de referencia en el archivo privado). Para El Quinche el referencial se construye con `db.preciosLocal`, que se
  alimenta de las ventas y ofertas que el propio usuario registre con el peso que ÉL mide. Desde v35 ese % se aprende de esos registros (`factorQuinche`) y el techo para negociar es el
  precio «máximo» de Santo Domingo × peso (decisión del usuario 10-dic-2026: pedir un % de ese máximo, 75% por defecto).
- **Consanguinidad**: el cruce Taurus × Manchas (madre-hijo) está aceptado **una sola generación**
  y su cría va **exclusivamente a venta comercial**, sea macho o hembra. No repetir en la
  generación siguiente: Normando 2 es el reemplazo.
- Las **vacunas no se dosifican por peso**; los antiparasitarios sí, y las vitaminas según su etiqueta (Vigantol ADE Fuerte va por categoría, no por peso). `sanDosis` y
  `dosisConPeso` calculan los ml y **siempre muestran de qué fecha es el peso**.

## Versiones

Versión: **v38** (20-dic-2026, **pulgadas de la cinta en Peso & CC**: celda azul «📏 Pulgadas de la cinta» que llena los kg con `CINTA_KG` (cinta OVNY del usuario, fila doble propósito, 25–111", leída de sus fotos; entre pulgadas interpola `cintaKg`) y guarda `r.pulg`; la tabla muestra «📏 40,5″». `pccPesoAviso` compara con el pesaje anterior del animal: más de ±`PCC_MAX_KG_DIA` 1,2 kg/día = «vuelve a medir» en rojo y confirmación al guardar. Las «libras» de esa cinta son kg×2, no libras reales: nunca usarlas. Editar un pesaje ahora fusiona con el registro. Normando 2, resuelto el 27-dic: el 98 kg del 20-dic es válido, lo confirma el 96 kg del 26-dic; la lectura baja fue la de 72 kg del 7-dic, así que su engorde se mide sin ella: 68 kg el 20-nov → 96 kg el 26-dic ≈ 0,78 kg/día). v37 (10-dic-2026, «¿Cuándo venderlo?» grafica **dos límites** (pedido del usuario): `planVentaAnimal` devuelve `rec` (tasa de tus lotes, `rendReferencia`) y `recCpn` (CPN 6,5%), con la misma regla `limite(t)`. Zona gris clara entre los dos = esperar le gana al CPN pero no a tus lotes; gris oscura desde `recCpn` = ya no le gana ni al CPN; puntos 🟢 «vende (lote)» y 🟡 «vende (CPN)» (si coinciden, «vende aquí»), leyenda bajo la gráfica y el cursor dice el tramo. Taurus: feb-2027 (lote) y jul-2027 (CPN); Hunter: jul-2028 ambos (pasa a toro). v36 (10-dic-2026, gráfica «¿Cuándo venderlo?»: el texto de la zona gris va arriba y «tu mínimo» sobre su línea, sin cruzarse; «techo Santo Domingo» al 40% del eje. Hunter (ternero) sigue valorado con precio de torete: no hay otra referencia, decisión del usuario). v35 (10-dic-2026, **techo Santo Domingo en «¿Cuánto pedir?»** de Ganado LM: `techoAnimal(a, kg)` = peso × precio «máximo» del último boletín ASOGAN de la categoría (`MKT.nivel(ci,'max')`); 4.º cuadro «Techo Santo Domingo», marca en la barra de ofertas (verde intenso entre «Pide» y el techo; el cursor dice «X% SD») y línea punteada en «¿Cuándo venderlo?». **Pide = % del techo** (celda azul `a.supuestos.pidePct`, vacío = `PIDE_PCT_TECHO_DEF` 75%), nunca bajo mínimo×1,1. El techo aquí nunca se alcanza (flete y riesgo del comprador): es para negociar. **El 54% se aprende** (`factorQuinche()`): cada registro de `preciosLocal` con peso se compara con el ASOGAN promedio de su categoría vigente a su fecha; últimos 6, venta pesa 2 y oferta 1; sin registros queda `QUINCHE_FACTOR_ASOGAN` 0,54. Botón «📍 Guardar oferta» junto a «Registrar esta venta» para alimentarlo. Taurus al 10-dic: techo $840, pide (75%) $630, vale ~$410). v34 (9-dic-2026, **«🔁 Volvió al celo»** en el panel reproductivo de toda hembra con servicio sin preñez confirmada: guarda el intento en `a.historialServicio[{inicio, celo}]` (se muestra «Servicios que no preñaron»), pone el celo como nuevo `fechaInicioServicio` y deja la preñez «Sin confirmar»; el parto probable (servicio + `REPRO_GESTACION_DIAS` 283) se corre solo. Confirmar preñez «Sí» fija `fechaParto` desde el servicio. `fechaPartoVigente(a)`: una `fechaParto` a menos de 200 días del `fechaPartoReal` era de esa misma preñez; `normalizarDb` la borra (Manchas: 5-sep-2026) y Pre-Parto, la ficha y la alerta de CC usan solo la vigente, así una vaca que ya parió una vez sí recibe el Pre-Parto de la preñez siguiente. Manchas: servicio 10-oct no preñó, celo y monta 7-dic). v33 (8-dic-2026, «👥 Repartir» también al editar un egreso ya guardado (`repartirGastoEntre(a, g, otros, idx)`, fuente única para agregar y editar; conserva el tipo 🔁/1️⃣). Migración `config.migRepartir2026` en `normalizarDb` reparte las compras «para todos» que estaban en un solo animal: vacunas 4-oct $20 y sal/melaza 20-jul $7 entre Manchas, Taurus y Hunter; Saguaymic 3-nov $14,40 entre Hunter, Manchas y Taurus; Neumobac 14-nov $5 y refuerzo 7-dic $1,50 entre Hunter y Normando 2 (ambos tienen la ficha respiratoria). El total no cambia. Descartado el aviso «aplicaste X sin egreso» (el usuario sí registra). v32 (8-dic-2026, deja de enviar `senal.proy` a Finanzas: se quitó `proyParaFinanzas`, que nadie usaba desde Finanzas v54). v31 (8-dic-2026, `publicarValoresAnimales()` deja en localStorage `ganaderia_valores_animales` lo del panel 📊 de cada animal (pide, vale, mínimo, cuándo vender, reproductores); Finanzas v53 lo lee porque ambas apps están en lsmiguel91-ui.github.io (mismo localStorage), sin pasar por el Apps Script, que NO se puede editar desde la nube (conector sin permiso de edición y script.google.com bloqueado: los cambios al GAS los pega el usuario). Se llama en el arranque, en `renderAll` y en `renderAnimales`). v30 (8-dic-2026, **«¿Cuánto pedir?» de Ganado LM rehecho a pedido del usuario: en El Quinche nadie compra por libra**, ofrecen un monto mirando el animal. La ÚNICA celda azul es «¿Cuánto te ofrecen?» (`a.supuestos.oferta`). Arriba, solo referencia: **Pide** (primera cifra para regatear = máx(referencia×1,15, mínimo×1,1), redondeado a $10), **Vale aprox.** (`valorRefAnimal`: último pesaje + engorde propio hasta hoy × 54% ASOGAN o sus ventas en `preciosLocal`) y **No aceptes menos de** (máx(costo + CPN, 90% de la referencia)). Con oferta: ✅ sobre la referencia / 🟡 entre mínimo y referencia / ⛔ bajo el mínimo, con ganancia y rinde/año. Barra `svgOfertaAnimal` (rojo/amarillo/verde) con cursor «te ofrecen $X → ganas $Y». Animal que crece: «📅 desde <mes> su valor pasaría tu mínimo» o «si esperas 6 meses valdría ~$X» (sin gastos futuros). **¿Cuándo venderlo?** (`planVentaAnimal`, `svgPlanVenta`): mes a mes hasta 36, peso con su engorde medido que baja con la edad (`FACTOR_CRECE_EDAD`), valor al precio de HOY (los machos pasan a precio de toro a los 24 meses), gasto mensual = SOLO los egresos 🔁 rutina de los últimos 12 meses (`gastoMensualAnimal`; cada egreso del animal es «🔁 se repite» (interno 'rutina': vacunas, desparasitantes, vitaminas, sal aunque dure meses) o «1️⃣ una vez» (interno 'puntual': leche hasta el destete, biberón, tratamientos, veterinario); el usuario no entendía «rutina/puntual» (8-dic-2026), la pregunta que decide es «¿lo vas a volver a gastar?»: `tipoGasto(g)` lo deduce de la descripción con `GASTO_RUTINA_RX` y `g.tipo` guarda lo que el usuario elija tocando el chip en 💸 Egresos; todo suma al mínimo, solo lo que se repite se proyecta, promediado en 12 meses) y mínimo con CPN; recomienda el primer mes en que esperar uno más rinde menos que `rendReferencia()` (sus lotes) y el valor ya cubre el mínimo. Se recalcula solo: el panel abierto se reabre en cada `renderAnimales` (egreso, peso, edición). **👥 Repartir egresos** (modal 💸 Egresos, solo al agregar: `renderRepartir`, `repartirHint`): se marcan otros animales activos y el monto se divide en partes iguales; cada uno recibe su egreso con la nota «(÷N: nombres)» y el redondeo queda en el animal abierto para que el total cuadre (Finanzas recibe N egresos `glm_` que suman lo pagado). **Reproductores fuera** (`a.noVenta`, botón «Es madre/reproductor: sacarlo de aquí» / «Volver a incluir»); decisión del usuario 8-dic-2026: Manchas se queda como madre y Normando 2 como reproductor (migración `config.migNoVenta2026`). Resultado al 8-dic: Taurus en ~2 meses (crece 0,22 kg/día), Hunter ~19 meses antes de pasar a toro. Pendiente aprobado: mostrar pide/mínimo de los animales en Finanzas; requiere que el Apps Script de Finanzas acepte animales (lo pega el usuario). v29 (8-dic-2026, **«Ver detalle» del lote solo deja la tabla de precios por mes** (salieron el semáforo «Análisis de venta», la tabla de escenarios y el simulador de oferta, a pedido del usuario) y suma la columna «Si vendes ese mes» con ⭐ el **mes tentativo** (`mesTentativoLote`: de 2 meses antes a 3 después de la fecha estimada, engorde hasta esa fecha y luego plano, gana el PRIMER mes a ±max($10, 3%) del mayor excedente sobre el CPN; también como tarjeta en los supuestos con «Usar esa fecha arriba»; `proyeccionVentaLote(lote, {fecha, tope})`). **Ganado LM: botón 📊 «¿Cuánto pedir?»** por animal activo (`proyeccionVentaAnimal`, `htmlSupuestosAnimal`, `a.supuestos` {fecha,kgDia,pesoKg,precio,oferta}): peso = último pesaje + engorde propio (`engordeAnimal`, de sus pesajes; adultos 0), precio = promedio de sus ventas en `preciosLocal` o 54% del ASOGAN de la categoría (`QUINCHE_FACTOR_ASOGAN`, ternero→torete), costo = valor + egresos, CPN sobre ese costo por el tiempo que lo tiene; «No aceptes menos de» = máx(costo + CPN, 90% del valor estimado). Misma gráfica (`svgGananciaLote` con `R.div` 1/2, `precioPiso`, `refLbl`). v28 (8-dic-2026, la señal que va a Finanzas lleva `senal.proy` = `proyParaFinanzas(lote)`: peso de compra y cabezas vivas por ítem, precio ASOGAN proyectado por mes (18 meses, `MKT.proyeccion`), costos, CPN y `lote.supuestos`; Finanzas v50 la dibujaba (verificado: el Apps Script deja pasar `senal.proy`), pero desde Finanzas v54 (8-dic-2026, a pedido del usuario) esa pantalla y la Señal Asogan salieron de Finanzas: **el análisis de venta del lote vive solo en Ganadería**. desde v32 Ganadería ya no envía `senal.proy`). v27 (8-dic-2026, **pantalla de supuestos del lote**: al tocar 📊 en un lote abierto lo primero son 5 celdas azules (fecha de venta, engorde kg/día, peso total lb, precio $/lb, monto total ofrecido) guardadas en `lote.supuestos` (solo lo que el usuario escribe; null = lo calcula la app), 3 cuadros (vendes en · tu ganancia 50% · rinde al año vs CPN), un veredicto, la gráfica SVG «tu ganancia según el precio» (zonas pierdes / menos que CPN / le ganas al CPN, con cursor) y «💰 Registrar esta venta» que precarga la venta. Fuente única: `proyeccionVentaLote(lote)`; `senalVentaLote` en engorde toma de ahí el equilibrio y el objetivo (peso a la fecha de venta, no el de hoy), así Finanzas recibe lo mismo. Lo anterior quedó dentro de «Ver detalle»; `config.usoVerDetalleLote` cuenta cuántas veces se abre: **revisar desde el 8-ene-2027 y, si casi no se usó, eliminar ese detalle** (pedido del usuario). `gdpLotesCerrados` también aprende de lotes simples vendidos con `pesoVentaLb`). v26 (8-dic-2026, **bajas de lote**: botón 🪦 en cada lote abierto → `lote.bajas[{id,fecha,cantidad,itemIdx,causa}]`; `bajasItem()` y `getCabezasPorItem`/`getCabezasLote` descuentan las bajas, así `pisoVentaItem`, el análisis, el simulador y la descripción a Finanzas (`tiposLoteTxt`: «9x torete (1 baja)») cuentan solo las vivas; el costo del muerto sigue en el capital. `lbCompraLote` sigue usando la cantidad comprada). v25 (7-dic-2026, la gráfica de crecimiento de Peso & CC ya no se queda en «necesitas otra medición» con pesajes cada 1-3 semanas: `pccMedicionesValidas` fija la 1ª medición y cuenta los bloques de 25 días desde el inicio de cada bloque). v24 (27-nov-2026, botones de Lotes igual que Ganado LM: «💸 Egresos» visible en cada lote, ✏️, 💰 venta, 🗑️ al final; el modal se titula «💸 Gastos · <lote>»). v23 (27-nov-2026, gastos de lote pagados por LM llegan a Finanzas como egreso Reinversión). v22 (18-nov-2026, la app muestra «App actualizada 18-nov-2026» en vez del número; sin tags). v21 (18-nov-2026): piso de venta por lote: equilibrio y «En engorde» en la señal que va a Finanzas. Antes v20 (17-nov-2026, Optimizador Bio vs Vigantol y guardia de 90 días del ADE). v14-v16 se hicieron desde claude.ai con la PC apagada. Historial reciente: v4 modal bajo el nav · v5 versión visible y
`preciosLocal` · v6 el simulador explica sus números · v7 % sobre el desembolso y referencia desde
el historial · v8 diagnóstico al pegar JSON · v9 fasciolicida pasa a Saguaymic Plus · v10 dosis con
fecha del peso y cálculo en pasos de protocolo · v11 formulario del boletín, sin importar/exportar · v12 el banner "Mercado ASOGAN — señal de hoy" sale de Visitas (queda solo en Lotes) · v13 guía desplegable de categorías por edad en Lotes, y el $/lb de compra (`compraLbItem`, `lbCompraLote`) en la tarjeta ASOGAN, el análisis, la venta (peso vendido opcional → `pesoVentaLb`) y la fila del lote. · v14 el protocolo respiratorio pasa a NEUMOBAC (bacterina, SC, 5 mL, refuerzo a 21 días; NO cubre IBR/DVB/PI3/BRSV) · v15 producto centralizado en `RESP_PRODUCTO`/`RESP_VIA`/`RESP_MODO` y `repararProductoRespiratoria()` · v16 auditoría de sanidad (brucelosis por edad incluyendo terneras, clostridial en serie de 2 dosis, ivermectina feb/ago intercalada con el fasciolicida may/nov) · v17 `repararRespiratoriaNov2026()` en `normalizarDb` alinea dia/intervalo de las fichas respiratorias con el catálogo (21 días), corrige la vía de la revacunación anual a SC y fija los datos de Normando 2; la fecha real de aplicación arranca en hoy y no acepta fechas futuras · v18 auditoría G1-G8: `_senal` sale del lote (mapa `SENAL_LOTE` en memoria; `_jsReg` la ignora al unir), `leerDrive` rechaza respuestas sin `animales`/`visitas` o con error y la unión no se aplica si deja la app sin animales, protocolos por ciclo (`t.ciclo`, `protCiclo`, `protocoloEnCurso`), `guardarLote` fusiona, la dosis por peso se congela al cumplir (`vac.dosis`, `t.dosisAplicada`) y avisa peso viejo (`avisoPesoViejo`: 30 días terneros, 90 adultos), `editadaManual` y `config.sanDescartes` frenan las reparaciones automáticas, `sincronizarSiHaceFalta` en `online`/`visibilitychange`, sin fechas futuras en brigada ni Peso & CC · v19 vitaminas ADE = **Vigantol ADE Fuerte** (Elanco; IM profunda; dosis FIJA por animal: terneros 2–3 ml, adultos 5–7 ml, campo `dosisCat` en la planilla) e ivermectina = **Ivermec-JB** 1% sola (1 ml/50 kg SC; su etiqueta prohíbe vacas en lactancia y los 28 días antes del parto; retiro carne 28 días). Fantel ya no aparece (las 2 fichas del Día 1 de Hunter y Normando 2 se reescriben a Vigantol en `normalizarDb`). `sanIvermRiesgo()`: aviso rojo y confirmación al asignar ivermectina a una hembra preñada, servida o lactando (Manchas). Decisión del usuario: a Manchas ya se le aplicó ivermectina porque su leche solo la toma Hunter; mientras pueda estar preñada NO se le aplica sin consultar al veterinario. · v20 (desde la nube) **Optimizador Bio ≠ Vigantol**: Optimizador Bio (Agro Insumos, cartilla Provegan) es sobre todo minerales (Se, Cu, Co, Fe, Zn, Mn, I, Ca, Mg) + fósforo orgánico + B12 + algo de D3/E, sin vitamina A, repetible a los 15–45 días; Vigantol es A-D3-E y no se repite antes de 90 días. Decisión: el ADE (Vigantol) sale SOLO de la planilla anual cada 90 días (ene/abr/jul/oct) y del Día 1 neonatal; Optimizador Bio queda donde se busca el mineral (verrugas con Cuprho Plus, Día 30 neonatal, crecimiento D30/D90, parto, pre-servicio, desparasitación). El protocolo de crecimiento ya no lleva Vigantol (D0 = pesar y registrar CC; D60 solo ivermectina). `sanAdeRiesgo()` avisa y pide confirmación al asignar o marcar cumplido un ADE a menos de 90 días del anterior (planilla o ficha con Vigantol/ADE en la dosis); `sinAvisoPeso` quita ese aviso del texto guardado. Se quitaron del catálogo el add-on Engorde Rápido (Engordan Plus ADE cada 30 días) y la Desparasitación Sierra mensual: la desparasitación es la de la planilla (ivermectina feb/ago + fasciolicida may/nov) y fuera de eso solo con signos o coprológico. Crecimiento D60 (ivermectina, ~3 meses) se omite si choca a <45 días con la de la planilla. Criterio del usuario: **mínimo de productos y compras**, lo que toque ni más ni menos; ADE siempre Vigantol. Hunter recibió el 4-oct 5 ml de ADE (dosis de adulto) a los 78 días: tenerlo presente; su próximo ADE (enero) es 2–3 ml. Pendiente: fotos de etiqueta de Cuprho Plus, «COBRE» y Selfos Plus de la cartilla Provegan para decidir un solo producto de cobre. → Resuelto en v20: el «COBRE» de la cartilla Provegan ES **Cuprho Plus** (= Cuprhormone Plus, Agroinsumos: dextronato de cobre 7 g + cobalto 0,043 g/100 ml; SOLO SC delante de la paleta; dosis por peso 2 ml ≤200 kg · 3 ml 200–250 kg · 5 ml >250 kg; repetir a 45–120 días; indicado para papilomatosis, fertilidad y retención de placenta; el exceso de cobre puede ser mortal). Toda ficha con «Cuprho Plus … según peso» calcula los ml en `dosisConPeso`. Pre-Parto quedó en 3 pasos (D-45 Cuprho + Optimizador, parto Optimizador, D+15 Cuprho + Optimizador): sin Magnacal de rutina (vaca de cría, fiebre de leche rara; si se cae al parir, veterinario) y sin el D+8 (Optimizador pide ≥15 días). Pre-Servicio: D-30 Cuprho (omitir si tuvo uno hace <45 días) + Optimizador, D-15 Optimizador. **Selfos Plus** (selenio + A-D-E + fósforo) y **Phosforplus** (fósforo + vitamina D) NO se compran: repiten lo que dan Optimizador Bio y Vigantol. La tarjeta fija de Nutrición ya no pide E-Se de Tornel.

## Estado, pendientes y datos privados

En el archivo privado de Drive `ganaderia_privado_AAAA-MM-DD.md` (carpeta `Ganadería`, el de fecha
más reciente): ids de los archivos, estado del hato, lotes con montos y pendientes. Al cerrar una
etapa, crear uno nuevo con la fecha del día y el contenido completo (el conector no reescribe archivos).
**Al empezar una sesión, leerlo después de este archivo.**

**Cada acuerdo se anota el mismo día (28-dic-2026).** Todo lo que el usuario decida o cambie en el chat sobre
el hato o los lotes (alimentación, destete, cambio de potrero, compra, venta, tratamiento, o que un pesaje
es válido o no) y que no quede registrado en la app se escribe ese mismo día, antes de cerrar la respuesta,
sin esperar a cerrar la etapa ni a que él lo pida:

- Crear en la carpeta `Ganadería` un archivo corto `ganaderia_acuerdo_AAAA-MM-DD_<nube|pc>_<tema>.md`, solo con
  lo nuevo: fecha (hora de Ecuador), qué se decidió, por qué y qué plan reemplaza. No hace falta rehacer el
  archivo privado completo: eso se hace al cerrar una etapa, y ahí se incorporan los acuerdos sueltos.
- Decirle en una línea que quedó anotado. Si el conector de Drive no está disponible, avisarle que **no** quedó.
- Nunca escribir el acuerdo en este archivo ni en un commit: el repo es público.

**Ida y vuelta entre la nube y la PC (28-dic-2026).** Ninguna ve el chat de la otra; las dos escriben y leen
estos archivos. Antes de responder sobre el hato o los lotes, **también en un chat que ya estaba abierto**, buscar en
Drive `title contains 'ganaderia_privado'` y `title contains 'ganaderia_acuerdo'` (por fecha de modificación) y leer
el privado más reciente y los acuerdos posteriores a él que no se hayan leído. Si algo se contradice, vale lo más
reciente. Bajarlos con `download_file_content`, no con `read_file_content`: este devuelve vacío un archivo recién
creado y corta los largos (comprobado). Nunca pedirle al usuario que lleve un mensaje de un chat al otro ni que repita lo ya acordado.

## Referencia completa

El detalle largo —catálogo de sanidad, protocolos, casos resueltos y errores documentados— está en
Google Drive, carpeta `Ganadería`: `ganadera-1_referencia.txt`, con un resumen en
`ganadera-1_prompt_manual.txt` (ids en el archivo privado). Son copias del 1-nov-2026
(su sección "Estado publicado" está desactualizada: manda este archivo). Este archivo es el extracto
operativo; ante una duda de detalle, ir allá.

## Cómo responde el usuario

Respuestas cortas y técnicas: qué se cambió y por qué, sin mostrar código ni salidas de terminal.
Si algo falla, una línea. Preguntas numeradas en un solo mensaje antes de ejecutar, y solo las que
no se resuelven leyendo Drive o el historial. Con "corrige todo" o "hazlo", ejecutar sin otra ronda.
Señalarle siempre los problemas o mejoras que se detecten, aunque no sean el tema de la conversación.
**Egresos de Ganado LM (8-dic-2026):** no hay celda de «gasto mensual esperado»: el usuario registra bien los egresos y el plan de venta se recalcula con ellos. En cada sesión, revisar los egresos de los animales activos y avisarle lo que falte o esté mal cargado (gasto «para todos» cargado a uno solo, meses sin egreso 🔁 de un animal, tipo 🔁/1️⃣ equivocado).

**No solo ejecutar (pedido del usuario, 8-dic-2026; vale para TODO lo suyo: Ganadería, Finanzas, su tablero personal y su trabajo en la Dirección de Infraestructura):** su idea es el punto de partida, no el techo. Siempre
proponer cómo mejorarla («me gusta tu idea; ¿qué tal si además…?», «¿lo prefieres así o así?») y traer
propuestas propias sin esperar a que las pida. Prefiere la app **sencilla y visual: gráficas en vez de
muros de números**, con pocos supuestos editables tipo celda azul de Excel que recalculan todo al instante.

**Al cambiar el ícono, cambiar también el nombre de los archivos** (manifest y sw.js; hoy `icon-ojo-*.png`): Chrome no actualiza el ícono de la app ya instalada si la dirección es la misma (30-dic-2026).
