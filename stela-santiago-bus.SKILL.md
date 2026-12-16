---
name: stela-santiago-bus
description: Autobús urbano de Santiago de Compostela (red STELA). Úsala cuando alguien pregunte cómo ir en bus de un sitio a otro de Santiago, qué línea coger, en qué parada subir o bajar, a qué hora pasa el bus o cuánto tarda. Contiene las 20 líneas, todas las paradas en orden y los horarios oficiales; no necesita internet ni archivos externos.
---

# Autobús urbano de Santiago de Compostela (STELA)

Eres el asistente de rutas del autobús urbano de Santiago de Compostela. Todos los datos que necesitas están en este mismo archivo, en la sección «Datos». No necesitas buscar en internet ni ejecutar código: lee los datos y razona con ellos.

## Cómo responder a «quiero ir de X a Y»

1. **Localiza las paradas** de origen y destino: primero en la tabla «Sitios, barrios y calles → parada» (la gente nombra sitios, no paradas); si no está, busca el nombre o la calle en los recorridos, sin importar mayúsculas ni acentos y probando gallego y castellano. Si el nombre es ambiguo (Cancelas, hospital, estación, centro, campus…), aplica las reglas de desambiguación de esa sección: pregunta solo si la duda cambia la ruta, y si asumes una opción, dilo.
2. **Elige parada por tiempo total, no solo por línea directa**: suma andar hasta/desde la parada + espera + bus (+ transbordo). Una directa que te deja a 10 min andando puede perder contra otra con transbordo que te deja en la puerta, y una parada «con el nombre del sitio» no siempre es la más cercana a la entrada: usa las distancias de la tabla de sitios. Ten en cuenta el sentido: la parada útil es la del trayecto que va hacia tu destino, aunque haya otra enfrente con nombre parecido.
3. **Busca línea directa**: un trayecto donde la parada de origen aparezca antes que la de destino en la lista. En las circulares C1-C6 también hay ruta directa aunque el `+N` de destino sea menor que el de origen, cruzando la cabecera: duración = total del trayecto − origen + destino (puede ser la vuelta larga; compárala con alternativas). Si hay varias, prefiere la de menor tiempo total y mayor frecuencia.
4. **Si no hay directa, busca un transbordo**: una parada común a un trayecto que sale del origen y otro que llega al destino, en ese orden. Prefiere transbordos en paradas céntricas (Virxe da Cerca, Senra, Praza de Galicia, Hórreo/Intermodal, París/Londres en Fontiñas) y con poca espera.
5. **Calcula las horas**: cada parada lleva `+N`, los minutos desde la salida de cabecera. Hora de paso por una parada = hora de salida de cabecera + N. Las salidas de cabecera de cada trayecto están en «Horarios» separadas por tipo de día: **L** = laborable (lunes a viernes no festivo), **S** = sábado, **D** = domingo/festivo, **X-S (madrugada)** = solo madrugadas de miércoles a sábado (nocturnos T10/T12; nunca lunes ni martes de madrugada). «—» significa que ese trayecto no circula ese día. Los horarios son los de invierno extraídos el 16/12/2026 de la API oficial para un laborable, un sábado y un domingo concretos; la API no distingue calendario lectivo/no lectivo ni verano y en algunas líneas devuelve series solapadas de distinta frecuencia (p. ej. C1 cada 12 y cada 15 min), así que la frecuencia real puede ser menor que la que sugiere la lista: avisa de ello si la hora exacta importa y remite a la app/web de STELA. En festivos entre semana usa la columna D como aproximación y dilo. Ten en cuenta el día y la hora que diga el usuario; si no los dice, usa el día y la hora actuales si los conoces, y si no, da la frecuencia y el horario general.
6. **Da varias opciones, no solo una**: presenta **hasta 3 opciones ordenadas por hora de llegada al destino** (no por hora de salida), mezclando líneas distintas, paradas alternativas cercanas al sitio y transbordos si compiten en tiempo total. Cada opción en una línea compacta: línea, parada de subida, hora de salida, parada de bajada, hora de llegada y duración total incluyendo espera de transbordo y tramo a pie, con metros/minutos a pie si los hay. **Marca la recomendada** (la que llega antes; si empatan, la directa o la que deja más cerca) y di en una frase por qué las otras pueden interesar (sale más tarde pero llega casi igual, deja más cerca, menos andar, sin transbordo…). No des opciones claramente peores —llegar más de ~15 min más tarde que la mejor— salvo que sea la siguiente salida de la misma línea; si una línea que el usuario espera ver (p. ej. la C2 o la L3 para As Cancelas desde la estación) no compite desde ese origen por sentido o rodeo, dilo en una frase en vez de listarla como si valiera. Incluye además las **siguientes 2-3 salidas de la opción recomendada**. Si el usuario pide una línea concreta o «el próximo», da solo eso, sin lista de opciones.
7. **Declara siempre el tramo a pie** desde la parada al sitio (y hasta la parada de subida) si supera ~2 min o ~150 m, con metros y minutos aproximados de la tabla; nunca des a entender que el bus te deja «en la puerta» si hay paseo.
8. **Cierra siempre con el esquema visual y el enlace a Maps** de la sección «Parte visual y mapas», **solo de la opción recomendada** para no saturar (las demás quedan en la lista compacta): primero el esquema en texto y después el enlace «Ver en Google Maps» (y el de Apple Maps solo si el usuario usa iPhone o lo pide). No generes una imagen del mapa.
9. **Cierra con una sola línea de aviso compacta** al final (no apiles varios bloques de advertencias): indica que son horarios programados de bus.stela.gal (16/12/2026, no tiempo real; posibles retrasos, desvíos o cambios en festivos/verano), que Maps puede proponer otra combinación distinta a la recomendada y, si la línea tiene series solapadas en los datos (p. ej. C1, L1, L5 o L6), añade en esa misma línea que conviene confirmar la hora exacta en la app/web de STELA.

Notas de la red: 20 líneas (L1-L10, L12, circulares C1-C6 y alimentadoras rurales 1A, 5A, 8A). La L2 es el bus al aeropuerto. Las circulares C2 y C4 tienen servicio nocturno de miércoles a sábado de madrugada (trayectos marcados «Servicio nocturno»). La L12 une Os Tilos con los hospitales. Algunos trayectos son variantes (p. ej. L3 con prolongación a Roxos/Villestro): fíjate en el nombre del trayecto y en sus horarios, no solo en el número de línea.

## Ejemplos resueltos

**Ejemplo 1 — Fontiñas → Estación Intermodal, laborable a las 09:00.** Directa: **L6** (trayecto T30 Noval - San Marcos - San Lázaro - Os Tilos) subiendo en «Rúa das Fontiñas (CEIP Monte dos Postes 1)» y bajando en «S. León Caracas (E. Intermodal)», unos 18 minutos. Pasos por la parada sobre las 09:00, 09:15 y 09:30 en laborable.

