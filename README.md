# Corona celestial v1.2.3 — Reyes de Luz Eterna

Juego de decisiones tipo Lapse/Reigns en un solo HTML autocontenido
(`index.html`, sin dependencias; funciona con `file://`). La v1.0 se subió a
GitHub el 2026-12-22 por orden de Equis («Lo subes ya el html no ocupo que me
lo pases, solo me pasas al final el link de nuevo»):
https://001x001.github.io/corona-celestial/

## Historia (lista de Equis + profundización autorizada, 2026-12-22)

Al empezar escoges ser **X** (pelo corto negro, lentes negros, cadena de oro)
o **Y** (pelo largo castaño, lentes rosas). El que no escoges sale como
compañero en ocasiones. X y Y están en casa cuando **Muse** (Mew con cadena
de oro) llega por un portal de la cuarta dimensión, los ve y los ignora; su
corona galáctica se coloca en el protagonista y el portal absorbe a los tres.
Caen en **Luz Eterna**, donde son reyes y deben fortalecer un mundo en caos.
Muse queda de consejero sorprendido; un **patito negro visitante con
contrato** explica las reglas (su verdad se revela en el Acto IV).

Misterio central, revelado por actos y pistas entre partidas: la corona no
era de Muse —él era su mensajero y nunca pedía ayuda—; buscaba **dos
corazones en una misma casa**. El caos nació con la **Primera Reina Alba**,
que gobernó sola, prohibió contradecirla y partió el reino en agendas; la
luz se hizo pedazos (las Estrellas de Luz). El patito, en su línea, se quedó
la corona solo y Luz Eterna se apagó: su contrato no roba el trono, quiere
cargar el peso él solo para que no se repita. Arcos de Muse aprendiendo a
pedir ayuda, del patito con momento de verdad, de Beerus/Nana (deuda y
cuidado) y de la pareja X/Y con callbacks a la casa. Cadenas mariposa:
puente/gallinas, sopa de Doña Lumen, deuda de Beerus, nota del patito.

- 5 actos con **objetivo visible** por acto y cadena final (día 12) que
  decide entre 8 finales de reinado según decisiones, Estrellas, facciones y
  banderas; 8 finales de extremos (0/100) se quedan.
- Estadísticas **Pueblo, Tesoro, Defensa y Magia** explicadas en el prólogo;
  **Estrellas de Luz** 0–12 visibles.
- **Elenco de 20 personajes distintos** (24 retratos en colección): X, Y,
  Muse, patito, Beerus, Nana, Doña Lumen, Capitana Vega, Maestra del Gremio,
  mercader, sirena, criatura de la grieta y 8 nuevos desbloqueables por
  actos/banderas con aviso y silueta con pista: Tilo (mensajero), Bruna
  (harrera), Ondina (sirena de la Marea), Tesorero Bóveda, Faro (farero),
  Runa (cartógrafa), Capitán Bigotes (espía felino) y Alba (eco de la
  Primera Reina). Cada quien empuja una estadística y recuerda tus muertes.
- Sin dioses ni religiones: verificado por búsqueda (0 referencias).

## Dinámicas Lapse/Reigns aplicadas (investigación 2026-12-22)

- **Vista previa parcial**: al arrastrar, punto chico (<10) o grande (≥10)
  sobre cada estadística tocada, **sin dirección**; se deduce del texto. El
  **Consejo** (1/día, 5 cartas) y el **Ojo de la grieta** revelan dirección
  exacta ▲/▼. Modo Sin vista previa sigue existiendo. Caos medio = tamaño
  impreciso, caos alto = puntitos ocultos, tramposos mienten en el tamaño.
- **Bolsa ponderada filtrada por estado**: condiciones (bandera, rango de
  estadística, protagonista, acto/día, personaje desbloqueado), peso,
  enfriamiento de 18 cartas, presión reactiva (cartas que corrigen una
  estadística en peligro pesan ×2.4) y cadenas con peso alto al activarse.
- **Muerte que progresa**: al caer, el otro (X↔Y) toma la corona con carta
  de legado y epitafio con causa exacta; calendario, Estrellas, banderas y
  facciones persisten. La corona aguanta **2 sucesiones** por historia; a la
  tercera caída llega el final de muerte. Explicado en prólogo y legado.
- **Presagio por coronación** (también tras sucesión): sesga pesos y efectos
  de su estadística y da objetivo opcional con recompensa.
- **Protecciones de un uso** visibles bajo las estadísticas (granero real,
  fondo de emergencia, guardia de palacio, sello antimágico), caducan a las
  25 cartas y salvan una vez de su extremo.
- **Piedad narrativa**: historia garantizada cada día (cada ~5 cartas) y, si
  mueres 3 veces sin ver nada nuevo, la siguiente historia se fuerza. Nada
  castiga sin elección: eventos entre días solo avisan o bendicen.
- **Colección ampliada**: personajes, muertes coleccionadas con conteo,
  logros tontos y finales; jugar mal a propósito también es contenido.
- **X/Y con pasivas** (X: Pueblo/Tesoro 56; Y: Defensa/Magia 56) y cartas
  propias sin duplicar el mazo común.
- **Minijuegos anunciados por carta** (decisiones 12, 27 y 42), saltables
  pagando una estadística, fallo suave (nunca muerte directa) y éxito que
  abre cadena: Atrapa la estrella, Esquiva la grieta, Canto de sirenas.
- Se conserva el motor: temporizadores de crisis, estados, reliquias,
  objetivos/arcos con desbloqueo persistente, pistas/misterios, carta dorada,
  ruiditos por personaje, modos reto, combo, FX por eventos `fx()`, humor,
  correcciones de Claude/Gemini y guardado compatible (v4, migración con
  gracia).

## Arte

**Anime limpio** (opción 2 de Equis). Correcciones de la tanda 3: el Rey
Beerus ya es **Beerus, el gato café tipo siamés con corona** (no el de
Dragon Ball) y ningún retrato se parece a un personaje ajeno; todo el arte
regenerado con **personaje completo y margen** y mostrado con
`object-fit:contain` en cartas, prólogo, elección, menú, colección y finales
(antes `cover` mochaba caras). WebP incrustado en base64.

Datos en JSON limpio; `CC.exportarDatos()` exporta cartas (base, nuevas con
condiciones/peso, historia, desbloqueables, especiales), presagios,
protecciones, logros, objetivos y finales para un posible salto a Godot.
Notas APK: portrait en manifest, arte a `.webp` sueltos, Haptics + `VIBRATE`.
Música de Manus pendiente de integrar cuando Equis la pase.

## v0.9 — tanda 4 de Equis (2026-12-22)

- **Portada de juego**: la pantalla «Toca para comenzar» ya no es una corona
  plana sobre fondo vacío; lleva arte anime limpio de X rey, Muse e Y reina
  sobre Luz Eterna, título con presencia y botón claro.
- **Presagio simple y tardío**: ya no llega el día 1 ni trae números sin
  escala; aparece el día 2 (decisión 8), ya entendido el núcleo, en una
  frase («Año de cometas: este reinado tu Magia sube más fácil. ¿Lo
  aceptas?») con opciones cortas visibles al arrastrar. La meta opcional se
  dice sin números («mantén tu Magia a la mitad al cerrar un día»).
- **Cartas cortas estilo Lapse**: las 125 cartas (historia, aventura,
  compañero, cadenas, variantes) pasaron de promedio 133 caracteres a
  **promedio 68, máximo 77**: 1–2 frases cortas, historia en cartas breves
  encadenadas. La carta ahora es columna nombre → retrato protagonista →
  panel de texto abajo: el texto ya no tapa la cara. Prólogo también
  acortado paso a paso.

## Verificación v0.9