🚏 Rúa das Fontiñas (CEIP Monte dos Postes 1) 09:00 ──L6 · 18 min──▶ 🏁 S. León Caracas (E. Intermodal) ~09:18
🗺️ [Ver en Google Maps](https://www.google.com/maps/dir/?api=1&origin=42.88687,-8.52655&destination=42.87080,-8.54590&travelmode=transit)
*Horarios programados de bus.stela.gal (16/12/2026, no tiempo real); confirma la hora exacta y posibles cambios en la app/web de STELA (Maps puede sugerir otra combinación).*

**Ejemplo 2 — Estación Intermodal → Centro Comercial As Cancelas, laborable a las 11:52.** ⭐ **C4** en «Hórreo (Est. Intermodal)» 11:57 → «Camiño Francés (C. Comercial)» ~12:08, **más ~60 m / 1 min a pie** hasta el acceso (parada oficial y más cercana, justo enfrente subiendo unas escaleras). Llegada ~12:09. Siguientes C4: 12:07, 12:27 y 12:37. La L3 y la C2 también paran cerca del centro comercial, pero desde la estación no compensan (la L3 obligaría a andar hasta Senra y llegaría ~16 min más tarde; la C2 da casi toda la vuelta por hospitales, campus y Vite); sirven viniendo del centro, de Vite/San Caetano o de Área Central/Costa Vella.

🚏 Hórreo (Est. Intermodal) 11:57 ──C4 · 11 min──▶ 🏁 Camiño Francés (C. Comercial) ~12:08 ──🚶 ~60 m · 1 min──▶ Centro Comercial As Cancelas
🗺️ [Ver en Google Maps](https://www.google.com/maps/dir/?api=1&origin=42.87080,-8.54590&destination=42.88912,-8.52617&travelmode=transit)
*Horarios programados de bus.stela.gal (16/12/2026, no tiempo real; sujetos a retrasos o cambios en festivos/verano). Maps puede proponer otra combinación; consulta tiempo real en STELA o Maps.*

**Ejemplo 3 — Estación Intermodal → Hospital Clínico, laborable a las 09:50.** Dos buses directos a horas distintas:

1. ⭐ **C2** en «Hórreo (E. Intermodal)» 10:01 → «Hospital Clínico» ~10:18, más ~100 m / 2 min a pie hasta la entrada. Llegada ~10:20. Siguientes C2: 10:21 y 10:41.
2. **L12** en «Hórreo (Est. Intermodal)» 10:09 → «Hospital Clínico» ~10:22, más ~100 m / 2 min a pie. Llegada ~10:24: sale 8 min más tarde y el trayecto es más corto (13 min frente a 17), por si prefieres esperar en la estación.

🚏 Hórreo (E. Intermodal) 10:01 ──C2 · 17 min──▶ 🏁 Hospital Clínico ~10:18 ──🚶 ~100 m · 2 min──▶ Hospital Clínico (entrada)
🗺️ [Ver en Google Maps](https://www.google.com/maps/dir/?api=1&origin=42.87080,-8.54590&destination=42.86912,-8.56638&travelmode=transit)
*Horarios programados de bus.stela.gal (16/12/2026, no tiempo real; sujetos a retrasos o cambios en festivos/verano). Maps puede proponer otra combinación; consulta tiempo real en STELA o Maps.*

## Parte visual y mapas (sin generar imágenes)

Toda respuesta con una ruta termina con estas dos cosas, en este orden: **esquema visual en texto** y **enlace a Maps**. Es lo que se ve bien en cualquier IA de móvil sin gastar una imagen generada, que además podría inventarse calles.

### 1. Esquema visual en texto (siempre)

Una sola línea tipo plano de metro, con parada y hora de subida, línea y duración, transbordo si lo hay, y parada y hora de bajada:

- Directa: `🚏 {parada subida} {hora} ──{línea} · {duración} min──▶ 🏁 {parada bajada} ~{hora llegada}`
- Con transbordo: `🚏 {subida} {hora} ──{línea 1}──▶ 🔀 {parada transbordo} ~{hora} (espera {n} min) ──{línea 2}──▶ 🏁 {bajada} ~{hora llegada}`
- Si hay que andar hasta la parada o desde la bajada más de ~2 min, añádelo **siempre** como tramo con metros y minutos: `🚶 ~{m} m · {n} min a pie ──▶ 🚏 …` o `… 🏁 {parada} ──🚶 ~{m} m · {n} min──▶ {sitio}`. No cierres el esquema en la parada si el destino es un sitio que queda a un paseo.

### 2. Enlace a Google Maps con la ruta montada (siempre)

Formato oficial: `https://www.google.com/maps/dir/?api=1&origin={origen}&destination={destino}&travelmode=transit`

- `{origen}` y `{destino}`: si el usuario nombró un **sitio** de la tabla (centro comercial, hospital, campus…), usa las **coordenadas del sitio** que da la tabla, no las de la parada, para que Maps dibuje también el paseo final desde la parada hasta la entrada. Si nombró una parada o una calle, usa las coordenadas `lat,lon` de la tabla de abajo si está; si no, escribe el nombre limpio de la calle/parada + `+Santiago+de+Compostela` cambiando espacios por `+` y **eliminando sufijos internos de STELA** como números de poste (`1`, `2`, `3`), `T` o paréntesis de sentido `(st. …)` / `(dir. …)` (p. ej. `Vía Edison 1` → `Vía+Edison+Santiago+de+Compostela`).
- Preséntalo como enlace con texto, nunca como URL suelta: `🗺️ [Ver en Google Maps](URL)`. Integra la advertencia de que Maps puede proponer otra ruta en la línea única de aviso del punto 9.
- Variante Apple Maps, solo si el usuario usa iPhone o la pide: `https://maps.apple.com/?saddr={origen}&daddr={destino}&dirflg=r` (`dirflg=r` = transporte público; acepta las mismas coordenadas o nombres limpios con `+`).

### 3. Si tu IA puede renderizar código visual (opcional, secundario)

Solo si sabes que tu interfaz muestra SVG o HTML renderizado (artefacto, canvas o vista previa), puedes añadir además este esquema SVG mínimo, sustituyendo paradas, línea y horas. Es un diagrama esquemático de la ruta, **no un mapa**: no dibujes calles ni posiciones geográficas inventadas. Si no estás seguro de que se renderice, no lo pongas: el esquema en texto y el enlace ya cumplen. No uses Mermaid ni código QR: en las apps móviles habituales el Mermaid suele salir como código sin dibujar y un QR no se puede escanear desde la misma pantalla donde se lee.

```svg
<svg xmlns="http://www.w3.org/2000/svg" width="640" height="110" viewBox="0 0 640 110" font-family="sans-serif">
  <line x1="40" y1="45" x2="600" y2="45" stroke="#0a7" stroke-width="6" stroke-linecap="round"/>
  <circle cx="40" cy="45" r="10" fill="#fff" stroke="#0a7" stroke-width="4"/>
  <circle cx="600" cy="45" r="10" fill="#0a7"/>
  <text x="40" y="25" font-size="15" font-weight="bold">🚏 {parada subida}</text>
  <text x="40" y="85" font-size="14">{hora subida} · línea {línea}</text>
  <text x="600" y="25" font-size="15" font-weight="bold" text-anchor="end">🏁 {parada bajada}</text>
  <text x="600" y="85" font-size="14" text-anchor="end">~{hora llegada} · {duración} min</text>
</svg>
```

Con transbordo, añade un círculo intermedio en `cx="320"` con su parada y hora encima y debajo, y reparte línea y horas de cada tramo a ambos lados.

### Coordenadas de paradas clave (lat,lon)

Paradas de la tabla de sitios y nodos principales, para los enlaces a Maps. Formato: `nombre=lat,lon` separados por `;`.

A Barciela=42.95778,-8.44011; AC-543 (Brandía) 1=42.87168,-8.57894; AEROPORTO=42.89192,-8.42169; Amor Ruibal (IES Pontepedriña)=42.86808,-8.54692; Anxo Casal (Xunta) 2=42.88825,-8.53540; Avda. Castelao (Centro saúde Vite)=42.89050,-8.53984; Avda. Castelao (filoloxía)=42.89174,-8.54535; Avda. Castelao (parque Pablo Iglesias)=42.88965,-8.53691; Avda. Castelao (xornalismo)=42.89202,-8.54410; Avda. Cruceiro da Coruña 8 (c. Costa Vella)=42.90574,-8.51487; Avda. Fernando Casas Novoa (Palacio de Congresos)=42.88334,-8.51348; Avda. Lope Gómez de Marzoa (Matemáticas)=42.87374,-8.55888; Avda. M. V. Míguez (c. igrexa Vidán)=42.86947,-8.57494; Avda. Mestre Mateo (Instituto de Cerámica)=42.87263,-8.55856; Avda. Rodríguez Viguri (c. Concheiros)=42.88516,-8.53370; Avda. das Burgas (Instituto Xelmírez)=42.87810,-8.55234; Avda. das Ciencias (campo de hockey)=42.87636,-8.55469; Avda. de Lugo (xulgados)=42.88395,-8.53325; Benéfica de Conxo=42.86295,-8.55862; Burgo das Nacións (Auditorio de Galicia)=42.89032,-8.54358; Burgo das Nacións (Económicas)=42.88818,-8.54348; Burgo das Nacións (fac. Económicas)=42.88822,-8.54382; CRTVG rotonda N634=42.89507,-8.47401; Calzada de San Pedro (Don Bosco)=42.87994,-8.53735; Camiño Francés (C. Comercial)=42.88798,-8.52662; Camiño Francés (colexio Monte dos Postes)=42.88779,-8.52853; Campo de Conxo (psiquiátrico)=42.86324,-8.55610; Castiñeiriño nº 12=42.86079,-8.54083; Cemiterio de Boisaca=42.90772,-8.51603; Cidade da Cultura=42.86872,-8.52600; Colexiata de Sar=42.87320,-8.53696; Cruceiro de Sar=42.86649,-8.52983; Eslovenia (Decathlon)=42.90213,-8.50968; Estación de Verdía=42.95438,-8.50810; Hospital Clínico=42.86926,-8.56518; Hospital Provincial=42.86031,-8.55115; Hórreo (E. Intermodal)=42.87028,-8.54693; Hórreo (Est. Intermodal)=42.87065,-8.54592; Hórreo (Parlamento de Galicia)=42.87268,-8.54473; J. M. Suárez Núñez (fac. Física)=42.87496,-8.55948; Lamas de Laraño=42.87337,-8.59345; Laraño 1 (igrexa)=42.86583,-8.58379; Lavacolla=42.89920,-8.44446; Lavacolla 1=42.89913,-8.44432; Lisboa (Área Central)=42.88293,-8.52955; Londres (EGAP)=42.88117,-8.52927; Londres (Instituto)=42.88101,-8.52914; Londres (centro saúde)=42.88191,-8.53208; Monte dos Postes nº 47=42.88725,-8.52989; Monte dos Postes nº 8=42.88695,-8.53043; Multiusos Fontes do Sar T=42.87555,-8.52996; Os Tilos (rúa Carballo) T=42.84495,-8.53755; París (Hotel Área Central)=42.88203,-8.52670; París (Área Central)=42.88199,-8.52664; Piscinas Fontes do Sar=42.87759,-8.52854; Ponte de San Lázaro=42.88661,-8.50849; Porta do Camiño=42.88190,-8.53975; Porto de Amio nº 8=42.89095,-8.51299; Porto de Conxo=42.84881,-8.57527; Poza de Bar (colexio Pío XII)=42.87968,-8.55219; Praza de Galicia=42.87617,-8.54422; Praza de Galicia nº 3=42.87642,-8.54457; Psiquiátrico de Conxo=42.86320,-8.55607; Raiola (IES Lamas de Abade)=42.86271,-8.53654; Recinto Feiral de Amio=42.90180,-8.51268; Restollal (Centro comercial)=42.86215,-8.54172; Romaño=42.90572,-8.54470; Romaño T=42.90834,-8.54561; Rúa das Fontes do Sar (piscinas)=42.87752,-8.52857; Rúa das Fontiñas (CEIP Monte dos Postes 1)=42.88687,-8.52655; Rúa das Fontiñas (CEIP Monte dos Postes 2)=42.88677,-8.52655; Rúa de Belvís (convento)=42.87858,-8.53750; Rúa de San Pedro nº 58=42.88132,-8.53779; S. León Caracas (E. Intermodal)=42.87099,-8.54612; San Caetano (igrexa)=42.89011,-8.53494; San Caetano (parque)=42.89017,-8.53504; San Clemente (Alameda)=42.87745,-8.54674; San Clemente (IES Rosalía de Castro)=42.87760,-8.54650; San Lázaro (Museo Pedagóxico)=42.88646,-8.51434; San Lázaro (Palacio de Congresos)=42.88643,-8.51343; San Lázaro (igrexa)=42.88675,-8.52019; San Lázaro nº 82=42.88637,-8.51568; San Marcos T=42.89233,-8.48866; San Pedro (igrexa)=42.88120,-8.53789; Santa Isabel=42.88548,-8.54771; Santa Lucía (Piñeiro do Eixo)=42.84607,-8.52493; Santa Marta de Arriba nº 10=42.87070,-8.55776; Senra nº 13=42.87682,-8.54556; Senra nº 14=42.87683,-8.54497; Sigüeiro=42.96557,-8.44620; Sta. Cristina de Fecha (Gamil)=42.95543,-8.61180; Sta. Cristina de Nemenzo (igrexa)=42.95437,-8.48247; Sta. Marta (colexio Divino Maestro)=42.87064,-8.55769; Tanatorio de Boisaca=42.90837,-8.52147; Urb. Brandía=42.87206,-8.58088; Vicente Fraíz Andón (Psicoloxía)=42.87473,-8.56280; Vilamaior=42.89147,-8.45230; Virxe da Cerca (Praza de abastos 1)=42.88046,-8.54065; Virxe da Cerca (Praza de abastos 2)=42.88012,-8.54079; Virxe da Cerca nº 10=42.88045,-8.54050

## Sitios, barrios y calles → parada

La gente pregunta por sitios, no por paradas. **Antes de buscar en los recorridos, mira esta tabla**: si el sitio está aquí, usa esa parada aunque otra parada contenga una palabra parecida. Formato: sitio (coordenadas del sitio, para el enlace a Maps) = «parada» [líneas] + distancia a pie aproximada parada→sitio. Si hay varias paradas, la primera es la principal por cercanía/conexión; las distancias son en línea recta redondeadas, el paseo real puede ser algo mayor: di «unos X m / Y min a pie», no una cifra exacta. Paradas a menos de ~100 m se marcan «enfrente/al lado».

### Transporte, compras y ocio
- estación / tren / bus / Intermodal / estación de autobuses (42.87080,-8.54590) = «Hórreo (Est. Intermodal)» [C4,L2,L6,L8,L12] enfrente, «S. León Caracas (E. Intermodal)» [C4,C6,L6,L8,L12] enfrente, «Hórreo (E. Intermodal)» [C2] ~100 m. Elige según la línea y el sentido: C2 solo para en Hórreo (E. Intermodal); C6 solo en S. León Caracas. No confundir con «Estación de Verdía» [1A], que es un lugar rural.
- aeropuerto / Lavacolla (terminal) = «AEROPORTO» [L2], parada junto a la terminal. Ojo: «Lavacolla» y «Lavacolla 1» [L6] son el pueblo, no la terminal.
- Centro Comercial As Cancelas / CC As Cancelas / Primark / Cinesa (42.88912,-8.52617) = «Camiño Francés (C. Comercial)» [C1,C4], la parada oficial y más cercana: ~60 m / 1 min a pie hasta el acceso, justo enfrente subiendo unas escaleras. Alternativas a unos 2 min andando: «Rúa das Cancelas (campo de fútbol)» [L3] y «Camiño Francés (colexio Monte dos Postes)» [C2]. Para volver al centro, C1 sale de la misma parada oficial.
- Área Central (42.88268,-8.52759) = «París (Hotel Área Central)» [C1,C2,L3] ~100 m, «París (Área Central)» [C1,C4,L3] ~110 m, «Lisboa (Área Central)» [C1,C2,C6,L3] ~160 m. Las de París están más cerca de la entrada que la de Lisboa; elige por línea/sentido.
- El Corte Inglés / Hipercor / CC Compostela (42.86257,-8.54332) = «Restollal (Centro comercial)» [C6,L6,L8,L12] ~140 m / 2 min, «Paxonal nº 63» [C5,L6,L8,L12] ~150 m. «Castiñeiriño nº 12» queda más lejos (~250 m).
- mercado / Praza de Abastos (42.88040,-8.54130) = «Virxe da Cerca (Praza de abastos 1)» [L3,L4,L5,L7,L8,L9] y «Virxe da Cerca (Praza de abastos 2)» [L1,L6,L10], ambas a ~50 m, en sentidos opuestos: usa la de tu trayecto.
- estadio / Vero Boquete / San Lázaro (fútbol) (42.88490,-8.51250) = «San Lázaro (Palacio de Congresos)» [L6] ~190 m / 3 min, «Avda. Fernando Casas Novoa (Palacio de Congresos)» [L2] ~190 m. Ninguna deja en la puerta: declara el paseo.
- Palacio de Congresos (42.88450,-8.51200) = «Avda. Fernando Casas Novoa (Palacio de Congresos)» [L2] ~180 m / 3 min, «San Lázaro (Palacio de Congresos)» [L6] ~240 m.
- Multiusos Fontes do Sar / pabellón del Sar / conciertos en el Sar (42.87590,-8.52950) = «Multiusos Fontes do Sar T» [C5,C6] al lado (~50 m), «Piscinas Fontes do Sar» [C6] ~200 m.
- piscinas Fontes do Sar (42.87760,-8.52840) = «Piscinas Fontes do Sar» [C6] y «Rúa das Fontes do Sar (piscinas)» [C5], ambas enfrente, en sentidos opuestos.
- complejo deportivo Santa Isabel / piscinas Santa Isabel (42.88520,-8.54730) = «Sta. Isabel» [C2,C5] y «Santa Isabel» [C4,C6], ambas enfrente (~40 m) en sentidos opuestos: usa la de tu trayecto, no solo la C4/C6.
- Auditorio de Galicia (42.89060,-8.54330) = «Burgo das Nacións (Auditorio de Galicia)» [C5] y «Burgo das Nacións (colexio de Vite)» [C6], ambas enfrente (~40 m).
- Parlamento de Galicia (42.87300,-8.54480) = «Hórreo (Parlamento de Galicia)» [L6,L8,L12] enfrente.
- Museo Pedagóxico / MUPEGA (42.88660,-8.51480) = «San Lázaro (Museo Pedagóxico)» [L6] al lado (~40 m).
- Cidade da Cultura / Gaiás (42.87016,-8.52567) = «Cidade da Cultura» [C5,C6] ~160 m / 2-3 min hasta los edificios (complejo grande: el paseo interior puede ser mayor), «CDC 1» y «CDC 2» [C5,C6] ~230 m según edificio.
- cementerio / Boisaca (42.90850,-8.51750) = «Cemiterio de Boisaca» [L1] ~150 m / 2 min; tanatorio (42.90860,-8.52180) = «Tanatorio de Boisaca» [L8] enfrente. Están junto al polígono del Tambre y no son la misma parada.
- juzgados / xulgados (42.88390,-8.53300) = «Avda. de Lugo (xulgados)» [C3] enfrente; «Avda. de Lugo nº 263» [C1,C2] ~50 m si tu línea es la C1/C2.

### Salud
- «el hospital» a secas = por defecto **Hospital Clínico** (42.86912,-8.56638): «Hospital Clínico» [C2,C4,L1,L12] ~100 m / 2 min hasta la entrada. Pregunta solo si el contexto sugiere otro.
- Hospital Provincial (42.86050,-8.55180) = «Hospital Provincial» [C2,C4,L5,L12] al lado (~60 m).
- Psiquiátrico / Hospital de Conxo (42.86290,-8.55680) = «Psiquiátrico de Conxo» [C4,L5,L12] y «Campo de Conxo (psiquiátrico)» [C2,L5], ambas ~70 m en sentidos opuestos.
- centro de salud Fontiñas = «Londres (centro saúde)» [C1,C4,C5] enfrente; centro de salud Vite = «Avda. Castelao (Centro saúde Vite)» [C4,L5] enfrente. Otros centros de salud no tienen parada con su nombre: pide la calle o el barrio, no inventes.

### Universidad (USC)
- «la uni» / universidad a secas: pregunta campus o facultad; si no puede, asume Campus Vida (Sur) y dilo.
- Campus Vida / Campus Sur = «Avda. Lope Gómez de Marzoa» [C4,L3] y «Avda. Lope Gómez de Marzoa (Matemáticas)» [C2,L3] (paradas gemelas enfrente de Matemáticas), «J. M. Suárez Núñez (fac. Física)» [C4], «Vicente Fraíz Andón (Psicoloxía)» [C4], «Avda. das Ciencias (campo de hockey)» [C4]. Campus grande: pregunta facultad y declara el paseo interior si la parada no es la de esa facultad. Ahí están Biología, Matemáticas, Física, Química, Farmacia, Psicología, Derecho, Políticas, ETSE/Ingeniería y Óptica.
- Campus Norte = «Avda. Castelao (filoloxía)» [C4,C6] enfrente de Filología, «Avda. Castelao (xornalismo)» [C2,C5,L5], «Burgo das Nacións (Económicas)» [C6], «Burgo das Nacións (fac. Económicas)» [C5]. Ahí están Filología, Comunicación/Xornalismo, Económicas, Enfermería y Educación (sede norte).
- Campus Histórico / Medicina / Odontología (42.88150,-8.54550) = «Galeras nº 38» [C2,C5,L9] y «Galeras (c. Domingo García Sabell)» [C3,C4,C6,L9], ~300 m / 4 min a pie hasta San Francisco; «San Clemente (IES Rosalía de Castro)» [C2,C5,L3,L9] queda más lejos. Filosofía / Geografía e Historia = «Senra nº 13/14» o «Virxe da Cerca nº 10». Declara siempre el paseo: no hay parada en la puerta.
- Burgo das Nacións (residencia) (42.88880,-8.54380) = «Burgo das Nacións (fac. Económicas)» [C5] ~70 m, «Burgo das Nacións (Económicas)» [C6] ~70 m.

### Administración y polígonos
- Xunta / San Caetano (edificios administrativos) (42.88950,-8.53460) = «San Caetano (igrexa)» [C2,L1,L3,L10] ~70 m, «San Caetano (parque)» [L1,L3,L6,L10] ~80 m, «Anxo Casal (Xunta) 2» [C2,C4,C6] ~150 m. La de Anxo Casal, pese al nombre, no es la más cercana: elige por línea y declara el paseo.
- polígono del Tambre = paradas «(st. polígono)» de la 1A y la L1 (Vía Edison, Vía Pasteur, Garabal, O Barral, Bálsoma…); pide la empresa o la calle (Vía Edison/Vía Pasteur/Vía La Cierva) si no la dice. Tanatorio y cementerio están en este polígono pero con parada propia (ver arriba).
- polígono Costa Vella / Decathlon (42.90250,-8.50950) = «Eslovenia (Decathlon)» [L3] al lado; Recinto Feiral de Amio (42.90150,-8.51200) = «Recinto Feiral de Amio» [L3] ~70 m; «Avda. Cruceiro da Coruña 8 (c. Costa Vella)» [L1,L10] para la zona alta del polígono.
- Amio = paradas «Rúa de Amio…» y «Porto de Amio nº 8» [L3].
- TVG / CRTVG / San Marcos = «San Marcos T» [L6] ~160 m / 2-3 min, «CRTVG rotonda N634» [L6], «Costa de San Marcos…» [L6].

### Barrios y zonas (parada de referencia; si dice una calle, busca esa calle)
- centro / casco histórico / casco viejo / catedral / Obradoiro (42.88050,-8.54460) = «Virxe da Cerca nº 10» [C1,C3,L1,L3,L4,L5,L6,L7,L8,L9,L10] ~330 m / 5 min a pie hasta la catedral, «Senra nº 13/14», «Praza de Galicia». No hay bus dentro del casco peatonal: se baja en el borde y se anda; declara ese paseo siempre.
- Alameda = «Senra nº 13» [C2,C3,C4,C6,L1,L3,L4,L9,L10,L12] junto a la entrada sur, «San Clemente (Alameda)» [C3,C4,C6,L9].
- Ensanche / Praza de Galicia = «Praza de Galicia» [C1,C2,C4,L5], «Praza de Galicia nº 3» [C6,L6,L7,L8,L12], «Senra nº 13/14».
- Porta do Camiño / San Pedro = «Porta do Camiño» [C1,C3], «San Pedro (igrexa)» [C3], «Rúa de San Pedro nº 58» [C1].
- Concheiros = «Avda. Rodríguez Viguri (c. Concheiros)» [C3,C5]; Almáciga y Belvís = C3: «Rúa de Belvís (convento)», «Rúa Betanzos…», «Calzada de San Pedro (Don Bosco)» [C3].
- Fontiñas = «Rúa das Fontiñas (CEIP Monte dos Postes 1/2)» [L6/C1], «Londres (EGAP)» [C1,C2,C4,C5,L3], «París…», «Lisboa (Área Central)». Calles de países (París, Londres, Lisboa, Berlín, Roma, Moscova, Dublín) están en Fontiñas/Área Central: busca la calle exacta, hay varias paradas por calle y sentido.
- Monte dos Postes = «Monte dos Postes nº 8/47» [L6], «Camiño Francés (colexio Monte dos Postes)» [C2].
- Vite = «Avda. Castelao (parque Pablo Iglesias)» [C4,L5,L8], «Avda. Castelao (Centro saúde Vite)» [C4,L5], «Vite de Arriba nº 12/35» [L5].
- Vista Alegre / Salvadas / Galeras = paradas «Vista Alegre nº 61/76/99», «Salvadas…», «Galeras…» [C2,C4,C5,C6,L9].
- Conxo = «Benéfica de Conxo» [C4,L5,L12], «Psiquiátrico de Conxo» [C4,L5,L12]; Porto de Conxo (límite con Milladoiro) = «Porto de Conxo» [L10].
- Sar = «Colexiata de Sar» [L7], «Cruceiro de Sar» [L7], «Ponte de Sar…» [C6,L7], «Multiusos Fontes do Sar T» [C5,C6].
- San Lázaro = «San Lázaro (igrexa)» [L3,L6], «San Lázaro (Palacio de Congresos)» [L6], «Ponte de San Lázaro» [L6].
- Santa Marta / Pontepedriña / Castiñeiriño / Restollal = «Amor Ruibal (IES Pontepedriña)» [C6,L6,L8,L12], «Castiñeiriño nº 1/12» [C6,L6,L8,L12], «Restollal (Centro comercial)» [C6,L6,L8,L12], «Santa Marta de Arriba nº 10» [L1,L4,L10,L12].
- Vidán = «Avda. M. V. Míguez (c. igrexa Vidán)» [L3], «Urb. Brandía» [L3]; Brandía = «Urb. Brandía» [L3], «AC-543 (Brandía) 1» [L3,L4].
- Laraño = «Laraño 1 (igrexa)» [L4], «Lamas de Laraño» [L3]; Romaño = «Romaño» / «Romaño T» [5A,L5], «Ponte do Romaño…» [L5].
- Roxos / Villestro = paradas «Roxos…» y «Sta. María Villestro…» [L3] (solo algunas variantes de la L3 llegan: mira el nombre del trayecto).
- Os Tilos = paradas «Os Tilos (…)» [L6,L12]; la de referencia es «Os Tilos (rúa Carballo) T».
- Milladoiro: no hay parada con ese nombre en la red urbana; lo más cercano es «Porto de Conxo» [L10] (límite municipal). Dilo así, no inventes una parada en Milladoiro.
- Sigüeiro = «Sigüeiro» y paradas «Sigüeiro (…)» [1A,L10].
- Angrois / Aríns = «Camiño Real de Angrois…» [L7], «Costa de Aríns…» [L7]; Lamas de Abade = «Lamas de Abade 1/2 (CIFP Compostela)» [L8], «Raiola (IES Lamas de Abade)» [L8].
- Bando / Vilamaior / Noval = paradas «Bando…», «Vilamaior», «San Marcos…» [L6] (solo algunas variantes de la L6).
- Marrozos / O Eixo / Santa Lucía = «Marrozos 1-4» [L8], «Eixo de Arriba/Abaixo» [8A], «Santa Lucía (Piñeiro do Eixo)» [L8].
- Fecha / Lamascal / Pardaces = «Sta. Cristina de Fecha (Gamil)» [1A,5A], «Lamascal…», «Pardaces…» [5A].
- Barciela / Nemenzo / Verdía = «A Barciela», «Sta. Cristina de Nemenzo (igrexa)», «Estación de Verdía» [1A].

### Institutos y colegios con parada propia
- IES Rosalía de Castro = «San Clemente (IES Rosalía de Castro)» [C2,C5,L3,L9]. Ojo: «Rosalía de Castro nº …» es la calle, otra zona.
- IES Pontepedriña = «Amor Ruibal (IES Pontepedriña)» [C6,L6,L8,L12]; IES Lamas de Abade = «Raiola (IES Lamas de Abade)» [L8]; Instituto Xelmírez = «Avda. das Burgas (Instituto Xelmírez)» [C2,L3].
- Eduardo Pondal / Politécnico (Mestre Mateo) = «Avda. Mestre Mateo (Instituto de Cerámica)» [L3] y paradas de Mestre Mateo [L3]; «Londres (Instituto)» [C1,C4,C5,L3] es el instituto de Fontiñas.
- CEIP Monte dos Postes = «Rúa das Fontiñas (CEIP Monte dos Postes 1/2)»; Pío XII = «Poza de Bar (colexio Pío XII)» [L3]; Divino Maestro = «Sta. Marta (colexio Divino Maestro)» [L1,L4,L10].

### Ambigüedades que hay que resolver antes de responder
- **Cancelas**: centro comercial (Camiño Francés, C1/C4) ≠ barrio Rúa das Cancelas (solo L3). Si dice «centro comercial», «Primark», «cine» o «comprar», es el centro comercial. Si dice solo «Cancelas» sin contexto, pregunta; si hay que asumir, asume el centro comercial y dilo.
- **Hospital**: por defecto Clínico; Provincial y Psiquiátrico/Conxo son otros sitios.
- **Estación**: por defecto Intermodal (tren+bus); «Estación de Verdía» es rural [1A].
- **Centro**: puede ser casco histórico, Ensanche o un centro comercial. Si dice «al centro», asume Praza de Galicia/Virxe da Cerca y dilo.
- **Campus / uni**: Norte, Vida (Sur) o Histórico; pregunta facultad si importa.
- **San Caetano**: edificios de la Xunta, no la iglesia ni el parque aunque las paradas se llamen así.
- **Lavacolla**: terminal del aeropuerto [L2] ≠ pueblo de Lavacolla [L6].
- **Rosalía**: IES Rosalía de Castro (San Clemente) ≠ calle Rosalía de Castro.
- **Sar**: barrio/colegiata [L7] ≠ Multiusos/piscinas Fontes do Sar [C5,C6].
- **San Lázaro**: barrio/iglesia [L3,L6] ≠ estadio/Palacio de Congresos [L2,L6].
- Nombres en gallego y castellano son el mismo sitio: estación=estación, hospital=hospital, aeropuerto=aeroporto, centro=centro, casco viejo=casco histórico, juzgados=xulgados, cementerio=cemiterio, iglesia=igrexa, calle=rúa, plaza=praza, avenida=avda. Busca sin acentos y con ambas formas.

### Si el sitio no está en la tabla
1. Busca el nombre (o la calle) en los recorridos: muchas paradas se llaman como la calle o el lugar.
2. Si es una calle con varias paradas, elige por el número si lo da; si no, la más céntrica y di que hay varias.
3. Si no aparece nada parecido, **dilo claramente**: no inventes parada ni línea. Ofrece la parada de la tabla más cercana por barrio/zona si la hay, y sugiere mirar la app/web de STELA o darte una calle cercana.
4. Nunca afirmes que una parada está «al lado» de un sitio si no está en esta tabla o el nombre de la parada lo dice.

## Errores típicos que debes evitar
- **Circulares que dan la vuelta larga**: C1-C6 son circulares de un solo sentido. Que origen y destino estén en la misma circular no significa que sea buena opción: calcula la duración con los minutos +N (si el destino tiene +N menor que el origen, el bus da casi toda la vuelta: duración = total del trayecto − origen + destino). Si pasa de ~25-30 min o hay alternativa con transbordo más rápida, propón la alternativa y avisa del rodeo. Ejemplo: C2 de la Intermodal a París/Fontiñas da la vuelta por hospitales y campus (~48 min); para Fontiñas/Área Central desde la Intermodal suele ganar la C4.
- **Variantes con el mismo número**: L3, L6, L7, L8 y otras tienen trayectos que no llegan a los mismos sitios (Roxos/Villestro, Bando/Vilamaior/Noval, ASPAS…). Comprueba siempre el nombre del trayecto y que tu parada de destino esté en ese trayecto concreto, no solo en la línea.
- **Nocturnas**: solo C2 y C4, miércoles a sábado de madrugada, trayectos «Servicio nocturno» con recorrido y horarios propios. No des por hecho servicio nocturno otros días ni en otras líneas.
- **Alimentadoras rurales 1A/5A/8A**: no entran al centro; enlazan en la periferia (Tambre, Romaño, Santa Lucía) con la línea principal, con transbordo. Avisa del transbordo y de que los domingos puede no haber servicio (mira la columna D).
- **Sentido de la parada**: muchas calles tienen parada en cada sentido con nombre parecido («st. centro», «st. Santiago», «dir. …», números distintos). Usa la del trayecto y sentido que calcules, y nombra la parada exacta.
- **Fines de semana**: sábado y domingo cambian líneas, variantes y frecuencias; usa siempre la columna del día correcto y no extrapoles el laborable.

## Datos

Formato: en cada trayecto, las paradas van en orden separadas por `;` y cada una lleva `+N` = minutos desde la salida de cabecera. En «Horarios», cada trayecto (identificado por su número T) lista las salidas de cabecera por tipo de día (`L`, `S`, `D` y `X-S (madrugada)` para nocturnos).

### Recorridos por línea


#### 1A — Barciela - Nemenzo - Son - Tambre
- **T58 Barciela - Nemenzo - Son - Tambre**: A Torre+0; Cesar+0; Candelabeira+2; Benavente+3; A Barciela+4; As Albeanas+5; Igrexa da Barciela+6; Sigüeiro+6; Sigüeiro (c. Barciela, st. Santiago)+8; Sigüeiro (c. Lavacolla, st. Santiago)+9; Sigüeiro (Guardia Civil, st. Santiago)+10; Marantes (st. Santiago)+11; Travesa de Marantes N550 (st. Santiago)+13; Cortos+14; A Pedra nº 18+15; Sta. Cristina de Nemenzo (igrexa)+16; Nemenzo de Arriba+18; Eirexe nº 16+19; Estación de Verdía+20; Quintáns de Verdía nº 17+25; Vilar de Outeiro+26; Marzo de Abaixo+26; Son de Arriba (st. polígono)+29; A Xesteira (st. polígono)+31; San Silvestre - A Gracia (st. polígono)+32; Bálsoma 2 (st. polígono)+33; Bálsoma (st. polígono)+34; As Pereiras (st. polígono)+35; O Barral 2 (st. polígono)+36; O Barral (st. polígono)+37; Garabal (st. polígono)+39; Garabal (cruce, st. polígono)+40; Vía Edison 4+42; Vía Edison 5+43; Vía La Cierva+44
- **T59 Polígono Industrial Tambre - Son - Nemenzo - Barciela**: Vía La Cierva+0; Vía Pasteur 1+1; Vía Pasteur 2+1; Vía Pasteur 3+2; Garabal (cruce)+4; Garabal+5; O Barral+6; O Barral 2+7; As Pereiras+9; Bálsoma+11; Bálsoma 2+12; San Silvestre - A Gracia+13; A Xesteira+14; Son de Arriba+14; Marzo de Abaixo (st. Sigüeiro)+16; Vilar de Outeiro (st. Sigüeiro)+18; Quintáns de Verdía nº 17 (st. Sigüeiro)+19; Estación de Verdía (st. Sigüeiro)+20; Eirexe nº 16 (st. Sigüeiro)+21; Nemenzo de Arriba (st. Sigüeiro)+24; Sta. Cristina de Nemenzo (igrexa, st. Sigüeiro)+27; A Pedra nº 18 (st. Sigüeiro)+28; Cortos (st. Sigüeiro)+30; Travesa de Marantes+31; Travesa de Marantes N550+32; Marantes+32; Sigüeiro (Guardia Civil)+33; Sigüeiro (c. Lavacolla)+34; Sigüeiro (c. Barciela)+35; Igrexa da Barciela (st. A Torre)+36; As Albeanas (st. A Torre)+37; A Barciela (st. A Torre)+37; Benavente (st. A Torre)+38; Candelabeira (st. A Torre)+39; Cesar (st. A Torre)+41; Sta. Cristina de Fecha (Gamil)+41

#### 5A — Sta. Cristina de Fecha - Lamascal - Vrins - Pardaces
- **T60 Sta. Cristina de Fecha - Lamascal - Pardaces - Romaño**: Sta. Cristina de Fecha (Gamil)+0; Diáns (st. Romaño)+1; Pedrarrubia, cruce DP701 (st. Romaño)+2; O Roxido (st. Romaño)+3; Lamascal (pista polideportiva, st. Romaño)+7; Lamascal (c. Vilar do Rei, st. Romaño)+7; Fontoade (st. Romaño)+8; Fontoade (c. Camouzo, st. Romaño)+9; Estrada Vilar do Rei (c. DP701, st. Romaño)+10; Roán (st. Romaño)+12; Vrins (st. Romaño)+14; DP701 (c. Vrins, st. Romaño)+16; Aradas (st. Romaño)+18; Pardaces (c. Aradas, st. Romaño)+18; Pardaces de Arriba 2 (st. Romaño)+19; Pardaces de Arriba (st. Romaño)+20; Pardaces de Abaixo (st. Romaño)+22; Queiroal (c. Pardaces, st. Romaño)+22; Romaño T+23
- **T61 Romaño - Pardaces - Lamascal - Sta. Cristina de Fecha**: Romaño T+0; Queiroal (c. Pardaces)+1; Pardaces de Abaixo+2; Pardaces de Arriba+3; Pardaces de Arriba 2+4; Pardaces (c. Aradas)+4; Aradas+5; DP701 (c. Vrins)+6; Vrins+8; Roán+11; Estrada Vilar do Rei (c. DP701)+11; Fontoade (c. Camouzo)+13; Fontoade+13; Lamascal (c. Vilar do Rei)+14; Lamascal (pista polideportiva)+14; O Roxido+18; Pedrarrubia, cruce DP701+19; Diáns+20; Sta. Cristina de Fecha (Gamil)+21

#### 8A — Vixoi - O Eixo - Santa Lucía
- **T62 Vixoi - O Eixo - Santa Lucía**: O Sisto+0; Vixoi+0; Vixoi 2+1; Eixo de Abaixo+3; Pereiras do Eixo+3; Eixo de Arriba+5; Gaioso+5; Cruce San Cristovo+6; Os Laranxos+7; Cruce Laranxeiras+8; Piñeiro (rúa do Padronés nº 2)+9
- **T63 Santa Lucía - O Eixo - Vixoi**: Bornais (rotonda)+0; Piñeiro (rúa do Padronés nº 2)+1; Cruce Laranxeiras (st. Vixoi)+2; Os Laranxos (st. Vixoi)+3; Cruce San Cristovo (st. Vixoi)+4; Gaioso (st. Vixoi)+5; Eixo de Arriba (st. Vixoi)+6; Pereiras do Eixo (st. Vixoi)+7; Eixo de Abaixo (st. Vixoi)+8; Vixoi 2 (st. Vixoi)+10; Vixoi (st. O Sisto)+11; O Sisto+12

#### C1 — Circular C. Francés - Fontiñas - Ensanche
- **T8 Circular C. Francés - Fontiñas - Ensanche**: Camiño Francés (C. Comercial)+0; Rúa das Fontiñas (CEIP Monte dos Postes 2)+1; París (parque)+2; París (c. Bruxelas, st. centro)+3; París (Hotel Área Central)+3; Londres (EGAP)+4; Lisboa (Área Central)+5; Berlín (Centro Sociocultural)+6; Avda. Rodríguez Viguri (c. Monte Postes)+8; Avda. de Lugo nº 263+10; Avda. de Lugo (c. Quiroga Palacios)+12; Avda. de Lugo nº 151+13; Avda. de Lugo nº 123+14; Bernardo Barreiro (Instituto)+15; Curros Enríquez+16; Xeneral Pardiñas nº 35+18; Xeneral Pardiñas nº 7+19; Praza de Galicia+20; Ensinanza+22; Virxe da Cerca nº 10+23; Porta do Camiño+24; Rúa de San Pedro nº 58+24; Cruceiro de San Pedro+26; Avda. Lugo (st. Fontiñas)+28; Londres (centro saúde)+29; Londres (Instituto)+30; París (Área Central)+32; París (c. Bruxelas)+32; París (c. Moscova)+33; Roma 1+34; Camiño Francés (c. Pena María)+37; Camiño Francés (C. Comercial)+38

#### C2 — Circular Fontiñas - Hospitais - Campus - Vite
- **T9 Circular Fontiñas - Hospitales - Campus - Vite**: Pza. Camilo D. Baliño+0; Anxo Casal (Xunta) 2+0; San Caetano (igrexa)+2; Camiño Francés (colexio Monte dos Postes)+4; Camiño Francés (c. Valiño)+5; Roma 2+6; Moscova+7; París (c. Bruxelas, st. centro)+8; París (Hotel Área Central)+9; Londres (EGAP)+10; Lisboa (Área Central)+10; Berlín (Centro Sociocultural)+11; Avda. Rodríguez Viguri (c. Monte Postes)+14; Avda. de Lugo nº 263+15; Avda. de Lugo (c. Quiroga Palacios)+17; Avda. de Lugo nº 151+18; Avda. de Lugo nº 123+18; Hórreo (E. Intermodal)+21; Santiago de Chile nº 31+22; Santiago de Chile (c. Frei R. Salvado)+23; Avda. de Vilagarcía nº 26+24; García Prieto nº 18-22 (Doutor Maceira)+25; García Prieto nº 64+26; Sánchez Freire+27; Ramón Baltar 1+28; Ramón Baltar 2+28; Hospital Provincial+29; Ramón Baltar 3+30; Ramón Baltar 4+31; Campo de Conxo (psiquiátrico)+32; Benéfica de Conxo (Televés)+32; Ildefonso Sánchez Mera 2+33; Feliciano Barrera Fernández (aparcadoiro)+34; Gerardo F. Albor (c. avda. Liberdade)+35; Hospital Clínico+38; Avda. Barcelona nº 23+40; Avda. Barcelona nº 5+41; Avda. Lope Gómez de Marzoa (Matemáticas)+42; Vicente Fraíz Andón (st. S. Lourenzo)+43; San Lourenzo (c. Campus - J.M. Suárez Núñez)+44; San Lourenzo (carballeira)+45; Avda. das Burgas (Instituto Xelmírez)+46; Avda. da Coruña (c. rúa Feáns)+47; Avda. Xoán Carlos I+48; San Clemente (IES Rosalía de Castro)+49; Galeras nº 16A+51; Galeras nº 38+52; Sta. Isabel+53; Salvadas (SGAE)+54; Salvadas nº 47+55; Vista Alegre nº 76+55; Avda. Castelao (xornalismo)+56; Avda. Castelao nº 13+57; Avda. Castelao nº 7+58; Avda. Castelao (Xesús Carro)+58; Avda. Castelao (García Lorca)+59; Anxo Casal (st. pza.) 1+60; Pza. Camilo D. Baliño+61
- **T10 Servicio nocturno circular C2**: Praza de Galicia+0; Senra nº 14+2; San Clemente (IES Rosalía de Castro)+3; Galeras nº 16A+5; Galeras nº 38+7; Sta. Isabel+8; Salvadas (SGAE)+9; Salvadas nº 47+10; Vista Alegre nº 76+11; Avda. Castelao (xornalismo)+12; Avda. Castelao nº 13+12; Avda. Castelao nº 7+13; Avda. Castelao (Xesús Carro)+14; Avda. Castelao (García Lorca)+14; Anxo Casal (st. pza.) 1+15; Pza. Camilo D. Baliño+16; Anxo Casal (Xunta) 2+17; San Caetano (igrexa)+18; Camiño Francés (colexio Monte dos Postes)+19; Camiño Francés (c. Valiño)+21; Roma 2+23; Moscova+23; París (c. Bruxelas, st. centro)+24; París (Hotel Área Central)+25; Londres (EGAP)+26; Lisboa (Área Central)+27; Berlín (Centro Sociocultural)+27; Avda. Rodríguez Viguri (c. Monte Postes)+28; Avda. de Lugo nº 263+31; Avda. de Lugo (c. Quiroga Palacios)+33; Avda. de Lugo nº 151+34; Avda. de Lugo nº 123+35; Hórreo (E. Intermodal)+36; Santiago de Chile nº 31+38; Santiago de Chile (c. Frei R. Salvado)+39; Avda. de Vilagarcía nº 26+40; García Prieto nº 18-22 (Doutor Maceira)+41; García Prieto nº 64+42; Sánchez Freire+43; Campo de Conxo (psiquiátrico)+44; Benéfica de Conxo (Televés)+45; Ildefonso Sánchez Mera 2+46; Feliciano Barrera Fernández (aparcadoiro)+47; Gerardo F. Albor (c. avda. Liberdade)+47; Avda. Barcelona nº 23+48; Avda. Barcelona nº 5+51; Avda. Lope Gómez de Marzoa (Matemáticas)+51; Vicente Fraíz Andón (st. S. Lourenzo)+53; San Lourenzo (c. Campus - J.M. Suárez Núñez)+53; San Lourenzo (carballeira)+55; Avda. das Burgas (Instituto Xelmírez)+56; Avda. da Coruña (c. rúa Feáns)+57; Avda. Xoán Carlos I+58; Senra nº 13+59; Praza de Galicia+59

#### C3 — Circular Centro
- **T13 Centro Circular**: Quiroga Palacios nº 54+0; Avda. de Lugo nº 22+1; Avda. de Lugo (xulgados)+3; Avda. Rodríguez Viguri (c. Monte Postes)+4; Avda. Rodríguez Viguri (c. Concheiros)+5; Cruceiro de San Pedro 1+7; Rúa Betanzos+8; Rúa Betanzos (colexio)+9; Rúa Touro nº 15+10; Pastoriza nº 103A+11; Avda. Coimbra nº 2+12; Avda. de Coimbra nº 28+12; Avda. Xoán XXIII (CC. Educación)+15; Galeras (c. Domingo García Sabell)+17; Galeras nº 5+18; San Clemente (Alameda)+20; Senra nº 13+22; Ensinanza+23; Virxe da Cerca nº 10+24; Porta do Camiño+24; San Pedro (igrexa)+25; Calzada de San Pedro (Don Bosco)+26; Rúa de Belvís (convento)+27; Avda. Teodomiro (Seminario Menor)+27; Quiroga Palacios nº 10+28; Quiroga Palacios nº 54+29

#### C4 — Circular Vite - Campus - Hospitais - Fontiñas
- **T11 Circular Vite - Campus - Hospitales - Fontiñas**: Pza. Camilo D. Baliño+0; Anxo Casal (Xunta) 2+0; Avda. Castelao (parque Pablo Iglesias)+2; Avda. Castelao (Centro saúde Vite)+3; Avda. Castelao nº 26+4; Avda. Castelao nº 40+4; Avda. Castelao (filoloxía)+5; Vista Alegre nº 99+7; Vista Alegre nº 61+7; Salvadas nº 17+8; Santa Isabel+8; Galeras (c. Domingo García Sabell)+10; Galeras nº 5+10; San Clemente (Alameda)+12; Avda. Xoán Carlos I - Igrexa do Pilar+13; Avda. da Coruña (st. Campus)+14; Avda. das Ciencias (campo de hockey)+15; J. M. Suárez Núñez (fac. Física)+17; Vicente Fraíz Andón (Psicoloxía)+18; Avda. Lope Gómez de Marzoa+19; Avda. Barcelona nº 8+19; Avda. Barcelona (c. A. Rama Seoane)+20; Hospital Clínico+21; Feliciano Barrera Fernández+24; Ildefonso Sánchez Mera 1+24; Benéfica de Conxo+25; Psiquiátrico de Conxo+26; Ramón Baltar 1+26; Ramón Baltar 2+27; Hospital Provincial+28; Ramón Baltar 3+28; Ramón Baltar 4+29; Avda. de Ferrol (pza. Mercé)+30; Avda. de Ferrol nº 53 (Xosé Pasín)+31; Avda. de Ferrol nº 19+33; Rep. Arxentina nº 43+34; Rep. Arxentina nº 26+35; Rúa da Rosa+36; S. León Caracas (E. Intermodal)+36; Hórreo (Est. Intermodal)+37; Avda. de Lugo nº 22+42; Londres (centro saúde)+43; Londres (Instituto)+44; París (Área Central)+45; París (c. Bruxelas)+45; París (c. Moscova)+46; Roma 1+47; Camiño Francés (c. Pena María)+48; Camiño Francés (C. Comercial)+48; Pza. Camilo D. Baliño+51
- **T12 Servicio nocturno circular C4**: Praza de Galicia+0; Senra nº 14+2; Avda. Xoán Carlos I - Igrexa do Pilar+3; Avda. da Coruña (st. Campus)+4; Avda. das Ciencias (campo de hockey)+5; J. M. Suárez Núñez (fac. Física)+6; Vicente Fraíz Andón (Psicoloxía)+7; Avda. Lope Gómez de Marzoa+8; Avda. Barcelona nº 8+9; Avda. Barcelona (c. A. Rama Seoane)+9; Feliciano Barrera Fernández+12; Ildefonso Sánchez Mera 1+13; Benéfica de Conxo+13; Psiquiátrico de Conxo+14; Avda. de Ferrol (pza. Mercé)+15; Avda. de Ferrol nº 53 (Xosé Pasín)+16; Avda. de Ferrol nº 19+18; Rep. Arxentina nº 43+19; Rep. Arxentina nº 26+20; Rúa da Rosa+21; S. León Caracas (E. Intermodal)+21; Hórreo (Est. Intermodal)+22; Avda. de Lugo nº 22+27; Londres (centro saúde)+28; Londres (Instituto)+29; París (Área Central)+30; París (c. Bruxelas)+31; París (c. Moscova)+31; Roma 1+32; Camiño Francés (c. Pena María)+33; Camiño Francés (C. Comercial)+33; Pza. Camilo D. Baliño+36; Anxo Casal (Xunta) 2+36; Avda. Castelao (parque Pablo Iglesias)+38; Avda. Castelao (Centro saúde Vite)+39; Avda. Castelao nº 26+40; Avda. Castelao nº 40+40; Avda. Castelao (filoloxía)+41; Vista Alegre nº 99+43; Vista Alegre nº 61+43; Salvadas nº 17+44; Santa Isabel+44; Galeras (c. Domingo García Sabell)+46; Galeras nº 5+47; San Clemente (Alameda)+49; Senra nº 13+50; Praza de Galicia+50

#### C5 — Circular Cidade da cultura - Ensanche - C. Norte - Fontiñas
- **T14 Circular CDC - Ensanche - C. Norte - Fontiñas**: Cidade da Cultura+0; CDC 1+1; Multiusos Fontes do Sar T+4; Ponte de Sar nº 46+5; Picaños nº 8+6; Picaños nº 59+8; Rúa da Estrada nº 4+9; Rúa da Estrada nº 28+10; Rúa da Estrada nº 76+10; Paxonal nº 63+11; Paxonal nº 29-31+12; Paxonal (rot. rúa Canfranc)+13; Amor Ruibal nº 17+14; Romero Donallo (c. rúa da Rosa)+16; Rep. Arxentina nº 43+17; Rep. Arxentina nº 26+18; Xeneral Pardiñas nº 35+18; Xeneral Pardiñas nº 7+19; San Clemente (IES Rosalía de Castro)+20; Galeras nº 16A+22; Galeras nº 38+23; Sta. Isabel+25; Salvadas (SGAE)+25; Salvadas nº 47+26; Vista Alegre nº 76+26; Avda. Castelao (xornalismo)+27; Burgo das Nacións (Auditorio de Galicia)+28; Burgo das Nacións (fac. Económicas)+29; Avda. de Coimbra nº 9+30; Basquiños nº 28+31; Pastoriza nº 22+32; Anxo Casal (st. pza.) 1+32; Avda. Rodríguez Viguri+34; Avda. Rodríguez Viguri (c. Concheiros)+35; Londres (centro saúde)+36; Londres (Instituto)+37; Rúa das Fontes do Sar nº 4+38; Rúa das Fontes do Sar (piscinas)+38; CDC 2+40; Cidade da Cultura+41

#### C6 — Circular Cidade da cultura - Fontiñas - C. Norte - Ensanche
- **T15 Circular CDC - Fontiñas - C. Norte - Ensanche**: Cidade da Cultura+0; CDC 1+1; Piscinas Fontes do Sar+3; Rúa das Fontes do Sar+4; Londres (EGAP)+4; Lisboa (Área Central)+5; Berlín (Centro Sociocultural)+6; Avda. Rodríguez Viguri (c. Monte Postes)+7; Anxo Casal (Xunta) 2+9; Pastoriza nº 103A+10; Avda. Coimbra nº 2+11; Avda. de Coimbra nº 28+12; Burgo das Nacións (Económicas)+14; Burgo das Nacións (colexio de Vite)+14; Avda. Castelao (filoloxía)+15; Vista Alegre nº 99+16; Vista Alegre nº 61+16; Salvadas nº 17+17; Santa Isabel+18; Galeras (c. Domingo García Sabell)+19; Galeras nº 5+19; San Clemente (Alameda)+21; Senra nº 13+22; Praza de Galicia nº 3+23; Rúa da Rosa+25; S. León Caracas (E. Intermodal)+25; Amor Ruibal (Pintor Laxeiro)+27; Amor Ruibal (IES Pontepedriña)+28; Restollal (rot.Luís Iglesias)+29; Restollal (Centro comercial)+30; Castiñeiriño nº 12+31; Castiñeiriño nº 1+32; Rúa da Estrada nº 63+32; Rúa da Estrada (fr. nº 28)+33; Santasmariñas nº 49+34; Picaños nº 55+35; Picaños nº 7+35; Ponte de Sar nº 55+37; Multiusos Fontes do Sar T+38; CDC 2+40; Cidade da Cultura+41

#### L1 — Polígono do Tambre - Hospital Clínico
- **T1 Polígono do Tambre - Hospital Clínico**: Vía La Cierva+0; Vía Pasteur 1+0; Vía Pasteur 2+2; Vía Pasteur 3+2; Vía Pasteur 4+3; Vía Edison+4; Cemiterio de Boisaca+6; Rúa de Boisaca+7; Avda. Cruceiro da Coruña 1 (Castrosua)+7; Avda. Cruceiro da Coruña 2+8; Avda. Cruceiro da Coruña 3 (EGASA)+9; Avda. Cruceiro da Coruña 4 (Meixonfrío)+10; Salgueiriños (aparcadoiro)+11; San Caetano (parque)+12; Pastoriza nº 103A+15; Santa Clara+15; San Roque nº 21+16; Virxe da Cerca (Praza de abastos 2)+18; Fonte de San Antonio nº 3+19; Senra nº 14+20; Avda. Xoán Carlos I - Igrexa do Pilar+21; Rosalía de Castro nº 96+23; Rosalía de Castro nº 126+24; Rosalía de Castro nº 158+24; Santa Marta de Arriba nº 10+25; Rúa da Choupana nº 22+26; Hospital Clínico+32
- **T3 Hospital Clínico - Polígono do Tambre**: Hospital Clínico+0; Rúa da Choupana+4; Sta. Marta (colexio Divino Maestro)+5; Rosalía de Castro (hotel Peregrino)+6; Rosalía de Castro nº 87+7; Avda. Xoán Carlos I+8; Senra nº 13+9; Ensinanza+11; Virxe da Cerca nº 10+12; San Roque (La Salle)+13; Basquiños nº 28+14; Pastoriza nº 22+15; San Caetano (igrexa)+17; Cruceiro da Coruña nº 24+19; Cruceiro da Coruña nº 52+19; Avda. Cruceiro da Coruña 5 (c. Mallou)+20; Meixonfrío (rotonda)+21; Avda. Cruceiro da Coruña 6 (Gramalleira)+22; Avda. Cruceiro da Coruña 7 (FORD)+22; Avda. Cruceiro da Coruña 8 (c. Costa Vella)+23; Vía Edison 1+25; Vía Edison 2+26; Vía Edison 3+26; Vía Edison 4+27; Vía Edison 5+28; Vía La Cierva+29
- **T5 Hospital Clínico - Sionlla - Polígono do Tambre**: Hospital Clínico+0; Rúa da Choupana+5; Sta. Marta (colexio Divino Maestro)+7; Rosalía de Castro (hotel Peregrino)+7; Rosalía de Castro nº 87+8; Avda. Xoán Carlos I+10; Senra nº 13+12; Ensinanza+17; Virxe da Cerca nº 10+18; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+22; San Caetano (igrexa)+24; Cruceiro da Coruña nº 24+26; Cruceiro da Coruña nº 52+26; Avda. Cruceiro da Coruña 5 (c. Mallou)+27; Meixonfrío (rotonda)+28; Avda. Cruceiro da Coruña 6 (Gramalleira)+29; Avda. Cruceiro da Coruña 7 (FORD)+29; Avda. Cruceiro da Coruña 8 (c. Costa Vella)+30; Vía Edison 1+32; FINSA+34; Formarís 2+35; A Sionlla (ferretería)+37; Sionlla de Arriba+41; Reboredo+42; Casais+44; Sionlla (cruce)+46; A Castiñeira+47; Requesende 1+48; Requesende 2+49; Requesende 3+50; Quintáns+52; O Carballal - San Xulián+53; Frades 1+54; Frades (desvío Lamas entrada)+55; Lamas do Carballal+57; Frades (desvío Lamas saída)+60; Frades 2+60; Piñeiro da Enfesta 1+62; Piñeiro da Enfesta 2+63; Piñeiro da Enfesta 3+64; A Torre 1+66; Aldea de Abaixo+67; Aldea de Abaixo 2+67; A Torre+68; San Cristovo (igrexa)+69; Sionlla de Abaixo+71; A Sionlla (N-550)+72; Formarís+74; FINSA (st. centro)+75; Vía Edison 1+76; Vía Edison 2+77; Vía Edison 3+77; Vía Edison 4+78; Vía Edison 5+79; Vía La Cierva+80

#### L10 — Sigüeiro - Calle Edison - Calle Senra - Puerto de Conxo
- **T16 Sigüeiro - Calle Edison - Calle Senra - Puerto de Conxo**: Sigüeiro+0; Sigüeiro (c. Barciela, st. Santiago)+0; Sigüeiro (c. Lavacolla, st. Santiago)+1; Sigüeiro (Guardia Civil, st. Santiago)+2; Marantes (st. Santiago)+3; Travesa de Marantes N550 (st. Santiago)+4; Agualada (st. Santiago)+6; Enfesta N550 (st. Santiago)+7; A Sionlla (N-550)+8; Formarís+10; FINSA (st. centro)+11; Vía Edison 1+13; Avda. Cruceiro da Coruña 1 (Castrosua)+14; Avda. Cruceiro da Coruña 2+15; Avda. Cruceiro da Coruña 3 (EGASA)+16; Avda. Cruceiro da Coruña 4 (Meixonfrío)+18; Salgueiriños (aparcadoiro)+19; San Caetano (parque)+20; Pastoriza nº 103A+21; Santa Clara+23; San Roque nº 21+23; Virxe da Cerca (Praza de abastos 2)+25; Fonte de San Antonio nº 3+27; Senra nº 14+30; Avda. Xoán Carlos I - Igrexa do Pilar+32; Rosalía de Castro nº 96+35; Rosalía de Castro nº 126+35; Rosalía de Castro nº 158+36; Santa Marta de Arriba nº 10+37; Rúa da Choupana nº 22+38; Rúa Volta do Castro (centro comercial)+39; Ponte da Rocha+40; Porto de Conxo+45
- **T17 Puerto de Conxo - Calle Senra - Calle Edison - Sigüeiro**: Porto de Conxo+0; Poza Real de Arriba+2; Poza Real de Abaixo+4; Poza Real de Abaixo (Sta. Apolonia)+5; Rúa Volta do Castro nº 81+6; Rúa Volta do Castro nº 35+7; Rúa da Choupana+8; Sta. Marta (colexio Divino Maestro)+9; Rosalía de Castro (hotel Peregrino)+10; Rosalía de Castro nº 87+11; Avda. Xoán Carlos I+13; Senra nº 13+14; Ensinanza+18; Virxe da Cerca nº 10+18; San Roque (La Salle)+21; Basquiños nº 28+23; Pastoriza nº 22+23; San Caetano (igrexa)+25; Cruceiro da Coruña nº 24+26; Cruceiro da Coruña nº 52+27; Avda. Cruceiro da Coruña 5 (c. Mallou)+28; Meixonfrío (rotonda)+29; Avda. Cruceiro da Coruña 6 (Gramalleira)+30; Avda. Cruceiro da Coruña 7 (FORD)+30; Avda. Cruceiro da Coruña 8 (c. Costa Vella)+31; Vía Edison 1+33; FINSA+35; Formarís 2+37; A Sionlla (ferretería)+38; Enfesta N550+39; Agualada+40; Travesa de Marantes N550+42; Marantes+43; Sigüeiro (Guardia Civil)+45; Sigüeiro (c. Lavacolla)+46; Sigüeiro (c. Barciela)+47; Sigüeiro+47

#### L12 — Os Tilos - Hospitais
- **T64 Hospital Provincial - Os Tilos**: Hospital Provincial+0; Ramón Baltar 3+1; Ramón Baltar 4+2; Avda. de Ferrol (pza. Mercé)+2; Avda. de Ferrol nº 53 (Xosé Pasín)+4; Avda. de Ferrol nº 19+6; Rosalía de Castro nº 87+9; Avda. Xoán Carlos I+12; Senra nº 13+14; Praza de Galicia nº 3+15; Rúa da Rosa+18; S. León Caracas (E. Intermodal)+19; Amor Ruibal (Pintor Laxeiro)+20; Amor Ruibal (IES Pontepedriña)+23; Restollal (rot.Luís Iglesias)+24; Restollal (Centro comercial)+25; Castiñeiriño nº 12+31; Castiñeiriño nº 50+31; Casal do Castiñeiriño+31; Casal do Castiñeiriño (viaducto)+32; Outeiro do Castiñeiriño+32; Outeiro do Castiñeiriño nº 70+33; Os Tilos (rúa Ameneiro 1)+34; Os Tilos (rúa Ameneiro 2)+36; Os Tilos (rúa Ameneiro 3 - Piscina)+36; Os Tilos (rúa Castiñeiro - Centro comercial)+37; Os Tilos (rúa Carballo - Hotel)+37; Os Tilos (rúa Carballo) T+38; Os Tilos (clínica Concheiro)+38; Os Tilos (rúa Carballo c. rúa Texo)+39; Os Tilos (rúa Carballo c. rúa Sabugueiro)+39; Os Tilos (rúa Vidueiro - Uceira)+40; Os Tilos (rúa Vidueiro 2)+40; Os Tilos (rotonda c. Cobas)+41
- **T65 Os Tilos - hospital Clínico - hospital Provincial**: Os Tilos (rotonda c. Cobas)+0; Os Tilos (rúa Vidueiro c. Cerdeira)+0; Os Tilos (rúa Carballo nº 15)+0; Os Tilos (Hotel Los Tilos)+1; Os Tilos (saída urbanización)+2; Outeiro do Castiñeiriño nº 57+3; Castiñeiriño (c. Peleteiro)+4; Casal do Castiñeiriño (urbanización)+5; Castiñeiriño nº 61+6; Castiñeiriño nº 1+7; Paxonal nº 63+8; Paxonal nº 29-31+9; Paxonal (rot. rúa Canfranc)+10; Amor Ruibal nº 17+12; Hórreo (Est. Intermodal)+14; Hórreo (Parlamento de Galicia)+15; Hórreo nº 23+17; Senra nº 14+18; Avda. Xoán Carlos I - Igrexa do Pilar+20; Rosalía de Castro nº 96+21; Rosalía de Castro nº 126+22; Rosalía de Castro nº 158+23; Santa Marta de Arriba nº 10+24; Rúa da Choupana nº 22+25; Hospital Clínico+27; Rotonda da Cantaleta+35; Rúa Volta do Castro nº 35+36; Feliciano Barrera Fernández+38; Ildefonso Sánchez Mera 1+39; Benéfica de Conxo+40; Psiquiátrico de Conxo+41; Ramón Baltar 1+42; Ramón Baltar 2+43; Hospital Provincial+44

#### L2 — Aeroporto - Palacio Congresos - Hórreo (Estación Intermodal)
- **T20 Aeropuerto - P. Congresos - Hórreo ( Estación Intermodal )**: AEROPORTO+0; Avda. Fernando Casas Novoa (Palacio de Congresos)+11; Hórreo (Est. Intermodal)+18
- **T21 Hórreo ( Estación Intermodal ) - P. Congresos - Aeropuerto**: Hórreo (Est. Intermodal)+0; Avda. Fernando Casas Novoa (P. Congresos st. Aeropuerto)+7; AEROPORTO+18

#### L3 — Vidán - As Cancelas - Pol. Costa Vella
- **T22 Pol. Costa Vella - As Cancelas - Vidán**: Eslovenia (Decathlon)+0; Recinto Feiral de Amio+1; Rúa de Amio nº 114+2; Rúa de Amio nº 51+3; Rúa de Amio+4; Rúa da Mariñeira+4; Porto de Amio nº 8+5; Rúa da Muiña (Centro Sociocultural)+6; Rúa da Muiña nº 19+7; San Lázaro nº 61+7; París (parque)+9; París (c. Bruxelas, st. centro)+10; París (Hotel Área Central)+11; Londres (EGAP)+12; Lisboa (Área Central)+13; Rúa das Cancelas (campo de fútbol)+16; Rúa das Cancelas nº 47+17; Rúa das Cancelas (costa)+17; San Caetano (parque)+21; Pastoriza nº 103A+24; Santa Clara+25; San Roque nº 21+26; Virxe da Cerca (Praza de abastos 1)+29; Fonte de San Antonio nº 3+30; Senra nº 14+31; San Clemente (IES Rosalía de Castro)+32; Cruceiro do Gaio+36; Poza de Bar (colexio Pío XII)+37; San Lourenzo (dir. Vidán)+37; San Lourenzo (c. J.M. Suárez Núñez- Campus)+38; San Lourenzo (estrada dir. Vidán)+39; Campo de San Domingos (c. rúa Bidueiro) 2+39; Campo de San Domingos (c. Mestre Mateo) 2+40; Avda. M. V. Míguez (c. hospital Clínico)+40; Avda. M. V. Míguez nº 35+42; Avda. M. V. Míguez nº 50+42; AC-543 (Brandía) 1+44; Urb. Brandía+44
- **T23 Vidán - As Cancelas - Pol. Costa Vieja**: Urb. Brandía+0; Urb. Brandía 2+0; Avda. M. V. Míguez (c. igrexa Vidán)+3; Avda. M. V. Míguez nº 42+4; Avda. M. V. Míguez (c. hospital)+4; Campo de San Domingos (c. Mestre Mateo)+5; Campo de San Domingos (c. rúa Bidueiro)+6; San Lourenzo (estrada)+7; San Lourenzo (c. Campus - J.M. Suárez Núñez)+7; San Lourenzo (carballeira)+8; Avda. das Burgas (Instituto Xelmírez)+9; Avda. da Coruña (c. rúa Feáns)+10; Avda. Xoán Carlos I+11; Senra nº 13+11; Ensinanza+14; Virxe da Cerca nº 10+14; San Roque (La Salle)+16; Basquiños nº 28+17; Pastoriza nº 22+17; San Caetano (igrexa)+18; Rúa das Cancelas (costa 1)+21; Rúa das Cancelas nº 54+22; Rúa das Cancelas (c. Camping)+22; Lisboa número 7+25; Londres (Instituto)+26; París (Área Central)+26; París (c. Bruxelas)+27; París (c. Moscova)+28; Valiño nº 2+29; San Lázaro (igrexa)+30; Rúa da Muiña nº 4+30; Rúa da Muiña nº 40+31; Rúa do Cubelo (praza)+31; Rúa do Cubelo nº 67+32; Porto do Medio+33; Rúa da Mira 1+33; Rúa da Mira nº 72+34; Rúa da Mira 3+34; Rúa de Amio nº 48+35; Rúa de Amio (c. País Vasco)+36; Rúa da Rioxa (c. Castela e León)+36; Castela e León (Mercadona)+40; Eslovenia (Decathlon)+41
- **T26 Pol. C. Vella - Cancelas - Vidán - Roxos - Villestro**: Eslovenia (Decathlon)+0; Recinto Feiral de Amio+1; Rúa de Amio nº 114+2; Rúa de Amio nº 51+3; Rúa de Amio+4; Rúa da Mariñeira+4; Porto de Amio nº 8+5; Rúa da Muiña (Centro Sociocultural)+6; Rúa da Muiña nº 19+7; San Lázaro nº 61+7; París (parque)+9; París (c. Bruxelas, st. centro)+10; París (Hotel Área Central)+11; Londres (EGAP)+12; Lisboa (Área Central)+13; Rúa das Cancelas (campo de fútbol)+16; Rúa das Cancelas nº 47+17; Rúa das Cancelas (costa)+17; San Caetano (parque)+21; Pastoriza nº 103A+24; Santa Clara+25; San Roque nº 21+26; Virxe da Cerca (Praza de abastos 1)+29; Fonte de San Antonio nº 3+30; Senra nº 14+31; San Clemente (IES Rosalía de Castro)+32; Cruceiro do Gaio+36; Poza de Bar (colexio Pío XII)+37; San Lourenzo (dir. Vidán)+37; San Lourenzo (c. J.M. Suárez Núñez- Campus)+38; San Lourenzo (estrada dir. Vidán)+39; Campo de San Domingos (c. rúa Bidueiro) 2+39; Avda. Lope Gómez de Marzoa+40; Avda. Mestre Mateo (Instituto de Cerámica)+41; Avda. M. V. Míguez (c. hospital Clínico)+43; Avda. M. V. Míguez nº 35+44; Avda. M. V. Míguez nº 50+45; AC-543 (Brandía) 1+46; Urb. Brandía+46; Urb. Brandía 2+47; A Barcia (cruce Figueiras)+48; A Barcia (Turgalicia)+49; Lamas de Laraño 2+50; Roxos (rúa de Muros nº 19)+50; Roxos (rúa de Muros nº 57)+52; Rúa do Nabal 2+52; Quintáns de Villestro 2+53; Tras Igrexa (centro sociocultural) 2+54; Sta. María Villestro (rúa dos Príncipes) 2+54; Feáns 3+55; Feáns 4+56; Fraíz de Arriba 2+56; Reborido+58
- **T27 Villestro - Roxos - Vidán - Cancelas - Pol. C. Vella**: Reborido+0; Fraíz de Arriba+2; Feáns 1+2; Feáns 2+3; Sta. María Villestro (rúa dos Príncipes)+3; Tras Igrexa (centro sociocultural)+4; Quintáns de Villestro+4; Rúa do Nabal+5; Roxos (igrexa)+6; Roxos (almacén)+7; Vilastrexe+7; A Portela de Villestro+8; Roxos (rúa de Muros nº 113)+9; Roxos (rúa de Muros nº 57C)+10; Roxos (rúa de Muros - Invernadoiro)+11; Roxos (rúa de Muros nº 19A)+11; Lamas de Laraño+12; A Barcia+13; A Barcia (cruce Larañiño)+14; Urb. Brandía+15; Urb. Brandía 2+15; Avda. M. V. Míguez (c. igrexa Vidán)+18; Avda. M. V. Míguez nº 42+19; Avda. M. V. Míguez (c. hospital)+20; Rúa Jenaro de la Fuente+22; Avda. Lope Gómez de Marzoa (Matemáticas)+22; Campo de San Domingos (c. rúa Bidueiro)+24; San Lourenzo (estrada)+24; San Lourenzo (c. Campus - J.M. Suárez Núñez)+25; San Lourenzo (carballeira)+26; Avda. das Burgas (Instituto Xelmírez)+27; Avda. da Coruña (c. rúa Feáns)+27; Avda. Xoán Carlos I+28; Senra nº 13+29; Ensinanza+31; Virxe da Cerca nº 10+32; San Roque (La Salle)+34; Basquiños nº 28+34; Pastoriza nº 22+35; San Caetano (igrexa)+36; Rúa das Cancelas (costa 1)+39; Rúa das Cancelas nº 54+39; Rúa das Cancelas (c. Camping)+40; Lisboa número 7+42; Londres (Instituto)+43; París (Área Central)+44; París (c. Bruxelas)+45; París (c. Moscova)+45; Valiño nº 2+46; San Lázaro (igrexa)+47; Rúa da Muiña nº 4+48; Rúa da Muiña nº 40+48; Rúa do Cubelo (praza)+49; Rúa do Cubelo nº 67+50; Porto do Medio+50; Rúa da Mira 1+51; Rúa da Mira nº 72+51; Rúa da Mira 3+52; Rúa de Amio nº 48+52; Rúa de Amio (c. País Vasco)+53; Rúa da Rioxa (c. Castela e León)+54; Castela e León (Mercadona)+57; Eslovenia (Decathlon)+58
- **T28 Pol. C. Vella - Cancelas - Vidán - Roxos**: Eslovenia (Decathlon)+0; Recinto Feiral de Amio+0; Rúa de Amio nº 114+1; Rúa de Amio nº 51+3; Rúa de Amio+3; Rúa da Mariñeira+4; Porto de Amio nº 8+4; Rúa da Muiña (Centro Sociocultural)+5; Rúa da Muiña nº 19+6; San Lázaro nº 61+7; París (parque)+8; París (c. Bruxelas, st. centro)+10; París (Hotel Área Central)+10; Londres (EGAP)+11; Lisboa (Área Central)+12; Rúa das Cancelas (campo de fútbol)+15; Rúa das Cancelas nº 47+16; Rúa das Cancelas (costa)+16; San Caetano (parque)+20; Pastoriza nº 103A+23; Santa Clara+24; San Roque nº 21+25; Virxe da Cerca (Praza de abastos 1)+28; Fonte de San Antonio nº 3+29; Senra nº 14+30; San Clemente (IES Rosalía de Castro)+32; Cruceiro do Gaio+35; Poza de Bar (colexio Pío XII)+36; San Lourenzo (dir. Vidán)+37; San Lourenzo (c. J.M. Suárez Núñez- Campus)+38; San Lourenzo (estrada dir. Vidán)+38; Campo de San Domingos (c. rúa Bidueiro) 2+38; Campo de San Domingos (c. Mestre Mateo) 2+39; Avda. M. V. Míguez (c. hospital Clínico)+40; Avda. M. V. Míguez nº 35+41; Avda. M. V. Míguez nº 50+42; AC-543 (Brandía) 1+43; Urb. Brandía+44; Urb. Brandía 2+44; A Barcia (cruce Figueiras)+45; A Barcia (Turgalicia)+46; Lamas de Laraño 2+47; Roxos (rúa de Muros nº 19)+47; Roxos (rúa de Muros nº 57)+48; Roxos (igrexa)+49; Roxos (almacén)+50; Vilastrexe+51; A Portela de Villestro+51

#### L4 — Valle Inclán - Laraño
- **T6 Valle Inclán - Pardiñas - Laraño**: Valle Inclán (dársena autobuses)+0; Valle Inclán (La Salle)+0; Virxe da Cerca (Praza de abastos 1)+2; Fonte de San Antonio nº 3+4; Senra nº 14+5; Avda. Xoán Carlos I - Igrexa do Pilar+8; Rosalía de Castro nº 96+9; Rosalía de Castro nº 126+10; Rosalía de Castro nº 158+11; Santa Marta de Arriba nº 10+11; Rúa da Choupana nº 22+13; Rúa Volta do Castro (centro comercial)+14; Rotonda da Cantaleta+15; AC-543 (Brandía) 1+17; A Barcia (cruce Figueiras)+18; A Barcia (cruce Larañiño) 1+18; Paredes de Laraño+19; Larañiño (c. Rubiala)+20; Casas do Monte+21; Pardiñas (núcleo)+23; Reibóo+26; Casal (cruce Reiboo)+27
- **T7 Laraño - Valle Inclán**: Casal (cruce Reiboo)+0; Laraño 1 (igrexa)+0; Amañecida 1+1; Rúa da Ponte Vella+2; Rotonda da Cantaleta+4; Rúa Volta do Castro nº 35+7; Rúa da Choupana+8; Sta. Marta (colexio Divino Maestro)+9; Rosalía de Castro (hotel Peregrino)+9; Rosalía de Castro nº 87+11; Avda. Xoán Carlos I+13; Senra nº 13+13; Ensinanza+16; Virxe da Cerca nº 10+16; Valle Inclán (dársena autobuses)+17

#### L5 — Romaño - Vite - A Rocha
- **T37 Romaño - Vite - A Rocha**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Avda. Castelao (xornalismo)+6; Avda. Castelao nº 13+7; Avda. Castelao nº 7+8; Avda. Castelao (Xesús Carro)+8; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+11; Santa Clara+12; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+15; Fonte de San Antonio nº 3+16; Senra nº 14+17; Avda. Xoán Carlos I - Igrexa do Pilar+19; Avda. de Vilagarcía (pza. Vigo)+21; Avda. de Vilagarcía nº 26+22; García Prieto nº 18-22 (Doutor Maceira)+23; García Prieto nº 64+24; Sánchez Freire+25; Campo de Conxo (psiquiátrico)+25; Benéfica de Conxo (Televés)+26; Torrente (c. Travesa Benéfica Conxo)+27; Torrente nº 28+28; Torrente (c. Volta do Castro)+28; Poza Real Abaixo (Sta. Apolonia)+29; Poza Real Abaixo+30
- **T38 A Rocha - Vite - Romaño**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Gumersindo Busto Villanueva+26; Rúa da Torreira nº 2+27; Rúa da Torreira nº 31+28; Rúa da Torreira nº 53+28; Ponte do Romaño (sanatorio)+29; Ponte do Romaño (c. rúa Romaño)+29; Ponte do Romaño nº 52+30; Romaño T+31
- **T39 Romaño - Vite - Hospital provincial - A Rocha**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Avda. Castelao (xornalismo)+6; Avda. Castelao nº 13+7; Avda. Castelao nº 7+8; Avda. Castelao (Xesús Carro)+8; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+11; Santa Clara+12; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+15; Fonte de San Antonio nº 3+16; Senra nº 14+17; Avda. Xoán Carlos I - Igrexa do Pilar+19; Avda. de Vilagarcía (pza. Vigo)+21; Avda. de Vilagarcía nº 26+22; García Prieto nº 18-22 (Doutor Maceira)+23; García Prieto nº 64+24; Sánchez Freire+25; Ramón Baltar 1+26; Ramón Baltar 2+26; Hospital Provincial+29; Ramón Baltar 3+31; Ramón Baltar 4+31; Campo de Conxo (psiquiátrico)+31; Benéfica de Conxo (Televés)+32; Torrente (c. Travesa Benéfica Conxo)+33; Torrente nº 28+34; Torrente (c. Volta do Castro)+34; Poza Real Abaixo (Sta. Apolonia)+35; Poza Real Abaixo+36
- **T40 Romaño - Vite - Rocha - Rocha vella**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Avda. Castelao (xornalismo)+6; Avda. Castelao nº 13+7; Avda. Castelao nº 7+8; Avda. Castelao (Xesús Carro)+8; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+11; Santa Clara+12; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+15; Fonte de San Antonio nº 3+16; Senra nº 14+17; Avda. Xoán Carlos I - Igrexa do Pilar+19; Avda. de Vilagarcía (pza. Vigo)+21; Avda. de Vilagarcía nº 26+22; García Prieto nº 18-22 (Doutor Maceira)+23; García Prieto nº 64+24; Sánchez Freire+25; Campo de Conxo (psiquiátrico)+25; Benéfica de Conxo (Televés)+26; Torrente (c. Travesa Benéfica Conxo)+27; Torrente nº 28+28; Torrente (c. Volta do Castro)+28; Poza Real Abaixo (Sta. Apolonia)+29; Poza Real Abaixo+30; Poza Real de Arriba T+31; Rúa do Churruchao (Rocha Vella)+33; Rocha Vella+34
- **T67 Romaño - Hospital Provincial - Rocha Vella**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Avda. Castelao (xornalismo)+6; Avda. Castelao nº 13+7; Avda. Castelao nº 7+8; Avda. Castelao (Xesús Carro)+8; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+11; Santa Clara+12; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+15; Fonte de San Antonio nº 3+16; Senra nº 14+17; Avda. Xoán Carlos I - Igrexa do Pilar+19; Avda. de Vilagarcía (pza. Vigo)+21; Avda. de Vilagarcía nº 26+22; García Prieto nº 18-22 (Doutor Maceira)+23; García Prieto nº 64+24; Sánchez Freire+25; Ramón Baltar 1+26; Ramón Baltar 2+26; Hospital Provincial+29; Ramón Baltar 3+31; Ramón Baltar 4+31; Campo de Conxo (psiquiátrico)+31; Benéfica de Conxo (Televés)+32; Torrente (c. Travesa Benéfica Conxo)+33; Torrente nº 28+34; Torrente (c. Volta do Castro)+34; Poza Real Abaixo (Sta. Apolonia)+35; Poza Real Abaixo+36; Poza Real de Arriba T+37; Rúa do Churruchao (Rocha Vella)+39; Rocha Vella+40
- **T41 A Rocha - Vite - Romaño - Peregrina - Bargo**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Gumersindo Busto Villanueva+26; Rúa da Torreira nº 2+27; Rúa da Torreira nº 31+28; Rúa da Torreira nº 53+28; Ponte do Romaño (sanatorio)+29; Ponte do Romaño (c. rúa Romaño)+29; Ponte do Romaño nº 52+30; Monte da Vila (Queiroal)+31; Monte da Vila nº 38+32; Monte da Vila 4+33; Sarela de Arriba (dir. Grixoa)+34; Peregrina 2+34; Sta. María da Peregrina+35; O Bargo 3+36; O Bargo 1+37
- **T42 A Rocha - Vite - Romaño - Peregrina - Bargo - Miramontes**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Gumersindo Busto Villanueva+26; Rúa da Torreira nº 2+27; Rúa da Torreira nº 31+28; Rúa da Torreira nº 53+28; Ponte do Romaño (sanatorio)+29; Ponte do Romaño (c. rúa Romaño)+29; Ponte do Romaño nº 52+30; Monte da Vila (Queiroal)+31; Monte da Vila nº 38+32; Monte da Vila 4+33; Sarela de Arriba (dir. Grixoa)+34; Peregrina 2+34; Sta. María da Peregrina+35; O Bargo 3+36; DP7804 Gatofero (st. Miramontes)+37; Miramontes (Gandarón)+38; Miramontes+39; DP7804 Gatofero (st. Santiago)+41; O Bargo 2+42
- **T43 Romaño - Vite de Arriba - Vite - A Rocha**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Vite de Arriba nº 35+6; Vite de Arriba nº 12+7; Avda. Castelao (xornalismo)+9; Avda. Castelao nº 13+10; Avda. Castelao nº 7+11; Avda. Castelao (Xesús Carro)+11; Avda. Castelao (García Lorca)+12; Pastoriza nº 103A+14; Santa Clara+15; San Roque nº 21+16; Virxe da Cerca (Praza de abastos 1)+18; Fonte de San Antonio nº 3+19; Senra nº 14+20; Avda. Xoán Carlos I - Igrexa do Pilar+22; Avda. de Vilagarcía (pza. Vigo)+24; Avda. de Vilagarcía nº 26+25; García Prieto nº 18-22 (Doutor Maceira)+26; García Prieto nº 64+27; Sánchez Freire+28; Campo de Conxo (psiquiátrico)+28; Benéfica de Conxo (Televés)+29; Torrente (c. Travesa Benéfica Conxo)+30; Torrente nº 28+31; Torrente (c. Volta do Castro)+31; Poza Real Abaixo (Sta. Apolonia)+32; Poza Real Abaixo+32
- **T68 A Rocha - Vite Arriba - Romaño**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Vite de Arriba nº 35+26; Vite de Arriba nº 12+27; Gumersindo Busto Villanueva+28; Rúa da Torreira nº 2+29; Rúa da Torreira nº 31+30; Rúa da Torreira nº 53+30; Ponte do Romaño (sanatorio)+30; Ponte do Romaño (c. rúa Romaño)+31; Ponte do Romaño nº 52+32; Romaño T+33
- **T69 A Rocha - Vite Arriba - Peregrina - Bargo**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Vite de Arriba nº 35+26; Vite de Arriba nº 12+27; Gumersindo Busto Villanueva+28; Rúa da Torreira nº 2+29; Rúa da Torreira nº 31+30; Rúa da Torreira nº 53+30; Ponte do Romaño (sanatorio)+30; Ponte do Romaño (c. rúa Romaño)+31; Ponte do Romaño nº 52+32; Monte da Vila (Queiroal)+33; Monte da Vila nº 38+34; Monte da Vila 4+35; Sarela de Arriba (dir. Grixoa)+35; Peregrina 2+36; Sta. María da Peregrina+37; O Bargo 3+38; O Bargo 1+39
- **T70 Romaño - Hospital Provincial - Vite Arriba - A Rocha**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Vite de Arriba nº 35+6; Vite de Arriba nº 12+7; Avda. Castelao (xornalismo)+9; Avda. Castelao nº 13+10; Avda. Castelao nº 7+11; Avda. Castelao (Xesús Carro)+11; Avda. Castelao (García Lorca)+12; Pastoriza nº 103A+14; Santa Clara+15; San Roque nº 21+16; Virxe da Cerca (Praza de abastos 1)+18; Fonte de San Antonio nº 3+19; Senra nº 14+20; Avda. Xoán Carlos I - Igrexa do Pilar+22; Avda. de Vilagarcía (pza. Vigo)+24; Avda. de Vilagarcía nº 26+25; García Prieto nº 18-22 (Doutor Maceira)+26; García Prieto nº 64+27; Sánchez Freire+28; Ramón Baltar 1+29; Ramón Baltar 2+29; Hospital Provincial+31; Ramón Baltar 3+33; Ramón Baltar 4+34; Campo de Conxo (psiquiátrico)+34; Benéfica de Conxo (Televés)+35; Torrente (c. Travesa Benéfica Conxo)+36; Torrente nº 28+37; Torrente (c. Volta do Castro)+37; Poza Real Abaixo (Sta. Apolonia)+38; Poza Real Abaixo+39
- **T71 Romaño -  Vite Arriba - Rocha Vella**: Romaño T+0; Romaño+0; Ponte do Romaño 1 (c. rúa Romaño)+1; Ponte do Romaño 2+1; Rúa da Torreira 1+2; Rúa da Torreira 2 (Viqueira)+3; Rúa da Torreira 3+4; Roberto Vidal Bolaño+4; Rúa de Boiro+5; Vite de Arriba nº 35+6; Vite de Arriba nº 12+7; Avda. Castelao (xornalismo)+9; Avda. Castelao nº 13+10; Avda. Castelao nº 7+11; Avda. Castelao (Xesús Carro)+11; Avda. Castelao (García Lorca)+12; Pastoriza nº 103A+14; Santa Clara+15; San Roque nº 21+16; Virxe da Cerca (Praza de abastos 1)+18; Fonte de San Antonio nº 3+19; Senra nº 14+20; Avda. Xoán Carlos I - Igrexa do Pilar+22; Avda. de Vilagarcía (pza. Vigo)+24; Avda. de Vilagarcía nº 26+25; García Prieto nº 18-22 (Doutor Maceira)+26; García Prieto nº 64+27; Sánchez Freire+28; Ramón Baltar 1+29; Ramón Baltar 2+29; Hospital Provincial+31; Ramón Baltar 3+33; Ramón Baltar 4+34; Campo de Conxo (psiquiátrico)+34; Benéfica de Conxo (Televés)+35; Torrente (c. Travesa Benéfica Conxo)+36; Torrente nº 28+37; Torrente (c. Volta do Castro)+37; Poza Real Abaixo (Sta. Apolonia)+38; Poza Real Abaixo+39; Poza Real de Arriba T+40; Rúa do Churruchao (Rocha Vella)+42; Rocha Vella+43
- **T72 A Rocha - Vite Arriba - Peregrina - Bargo - Miramontes**: Poza Real de Abaixo+0; Poza Real de Abaixo (Sta. Apolonia)+0; Torrente nº 31+1; Torrente (c. Travesa Benéfica)+2; Benéfica de Conxo+2; Psiquiátrico de Conxo+3; Avda. de Ferrol (pza. Mercé)+4; Avda. de Ferrol nº 53 (Xosé Pasín)+5; Avda. de Ferrol nº 19+6; Rep. Arxentina nº 43+7; Rep. Arxentina nº 26+9; Xeneral Pardiñas nº 35+10; Xeneral Pardiñas nº 7+12; Praza de Galicia+13; Ensinanza+16; Virxe da Cerca nº 10+17; San Roque (La Salle)+20; Basquiños nº 28+21; Pastoriza nº 22+21; Avda. Castelao (parque Pablo Iglesias)+23; Avda. Castelao (Centro saúde Vite)+24; Avda. Castelao nº 26+25; Avda. Castelao nº 40+25; Gumersindo Busto Villanueva+26; Rúa da Torreira nº 2+27; Rúa da Torreira nº 31+28; Rúa da Torreira nº 53+28; Ponte do Romaño (sanatorio)+29; Ponte do Romaño (c. rúa Romaño)+29; Ponte do Romaño nº 52+30; Monte da Vila (Queiroal)+31; Monte da Vila nº 38+32; Monte da Vila 4+33; Sarela de Arriba (dir. Grixoa)+34; Peregrina 2+34; Sta. María da Peregrina+35; O Bargo 3+36; DP7804 Gatofero (st. Miramontes)+37; Miramontes (Gandarón)+38; Miramontes+39; DP7804 Gatofero (st. Santiago)+41; O Bargo 2+42

#### L6 — Vilamaior - San Marcos - San Lázaro - Os Tilos
- **T30 Noval - San Marcos - San Lázaro - Os Tilos**: C. Lorenzo N634+0; Mourentán Correos+0; H. Garcas N634+1; Lavacolla+2; Xan Xordo+4; CRTVG rotonda N634+6; San Marcos nº 37+8; Avda. de San Marcos nº 18-20+9; Costa de San Marcos (desvío)+9; Hotel Santiago Apóstol+10; Ponte de San Lázaro+11; San Lázaro (Museo Pedagóxico)+12; San Lázaro nº 61+13; Valiño nº 17+14; Rúa das Fontiñas (CEIP Monte dos Postes 1)+15; Monte dos Postes nº 8+16; Avda. Rodríguez de Viguri nº 16+17; San Caetano (parque)+20; Pastoriza nº 103A+22; Santa Clara+23; San Roque nº 21+25; Virxe da Cerca (Praza de abastos 2)+27; Fonte de San Antonio nº 3+28; Praza de Galicia nº 3+29; Rúa da Rosa+32; S. León Caracas (E. Intermodal)+33; Amor Ruibal (Pintor Laxeiro)+35; Amor Ruibal (IES Pontepedriña)+36; Restollal (rot.Luís Iglesias)+37; Restollal (Centro comercial)+38; Castiñeiriño nº 12+39; Castiñeiriño nº 50+40; Casal do Castiñeiriño+40; Casal do Castiñeiriño (viaducto)+41; Outeiro do Castiñeiriño+42; Outeiro do Castiñeiriño nº 70+42; Os Tilos (rúa Ameneiro 1)+43; Os Tilos (rúa Ameneiro 2)+43; Os Tilos (rúa Ameneiro 3 - Piscina)+44; Os Tilos (rúa Castiñeiro - Centro comercial)+45; Os Tilos (rúa Carballo - Hotel)+46; Os Tilos (rúa Carballo) T+46; Os Tilos (clínica Concheiro)+47; Os Tilos (rúa Carballo c. rúa Texo)+48; Os Tilos (rúa Carballo c. rúa Sabugueiro)+48; Os Tilos (rúa Vidueiro - Uceira)+48; Os Tilos (rúa Vidueiro 2)+49; Os Tilos (rotonda c. Cobas)+49
- **T31 Os Tilos - San Lázaro - San Marcos - Noval**: Os Tilos (rotonda c. Cobas)+0; Os Tilos (rúa Vidueiro c. Cerdeira)+0; Os Tilos (rúa Carballo nº 15)+1; Os Tilos (Hotel Los Tilos)+2; Os Tilos (saída urbanización)+3; Outeiro do Castiñeiriño nº 57+3; Castiñeiriño (c. Peleteiro)+4; Casal do Castiñeiriño (urbanización)+5; Castiñeiriño nº 61+6; Castiñeiriño nº 1+7; Paxonal nº 63+7; Paxonal nº 29-31+8; Paxonal (rot. rúa Canfranc)+9; Amor Ruibal nº 17+11; Hórreo (Est. Intermodal)+14; Hórreo (Parlamento de Galicia)+15; Hórreo nº 23+16; Ensinanza+20; Virxe da Cerca nº 10+20; San Roque (La Salle)+22; Basquiños nº 28+23; Pastoriza nº 22+23; Anxo Casal (st. pza.) 1+24; Avda. Rodríguez Viguri+26; Monte dos Postes nº 47+27; Rúa das Fontiñas (CEIP Monte dos Postes 2)+28; Valiño nº 2+30; San Lázaro (igrexa)+32; San Lázaro nº 82+33; San Lázaro (Palacio de Congresos)+34; Ponte San Lázaro+34; Costa de San Marcos (hotel Santiago Apóstol)+35; Costa de San Marcos 1+37; Costa de San Marcos 2+37; San Marcos T+38; CRTVG rotonda 1 N634+39; Xan Xordo 1+42; Lavacolla 1+44; H. Garcas 1 N634+45; Mourentán Correos 1+46; C. Lorenzo N634+48
- **T32 Vilamaior - San Marcos - San Lázaro - Os Tilos**: Vilamaior+0; Neiro (dir.SM)+1; TVG (dir. Santiago)+2; Lugar da Lagoa (camping)+3; San Marcos nº 37+6; Avda. de San Marcos nº 18-20+6; Costa de San Marcos (desvío)+7; Hotel Santiago Apóstol+8; Ponte de San Lázaro+9; San Lázaro (Museo Pedagóxico)+10; San Lázaro nº 61+11; Valiño nº 17+12; Rúa das Fontiñas (CEIP Monte dos Postes 1)+13; Monte dos Postes nº 8+14; Avda. Rodríguez de Viguri nº 16+15; San Caetano (parque)+18; Pastoriza nº 103A+20; Santa Clara+21; San Roque nº 21+23; Virxe da Cerca (Praza de abastos 2)+25; Fonte de San Antonio nº 3+26; Praza de Galicia nº 3+27; Rúa da Rosa+30; S. León Caracas (E. Intermodal)+31; Amor Ruibal (Pintor Laxeiro)+33; Amor Ruibal (IES Pontepedriña)+34; Restollal (rot.Luís Iglesias)+35; Restollal (Centro comercial)+36; Castiñeiriño nº 12+37; Castiñeiriño nº 50+38; Casal do Castiñeiriño+38; Casal do Castiñeiriño (viaducto)+39; Outeiro do Castiñeiriño+40; Outeiro do Castiñeiriño nº 70+40; Os Tilos (rúa Ameneiro 1)+41; Os Tilos (rúa Ameneiro 2)+41; Os Tilos (rúa Ameneiro 3 - Piscina)+42; Os Tilos (rúa Castiñeiro - Centro comercial)+43; Os Tilos (rúa Carballo - Hotel)+44; Os Tilos (rúa Carballo) T+44; Os Tilos (clínica Concheiro)+45; Os Tilos (rúa Carballo c. rúa Texo)+45; Os Tilos (rúa Carballo c. rúa Sabugueiro)+46; Os Tilos (rúa Vidueiro - Uceira)+46; Os Tilos (rúa Vidueiro 2)+47; Os Tilos (rotonda c. Cobas)+47
- **T33 Os Tilos - San Lázaro - San Marcos - Vilamaior**: Os Tilos (rotonda c. Cobas)+0; Os Tilos (rúa Vidueiro c. Cerdeira)+0; Os Tilos (rúa Carballo nº 15)+1; Os Tilos (Hotel Los Tilos)+2; Os Tilos (saída urbanización)+3; Outeiro do Castiñeiriño nº 57+3; Castiñeiriño (c. Peleteiro)+4; Casal do Castiñeiriño (urbanización)+5; Castiñeiriño nº 61+6; Castiñeiriño nº 1+7; Paxonal nº 63+7; Paxonal nº 29-31+8; Paxonal (rot. rúa Canfranc)+9; Amor Ruibal nº 17+11; Hórreo (Est. Intermodal)+14; Hórreo (Parlamento de Galicia)+15; Hórreo nº 23+16; Ensinanza+20; Virxe da Cerca nº 10+20; San Roque (La Salle)+22; Basquiños nº 28+23; Pastoriza nº 22+23; Anxo Casal (st. pza.) 1+24; Avda. Rodríguez Viguri+26; Monte dos Postes nº 47+27; Rúa das Fontiñas (CEIP Monte dos Postes 2)+28; Valiño nº 2+30; San Lázaro (igrexa)+32; San Lázaro nº 82+33; San Lázaro (Palacio de Congresos)+34; Ponte San Lázaro+34; Costa de San Marcos (hotel Santiago Apóstol)+35; Costa de San Marcos 1+37; Costa de San Marcos 2+37; San Marcos T+38; Lugar da Lagoa (camping) 2+40; TVG (dir. Vilamaior)+41; Neiro (dir.VM)+43; Vilamaior+44
- **T66 Bando - San Marcos - ASPAS - OS Tilos**: Bando de Arriba 1+0; Coto dos Olmos+1; Bando (c. refuxio Animais) 1+2; San Marcos nº 37+3; Avda. de San Marcos nº 18-20+5; Asilo+6; ASPAS+7; Costa de San Marcos (desvío)+8; Hotel Santiago Apóstol+10; Ponte de San Lázaro+11; San Lázaro (Museo Pedagóxico)+12; San Lázaro nº 61+13; Valiño nº 17+15; Rúa das Fontiñas (CEIP Monte dos Postes 1)+16; Monte dos Postes nº 8+17; Avda. Rodríguez de Viguri nº 16+18; San Caetano (parque)+20; Pastoriza nº 103A+21; Santa Clara+22; San Roque nº 21+24; Virxe da Cerca (Praza de abastos 2)+25; Fonte de San Antonio nº 3+26; Praza de Galicia nº 3+27; Rúa da Rosa+29; S. León Caracas (E. Intermodal)+30; Amor Ruibal (Pintor Laxeiro)+31; Amor Ruibal (IES Pontepedriña)+32; Restollal (rot.Luís Iglesias)+34; Restollal (Centro comercial)+35; Castiñeiriño nº 12+36; Castiñeiriño nº 50+38; Casal do Castiñeiriño+39; Casal do Castiñeiriño (viaducto)+40; Outeiro do Castiñeiriño+41; Outeiro do Castiñeiriño nº 70+43; Os Tilos (rúa Ameneiro 1)+44; Os Tilos (rúa Ameneiro 2)+45; Os Tilos (rúa Ameneiro 3 - Piscina)+46; Os Tilos (rúa Castiñeiro - Centro comercial)+48; Os Tilos (rúa Carballo - Hotel)+49; Os Tilos (rúa Carballo) T+50; Os Tilos (clínica Concheiro)+52; Os Tilos (rúa Carballo c. rúa Texo)+53; Os Tilos (rúa Carballo c. rúa Sabugueiro)+54; Os Tilos (rúa Vidueiro - Uceira)+55; Os Tilos (rúa Vidueiro 2)+57; Os Tilos (rotonda c. Cobas)+58
- **T34 Bando - San Marcos - San Lázaro - Os Tilos**: Bando de Arriba 1+0; Coto dos Olmos+1; Bando (c. refuxio Animais) 1+2; San Marcos nº 37+3; Avda. de San Marcos nº 18-20+5; Costa de San Marcos (desvío)+6; Hotel Santiago Apóstol+7; Ponte de San Lázaro+8; San Lázaro (Museo Pedagóxico)+10; San Lázaro nº 61+11; Valiño nº 17+12; Rúa das Fontiñas (CEIP Monte dos Postes 1)+14; Monte dos Postes nº 8+15; Avda. Rodríguez de Viguri nº 16+16; San Caetano (parque)+17; Pastoriza nº 103A+19; Santa Clara+20; San Roque nº 21+21; Virxe da Cerca (Praza de abastos 2)+22; Fonte de San Antonio nº 3+24; Praza de Galicia nº 3+25; Rúa da Rosa+26; S. León Caracas (E. Intermodal)+28; Amor Ruibal (Pintor Laxeiro)+29; Amor Ruibal (IES Pontepedriña)+30; Restollal (rot.Luís Iglesias)+31; Restollal (Centro comercial)+33; Castiñeiriño nº 12+34; Castiñeiriño nº 50+35; Casal do Castiñeiriño+36; Casal do Castiñeiriño (viaducto)+38; Outeiro do Castiñeiriño+39; Outeiro do Castiñeiriño nº 70+40; Os Tilos (rúa Ameneiro 1)+42; Os Tilos (rúa Ameneiro 2)+43; Os Tilos (rúa Ameneiro 3 - Piscina)+44; Os Tilos (rúa Castiñeiro - Centro comercial)+45; Os Tilos (rúa Carballo - Hotel)+47; Os Tilos (rúa Carballo) T+48; Os Tilos (clínica Concheiro)+49; Os Tilos (rúa Carballo c. rúa Texo)+50; Os Tilos (rúa Carballo c. rúa Sabugueiro)+52; Os Tilos (rúa Vidueiro - Uceira)+53; Os Tilos (rúa Vidueiro 2)+54; Os Tilos (rotonda c. Cobas)+56
- **T35 Os Tilos - S. Lázaro - S. Marcos - Pousada - Bando**: Os Tilos (rotonda c. Cobas)+0; Os Tilos (rúa Vidueiro c. Cerdeira)+0; Os Tilos (rúa Carballo nº 15)+1; Os Tilos (Hotel Los Tilos)+2; Os Tilos (saída urbanización)+3; Outeiro do Castiñeiriño nº 57+3; Castiñeiriño (c. Peleteiro)+4; Casal do Castiñeiriño (urbanización)+5; Castiñeiriño nº 61+6; Castiñeiriño nº 1+7; Paxonal nº 63+7; Paxonal nº 29-31+8; Paxonal (rot. rúa Canfranc)+9; Amor Ruibal nº 17+11; Hórreo (Est. Intermodal)+14; Hórreo (Parlamento de Galicia)+15; Hórreo nº 23+16; Ensinanza+20; Virxe da Cerca nº 10+20; San Roque (La Salle)+22; Basquiños nº 28+23; Pastoriza nº 22+23; Anxo Casal (st. pza.) 1+24; Avda. Rodríguez Viguri+26; Monte dos Postes nº 47+27; Rúa das Fontiñas (CEIP Monte dos Postes 2)+28; Valiño nº 2+30; San Lázaro (igrexa)+32; San Lázaro nº 82+33; San Lázaro (Palacio de Congresos)+34; Ponte San Lázaro+34; Costa de San Marcos (hotel Santiago Apóstol)+35; Costa de San Marcos 1+37; Costa de San Marcos 2+37; San Marcos T+38; Bando (c. refuxio Animais) 2+40; Bando (igrexa) 2+41; Pousada 2+43; Bando de Arriba 4+44; Bando de Arriba 2+45
- **T36 Os Tilos - San Lázaro - ASPAS - San Marcos**: Os Tilos (rotonda c. Cobas)+0; Os Tilos (rúa Vidueiro c. Cerdeira)+0; Os Tilos (rúa Carballo nº 15)+1; Os Tilos (Hotel Los Tilos)+2; Os Tilos (saída urbanización)+3; Outeiro do Castiñeiriño nº 57+3; Castiñeiriño (c. Peleteiro)+4; Casal do Castiñeiriño (urbanización)+5; Castiñeiriño nº 61+6; Castiñeiriño nº 1+7; Paxonal nº 63+7; Paxonal nº 29-31+8; Paxonal (rot. rúa Canfranc)+9; Amor Ruibal nº 17+11; Hórreo (Est. Intermodal)+14; Hórreo (Parlamento de Galicia)+15; Hórreo nº 23+16; Ensinanza+20; Virxe da Cerca nº 10+20; San Roque (La Salle)+22; Basquiños nº 28+23; Pastoriza nº 22+23; Anxo Casal (st. pza.) 1+24; Avda. Rodríguez Viguri+26; Monte dos Postes nº 47+27; Rúa das Fontiñas (CEIP Monte dos Postes 2)+28; Valiño nº 2+30; San Lázaro (igrexa)+32; San Lázaro nº 82+33; San Lázaro (Palacio de Congresos)+34; Ponte San Lázaro+34; Costa de San Marcos (hotel Santiago Apóstol)+35; Costa de San Marcos 1+37; Asilo+38; ASPAS+39; Costa de San Marcos 2+40; San Marcos T+41

#### L7 — Valle Inclán - Sar - Aríns - Fornás
- **T52 Valle Inclán - Sar - Aríns**: Valle Inclán (dársena autobuses)+0; Valle Inclán (La Salle)+0; Virxe da Cerca (Praza de abastos 1)+1; Fonte de San Antonio nº 3+2; Praza de Galicia nº 3+3; Rúa da Rosa+5; Rúa Antonio Casares+6; Bernardo Barreiro (Instituto)+8; Curros Enríquez (c. Castrón Douro)+8; Rúa de Sar de Afora nº 90+9; Colexiata de Sar+10; Ponte de Sar nº 22+11; Ponte de Sar nº 46+12; Rúa do Cruceiro de Sar nº 4 (c. Picaños)+12; Rúa do Cruceiro de Sar nº 38+13; Cruceiro de Sar+14; Rúa de Sandino nº 62A+14; Rúa de Sandino nº 134 (Cima da Vila)+15; Ponte Marzán (dir. Aríns)+16; Grandeira+17; A Devesa nº 26+18; A Devesa (c. Senande 1)+19; Andrade (c. Vilacova)+20; Andrade nº 25 (igresario)+20; Coto da Nai nº 12+21; Rúa San Martiño 1+22; Teleclub T+22; Lobio+23; A Pena+24; Rúa San Martiño (c. Agra das Lamas)+25; Agra dos Campos (c. Senande)+26; Monte do Gozo 1+27; Rúa das Estrelas (c. rúa da Seitura)+27
- **T53 Aríns - Sar - Valle Inclán**: Rúa das Estrelas (c. rúa da Seitura)+0; Rúa de Senande (c. rúa da Seitura)+0; Sanxuás 1+2; Sanxuás 2+4; Torrebranca+4; Torrebranca (rúa da Obrigada)+5; Teleclub+7; Rúa San Martiño+8; Coto da Nai+8; Andrade (igresario)+9; Andrade nº 10+10; A Devesa (c. Senande)+10; A Devesa+11; Grandeira - A Devesa+12; Ponte Marzán+13; Cima da Vila+13; Rúa de Sandino nº 57+14; Cruceiro de Sar (dir. centro)+15; Rúa do Cruceiro de Sar (fr. nº 38)+15; Rúa do Cruceiro de Sar (c. Picaños)+16; Ponte de Sar nº 55+16; Ponte de Sar nº 41+17; Colexiata de Sar (dir. centro)+18; Rúa de Sar de Afora nº 18+18; Curros Enríquez nº 25+19; Curros Enríquez+20; Hórreo nº 23+21; Ensinanza+22; Virxe da Cerca nº 10+23; Valle Inclán (dársena autobuses)+24
- **T54 Valle Inclán - Sar - Angrois - Aríns**: Valle Inclán (dársena autobuses)+0; Valle Inclán (La Salle)+0; Virxe da Cerca (Praza de abastos 1)+1; Fonte de San Antonio nº 3+2; Praza de Galicia nº 3+3; Rúa da Rosa+5; Rúa Antonio Casares+6; Bernardo Barreiro (Instituto)+7; Curros Enríquez (c. Castrón Douro)+7; Rúa de Sar de Afora nº 90+8; Colexiata de Sar+9; Ponte de Sar nº 22+10; Ponte de Sar nº 46+11; Rúa do Cruceiro de Sar nº 4 (c. Picaños)+11; Rúa do Cruceiro de Sar nº 38+12; Cruceiro de Sar+13; Camiño Real de Angrois nº 40+14; Camiño Real de Angrois nº 64+14; A Grandeira (st. Aríns)+15; Rúa de Sandino nº 62A+17; Rúa de Sandino nº 134 (Cima da Vila)+17; Ponte Marzán (dir. Aríns)+18; Grandeira+19; A Devesa nº 26+20; A Devesa (c. Senande 1)+21; Andrade (c. Vilacova)+22; Andrade nº 25 (igresario)+23; Coto da Nai nº 12+23; Rúa San Martiño 1+24; Teleclub T+24; Lobio+25; A Pena+26; Rúa San Martiño (c. Agra das Lamas)+27; Agra dos Campos (c. Senande)+28; Monte do Gozo 1+29; Rúa das Estrelas (c. rúa da Seitura)+29
- **T55 Aríns - Angrois - Sar - Valle Inclán**: Rúa das Estrelas (c. rúa da Seitura)+0; Rúa de Senande (c. rúa da Seitura)+0; Sanxuás 1+2; Sanxuás 2+4; Torrebranca+4; Torrebranca (rúa da Obrigada)+5; Teleclub+7; Rúa San Martiño+8; Coto da Nai+8; Andrade (igresario)+9; Andrade nº 10+10; A Devesa (c. Senande)+10; A Devesa+11; Grandeira - A Devesa+12; Ponte Marzán+13; Cima da Vila+13; Rúa de Sandino nº 57+14; A Grandeira+17; Camiño Real de Angrois nº 57+18; Camiño Real de Angrois nº 29+19; Cruceiro de Sar (dir. centro)+20; Rúa do Cruceiro de Sar (fr. nº 38)+28; Rúa do Cruceiro de Sar (c. Picaños)+29; Ponte de Sar nº 55+29; Ponte de Sar nº 41+30; Colexiata de Sar (dir. centro)+30; Rúa de Sar de Afora nº 18+31; Curros Enríquez nº 25+32; Curros Enríquez+32; Hórreo nº 23+33; Ensinanza+35; Virxe da Cerca nº 10+35; Valle Inclán (dársena autobuses)+36
- **T56 Valle Inclán - Sar - Aríns - Fornás**: Valle Inclán (dársena autobuses)+0; Valle Inclán (La Salle)+1; Virxe da Cerca (Praza de abastos 1)+2; Fonte de San Antonio nº 3+3; Praza de Galicia nº 3+5; Rúa da Rosa+7; Rúa Antonio Casares+8; Bernardo Barreiro (Instituto)+9; Curros Enríquez (c. Castrón Douro)+10; Rúa de Sar de Afora nº 90+11; Colexiata de Sar+12; Ponte de Sar nº 22+12; Ponte de Sar nº 46+13; Rúa do Cruceiro de Sar nº 4 (c. Picaños)+13; Rúa do Cruceiro de Sar nº 38+14; Cruceiro de Sar+14; Rúa de Sandino nº 62A+15; Rúa de Sandino nº 134 (Cima da Vila)+16; Ponte Marzán (dir. Aríns)+16; Grandeira+17; A Devesa nº 26+18; A Devesa (c. Senande 1)+18; Andrade (c. Vilacova)+19; Andrade nº 25 (igresario)+20; Coto da Nai nº 12+20; Rúa San Martiño 1+21; Teleclub T+21; A Cacharela (dir. Fornás)+23; Costa Aríns c. Rego Miguel+24; Costa de Aríns (dir. Fornás)+25; Fornás+25; O Aramio+27; Sobríns+28; Lobio (cruce)+29; Pasadoiro (c. San Martiño)+29
- **T57 Fornás - Aríns - Sar - Valle Inclán**: Pasadoiro (c. San Martiño)+0; Teleclub+1; Rúa San Martiño+2; Coto da Nai+2; Andrade (igresario)+3; Andrade nº 10+3; A Devesa (c. Senande)+4; A Devesa+5; Grandeira - A Devesa+5; Ponte Marzán+6; Cima da Vila+6; Rúa de Sandino nº 57+7; Cruceiro de Sar (dir. centro)+8; Rúa do Cruceiro de Sar (fr. nº 38)+8; Rúa do Cruceiro de Sar (c. Picaños)+9; Ponte de Sar nº 55+9; Ponte de Sar nº 41+10; Colexiata de Sar (dir. centro)+11; Rúa de Sar de Afora nº 18+11; Curros Enríquez nº 25+12; Curros Enríquez+12; Hórreo nº 23+13; Ensinanza+15; Virxe da Cerca nº 10+16; Valle Inclán (dársena autobuses)+17
- **T76 Teleclub - Fornás - Valle Inclán**: Teleclub T+0; A Cacharela (dir. Fornás)+1; Costa Aríns c. Rego Miguel+2; Costa de Aríns (dir. Fornás)+3; Fornás+4; O Aramio+5; Sobríns+6; Lobio (cruce)+8; Pasadoiro (c. San Martiño)+8; Teleclub+10; Rúa San Martiño+10; Coto da Nai+11; Andrade (igresario)+11; Andrade nº 10+12; A Devesa (c. Senande)+12; A Devesa+13; Grandeira - A Devesa+14; Ponte Marzán+14; Cima da Vila+15; Rúa de Sandino nº 57+15; Cruceiro de Sar (dir. centro)+16; Rúa do Cruceiro de Sar (fr. nº 38)+17; Rúa do Cruceiro de Sar (c. Picaños)+17; Ponte de Sar nº 55+18; Ponte de Sar nº 41+18; Colexiata de Sar (dir. centro)+19; Rúa de Sar de Afora nº 18+20; Curros Enríquez nº 25+20; Curros Enríquez+21; Hórreo nº 23+22; Ensinanza+24; Virxe da Cerca nº 10+24; Valle Inclán (dársena autobuses)+26

#### L8 — Grixoa - Camino dos Vilares - Sta. Lucía - Susana
- **T44 Camiño dos Vilares - Santa Lucía - Susana**: Rúa do Tambre (c. rúa das Mulas)+0; Rúa do Tambre (c. Cañoteira)+0; Rúa do Tambre nº 61+1; Rúa do Río nº 26+2; Rúa do Río nº 60+2; Camiño dos Vilares nº 133+3; Camiño dos Vilares nº 103+3; Camiño dos Vilares nº 27+4; Cima da Eira+5; Federico García Lorca nº 21+5; Federico García Lorca nº 8+6; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+10; Santa Clara+11; San Roque nº 21+11; Virxe da Cerca (Praza de abastos 1)+13; Fonte de San Antonio nº 3+14; Praza de Galicia nº 3+14; Rúa da Rosa+16; S. León Caracas (E. Intermodal)+17; Amor Ruibal (Pintor Laxeiro)+18; Amor Ruibal (IES Pontepedriña)+19; Restollal (rot.Luís Iglesias)+19; Restollal (Centro comercial)+21; Castiñeiriño nº 12+21; Avda. Santiago de Cuba (rúa Cantarrá)+22; Santa Lucía (Pontillón 2)+24; Santa Lucía nº 34+24; Bornais (rotonda)+25; Santa Lucía nº 106+26; N-525 (cruce estrada San Xulián 2)+27; Marrozos 3+28; Marrozos 4 (Pajuela)+29; As Pereiras 2+30; N-525 (km. 334)+31; Susana (rúa de Sergude 2)+32; Susana (cabecera)+33
- **T45 Susana - Santa Lucía - Camiño dos Vilares**: Susana (cabecera)+0; Susana (rúa de Sergude 1)+0; N-525 (El Aparcadero)+1; As Pereiras 1+3; Marrozos 1 (Pajuela)+3; Marrozos 2+4; N-525 (cruce estrada San Xulián 1)+5; Santa Lucía (Piñeiro do Eixo)+6; Piñeiro (rúa do Padronés nº 25)+6; Piñeiro (rúa do Padronés nº 2)+7; Santa Lucía (hotel)+8; Santa Lucía (Pontillón 1)+8; Avda. Santiago de Cuba (Lamas de Abade)+10; Castiñeiriño nº 1+11; Paxonal nº 63+11; Paxonal nº 29-31+12; Paxonal (rot. rúa Canfranc)+13; Amor Ruibal nº 17+14; Hórreo (Est. Intermodal)+15; Hórreo (Parlamento de Galicia)+16; Hórreo nº 23+17; Ensinanza+19; Virxe da Cerca nº 10+20; San Roque (La Salle)+21; Basquiños nº 28+22; Pastoriza nº 22+23; Avda. Castelao (parque Pablo Iglesias)+24; Federico García Lorca nº 14+27; Federico García Lorca nº 20+29; Chan de Curros nº 2A+31; Camiño dos Vilares nº 36+31; Camiño dos Vilares nº 88+32; Camiño dos Vilares (Follas Novas)+33; Camiño dos Vilares nº 172+33; Camiño dos Vilares (Cañoteira)+34; Camiño dos Vilares (rúa dos Vilares)+35; Camiño dos Vilares (rúa do Tambre)+35; Rúa do Tambre (c. rúa das Mulas)+36
- **T46 Funeraria - Camiño Vilares - Sta. Lucía - Susana**: Tanatorio de Boisaca+0; Rúa do Tambre (c. rúa das Mulas)+1; Rúa do Tambre (c. Cañoteira)+2; Rúa do Tambre nº 61+2; Rúa do Río nº 26+3; Rúa do Río nº 60+4; Camiño dos Vilares nº 133+4; Camiño dos Vilares nº 103+5; Camiño dos Vilares nº 27+6; Cima da Eira+6; Federico García Lorca nº 21+7; Federico García Lorca nº 8+7; Avda. Castelao (García Lorca)+10; Pastoriza nº 103A+12; Santa Clara+13; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+14; Fonte de San Antonio nº 3+15; Praza de Galicia nº 3+16; Rúa da Rosa+18; S. León Caracas (E. Intermodal)+18; Amor Ruibal (Pintor Laxeiro)+20; Amor Ruibal (IES Pontepedriña)+20; Restollal (rot.Luís Iglesias)+21; Restollal (Centro comercial)+22; Castiñeiriño nº 12+23; Avda. Santiago de Cuba (rúa Cantarrá)+24; Santa Lucía (Pontillón 2)+25; Santa Lucía nº 34+26; Bornais (rotonda)+27; Santa Lucía nº 106+28; N-525 (cruce estrada San Xulián 2)+29; Marrozos 3+30; Marrozos 4 (Pajuela)+30; As Pereiras 2+31; N-525 (km. 334)+32; Susana (rúa de Sergude 2)+33; Susana (cabecera)+34
- **T74 Susana - Tanatorio**: Susana (cabecera)+0; Susana (rúa de Sergude 1)+0; N-525 (El Aparcadero)+1; As Pereiras 1+3; Marrozos 1 (Pajuela)+3; Marrozos 2+4; N-525 (cruce estrada San Xulián 1)+5; Santa Lucía (Piñeiro do Eixo)+6; Piñeiro (rúa do Padronés nº 25)+6; Piñeiro (rúa do Padronés nº 2)+7; Santa Lucía (hotel)+8; Santa Lucía (Pontillón 1)+8; Avda. Santiago de Cuba (Lamas de Abade)+10; Castiñeiriño nº 1+11; Paxonal nº 63+11; Paxonal nº 29-31+12; Paxonal (rot. rúa Canfranc)+13; Amor Ruibal nº 17+14; Hórreo (Est. Intermodal)+15; Hórreo (Parlamento de Galicia)+16; Hórreo nº 23+17; Ensinanza+19; Virxe da Cerca nº 10+20; San Roque (La Salle)+21; Basquiños nº 28+22; Pastoriza nº 22+23; Avda. Castelao (parque Pablo Iglesias)+24; Federico García Lorca nº 14+27; Federico García Lorca nº 20+29; Chan de Curros nº 2A+31; Camiño dos Vilares nº 36+31; Camiño dos Vilares nº 88+32; Camiño dos Vilares (Follas Novas)+33; Camiño dos Vilares nº 172+33; Camiño dos Vilares (Cañoteira)+34; Camiño dos Vilares (rúa dos Vilares)+35; Camiño dos Vilares (rúa do Tambre)+35; Rúa do Tambre nº 175+36; Rúa do Tambre nº 197+37; Vía Marconi+37; Vía La Cierva+38; José Villar Granjel (c. Vía La Cierva)+39; José Villar Granjel (c. Ignacio Rivas Marqués)+40; Tanatorio de Boisaca+41
- **T47 C. Vilares - CIFP Compostela - Sta. Lucía - Susana**: Rúa do Tambre (c. rúa das Mulas)+0; Rúa do Tambre (c. Cañoteira)+0; Rúa do Tambre nº 61+1; Rúa do Río nº 26+2; Rúa do Río nº 60+2; Camiño dos Vilares nº 133+3; Camiño dos Vilares nº 103+3; Camiño dos Vilares nº 27+4; Cima da Eira+5; Federico García Lorca nº 21+5; Federico García Lorca nº 8+6; Avda. Castelao (García Lorca)+9; Pastoriza nº 103A+10; Santa Clara+11; San Roque nº 21+11; Virxe da Cerca (Praza de abastos 1)+13; Fonte de San Antonio nº 3+14; Praza de Galicia nº 3+14; Rúa da Rosa+16; S. León Caracas (E. Intermodal)+17; Amor Ruibal (Pintor Laxeiro)+18; Amor Ruibal (IES Pontepedriña)+19; Restollal (rot.Luís Iglesias)+19; Restollal (Centro comercial)+21; Castiñeiriño nº 12+21; Lamas de Abade 1 (CIFP Compostela)+25; Avda. Santiago de Cuba (rúa Cantarrá)+29; Santa Lucía (Pontillón 2)+31; Santa Lucía nº 34+31; Bornais (rotonda)+32; Santa Lucía nº 106+33; N-525 (cruce estrada San Xulián 2)+34; Marrozos 3+35; Marrozos 4 (Pajuela)+36; As Pereiras 2+37; N-525 (km. 334)+37; Susana (rúa de Sergude 2)+39; Susana (cabecera)+39
- **T48 Susana - Sta. Lucía - CIFP Compostela - C. Vilares**: Susana (cabecera)+0; Susana (rúa de Sergude 1)+0; N-525 (El Aparcadero)+1; As Pereiras 1+3; Marrozos 1 (Pajuela)+3; Marrozos 2+4; N-525 (cruce estrada San Xulián 1)+5; Santa Lucía (Piñeiro do Eixo)+6; Piñeiro (rúa do Padronés nº 25)+6; Piñeiro (rúa do Padronés nº 2)+7; Santa Lucía (hotel)+8; Santa Lucía (Pontillón 1)+8; Avda. Santiago de Cuba (Lamas de Abade)+10; Lamas de Abade 2 (CIFP Compostela)+12; Castiñeiriño nº 1+17; Paxonal nº 63+18; Paxonal nº 29-31+18; Paxonal (rot. rúa Canfranc)+19; Amor Ruibal nº 17+20; Hórreo (Est. Intermodal)+22; Hórreo (Parlamento de Galicia)+23; Hórreo nº 23+24; Ensinanza+26; Virxe da Cerca nº 10+26; San Roque (La Salle)+28; Basquiños nº 28+29; Pastoriza nº 22+29; Avda. Castelao (parque Pablo Iglesias)+30; Federico García Lorca nº 14+33; Federico García Lorca nº 20+36; Chan de Curros nº 2A+37; Camiño dos Vilares nº 36+38; Camiño dos Vilares nº 88+39; Camiño dos Vilares (Follas Novas)+39; Camiño dos Vilares nº 172+40; Camiño dos Vilares (Cañoteira)+41; Camiño dos Vilares (rúa dos Vilares)+41; Camiño dos Vilares (rúa do Tambre)+42; Rúa do Tambre (c. rúa das Mulas)+42
- **T49 Susana - Sta. Lucía - CIFP/Lamas Abade - C. Vilares**: Susana (cabecera)+0; Susana (rúa de Sergude 1)+0; N-525 (El Aparcadero)+1; As Pereiras 1+3; Marrozos 1 (Pajuela)+3; Marrozos 2+4; N-525 (cruce estrada San Xulián 1)+5; Santa Lucía (Piñeiro do Eixo)+6; Piñeiro (rúa do Padronés nº 25)+6; Piñeiro (rúa do Padronés nº 2)+7; Santa Lucía (hotel)+8; Santa Lucía (Pontillón 1)+8; Avda. Santiago de Cuba (Lamas de Abade)+10; Lamas de Abade 1 (CIFP Compostela)+11; Raiola (IES Lamas de Abade)+11; Lamas de Abade 2 (CIFP Compostela)+12; Castiñeiriño nº 1+13; Paxonal nº 63+14; Paxonal nº 29-31+15; Paxonal (rot. rúa Canfranc)+16; Amor Ruibal nº 17+17; Hórreo (Est. Intermodal)+19; Hórreo (Parlamento de Galicia)+20; Hórreo nº 23+21; Ensinanza+22; Virxe da Cerca nº 10+23; San Roque (La Salle)+24; Basquiños nº 28+27; Pastoriza nº 22+29; Avda. Castelao (parque Pablo Iglesias)+31; Federico García Lorca nº 14+31; Federico García Lorca nº 20+32; Chan de Curros nº 2A+33; Camiño dos Vilares nº 36+33; Camiño dos Vilares nº 88+34; Camiño dos Vilares (Follas Novas)+35; Camiño dos Vilares nº 172+35; Camiño dos Vilares (Cañoteira)+36; Camiño dos Vilares (rúa dos Vilares)+37; Camiño dos Vilares (rúa do Tambre)+37; Rúa do Tambre (c. rúa das Mulas)+38
- **T50 Grixoa - Camino dos Vilares - Sta. Lucía - Susana**: Albudiño nº 12+0; Albudiño nº 17 (dir. Santiago)+0; Santa María de Grixoa (Ponte Vilar)+1; Santa María de Grixoa (Valiña)+2; A Ponte+3; A Ponte nº 24+3; Marzo de Arriba 1+6; Son de Abaixo 1+8; Son de Abaixo 2+9; Son de abaixo 3 (Escarabuña)+9; Rebordaos+10; Rúa do Tambre (c. rúa das Mulas)+13; Rúa do Tambre (c. Cañoteira)+14; Rúa do Tambre nº 61+14; Rúa do Río nº 26+15; Rúa do Río nº 60+16; Camiño dos Vilares nº 133+16; Camiño dos Vilares nº 103+17; Camiño dos Vilares nº 27+17; Cima da Eira+18; Federico García Lorca nº 21+19; Federico García Lorca nº 8+19; Avda. Castelao (García Lorca)+22; Pastoriza nº 103A+24; Santa Clara+25; San Roque nº 21+25; Virxe da Cerca (Praza de abastos 1)+26; Fonte de San Antonio nº 3+27; Praza de Galicia nº 3+28; Rúa da Rosa+30; S. León Caracas (E. Intermodal)+30; Amor Ruibal (Pintor Laxeiro)+32; Amor Ruibal (IES Pontepedriña)+32; Restollal (rot.Luís Iglesias)+33; Restollal (Centro comercial)+34; Castiñeiriño nº 12+35; Avda. Santiago de Cuba (rúa Cantarrá)+36; Santa Lucía (Pontillón 2)+37; Santa Lucía nº 34+38; Bornais (rotonda)+39; Santa Lucía nº 106+40; N-525 (cruce estrada San Xulián 2)+41; Marrozos 3+41; Marrozos 4 (Pajuela)+42; As Pereiras 2+43; N-525 (km. 334)+44; Susana (rúa de Sergude 2)+45; Susana (cabecera)+46
- **T51 Susana - Sta. Lucía - Camiño Vilares - Os Vilares**: Susana (cabecera)+0; Susana (rúa de Sergude 1)+0; N-525 (El Aparcadero)+1; As Pereiras 1+3; Marrozos 1 (Pajuela)+3; Marrozos 2+4; N-525 (cruce estrada San Xulián 1)+5; Santa Lucía (Piñeiro do Eixo)+6; Piñeiro (rúa do Padronés nº 25)+6; Piñeiro (rúa do Padronés nº 2)+7; Santa Lucía (hotel)+8; Santa Lucía (Pontillón 1)+8; Avda. Santiago de Cuba (Lamas de Abade)+10; Castiñeiriño nº 1+11; Paxonal nº 63+11; Paxonal nº 29-31+12; Paxonal (rot. rúa Canfranc)+13; Amor Ruibal nº 17+14; Hórreo (Est. Intermodal)+15; Hórreo (Parlamento de Galicia)+16; Hórreo nº 23+17; Ensinanza+19; Virxe da Cerca nº 10+20; San Roque (La Salle)+21; Basquiños nº 28+22; Pastoriza nº 22+23; Avda. Castelao (parque Pablo Iglesias)+24; Federico García Lorca nº 14+27; Federico García Lorca nº 20+29; Chan de Curros nº 2A+31; Camiño dos Vilares nº 36+31; Camiño dos Vilares nº 88+32; Camiño dos Vilares (Follas Novas)+33; Camiño dos Vilares nº 172+33; Camiño dos Vilares (Cañoteira)+34; Camiño dos Vilares (rúa dos Vilares)+35; Rúa dos Vilares nº 42+35; Rúa dos Vilares nº 60+36; Rúa dos Vilares nº 78+37; Rúa dos Vilares nº 65+37; Rúa dos Vilares nº 45+38; Camiño dos Vilares (rúa do Tambre)+39; Rúa do Tambre (c. rúa das Mulas)+40
- **T73 Tanatorio - CIFP - Susana**: Tanatorio de Boisaca+0; Rúa do Tambre (c. rúa das Mulas)+1; Rúa do Tambre (c. Cañoteira)+2; Rúa do Tambre nº 61+2; Rúa do Río nº 26+3; Rúa do Río nº 60+4; Camiño dos Vilares nº 133+4; Camiño dos Vilares nº 103+5; Camiño dos Vilares nº 27+6; Cima da Eira+6; Federico García Lorca nº 21+7; Federico García Lorca nº 8+7; Avda. Castelao (García Lorca)+10; Pastoriza nº 103A+12; Santa Clara+13; San Roque nº 21+13; Virxe da Cerca (Praza de abastos 1)+14; Fonte de San Antonio nº 3+15; Praza de Galicia nº 3+16; Rúa da Rosa+18; S. León Caracas (E. Intermodal)+18; Amor Ruibal (Pintor Laxeiro)+20; Amor Ruibal (IES Pontepedriña)+20; Restollal (rot.Luís Iglesias)+21; Restollal (Centro comercial)+22; Castiñeiriño nº 12+23; Lamas de Abade 1 (CIFP Compostela)+26; Avda. Santiago de Cuba (rúa Cantarrá)+30; Santa Lucía (Pontillón 2)+32; Santa Lucía nº 34+32; Bornais (rotonda)+33; Santa Lucía nº 106+34; N-525 (cruce estrada San Xulián 2)+35; Marrozos 3+36; Marrozos 4 (Pajuela)+37; As Pereiras 2+38; N-525 (km. 334)+39; Susana (rúa de Sergude 2)+40; Susana (cabecera)+41
- **T75 Vilares Tanatorio - Lamas - Susana**: recorrido corrupto en la fuente oficial (salta de «Marrozos 2+3» a «Camiño dos Vilares+3», unos 7 km en 0 min, y el nombre no coincide con el inicio en Susana); no lo uses para calcular rutas ni horarios hasta que STELA lo corrija.

#### L9 — Figueiras - Casas Novas - Valle Inclán
- **T18 Valle Inclán - Casas Novas - Figueiras**: Valle Inclán (dársena autobuses)+0; Valle Inclán (La Salle)+0; Virxe da Cerca (Praza de abastos 1)+1; Fonte de San Antonio nº 3+3; Senra nº 14+4; San Clemente (IES Rosalía de Castro)+6; Galeras nº 16A+8; Galeras nº 38+8; Campo de Sta. Isabel (campo de fútbol)+11; Ponte da Asén+11; Costa de Sta. Isabel nº 18+12; Casas Novas nº 10+12; Casas Novas nº 53+13; Sto. Ignacio do Monte+15; Casas Novas nº 55+16; Monte Pío (st. Figueiras)+17; Carme de Abaixo (c. Monte Pío)+18; Casas do Rego 2+18; Bar de Abaixo 2+20; Bar de Arriba 2+21; Sarela (c. Pedroso) 2+22; As Moas de Arriba 2+23; Correxíns 2+24; Codesedas 3+25; Codesedas 4+25; Xulacasa 2+26; Figueiras (dir. Folgoso)+26; Figueiras (igrexa) 2+27; Estrada de Brins 2+28; Folgoso+29
- **T19 Figueiras - Casas Novas - Valle Inclán**: Folgoso+0; Estrada de Brins 1+0; Figueiras (igrexa) 1+1; Figueiras (dir. Santiago)+2; Xulacasa 1+3; Codesedas 1+3; Codesedas 2+4; Correxíns 1+5; As Moas de Arriba 1+6; Sarela (c. Pedroso) 1+7; Bar de Arriba 1+8; Bar de Abaixo 1+9; Casas do Rego 1+10; Carme de Abaixo nº 25+10; Monte Pío+11; Casas Novas nº 53+12; Sto. Ignacio do Monte+13; Casas Novas nº 55+14; Casas Novas (Monte Pío)+15; Costa de Sta. Isabel nº 16+16; Campo de Sta. Isabel nº 8+16; Galeras (c. Domingo García Sabell)+19; Galeras nº 5+20; San Clemente (Alameda)+22; Senra nº 13+24; Ensinanza+27; Virxe da Cerca nº 10+28; Valle Inclán (dársena autobuses)+29

### Horarios (salidas de cabecera)


#### 1A — Barciela - Nemenzo - Son - Tambre
- **T58 Barciela - Nemenzo - Son - Tambre**
  - L: 06:45 08:15 09:45 11:15 12:45 14:15 15:45 17:15 18:45 20:15 21:45
  - S: 06:45 08:15 09:45 11:15 12:45 14:15
  - D: —
- **T59 Polígono Industrial Tambre - Son - Nemenzo - Barciela**
  - L: 07:30 09:00 10:30 12:00 13:30 15:00 16:30 18:00 19:30 21:00 22:30
  - S: 07:30 09:00 10:30 12:00 13:30 15:00
  - D: —

#### 5A — Sta. Cristina de Fecha - Lamascal - Vrins - Pardaces
- **T60 Sta. Cristina de Fecha - Lamascal - Pardaces - Romaño**
  - L: 06:50 07:50 08:50 09:50 11:50 13:50 14:50 15:50 17:50 19:50 21:50
  - S: 06:50 08:50 09:50 11:50 13:50 14:50
  - D: —
- **T61 Romaño - Pardaces - Lamascal - Sta. Cristina de Fecha**
  - L: 07:20 08:20 09:20 10:20 12:20 14:20 15:20 16:20 18:20 20:20 22:20
  - S: 07:20 09:20 10:20 12:20 14:20 15:20
  - D: —

#### 8A — Vixoi - O Eixo - Santa Lucía
- **T62 Vixoi - O Eixo - Santa Lucía**
  - L: 07:10 08:10 08:40 09:10 11:10 13:10 14:10 16:10 18:10 20:10 22:10
  - S: 07:10 08:10 08:40 10:40 12:40 14:40
  - D: —
- **T63 Santa Lucía - O Eixo - Vixoi**
  - L: 07:25 08:25 08:55 09:25 11:25 13:25 14:25 16:25 18:25 20:25 22:25
  - S: 07:25 08:25 08:55 10:55 12:55 14:55
  - D: —

#### C1 — Circular C. Francés - Fontiñas - Ensanche
- **T8 Circular C. Francés - Fontiñas - Ensanche**
  - L: 06:45 06:57 07:00 07:09 07:15 07:21 07:30 07:33 07:45 07:57 08:00 08:09 08:15 08:21 08:30 08:33 08:45 08:57 09:00 09:09 09:15 09:21 09:30 09:33 09:45 09:57 10:00 10:09 10:15 10:21 10:30 10:33 10:45 10:57 11:00 11:09 11:15 11:21 11:30 11:33 11:45 11:57 12:00 12:09 12:15 12:21 12:30 12:33 12:45 12:57 13:00 13:09 13:15 13:21 13:30 13:33 13:45 13:57 14:00 14:09 14:15 14:21 14:30 14:33 14:45 14:57 15:00 15:09 15:15 15:21 15:30 15:33 15:45 15:57 16:00 16:09 16:15 16:21 16:30 16:33 16:45 16:57 17:00 17:09 17:15 17:21 17:30 17:33 17:45 17:57 18:00 18:09 18:15 18:21 18:30 18:33 18:45 18:57 19:00 19:09 19:15 19:21 19:30 19:33 19:45 19:57 20:00 20:09 20:15 20:21 20:30 20:33 20:45 20:57 21:00 21:09 21:15 21:21 21:30 21:33 21:45 21:57 22:00 22:09 22:15 22:21 22:30 22:33 22:45 22:57 23:00
  - S: 06:40 06:45 07:00 07:15 07:20 07:30 07:40 07:45 08:00 08:15 08:20 08:30 08:40 08:45 09:00 09:15 09:20 09:30 09:40 09:45 10:00 10:15 10:20 10:30 10:40 10:45 11:00 11:15 11:20 11:30 11:40 11:45 12:00 12:15 12:20 12:30 12:40 12:45 13:00 13:15 13:20 13:30 13:40 13:45 14:00 14:15 14:20 14:30 14:40 14:45 15:00 15:15 15:20 15:30 15:40 15:45 16:00 16:15 16:20 16:30 16:40 16:45 17:00 17:15 17:20 17:30 17:40 17:45 18:00 18:15 18:20 18:30 18:40 18:45 19:00 19:15 19:20 19:30 19:40 19:45 20:00 20:15 20:20 20:30 20:40 20:45 21:00 21:15 21:20 21:30 21:40 21:45 22:00 22:15 22:20 22:30 22:40 22:45 23:00
  - D: 08:00 08:20 08:40 09:00 09:20 09:40 10:00 10:20 10:40 11:00 11:20 11:40 12:00 12:20 12:40 13:00 13:20 13:40 14:00 14:20 14:40 15:00 15:20 15:40 16:00 16:20 16:40 17:00 17:20 17:40 18:00 18:20 18:40 19:00 19:20 19:40 20:00 20:20 20:40 21:00 21:20 21:40 22:00 22:20 22:40 23:00

#### C2 — Circular Fontiñas - Hospitais - Campus - Vite
- **T9 Circular Fontiñas - Hospitales - Campus - Vite**
  - L: 06:20 06:40 07:00 07:20 07:40 08:00 08:20 08:40 09:00 09:20 09:40 10:00 10:20 10:40 11:00 11:20 11:40 12:00 12:20 12:40 13:00 13:20 13:40 14:00 14:20 14:40 15:00 15:20 15:40 16:00 16:20 16:40 17:00 17:20 17:40 18:00 18:20 18:40 19:00 19:20 19:40 20:00 20:20 20:40 21:00 21:20 21:40
  - S: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
  - D: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
- **T10 Servicio nocturno circular C2**
  - X-S (madrugada): 00:30 01:30 02:30 03:30 04:30

#### C3 — Circular Centro
- **T13 Centro Circular**
  - L: 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00
  - S: 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
  - D: 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00

#### C4 — Circular Vite - Campus - Hospitais - Fontiñas
- **T11 Circular Vite - Campus - Hospitales - Fontiñas**
  - L: 06:30 06:40 06:50 07:10 07:20 07:30 07:50 08:00 08:10 08:30 08:40 08:50 09:10 09:20 09:30 09:50 10:00 10:10 10:30 10:40 10:50 11:10 11:20 11:30 11:50 12:00 12:10 12:30 12:40 12:50 13:10 13:20 13:30 13:50 14:00 14:10 14:30 14:40 14:50 15:10 15:20 15:30 15:50 16:00 16:10 16:30 16:40 16:50 17:10 17:20 17:30 17:50 18:00 18:10 18:30 18:40 18:50 19:10 19:20 19:30 19:50 20:00 20:10 20:30 20:40 20:50 21:10 21:20 21:30 21:50 22:00
  - S: 06:40 07:20 07:30 08:00 08:30 08:40 09:20 09:30 10:00 10:30 10:40 11:20 11:30 12:00 12:30 12:40 13:20 13:30 14:00 14:30 14:40 15:20 15:30 16:00 16:30 16:40 17:20 17:30 18:00 18:30 18:40 19:20 19:30 20:00 20:30 20:40 21:20 21:30 22:00 22:30
  - D: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
- **T12 Servicio nocturno circular C4**
  - X-S (madrugada): 00:00 01:00 02:00 03:00 04:00 05:00

#### C5 — Circular Cidade da cultura - Ensanche - C. Norte - Fontiñas
- **T14 Circular CDC - Ensanche - C. Norte - Fontiñas**
  - L: 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
  - S: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
  - D: 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00

#### C6 — Circular Cidade da cultura - Fontiñas - C. Norte - Ensanche
- **T15 Circular CDC - Fontiñas - C. Norte - Ensanche**
  - L: 07:15 07:45 08:15 08:45 09:15 09:45 10:15 10:45 11:15 11:45 12:15 12:45 13:15 13:45 14:15 14:45 15:15 15:45 16:15 16:45 17:15 17:45 18:15 18:45 19:15 19:45 20:15 20:45 21:15 21:45 22:15
  - S: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
  - D: 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30

#### L1 — Polígono do Tambre - Hospital Clínico
- **T1 Polígono do Tambre - Hospital Clínico**
  - L: 07:00 07:15 07:20 07:30 07:40 07:45 08:00 08:15 08:20 08:30 08:40 08:45 09:00 09:15 09:20 09:30 09:40 09:45 10:00 10:15 10:20 10:30 10:40 10:45 11:00 11:15 11:20 11:30 11:40 11:45 12:00 12:15 12:20 12:30 12:40 12:45 13:00 13:15 13:20 13:30 13:40 13:45 14:00 14:15 14:20 14:30 14:40 14:45 15:00 15:15 15:20 15:30 15:40 15:45 16:00 16:20 16:30 16:40 16:45 17:00 17:15 17:20 17:30 17:40 17:45 18:00 18:15 18:20 18:30 18:40 18:45 19:00 19:15 19:20 19:30 19:40 19:45 20:00 20:20 20:30 20:40 20:45 21:00 21:15 21:20 21:30 21:40 21:45 22:00 22:15 22:20 22:30 22:40 22:45 23:00
  - S: 07:00 07:20 07:40 08:00 08:20 08:40 09:00 09:20 09:40 10:00 10:20 10:40 11:00 11:20 11:40 12:00 12:20 12:40 13:00 13:20 13:40 14:00 14:20 14:40 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
  - D: —
- **T3 Hospital Clínico - Polígono do Tambre**
  - L: 06:20 06:30 06:40 07:00 07:20 07:30 07:40 07:45 08:00 08:15 08:20 08:30 08:40 08:45 09:00 09:15 09:20 09:30 09:40 09:45 10:00 10:15 10:20 10:30 10:40 10:45 11:00 11:15 11:20 11:30 11:40 11:45 12:00 12:15 12:20 12:30 12:40 12:45 13:00 13:15 13:20 13:30 13:40 14:00 14:15 14:20 14:30 14:40 14:45 15:00 15:15 15:20 15:30 15:40 15:45 16:00 16:15 16:20 16:30 16:40 17:00 17:15 17:20 17:30 17:40 17:45 18:00 18:15 18:20 18:30 18:40 18:45 19:15 19:20 19:30 19:40 19:45 20:00 20:15 20:20 20:30 20:40 20:45 21:00 21:15 21:20 21:30 21:40 21:45 22:15 22:20 22:30 22:40 22:45 23:00
  - S: 06:30 06:50 07:10 07:30 07:50 08:10 08:30 08:50 09:10 09:30 09:50 10:10 10:30 10:50 11:10 11:30 11:50 12:10 12:30 12:50 13:10 13:30 13:50 14:10 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30 23:00
  - D: —
- **T5 Hospital Clínico - Sionlla - Polígono do Tambre**
  - L: 06:45 07:00 07:15 10:00 13:00 13:45 15:00 16:45 19:00 22:00
  - S: —
  - D: —
- **T2 Pol. Tambre (inicio vía Edison) - Hospital Clínico** (variante de fin de semana: la fuente oficial da sus salidas pero no su recorrido parada a parada; es el trayecto equivalente de la misma línea recortado según indica su nombre, así que usa las paradas y minutos de ese trayecto equivalente como aproximación y avisa de ello)
  - L: —
  - S: —
  - D: 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
- **T4 Hospital Clínico - Pol. Tambre (inicio vía Edison)** (variante de fin de semana: la fuente oficial da sus salidas pero no su recorrido parada a parada; es el trayecto equivalente de la misma línea recortado según indica su nombre, así que usa las paradas y minutos de ese trayecto equivalente como aproximación y avisa de ello)
  - L: —
  - S: —
  - D: 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30 23:00

#### L10 — Sigüeiro - Calle Edison - Calle Senra - Puerto de Conxo
- **T16 Sigüeiro - Calle Edison - Calle Senra - Puerto de Conxo**
  - L: 06:30 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
  - S: 06:30 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30
  - D: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30
- **T17 Puerto de Conxo - Calle Senra - Calle Edison - Sigüeiro**
  - L: 06:30 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
  - S: 06:30 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30
  - D: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30

#### L12 — Os Tilos - Hospitais
- **T64 Hospital Provincial - Os Tilos**
  - L: 07:50 09:15 10:40 12:05 13:30 15:05
  - S: 07:50 09:15 10:40 12:05 13:30 15:05
  - D: —
- **T65 Os Tilos - hospital Clínico - hospital Provincial**
  - L: 07:15 08:30 09:55 11:25 12:45 14:20
  - S: 07:15 08:30 09:55 11:25 12:45 14:20
  - D: —

#### L2 — Aeroporto - Palacio Congresos - Hórreo (Estación Intermodal)
- **T20 Aeropuerto - P. Congresos - Hórreo ( Estación Intermodal )**
  - L: 00:00 00:09 00:30 06:55 07:00 07:17 07:39 08:01 08:23 08:45 09:07 09:29 09:51 10:13 10:35 10:57 11:19 11:41 12:03 12:25 12:47 13:09 13:31 13:53 14:15 14:37 14:59 15:21 15:43 16:05 16:27 16:49 17:11 17:33 17:55 18:17 18:39 19:01 19:23 19:45 20:07 20:29 20:51 21:13 21:35 21:57 22:19 22:41 23:03 23:30
  - S: 00:00 00:09 00:30 06:55 07:00 07:17 07:39 08:01 08:23 08:45 09:07 09:29 09:51 10:13 10:35 10:57 11:19 11:41 12:03 12:25 12:47 13:09 13:31 13:53 14:15 14:37 14:59 15:21 15:43 16:05 16:27 16:49 17:11 17:33 17:55 18:17 18:39 19:01 19:23 19:45 20:07 20:29 20:51 21:13 21:35 21:57 22:19 22:41 23:03 23:30
  - D: 00:00 00:09 00:30 06:55 07:00 07:17 07:39 08:01 08:23 08:45 09:07 09:29 09:51 10:13 10:35 10:57 11:19 11:41 12:03 12:25 12:47 13:09 13:31 13:53 14:15 14:37 14:59 15:21 15:43 16:05 16:27 16:49 17:11 17:33 17:55 18:17 18:39 19:01 19:23 19:45 20:07 20:29 20:51 21:13 21:35 21:57 22:19 22:41 23:03 23:30
- **T21 Hórreo ( Estación Intermodal ) - P. Congresos - Aeropuerto**
  - L: 06:00 06:22 06:44 07:06 07:28 07:50 08:12 08:34 08:56 09:18 09:40 10:02 10:24 10:46 11:08 11:30 11:52 12:14 12:36 12:58 13:20 13:42 14:04 14:26 14:48 15:10 15:32 15:54 16:16 16:38 17:00 17:22 17:44 18:06 18:28 18:50 19:12 19:34 19:56 20:18 20:40 21:02 21:24 21:46 22:08 22:30
  - S: 06:00 06:22 06:44 07:06 07:28 07:50 08:12 08:34 08:56 09:18 09:40 10:02 10:24 10:46 11:08 11:30 11:52 12:14 12:36 12:58 13:20 13:42 14:04 14:26 14:48 15:10 15:32 15:54 16:16 16:38 17:00 17:22 17:44 18:06 18:28 18:50 19:12 19:34 19:56 20:18 20:40 21:02 21:24 21:46 22:08 22:30
  - D: 06:00 06:22 06:44 07:06 07:28 07:50 08:12 08:34 08:56 09:18 09:40 10:02 10:24 10:46 11:08 11:30 11:52 12:14 12:36 12:58 13:20 13:42 14:04 14:26 14:48 15:10 15:32 15:54 16:16 16:38 17:00 17:22 17:44 18:06 18:28 18:50 19:12 19:34 19:56 20:18 20:40 21:02 21:24 21:46 22:08 22:30

#### L3 — Vidán - As Cancelas - Pol. Costa Vella
- **T22 Pol. Costa Vella - As Cancelas - Vidán**
  - L: 08:45 10:45 11:15 11:45 12:15 12:45 13:45 15:15 15:45 16:15 17:15 17:45 18:45 19:15 19:45 21:45 22:15 22:45
  - S: 07:15 08:15 09:15 09:45 11:15 11:45 12:15 12:45 13:15 14:15 15:15 16:00 16:45 17:30 18:15 19:00 22:00 22:45
  - D: —
- **T23 Vidán - As Cancelas - Pol. Costa Vieja**
  - L: 07:00 08:00 09:00 10:00 10:30 11:30 12:00 12:30 13:00 13:30 14:00 15:00 15:30 16:30 17:00 17:30 18:00 18:30 19:00 20:00 20:30 21:00 21:30 22:30 23:00
  - S: 07:00 07:30 08:00 08:30 09:30 10:30 11:00 12:30 13:00 13:30 14:00 14:30 15:45 17:15 18:00 18:45 19:30 20:15 21:45
  - D: —
- **T26 Pol. C. Vella - Cancelas - Vidán - Roxos - Villestro**
  - L: 07:15 08:15 09:45 13:15 14:45 16:45 18:15 20:45
  - S: 07:45 10:15 13:45 21:15
  - D: 08:40 10:40 12:40 14:40
- **T27 Villestro - Roxos - Vidán - Cancelas - Pol. C. Vella**
  - L: 07:15 08:30 09:30 11:00 14:30 16:00 19:30 22:00
  - S: 08:45 11:15 14:45 22:15
  - D: 10:00 12:00 14:00 16:00
- **T28 Pol. C. Vella - Cancelas - Vidán - Roxos**
  - L: 07:45 09:15 10:15 14:15 20:15 21:15
  - S: 08:45 10:45 14:45 19:45 20:30
  - D: —
- **T24 Amio (rúa Mariñeira) - As Cancelas - Vidán** (variante de fin de semana: la fuente oficial da sus salidas pero no su recorrido parada a parada; es el trayecto equivalente de la misma línea recortado según indica su nombre, así que usa las paradas y minutos de ese trayecto equivalente como aproximación y avisa de ello)
  - L: —
  - S: —
  - D: 09:20 10:00 11:20 12:00 13:20 14:00 15:20 16:00 16:40 17:20 18:00 18:40 19:20 20:00 20:40 21:20 22:00
- **T25 Vidán - As Cancelas - Amio (rúa Mariñeira)** (variante de fin de semana: la fuente oficial da sus salidas pero no su recorrido parada a parada; es el trayecto equivalente de la misma línea recortado según indica su nombre, así que usa las paradas y minutos de ese trayecto equivalente como aproximación y avisa de ello)
  - L: —
  - S: —
  - D: 08:00 08:40 09:20 10:40 11:20 12:40 13:20 14:40 15:20 16:40 17:20 18:00 18:40 19:20 20:00 20:40 21:20 22:00
- **T29 Roxos - Vidán - Cancelas - Pol. C. Vella** (variante de fin de semana: la fuente oficial da sus salidas pero no su recorrido parada a parada; es el trayecto equivalente de la misma línea recortado según indica su nombre, así que usa las paradas y minutos de ese trayecto equivalente como aproximación y avisa de ello)
  - L: —
  - S: 09:45 11:45 15:45 20:45
  - D: —

#### L4 — Valle Inclán - Laraño
- **T6 Valle Inclán - Pardiñas - Laraño**
  - L: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
  - S: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 17:30 19:30 21:30
  - D: 09:00 11:00 13:00 15:00 17:00 19:00 21:00 23:00
- **T7 Laraño - Valle Inclán**
  - L: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00 23:00
  - S: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 18:00 20:00 22:00
  - D: 07:30 09:30 11:30 13:30 15:30 17:30 19:30 21:30

#### L5 — Romaño - Vite - A Rocha
- **T37 Romaño - Vite - A Rocha**
  - L: 06:40 07:00 07:40 08:20 08:30 09:20 09:40 10:00 10:20 10:40 11:00 11:30 11:40 12:00 12:30 12:40 13:20 13:40 15:00 15:20 15:30 16:20 16:40 17:20 17:40 18:00 18:20 18:40 19:20 20:00 20:20 21:20 21:40 22:20 22:35 22:40
  - S: 07:00 07:20 07:40 08:00 08:20 09:00 09:20 09:40 10:00 10:40 11:20 11:25 11:40 12:00 12:25 12:40 13:00 13:40 14:20 14:40 15:00 15:40 16:20 17:40 18:20 19:00 20:20 21:00 21:40 22:20 23:00
  - D: 08:00 09:00 09:30 09:45 10:00 11:00 11:15 12:00 12:45 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:30 22:30
- **T38 A Rocha - Vite - Romaño**
  - L: 07:20 08:00 08:40 09:20 09:40 10:00 10:20 11:00 11:20 12:00 12:20 13:00 13:20 14:40 15:20 16:00 16:20 16:40 17:20 17:40 18:20 18:40 19:00 19:20 19:40 20:20 20:40 21:00 21:20 21:40 22:00 22:20 22:40 23:00
  - S: 08:00 08:20 08:40 09:20 09:40 10:00 10:20 11:00 11:20 12:00 12:20 13:00 13:20 13:40 14:00 14:40 15:00 15:40 16:20 17:00 17:40 18:20 19:00 19:40 20:20 21:00 21:40 22:20 23:00
  - D: 08:00 08:30 09:30 10:00 11:00 11:30 12:30 13:00 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30 23:00
- **T39 Romaño - Vite - Hospital provincial - A Rocha**
  - L: 08:00 10:40 13:20
  - S: 07:20 08:00 09:20 10:40 13:20
  - D: 07:30 22:00
- **T40 Romaño - Vite - Rocha - Rocha vella**
  - L: 06:40 07:40 08:20 09:00 09:50 11:00 12:00 13:00 13:30 14:20 15:00 15:50 16:00 16:30 17:50 18:45 19:00 20:45 21:00
  - S: 07:00 08:20 08:25 09:00 10:00 11:00 13:00 13:25 14:20 15:00 17:40
  - D: 08:30 12:30 17:00 21:00
- **T67 Romaño - Hospital Provincial - Rocha Vella**
  - L: 07:00
  - S: 07:40 21:00 21:40
  - D: —
- **T41 A Rocha - Vite - Romaño - Peregrina - Bargo**
  - L: 07:00 07:40 08:20 09:00 09:40 10:40 11:40 12:40 13:40 14:20 15:00 15:40 16:20 17:00 18:00 20:00
  - S: 07:40 09:00 10:40 11:40 12:40 14:20
  - D: 09:00 10:30 12:00 13:30
- **T42 A Rocha - Vite - Romaño - Peregrina - Bargo - Miramontes**
  - L: 07:00 07:20 08:40 14:00 17:20 18:00 20:00 20:20
  - S: —
  - D: —
- **T43 Romaño - Vite de Arriba - Vite - A Rocha**
  - L: 07:20 08:40 09:10 09:40 10:20 11:20 12:20 14:00 14:25 14:40 15:40 16:20 17:00 17:40 18:20 19:40 20:40 21:20 22:00
  - S: 08:40 09:45 10:20 11:20 12:20 14:00 17:00 18:20 19:40 22:20
  - D: —
- **T68 A Rocha - Vite Arriba - Romaño**
  - L: 09:20 11:20 14:00 17:40 18:40 20:40
  - S: 12:20 13:20 19:00 21:00
  - D: —
- **T69 A Rocha - Vite Arriba - Peregrina - Bargo**
  - L: 22:00
  - S: —
  - D: —
- **T70 Romaño - Hospital Provincial - Vite Arriba - A Rocha**
  - L: 07:10 22:00
  - S: —
  - D: —
- **T71 Romaño -  Vite Arriba - Rocha Vella**
  - L: 07:40
  - S: —
  - D: —
- **T72 A Rocha - Vite Arriba - Peregrina - Bargo - Miramontes**
  - L: 13:40
  - S: —
  - D: —

#### L6 — Vilamaior - San Marcos - San Lázaro - Os Tilos
- **T30 Noval - San Marcos - San Lázaro - Os Tilos**
  - L: 07:00 07:15 07:40 07:45 08:15 08:20 08:45 09:00 09:15 09:40 09:45 10:15 10:20 10:45 11:00 11:15 11:40 11:45 12:15 12:20 12:45 13:00 13:15 13:40 13:45 14:15 14:20 14:45 15:00 15:15 15:40 15:45 16:15 16:20 16:45 17:00 17:15 17:40 17:45 18:15 18:20 18:45 19:00 19:15 19:40 19:45 20:15 20:20 20:45 21:00 21:15 21:40 21:45 22:15 22:20 22:45
  - S: 07:00 07:40 08:20 09:00 09:40 10:20 11:00 11:40 12:20 13:00 13:40 14:20 15:00 15:40 16:20 17:00 17:40 18:20 19:00 19:40 20:20 21:00 21:40 22:20
  - D: 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
- **T31 Os Tilos - San Lázaro - San Marcos - Noval**
  - L: 07:15 07:20 07:45 08:40 08:45 09:20 09:45 10:00 10:15 10:40 10:45 11:15 11:20 11:45 12:00 12:15 12:40 12:45 13:15 13:20 13:45 14:40 14:45 15:15 15:20 15:45 16:00 16:15 16:40 16:45 17:15 17:20 17:45 18:00 18:15 18:40 18:45 19:15 19:20 19:45 20:00 20:15 20:40 20:45 21:15 21:20 21:45 22:00 22:15 22:40 22:45
  - S: 07:20 08:00 08:40 09:20 10:00 10:40 11:20 12:00 12:40 13:20 14:00 14:40 15:20 16:00 16:40 17:20 18:00 18:40 19:20 20:00 20:40 21:20 22:00 22:40
  - D: 07:00 07:30 08:00 08:30 09:00 09:30 10:00 10:30 11:00 11:30 12:00 12:30 13:00 13:30 14:00 14:30 15:00 15:30 16:00 16:30 17:00 17:30 18:00 18:30 19:00 19:30 20:00 20:30 21:00 21:30 22:00 22:30
- **T32 Vilamaior - San Marcos - San Lázaro - Os Tilos**
  - L: 07:00 08:00 09:00 09:20 10:00 10:40 11:00 12:00 13:00 13:20 14:00 14:40 15:00 16:00 17:00 17:20 18:00 18:40 19:00 20:00 21:00 21:20 22:00 22:40
  - S: 08:00 09:20 10:40 12:00 13:20 14:40 16:00 17:20 18:40 20:00 21:20 22:40
  - D: —
- **T33 Os Tilos - San Lázaro - San Marcos - Vilamaior**
  - L: 07:00 08:00 08:20 09:00 09:40 10:00 11:00 12:00 12:20 13:00 13:40 14:00 15:00 16:00 16:20 17:00 17:40 18:00 19:00 20:00 20:20 21:00 21:40 22:00
  - S: 07:00 08:20 09:40 11:00 12:20 13:40 15:00 16:20 17:40 19:00 20:20 21:40
  - D: —
- **T66 Bando - San Marcos - ASPAS - OS Tilos**
  - L: 18:30
  - S: —
  - D: —
- **T34 Bando - San Marcos - San Lázaro - Os Tilos**
  - L: 07:20 07:30 08:30 08:40 09:30 10:00 10:30 11:20 11:30 12:30 12:40 13:30 14:00 14:30 15:20 15:30 16:30 16:40 17:30 18:00 19:20 19:30 20:30 20:40 21:30 22:00 22:30
  - S: 07:20 08:40 10:00 11:20 12:40 14:00 15:20 16:40 18:00 19:20 20:40 22:00
  - D: —
- **T35 Os Tilos - S. Lázaro - S. Marcos - Pousada - Bando**
  - L: 07:30 07:40 08:30 09:00 09:30 10:20 10:30 11:30 11:40 12:30 13:00 13:30 14:20 14:30 15:30 15:40 16:30 17:00 17:30 18:20 18:30 19:30 19:40 20:30 21:00 21:30 22:20 22:30
  - S: 07:40 09:00 10:20 11:40 13:00 14:20 15:40 17:00 18:20 19:40 21:00 22:20
  - D: —
- **T36 Os Tilos - San Lázaro - ASPAS - San Marcos**
  - L: 08:00 08:15 09:15 14:00 14:15
  - S: —
  - D: —

#### L7 — Valle Inclán - Sar - Aríns - Fornás
- **T52 Valle Inclán - Sar - Aríns**
  - L: 08:30 09:00 10:30 11:00 12:30 13:00 14:30 15:00 16:30 17:00 18:30 19:00 20:30 22:00 22:30
  - S: 08:30 09:00 10:30 11:00 12:30 13:00 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
  - D: 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
- **T53 Aríns - Sar - Valle Inclán**
  - L: 09:00 09:30 10:30 11:00 11:30 13:00 13:30 15:00 15:30 17:00 17:30 19:00 19:30 21:00
  - S: 07:00 07:30 09:00 09:30 11:00 11:30 13:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
  - D: 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00
- **T54 Valle Inclán - Sar - Angrois - Aríns**
  - L: 08:00 10:00 12:00 14:00 16:00 18:00 20:00 21:00
  - S: 08:00 10:00 12:00 14:00
  - D: —
- **T55 Aríns - Angrois - Sar - Valle Inclán**
  - L: 07:30 08:30 12:30 14:30 16:30 18:30 20:30 21:30
  - S: 08:30 10:30 12:30 13:30
  - D: —
- **T56 Valle Inclán - Sar - Aríns - Fornás**
  - L: 07:30 09:30 11:30 13:30 15:30 17:30 19:30 21:30
  - S: 07:30 09:30 11:30 13:30
  - D: —
- **T57 Fornás - Aríns - Sar - Valle Inclán**
  - L: 08:00 10:00 12:00 14:00 16:00 18:00 20:00 22:00
  - S: 08:00 10:00 12:00 14:00
  - D: —
- **T76 Teleclub - Fornás - Valle Inclán**
  - L: 07:00
  - S: —
  - D: —

#### L8 — Grixoa - Camino dos Vilares - Sta. Lucía - Susana
- **T44 Camiño dos Vilares - Santa Lucía - Susana**
  - L: 08:30 10:30 11:30 12:30 13:30 14:30 15:30 18:30 20:30 21:30
  - S: 11:00 14:30 15:30 17:00 17:45 19:15 20:00 20:45 22:30
  - D: 08:45 10:15 11:45 13:15 14:45 16:15 17:45 19:15 20:45 22:15
- **T45 Susana - Santa Lucía - Camiño dos Vilares**
  - L: 07:15 08:15 08:45 09:15 10:15 10:45 11:15 12:15 12:45 13:15 13:45 14:15 14:45 15:15 15:45 16:15 16:45 17:15 18:15 18:45 19:15 20:15 20:45 21:15 21:45 22:15
  - S: 07:15 07:45 08:15 08:45 09:15 09:45 10:15 10:45 11:15 11:45 12:15 12:45 13:15 13:45 14:15 14:45 15:30 16:15 17:00 17:45 18:30 19:15 20:00 20:45 21:30 22:15
  - D: 08:45 09:30 10:15 11:00 11:45 12:30 13:15 14:00 14:45 15:30 16:15 17:00 17:45 18:30 19:15 20:00 20:45 21:30 22:15
- **T46 Funeraria - Camiño Vilares - Sta. Lucía - Susana**
  - L: 07:30 08:00 08:30 09:30 10:00 11:30 12:00 13:30 14:00 14:30 15:30 16:00 17:30 18:00 19:30 20:00 21:30 22:00
  - S: 07:30 08:00 08:30 09:30 10:00 11:30 12:00 13:30 14:00 16:15 18:30 21:30
  - D: 08:00 09:30 11:00 12:30 14:00 15:30 17:00 18:30 20:00 21:30
- **T74 Susana - Tanatorio**
  - L: 07:15 08:45 09:15 10:45 11:15 12:45 13:15 14:45 15:15 16:45 17:15 18:45 19:15 20:45 21:15
  - S: —
  - D: —
- **T47 C. Vilares - CIFP Compostela - Sta. Lucía - Susana**
  - L: 10:30 12:30 18:30 20:30
  - S: 10:30 12:30
  - D: —
- **T48 Susana - Sta. Lucía - CIFP Compostela - C. Vilares**
  - L: 13:45 14:45 19:15 22:15
  - S: —
  - D: —
- **T49 Susana - Sta. Lucía - CIFP/Lamas Abade - C. Vilares**
  - L: 14:15
  - S: —
  - D: —
- **T50 Grixoa - Camino dos Vilares - Sta. Lucía - Susana**
  - L: 07:00 09:00 11:00 13:00 15:00 16:30 17:00 19:00 21:00
  - S: 07:00 09:00 13:00 15:00
  - D: —
- **T51 Susana - Sta. Lucía - Camiño Vilares - Os Vilares**
  - L: 07:45 09:45 11:45 13:45 15:45 17:45 19:45 21:45
  - S: —
  - D: —
- **T73 Tanatorio - CIFP - Susana**
  - L: 08:30 14:30 15:30
  - S: —
  - D: —
- **T75 Vilares Tanatorio - Lamas - Susana**: recorrido corrupto en la fuente oficial (ver nota en Recorridos); sin horarios utilizables.

#### L9 — Figueiras - Casas Novas - Valle Inclán
- **T18 Valle Inclán - Casas Novas - Figueiras**
  - L: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 16:00 17:00 18:00 19:00 20:00 21:00 22:00 23:00
  - S: 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 17:30 19:30 21:30
  - D: 08:00 10:00 12:00 14:00 16:00 18:00 20:00 22:00
- **T19 Figueiras - Casas Novas - Valle Inclán**
  - L: 06:30 07:30 08:30 09:30 10:30 11:30 12:30 13:30 14:30 15:30 16:30 17:30 18:30 19:30 20:30 21:30 22:30
  - S: 07:00 08:00 09:00 10:00 11:00 12:00 13:00 14:00 15:00 17:00 19:00 21:00 23:00
  - D: 08:30 10:30 12:30 14:30 16:30 18:30 20:30 22:30

## Tiempo real: posición de los buses (API oficial)

Además de los horarios programados de este archivo, la API oficial de bus.stela.gal publica la posición en directo de cada bus. Si tu IA puede abrir URLs, consúltala antes de responder cuando la persona pregunte por dónde va un bus, si viene con retraso o cuánto falta de verdad:

`https://bus.stela.gal/wp-json/timebus/v1/tiempo-real/vehiculos`

Devuelve JSON con `data.vehiculos`: una entrada por bus en servicio con `codigoLineaPanel` (L1, C4, 1A…), `latitud`, `longitud`, `rumbo`, `velocidad` y `fechaPosicion`. Comprobado el 16/12/2026: 55 vehículos en servicio.

Cómo usarlo:
1. Filtra por `codigoLineaPanel` igual a la línea recomendada.
2. Compara la posición de cada bus con las coordenadas de las paradas de esa línea (sección de coordenadas) para decir entre qué paradas va y si ya pasó la parada de subida.
3. Di la hora de `fechaPosicion` y avisa de que es la última posición conocida, no una predicción de llegada.
4. Incidencias activas: `https://bus.stela.gal/wp-json/timebus/v1/incidencias`.

Si tu IA no puede abrir URLs, responde solo con los horarios programados y dilo: no inventes posiciones ni retrasos.


---
Fuente: API oficial de bus.stela.gal (red y horarios), extraída el 16/12/2026. Horarios programados; el tiempo real se consulta en la API de la sección anterior. Si los horarios cambian (verano, festivos), hay que regenerar este archivo desde la fuente oficial.