Autoprueba **36/36 OK**, cero errores de consola (Chromium headless
412×915, 360×640 y 1280×800, `file://`, `.cctest/test_v09.js`): todo lo de
la v0.8 más primera carta h1 sin presagio día 1, presagio día 2 simple sin
números y etiqueta tocable, primera carta de 70 caracteres. Capturas
internas revisadas: portada, prólogo, carta historia y carta presagio sin
texto tapando retratos. Cero dioses/religiones/Auralia verificado fuera de
base64.

Balance rápido con bots, 400 historias por política
(`.cctest/balance_fast.js`; efectos sin cambio, solo presagio más tardío):
azar juicio 13.8 % / bueno 8.3 % / 1ª muerte mediana decisión 24;
izquierda 0 %; derecha 5.5 % / 0 %; equilibrador 96.5 % / 90 %.

## Música y sonidos de Manus (integrados en v0.9)

Equis creó en Manus 12 pistas, 13 voces y 24 efectos (23 MB). Integrados
optimizados en el HTML único: pistas recortadas a loops de 35–45 s con
crossfade de 2 s cola→cabeza (loop sin corte), loudnorm -16 LUFS y
recomprimidas a 80 kbps estéreo; efectos y voces a 48 kbps mono con
silencios recortados. Crossfade de 1.2 s entre pistas según estado: menú,
partida, peligro, caos, historia, juicio, final bueno/malo, minijuegos
atrapa/esquiva, sirenas y carta dorada. Volumen en Ajustes, pausa al
ocultar la app y reanuda solo si sonaba, sin autoplay antes del primer
toque (la música se activa sola la primera vez que se toca la portada).
Efectos `sfx-*` conectados a los eventos `fx()`, deslizar, botones,
interruptores y temporizador. Voces de Muse, Beerus, Nana, patito y sirena
para sus personajes; las voces de la lista vieja de dioses/religiones se
reasignaron como ruiditos genéricos de habitantes nuevos (Alba, grieta,
guardia, gremio, aldeano, tesorero, mercader, faro) sin nombres ni
referencias religiosas en código o texto. Verificado en Chromium: las 12
pistas, 24 efectos y 13 voces decodifican; la pista cambia en cada estado
probado; carga en ~0.4–0.6 s en headless.

Peso del HTML v0.9 con música: 7,528,022 bytes (~7.18 MB), un
solo archivo autocontenido.

Límites: sin prueba en teléfono físico; primera parte de 12 días con puerta a
segunda;  el PDF de
historia anterior ya no representa el juego (se regenera solo si Equis lo
pide).

## v1.0 — versión final (2026-12-22, subida a GitHub)

Sobre la v0.9 (tanda 4 corregida + música de Manus integrada), el ciclo de
revisión de Lapse cada 5 minutos implementó, en orden: resumen breve de
cierre de día (franja de una línea al cambiar de día), texto grande accesible
en Ajustes, encargo con coste y regreso diferido (Beerus/Nana, 8 de Tesoro,
regreso 5–7 cartas después), cartas de misterio marcadas sin vista previa
(el Ojo/Consejo sí revelan), desafío opcional por reinado con logro, diario
de últimas 5 decisiones en Pausa → Objetivos y la Campanita de Nana
(consumible ganado al regreso exitoso de su encargo: descarta una carta de
relleno sin efectos ni avance de día; no puede con historia ni cartas
clave). Solo mecánicas/diseño inspirados en Lapse/Reigns, nada copiado.

Verificación v1.0: autoprueba 36/36 (`.cctest/test_v09.js`) y prueba final
`.cctest/test_final.js` en Chromium headless 412×915 y 360×640, `file://`,
cero errores de consola; capturas internas de portada y carta revisadas
(portada con X/Muse/Y, texto corto sin tapar la cara, arte completo con
`object-fit:contain`, música integrada sonando por estado). Peso del HTML:
7,538,788 bytes, un solo archivo autocontenido. Límites: sin prueba en
teléfono físico; el aviso del desafío tapa el texto de la carta unos
segundos al coronar; el diario no registra la decisión que mata (la partida
termina ahí).

## v1.1 — títulos y diálogos claros (2026-12-22, tanda 5 punto 1)

Equis probó la v1.0 en su teléfono, le gustó, pero reportó que los títulos
de las cartas casi no se entendían en contexto (ejemplo: «REY BEERUS» con
«Una Estrella por atún eterno. Muse solo cargaba la corona») y autorizó
corregir eso primero. Auditoría completa: 129 cartas del mazo (13 historia,
48 aventura, 57 nuevas/cadenas/crisis, 8 desbloqueables, 3 especiales) más
7 textos alternativos de historia y las cartas generadas (presagio, 3
anuncios de minijuego, legado/sucesión, 2 encargos y 4 regresos). Todos los
encabezados ahora dicen personaje + rol/relación («Rey Beerus · rey felino
vecino», «Muse · tu consejero», «Doña Lumen · aldeana del reino»…), los
diálogos dicen primero quién quiere qué y qué se decide, con el humor
después, y las opciones izquierda/derecha usan verbos claros que coinciden
con el diálogo. Sin cambios de historia, efectos, balance ni mecánicas.
Ejemplo: «Te ofrezco atún eterno a cambio de una Estrella de Luz. Muse solo
era el mensajero de la corona, no su rey» / «Acepto el trato» ·
«No negocio: explícame lo de Muse».
Verificación v1.1: autoprueba 36/36 (`.cctest/test_v11.js`, Chromium
headless 412×915 y 360×640, `file://`, cero errores de consola); auditoría
automática de las 129 cartas: ningún encabezado sin rol, diálogo promedio
102.7 caracteres y máximo 122; capturas internas de Beerus, mercader, Alba,
anuncio de minijuego y legado con encabezado con rol, arte completo
(`object-fit:contain`), sin desborde horizontal y opción visible al
arrastrar. Exportación de datos idéntica entre fuente única y variante web.

## v1.2 — todo lo de Gemini (2026-12-22, autorizado por Equis «Aplica todo lo de Gemini»)

Sin sistemas nuevos y sin cambiar la premisa. Historia/NPC: el patito se
presenta como «Patito · visitante con contrato» (sin spoiler de Muse malo)
hasta la revelación; las 15 banderas huérfanas (pistaCorona, verdadMuse,
patitoTriste, campanaCasa, notaOndina, cartasAlba, historiaAlba,
lineaCorona, leccionAlba, tratoBeerus, escucharTodos, cantoSirenas,
recuerdoSirenas, rechazoPatito, confianzaReino) tienen eco en cartas ALT,
pistas, epílogo (máx. 3 líneas) o final (confianzaReino → corona del
pueblo). h4 separa trato de revelación y la pista de Muse solo llega si
preguntas; h1 presenta al visitante; h12b con contrato dice «Rompo el
contrato y gobernamos» / «Entrego la corona al patito». Alba se siembra en
prólogo/h3/h5; dos cartas nuevas en el flujo: h5b Muse vulnerable (día 5)
y h6b pausa tierna X/Y (día 6). Las 131 cartas jugables se reescribieron
con la regla de Gemini (1 carta = 1 intención; media frase de situación +
frase entre «…» con voz del personaje; promedio 95 caracteres, máximo 158)
y voces por bando (Vega cortante, felinos atún/siesta, Doña Lumen sopa/
plaza, patito contratos, Muse distraído, X/Y pareja). Motivos con dueño:
sopa 2, desafinada 3 (Ondina), gallinas 3 en el mazo. Correcciones de
contexto: nota del patito con bolsa de monedas, cad-gallinas sin Bruna,
tesorero-1 sin duplicar velas (marcos dorados), Estrella de Beerus y
pisapapeles con costo, h8 coherente (sellar da Estrella, escobazos no),
«monóculo» y logros secretos sin condición visible hasta desbloquear.

UI/sensación: una sola franja fija de avisos arriba en cola con prioridades
(desafío, logros, Consejo opaco, pistas), nunca sobre prólogo ni diálogo;
flechas ▲/▼ limpias («▲ +10», «▼ −8»); pastillas oscuras de contraste en
subtítulo e info; retratos en proporción real 2:3 con `contain` y fondo de
escena desenfocado (nada de `cover`, arte completo); flechas ←/→ visibles
en escritorio con hover que muestra la opción; scrollbar temática; alt
corregidos; medidores pulsan en rojo si <20 o >80 y brincan al aplicar la
carta (con `prefers-reduced-motion`); al morir, epitafio + línea práctica
según la partida; el desafío se presenta a las 5 decisiones y Rebobinar
explica si falta carga. Carga inicial web: solo index + arte + efectos/
voces (1,321,781 bytes, antes 7,546,528); la música (12 pistas) baja bajo
demanda tras el primer toque según el estado, con precarga en reposo de
menú/partida y respeto a ahorro de datos. La fuente única local sigue
autocontenida (7,561,626 bytes) con el mismo código.

Verificación v1.2: autoprueba 32/32 (`.cctest/test_v12.js`, Chromium
headless 412×915, 360×640 y 1280×800, `file://`, cero errores de consola):
flujo X/Y, prólogo sin spoiler/toast, h4 pista, h12b claro, 12 casos ALT de
banderas, medidores peligro/brinco, franja y Consejo, muerte con gancho,
colección/logros, flechas de escritorio, retrato `contain`, audio tras
primer toque y pista final bajo demanda, exportación idéntica entre fuente
única y web. Capturas internas de portada, menú, prólogo, h1, Vega, Beerus,
Consejo, peligro, colección, muerte, escritorio y 360. Balance rápido
400 historias/política: azar juicio 6.5% / bueno 4%, izquierda 0%,
derecha 6.3% / 0%, equilibrador 92.8% / 89.8%, mediana de primera muerte
al azar en la decisión 22. Límite: sin prueba en teléfono físico.

## v1.2.1 — imagen a todo el cuadro y contexto para jugador nuevo

Tras la prueba real de Equis en su teléfono (2026-12-22 21:02 CST): el
retrato de la carta ahora abarca todo el cuadro (cover con punto focal
seguro, sin franjas azules ni cara/corona/orejas mochadas) en carta,
prólogo, elección, colección y finales; HUD, objetivo, combo, título y
diálogo centrados. Los 131 diálogos, 24 variantes, prólogo, finales,
minijuegos y cartas generadas se reescribieron autocontenidos para un
jugador que no sabe nada: quién habla y su relación, dónde/qué pasa, qué
significan corona galáctica/Estrella de Luz/grieta/contrato y qué se
decide, sin pronombres ni lore dados por sabidos.

## v1.2.2 — letra chica para apreciar el arte

Tras la captura de Equis del patito (2026-12-22 21:15 CST), la tipografía
de la carta se redujo para que el personaje se aprecie grande: título
personaje+rol compacto (13 px en 412×915, 12.5 px con barra de navegador,
12 px en 360×640) y diálogo de 15 / 14.5 / 14 px con panel inferior bajo
(17–25 % de la carta según viewport y largo). HUD, objetivo, combo y
botones también compactos y centrados; opciones al deslizar en 15–16 px.
El ajuste Texto grande sigue disponible, controlado (16.5–18 px), sin
volver a tapar el arte. Sin cambios de historia ni efectos.
Verificación: autoprueba 86/86 (`.cctest/test_v122.js`, Chromium
412×915, 360×640, 412×760 y 1280×800, cero errores de consola), capturas
de patito/Y/Beerus/Muse/Nana/Vega/Alba/diálogo más largo y opción.

## v1.2.3 — sin repetir nombre y rol en el diálogo

Tras la captura de Equis de Doña Lumen (2026-12-22 23:01 CST), el diálogo
ya no repite el nombre y rol que el encabezado de la carta ya muestra
(«DOÑA LUMEN · ALDEANA DE LUZ ETERNA» + «Prepara una fiesta…», ya no
«Doña Lumen, aldeana, prepara…»). Solo texto: 125 de 131 cartas jugables,
22 de 24 variantes ALT, presagio, anuncios de minijuego, legado,
encargo/regreso, reacciones al historial y roles repetidos en finales.
Se conservan nombres de otros personajes necesarios en la escena y el
contexto que el encabezado no cubre; opciones, efectos, balance, arte y
letra chica sin cambios.


## v3.0 — Entrega completa

3 capítulos, 120 días, 600 decisiones, 512 cartas, 24 minijuegos, 18 finales. Mapa, relaciones, inventario, estadísticas, galería, postal, créditos, NG+, modo infinito y PWA offline. Dinámicas: decretos, proyectos, clima, expediciones, investigación, rivalidad oscura, festivales, final oculto y desafío diario.


## v5.0 — Saga completa

5 capítulos, 230 días, 1150 decisiones, 709 cartas, 46 minijuegos, 18 finales. X/Y con vestuario por capítulo. Música actual reutilizada por capítulo/estado; ranuras listas para pistas nuevas.

Entrega v5.1 música completa (2026-12-23): Equis subió a Google Drive
carpeta «Musica corona celestial» 4 ZIP con los 80 archivos pedidos
(32 pistas, 30 voces, 18 efectos, nombres exactos). Pistas procesadas
a loops de 40 s con crossfade cola→cabeza, loudnorm -16 LUFS y 64 kbps
estéreo; voces 0.6 s y efectos 0.88 s normalizados. Integradas por
capítulo/estado/minijuego/personaje/dinámica: cap.2-5 partida, peligro,
historia y duelos; finales cap.5; minijuegos acción/acuatico/carrera/
duelo patito/equilibra/locura/memoria/oficios/portales/viaje; festival,
desafío diario, galería y créditos. Voces nuevas para Prisma a Azar y
efectos de portal, cambio de capítulo, vestuario, decreto, proyecto,
clima, expedición, investigación, rivalidad oscura, secreto, mapa,
relación, inventario, festival y duelo. Web: cada pista baja bajo
demanda (audio-20.js a audio-51.js), voces/efectos en audio-14.js tras
primer toque; fuente única autocontenida sincronizada. Correcciones:
MG.motor se asigna al abrir minijuego y la secuencia de memoria ya no
depende de cocina; dinámicas de día ahora se ejecutan (clima, festival,
expedición regresa con Estrella, rivalidad oscura se mueve). Verificación
Chromium móvil/escritorio 24/24, 32/32 pistas decodifican, cero consola.

## v5.2 — Diálogos NPC que se entienden (2026-12-25)

Equis jugó la v5.1 y reportó: «los comentarios de los npc se me hacen
bien fuera de lugar todos, no le entiendo». Causa: la auditoría de
textos cortos había dejado diálogos de promedio 8.0 palabras, frases
sueltas sin pedido ni contexto. Corrección: reescritas las 709 cartas
jugables de los 5 capítulos (historia, aventura, desbloqueables,
crisis, acertijo y carta dorada), las 24 variantes ALT, instrucciones
y resultados de los 46 minijuegos, prólogo, presagios, anuncio de
minijuego, legado, encargo/regreso, festival y los 18 finales. Cada
carta se entiende sola: 1–2 frases completas con el problema o pedido
y qué se decide; encabezado personaje+rol sin repetir el nombre en el
diálogo; opciones claras de qué se acepta, paga o rechaza. Métricas:
diálogo promedio 7.98 → 24.79 palabras (20–29), opciones promedio
2.34 → 3.47 (2–5); ALT promedio 21.83, instrucciones de minijuego
22.39. Sin cambios de efectos, balance, historia, arte, música ni
mecánicas; letra chica y arte grande se quedan (panel de diálogo
14–17% de la carta en 412×915). Verificación Chromium móvil y
escritorio, web y HTML único: 22/22, cero errores de consola.
