# Método de observación · Strata Observatory · versión 14.2

**Qué es este documento.** La descripción completa de cómo observamos, escrita para quien **no se fía de nosotros**. Se sella junto a cada observación que produce, de modo que dentro de diez años se pueda saber no sólo qué medimos sino **cómo lo medimos entonces**.

**Qué no es.** No argumenta que lo que medimos importe. No recomienda nada ni puntúa a nadie. Y no describe cómo se fecha el archivo: eso está en el procedimiento de verificación, que se publica aparte y funciona sin acceso a nuestros datos.

**Alcance de esta versión.** Cubre la **Capa 0 (censo)** y, de la **Capa 1 (afirmaciones)**, sólo una parte: **lo que el objeto declara de sí mismo en tres familias**, guardado tal cual y como serie (apartado 4). No cubre la licencia ni las capacidades de los servicios listados, y de nada de lo declarado se deduce todavía ninguna caída: se observa. Las sondas de comportamiento —Capa 2— **no están implementadas y no se describen aquí**: prometer un método que no se ejecuta sería exactamente lo que este proyecto no hace. Su diseño está en un documento aparte, que no se sella, no viaja en las copias y no es este método.

**Quién lo mantiene.** Strata Observatory, mantenido por Luis Calvo Ruiz. Sus datos de contacto al día están en https://github.com/strataobservatory. Aquí se nombra a quién y se apunta a dónde mirar, pero no se escribe ningún correo ni identificador: esos datos cambian, y este texto, una vez sellado, no.

---

## 1. El universo observado

Tres clases de objeto, que son el mismo ecosistema visto a tres niveles:

1. **Registros y directorios.** Los sitios que listan a los demás.
2. **Servicios listados en ellos.** El grueso de la población.
3. **Servicios y agentes con ficha propia en su dominio**, hallados sondeando rutas estándar sobre dominios ya conocidos.

**Ámbito: global.** No hay eje geográfico —estos objetos no tienen nacionalidad— ni filtro de idioma.

### La regla de inclusión

Un objeto entra en el censo si aparece en alguna de estas fuentes:

- **Listas enumerables** — las cuatro nombradas más abajo, y sólo ésas. Una quinta consta como declarada y aún no incorporada, sin estado de cobertura.
- **Rastro de dependencia**, hasta **dos niveles** desde un objeto ya censado. Al segundo nivel sólo entra lo que pertenece a las clases de arriba, no toda dependencia transitiva. **No se ejecuta**: se intentó una vez, el 2026-09-02, y no dio ningún objeto, porque su fuente es el repositorio de paquetes, que no se lee.
- **Frontera**: sondeo de rutas estándar sobre dominios conocidos, y vigilancia **filtrada por patrón de nombre** de los registros públicos de certificados. **Desde la versión 13 la pasada diaria ejecuta el sondeo**, por la rotación de abajo: cada día una parte declarada de las direcciones base que ya publican los objetos del censo. Antes se hizo una sola vez, el 2026-09-02, y halló 34 servicios con ficha propia en 23 dominios. La vigilancia de los registros de certificados **no se ha hecho nunca**: su señal de exclusión nos la prohíbe desde el primer día.

**Ese filtro es parte de la frontera del universo**, no un detalle de implementación: lo que queda fuera del patrón consta como fuera de la regla de inclusión, **no como inexistente**.

**Qué se ejecuta cada día.** De los tres mecanismos de arriba, **las listas enumerables se recorren enteras en cada pasada, y desde la versión 13 también el sondeo de rutas, por la rotación**: cada día la parte que su calendario le asigna, no el universo entero. A los servicios que halló la frontera y que admite su regla (abajo) se les mira además cada día en su propia dirección, una petición cada uno. Del 2026-09-02 a la versión 13 **el universo sólo creció por las listas**, y lo que la frontera habría hallado en esos días no está. La quinta fila de la tabla de arriba es la de la vuelta: se nombra porque lo que halla entra por ella, pero **no es una lista enumerable** y no cuenta como tal en ningún rastro ni en el histórico de las fuentes. Hasta la versión 7 esto no se decía, y la regla de inclusión ejecutada que se guardaba en el archivo seguía describiendo el barrido de aquel día. Desde la 8, la pasada la reescribe cada día con lo que se hizo ese día. Cambiar cada cuánto se vuelve a cada dominio, o qué dominios entran en la rotación, es cambiar lo que se observa: una versión nueva, con su discontinuidad.

**Lo que halla el sondeo es una clase aparte en cuanto a nacimiento.** El sondeo vuelve a
cada dominio cada V días, según su clase, así que la fecha de nacimiento de lo que halla no
es un día sino una ventana de hasta V días. **Ningún agregado lo mezcla con lo que se lee
entero cada día sin decirlo.**

| Clase | Qué dominios | V |
|---|---|---|
| `clase_1` | los que en su última visita publicaban alguna declaración admitida | V = 1 |
| `clase_2` | el resto, en tres grupos por una partición determinista del propio dominio | V = 3 |

Lo que el método promete es V, no la hora que cueste.

**Qué bases se visitan cada día.** El universo de la rotación son las direcciones base
—esquema y host— que declaran los objetos del censo en su punto de acceso o en su dirección,
tal como estaban selladas **antes** del día: de cada objeto, el valor vigente ese día de cada
uno de los dos atributos entre los hechos sellados en días anteriores (el de fecha de validez
más reciente; a igualdad, el registrado más tarde; a igualdad, el de mayor valor). Ninguna
base es nuestra: cada una sale de una dirección ya sellada de un objeto.

La **clase 1** se visita cada día. La **clase 2** se reparte en tres grupos por una partición
determinista del propio dominio, y cada día se visita uno: **el grupo de un dominio** es el
entero sin signo que forman los 8 primeros bytes del SHA-256 de su nombre en minúsculas
(big-endian), módulo 3; **el grupo del día** es su número en el calendario gregoriano
proléptico, contando el 0001-01-01 como 1, módulo 3. Un dominio es de clase 1 si en su última
visita sellada alguna de sus bases publicaba una declaración admitida (una ruta con protocolo
de agentes dio una declaración y la visita no cae en B′). **La parte del día** es la clase 1
entera más el grupo de la clase 2 que toca, si ese grupo ya entró en la primera vuelta.

| Rotación | Valor |
|---|---|
| `grupos_de_la_rotacion` | 3 |
| `techo_de_la_vuelta` | 3 horas |

**La vuelta tiene un techo de 3 horas** desde la versión 14.1; hasta la 14 era de 2. Se sondea primero lo que cubre la lista de exclusión
—no se le pide nada, no gasta tiempo y nunca queda entre lo que faltó—, luego la clase 1 y
luego el resto, en un orden que cambia cada día. Si la vuelta toca el techo, para: la
cobertura del sondeo es `enumerada` con corte, y el corte dice, base a base, lo que faltó
(«techo de 3 horas: faltaron N bases: …»; los días sellados hasta la versión 14 dicen «techo de 2 horas»). La cobertura del sondeo se declara siempre sobre
la parte del día, no sobre el universo, y el verificador rehace la parte con lo que lleva el
archivo y la recuenta.

**La vuelta visita veinte bases a la vez** desde la versión 14.2; desde la 13.1 visitaba diez,
que es lo que se midió el 2026-10-16. Otra cifra necesitaría su propia medida. El 2026-11-30
se midieron veinte, sobre una copia del censo, por el mismo código de la pasada y con la parte
del día del grupo mayor (18.608 bases, el grupo 2 con la clase 1). Cupo en 1,32 horas, pero 81
de sus 99.770 turnos llegaron a su host antes de que pasara su espera, 16 milésimas antes como
mucho, y la medida exigía que ninguno; por eso la 14.1 siguió en diez y subió el techo a 3
horas. El turno medía con un reloj de 15,6 milésimas de resolución, y una redirección al mismo
host no guardaba turno (apartado 9). Con los dos arreglados, el 2026-12-11 se volvieron a medir
veinte, igual, con la parte del día entera del 2026-12-12 (22.480 bases, el grupo 0 con la
clase 1): **cupo en 1,64 horas, y ninguno de sus 121.451 turnos llegó a su host dentro de su
espera**, contados con el mismo reloj del turno. **El techo sigue en 3 horas.** La cortesía sigue siendo de una petición por segundo por host, y
por host de destino cuando hay redirección, **compartida entre todas las bases que se visitan a
la vez**: dos orígenes que llevan al mismo destino guardan el mismo turno. El `robots.txt` de
cada esquema, host y puerto se pide **una sola vez por pasada**, aunque dos visitas lo
necesiten a la vez (apartado 2). Las bases empiezan en el orden de la vuelta, y el techo
significa lo mismo que con una a la vez: al tocarlo no empieza ninguna base más, las que ya
habían empezado terminan y se sellan, y lo que faltó es lo que no empezó. Las visitas se sellan
ordenadas por base, así que lo sellado no depende de cuál terminó antes. **Del 2026-11-07 a la
entrada de la versión 13.1, la vuelta fue de una en una**, y lo que la versión 13 decía de la
medida —«unas 0,9 cada grupo»— no describía al instrumento: la medida se hizo con diez
dominios a la vez, y la pasada que la usaba iba de uno en uno. El 2026-11-07 la tanda del grupo
0 tocó el techo con 1.167 de sus 9.846 bases visitadas.

**La primera vuelta entra por tandas.** No cabe bajo el techo (medido el 16-10, con diez
dominios a la vez: 2,71 horas la vuelta entera), así que entra por los tres grupos de la propia rotación,
como tandas declaradas y con un día ordinario entre una y otra. Empieza el día de la primera
discontinuidad declarada sobre el sondeo (apartado 8) con la tanda del grupo 0; después, la
del grupo 1 y la del 2, en ese orden. Toca una tanda cuando queda algún grupo sin completar
y el último día sellado con vuelta no fue uno en que entró una tanda, salvo que ese día la
vuelta ceda a una entrada (abajo). **Hasta su primera
visita, una base es de la primera vuelta, y el calendario no la visita por su cuenta**: de un
grupo que no está completo, el calendario sólo visita las bases que ya la tuvieron. La tanda
va al final de la vuelta, después de lo que el calendario promete: si el techo ya cortó la
parte del día, la tanda no empieza. **Lo que el techo deja de una tanda sigue siendo tanda
pendiente**: se dice en el corte, y se intenta como resto de esa tanda, con su guarda, tras un
día ordinario. Un grupo está completo cuando su tanda entra sin que el techo deje nada suyo,
y **la primera vuelta termina cuando cada base ha tenido su primera visita**. **La guarda de
capacidad la juzga la propia pasada** (apartado 4): si la tanda no cabe, no entra —ni sus
altas ni nada que la dé por hecha—, el día se sella con su parte ordinaria y la tanda se
intenta otra vez al día siguiente, que es un día ordinario completo. **De una tanda rechazada
se sellan sus visitas, sin consumir, y la cuenta que la rechazó**: las visitas van marcadas
como de una tanda rechazada —no cambian la clase de ningún dominio, no dan altas y no sirven
de lectura de referencia ni de primera visita— y la cuenta dice las hojas que habría puesto
la tanda, las hojas del día sin ella, el límite y el día ordinario medido, para que cualquiera
rehaga que no cabía. Si ni las visitas cupieran, se sella sólo la cuenta, con el número de
visitas. Un día perdido no cuenta como día ordinario.

**La primera vuelta cede a las entradas.** Una tanda, o un resto, no cae nunca en el día de
entrada de una versión de este método ni en el siguiente: ese día la tanda que tocaba no se
intenta, y **el día lo dice dentro del sello**, en el rastro de la vuelta (apartado 11), con
estas palabras: «tanda aplazada: día de entrada de la versión X» o «tanda aplazada: día
siguiente a la entrada de la versión X». Los días de entrada salen de lo sellado, no de una
lista nuestra: el primer día sellado con cada versión y el día sellado que le sigue, y los
del calendario de entrada de la propia versión —en la 13.1, el del protocolo de las listas
(apartado 4)—: el día en que una de sus tandas entra o se rechaza y el siguiente, y cada día
mientras le quede una tanda por entrar. «El siguiente» es el siguiente día sellado: un día
perdido no es un día ordinario medido. **La pausa dura lo que ese calendario**, que queda
escrito antes; no hay plazo elegido. Si ese calendario se para porque una fuente sola no cabe,
la pausa no se alarga sola: la vuelta deja de ceder por él, y la parada va en el sello (apartado 4). Un calendario nuevo para esa fuente lo vuelve a abrir, y sus días paran la vuelta como los primeros. **Cede todos los días en que ese calendario está abierto**, desde el primer intento hasta el día siguiente a la última entrada; el día en que está abierto y no intenta, el texto no dice «día de entrada», que diría más de lo que pasó, sino «tanda aplazada: calendario de entrada de la versión X abierto, sin intento hoy», seguido del motivo de la espera tal como lo sella ese calendario. **Nunca hay dos calendarios de entrada abiertos a la vez**: si la pasada viera dos, se para en vez de elegir uno. Nada se pierde: cada base sigue con
un solo dueño, la primera vuelta, y una base sin visita no da nacimientos. El precio es que las
altas de la frontera entran más tarde. Quien verifique el archivo rehace con lo sellado qué días
cede la vuelta: una tanda en uno de ellos es un fallo, y también un día en que tocaba una tanda
sin tanda ni aplazamiento sellado.

### Las listas enumerables, nombradas

La versión 1 decía «registros y directorios públicos» sin nombrar ninguno, y esa vaguedad tuvo una consecuencia medible: se implementaron dos fuentes, y las otras tres **no quedaron excluidas: quedaron ausentes** — sin aparecer siquiera entre los descartes, de modo que nadie podía notar que faltaban. Un universo que no se nombra no se puede auditar.

Se recorren en este orden:

| Orden | Fuente | Identificador en el código |
|---|---|---|
| 1 | Registro oficial del protocolo | `registro-oficial-mcp` |
| 2 | Directorio Smithery | `directorio-smithery` |
| 3 | Directorio Glama | `directorio-glama` |
| 4 | Directorio PulseMCP | `directorio-pulsemcp` |
| 5 | La vuelta de la rotación de la frontera (no es una lista: el sondeo de rutas, abajo) | `frontera-rutas-estandar` |

**La columna del identificador no es decorativa.** Es lo que permite comprobar a máquina que el método y el instrumento dicen lo mismo: si esta tabla nombra una fuente que el censo no intenta, o el censo intenta una que esta tabla no nombra, la verificación falla. El defecto que motivó la versión 2 queda así convertido en barrera.

Añadir o quitar una fuente de esta tabla es **cambiar el universo observado**, y por tanto una modificación del método con su entrada en el historial — nunca un cambio de configuración.

### Una fuente declarada que aún no se incorpora

Hay una quinta fuente que el proyecto decidió observar y que todavía no se lee. **No está en la tabla de arriba y no lleva estado de cobertura**: los tres estados de una fuente describen un intento, y con ella no se intenta nada. Tampoco se calla: consta aquí, con el día desde el que consta así y por qué, y se enseña en el histórico y en el cuadro.

| Fuente | Desde | Por qué no se incorpora todavía |
|---|---|---|
| `repositorio-npm` | 2026-09-17 | se sabe qué permite —sus condiciones permiten replicar el registro público por sus interfaces—, pero no hay todavía un recorrido determinista: su búsqueda devuelve como mucho 5.000 resultados, en un orden que se mueve, y la consulta por la palabra clave declara 72.182. Leerla así sería leer por posición, el defecto que ya retiró dos lecturas. Hasta la versión 7 constaba cada día `ilegible`, y no lo era: sí se sabía qué permite |

Incorporarla será, como cualquier cambio de la tabla de arriba, una versión nueva del método, y el día que entre será una discontinuidad declarada sobre esa fuente.

### Un directorio que pide salir

**Un directorio puede pedir que se le deje de leer, y se le atiende.** Dejar de leer una fuente es un cambio de **nuestra** lectura, así que entra en una versión de este método como una discontinuidad declarada, y esa versión **nombra la fuente**, aquí abajo y con el día: sin nombrarla nadie podría saber por qué cambió el censo, y un directorio es un servicio público, no una persona. La fuente sale de la tabla de las listas enumeradas y desde ese día no se lee ni lleva estado de cobertura. **Sus objetos que sólo se conocían por ella salen por exclusión de su fuente**: una salida sellada con ese motivo, sin baja y fuera de toda tasa, igual que la salida por cambio de regla (apartado 10); ese día constan una última vez, no observables por política, y su historia sellada se queda. **Los que también trae otra fuente siguen**, y desde ese día se les mira por ella; los que se miran en su propia dirección siguen como estaban. La exclusión es por dirección (apartado 2), y la de la fuente no cubre las de sus objetos.

**Y deja de contar como lista que listó al objeto desde el día de su salida.** La ausencia se juzga entre las listas que leemos (apartado 10), y una puerta que no podemos preguntar porque nos han pedido no hacerlo no cuenta entre ellas: si siguiera contando, un objeto que también traía no podría faltar nunca, y eso sería esconder una muerte por una decisión nuestra. Un día anterior a su salida se juzga como entonces. **Una ausencia —y la baja que salga de ella— de un objeto que también estaba en ese directorio lleva sellado que una de sus fuentes ya no se lee a petición**, con la fuente y el día de su salida, para que la etiqueta no diga más que la observación; y **la tasa se da con y sin ellas**. El día de la salida es discontinuidad declarada: ninguna ausencia que empiece ese día lleva a baja. Hasta la versión 11.1 una fuente que pidió salir dejaba de leerse, pero nada decía si seguía siendo una lista que lo listó.

| Fuente | Cómo | Desde |
|---|---|---|

Hoy no ha pedido salir ninguna.

### Glama, por su mapa del sitio y por tramos

Hasta la versión 8.4 Glama constaba cada día **excluida**: se intentaba su interfaz de programación, y su `robots.txt` la cierra a nuestro agente. Pero el mismo sitio publica **un mapa del sitio con una ficha por servidor**, que no cierra, igual que PulseMCP. Desde la versión 9 Glama se lee **por el conjunto que declara ese mapa**, y se deja de intentar su interfaz. Se leen sólo los submapas de servidores; los de conectores remotos son otra clase de objeto y no se leen. De cada ficha se guarda sólo su identificador: es lo único inequívoco de una página pensada para personas.

**No entra de una vez, porque no cabe.** Medido sobre una copia del censo el 2026-10-05, sin pedir nada más que el mapa: 96.340 servidores en diez submapas, ninguno el mismo objeto que uno ya censado, 8 entradas por objeto que entra. Todo en un día ocuparía más de las tres cuartas partes de la capacidad del día. Así que entra **por tramos**, y la partición es la de la propia fuente —sus submapas, en el orden de su índice—, nunca «los primeros N» de una lista:

- **Tramo 1**: submapas 1 a 3. **Tramo 2**: 4 a 6. **Tramo 3**: del 7 al último que declare su índice ese día.
- **Nunca en días seguidos**: entre un tramo y el siguiente, al menos un día ordinario entero, sellado y medido.
- **Cada tramo es una discontinuidad declarada** sobre la fuente, con su día, en la tabla del apartado 8: ese día, sus altas no son nacimientos.
- **Una guarda en la misma pasada que sella, que rechaza en vez de avisar.** El día de un tramo, antes de dar de alta nada, la pasada suma las entradas del **último día ordinario sellado** —contadas en el archivo— y **lo que el tramo añade sobre ese día**, contado con las fichas que trae: cada ficha que no está en el censo cuenta como un alta entera, cada una del tramo que ya está como una cobertura, y cada nombre equivalente en otro directorio como un vínculo. **La cobertura de lo que entró en tramos anteriores no se suma**: ya está dentro del día ordinario, que también lo cubrió, y contarla otra vez sería contar dos veces el mismo día. Si la suma pasa de **la mitad de la capacidad del día** (2²⁰ entradas; la mitad, porque el margen tiene que cubrir también el eco del día siguiente), **el tramo no entra ese día**, y las dos cifras quedan escritas en el estado de la fuente de ese día, dentro del sello. Un tramo rechazado no entra en otra fecha sin una versión nueva del método.

**Mientras no se lea todo lo que su índice declara, Glama consta con el corte dicho**: qué submapas se leen y cuáles aún no han entrado. Esos días Glama no sostiene ninguna ausencia ni ningún nacimiento, porque lo que aparece o falta en un submapa leído puede venir de uno que todavía no se lee: medido, la partición se corre unas pocas fichas por semana en los bordes entre submapas. Desde el día del último tramo se lee entera, y los submapas que el índice añada después se leen como parte de ella.

**Glama no se vuelve a leer el mismo día si se cae**: su lista se mueve, y otra lectura sería otra muestra.

### Cada fuente consta con su resultado, y son tres distintos

De cada pasada, toda fuente de la tabla queda registrada en uno de estos estados. **Ninguna puede omitirse en silencio.**

| Estado | Qué significa |
|---|---|
| **Enumerada** | Se recorrió entera, o se dice dónde se cortó |
| **Excluida** | Sus señales de exclusión prohíben la superficie enumerable. Se registra y se para |
| **Ilegible** | No se pudo saber qué permite. No saber si está permitido no es permiso |

**«No se intentó» y «no nos dejaron» son cosas distintas y no pueden producir el mismo informe.** La primera habla de nosotros; la segunda, del sitio. Confundirlas convertiría un olvido propio en una negativa ajena, que es una afirmación falsa sobre un tercero.

**Una fuente que se cae no se da por perdida a la primera, y se dice cuándo se leyó.** Cada página que falla por el transporte se vuelve a pedir hasta tres veces más, con esperas crecientes de 20, 60 y 180 segundos; una negativa no se vuelve a pedir nunca. Si aun así la enumeración se corta, la fuente se lee entera otra vez **al acabar las demás listas**, y si sigue caída, **una tercera vez unas dos horas después**; mientras tanto el día no se sella. La tercera sólo se intenta si cabe en el mismo día UTC: una lista leída al día siguiente sería la del día siguiente. Si tampoco sale, el día se sella con su hueco, como hasta ahora. **Esto sólo vale para las fuentes cuya lista no se mueve de un día para otro** —hoy, el registro oficial—: en una lista que se mueve, otra lectura sería otra muestra, y quedarse con la que sale limpia sería elegir por el resultado. **De cada fuente se sella, cada día, cuándo se leyó y en qué vuelta** —la primera, la segunda o la tercera—: las listas de un mismo día pueden leerse con horas de diferencia, y quien las compare tiene que poder verlo. La hora es la de nuestro reloj, y así se declara. Se sella desde el 2026-10-03: los días anteriores no la tienen.

### La regla de inclusión de la frontera, ruta por ruta

Desde la versión 10 la regla de la frontera **nombra todas las rutas que se sondean**, y lo que decide cada una:

| Ruta | Decisión | Protocolo de agentes |
|---|---|---|
| `/.well-known/mcp.json` | entra | `mcp` |
| `/.well-known/agent-card.json` | entra | `a2a` |
| `/.well-known/agent.json` | entra | `a2a` |
| `/.well-known/ai-plugin.json` | entra | `openai-plugin` |
| `/.well-known/oauth-protected-resource` | **fuera** | — |

- La última queda fuera porque es un **metadato de infraestructura**: no declara ser un servicio para agentes, y aparece porque la sonda pasó por ahí. **Lo que sólo aparece porque nuestra sonda pasó por ahí no forma parte del universo**: un subproducto del método de observación nunca es un objeto observado, y admitirlo no ampliaría el censo, cambiaría de qué es censo.
- **Fuera también el dominio que da el mismo contenido, byte a byte, en rutas de protocolos distintos**: demostrablemente no es una declaración. El mismo contenido en `agent.json` y en `agent-card.json` no cuenta: es la migración de un protocolo, y las dos rutas son del mismo.
- **Una ruta que esta tabla no nombre detiene la pasada** antes de pedir nada, en vez de adivinar si entra: admitir por error queda sellado para siempre, y pararse cuesta un día.

**Los servicios que halló la frontera se juzgan con esta regla una sola vez**, el primer día que corrió la versión 10. Los que la regla deja fuera **salen del censo por cambio de regla** (apartado 10), nunca como bajas; los demás se quedan y reciben sus dos atributos (apartado 4). Esa evaluación lleva delante **la misma guarda de capacidad que los tramos de Glama**: si el último día ordinario sellado más lo que la evaluación va a sellar pasa de la mitad de la capacidad del día, no se escribe nada de ella, y se vuelve a intentar al día siguiente con la cifra de ese día.

Sondear dominios nuevos sigue sin hacerse: la versión 10 cambió **qué cuenta** de lo que ya se halló, no lo que se busca.

### Smithery: el total de cada página, y dónde cae cada repetido

Smithery se lee por páginas, con la semilla del día y **de cien en cien** (`pageSize=100`). Cien es el máximo que acepta: con 150, 200, 250 y 500 contesta un error (medido el 2026-10-10 y el 2026-10-12). Ese tamaño consta en el código versionado desde el 2026-09-04; de los dos días anteriores no queda código que lo diga. Como la semilla, es parte de cómo se lee la fuente, y quien quiera repetir la lectura de un día lo necesita: cambiarlo es una versión nueva de este método. Un día de cada seis, más o menos, llega **una fila repetida y otra que falta**, y ese día la lectura consta con su corte: no recorrible. Dos causas dan esa misma cuenta final —un alta que cae en la parte ya leída, o un servidor que cambia de puesto mientras se lee—, y lo que las distingue es **el total que declara cada página** y **en qué página y en qué puesto cae cada repetido**. Hasta la versión 9 del total sólo quedaba el de la última página y del repetido sólo cuántos: la evidencia llegaba cada día y se tiraba.

Desde la versión 10 se sella, en el estado de Smithery de cada día, **la serie de totales de todas sus páginas** y, de cada fila repetida, **su página, su puesto y dónde se vio la primera vez**. **Es una observación y no gobierna nada**: una lectura con repetidos sigue constando no recorrible, como hasta ahora. Y si una fila sellada dice que hubo repetidos, el estado de ese día tiene que declarar su corte: si no, el archivo se desdiría a sí mismo.

**Este censo no aspira a ser completo. Aspira a ser profundo y consistente.** No se puede enumerar lo que no se sabe que existe, y decir lo contrario sería la primera mentira del archivo.

---

## 2. Cómo se observa

**El agente se identifica siempre**, en la cabecera de cada petición, con su nombre —`strata-observatory`—, la dirección de la página del proyecto, que enlaza en un paso a donde se publican todas las versiones de este documento, y su correo de contacto. Un registro construido escondiéndose no atestigua nada.

**Sólo superficie pública, en sentido estricto**: accesible sin credenciales ajenas, sin rodear ningún control y sin aceptar condiciones que lo prohíban.

**Las señales de exclusión del sitio se respetan como norma absoluta.** Lo que no se pueda observar así consta como **no observable por política** y permanece en el censo con su motivo.

**Seguir una redirección a otro host es hacer una petición nueva a otro sitio**, y se rige por todo lo que rige una petición. Antes de seguirla se mira **la lista de exclusión** del destino (abajo); después, **su `robots.txt`**, pedido una vez por pasada y por host como el de cualquier otro; y se respeta **la cortesía de una petición por segundo por host de destino**, compartida entre todos los orígenes que lleven a él. Si cualquiera de las tres lo impide, no se sigue, y el origen consta **no observable por política** con el motivo «destino de la redirección»: no es «no se pudo mirar» ni un fallo del observado, porque lo decidimos nosotros. Otro host, para la cortesía y para la lista, es otro nombre de host: de `http` a `https` con el mismo nombre no lo es, y de `a.ai` a `www.a.ai`, sí. **El `robots.txt`, en cambio, va por esquema, host y puerto**, como dice su estándar (RFC 9309): sus reglas valen sólo para el mismo esquema, host y puerto, así que una redirección de `http` a `https` con el mismo nombre, o a otro puerto, pide antes el `robots.txt` de su destino y lo obedece; si lo prohíbe o no se puede leer, el origen consta no observable por política con el mismo motivo. Hasta la versión 11.1 ese salto se seguía sin pedirlo. Una redirección dentro del mismo esquema, host y puerto se sigue como hasta ahora, mirando la lista. **Desde la versión 14.2, una redirección al mismo nombre de host guarda su turno como cualquier petición**, cambie o no de esquema o de puerto: es otra petición al mismo host. Hasta la 14.1 este apartado decía de ese salto que «no guarda otro turno, porque es el mismo host», y de la redirección dentro del mismo esquema, host y puerto no decía nada de turno; las dos se pedían sin esperar el suyo, y eso contradecía la cortesía de una petición por segundo por host (apartado 9). Y un `robots.txt` que redirige a otro host cuya política no se sabe todavía no se sigue: no se abre una lectura dentro de otra, y no saber qué permite no es permiso. **Tampoco cuando ya se sabe**: si el `robots.txt` de un host redirige a una página de otro host que no es su `robots.txt`, no se sigue, se sepa o no ya la política de ese host, y el origen consta no observable por política; hasta la versión 13 se seguía si esa política ya se sabía. Hasta la versión 11 una redirección a otro host se seguía sin preguntar nada al destino, mientras este apartado ya decía que las exclusiones son norma absoluta: era una afirmación falsa. **Una redirección no cierra nunca la serie del origen**: el excluido es la dirección que nos dieron, no el objeto que manda a ella. Lo que el objeto declara de sí mismo con una dirección bajo la lista sí cierra su serie: eso lo dice él.

**Y las señales de USO declaradas también se respetan.** Algunos sitios declaran en su `robots.txt`, junto a las exclusiones, cómo permiten que se consuma su contenido —búsqueda, entrada a modelos, entrenamiento, y con qué alcance—. **Nuestro uso es de referencia y archivo: se guarda lo que el objeto declara de sí mismo para poder decir después qué decía y cuándo. No se entrena nada con ello, y no se redistribuye el contenido ajeno.** La señal concreta de cada sitio no se copia aquí: se registra **en cada pasada**, con su fecha, porque es una declaración del observado y puede cambiar cualquier día — y una frase de un tercero congelada dentro de nuestra doctrina dejaría de ser suya. Que no la declaren no es permiso ni prohibición, y así consta.

**Carga cero sobre el observado.** Se pregunta si algo ha cambiado antes de descargarlo: se guarda el hash en cada pasada y el contenido **sólo cuando el hash cambia**.

**Si un objeto bloquea el acceso, se registra el bloqueo y se para. No se rodea.** El bloqueo es un dato en sí mismo.

**Quien no quiera ser observado puede pedirnos que paremos, y lo que prometemos es por dirección.** Paramos las direcciones que nos den; una ficha suya publicada en otra dirección es otra dirección, y para pararla tienen que nombrárnosla. Como no se vinculan objetos por su propietario (abajo), no podemos saber que una ficha en otro directorio es del mismo proyecto. Hasta la versión 11 este párrafo decía que quien no quisiera ser observado podía pararnos, que prometía más.

**La vía automática es su propio `robots.txt`.** Si nombra a nuestro agente, se respeta como cualquier exclusión en la pasada siguiente, sin que nadie de nuestro lado tenga que leer nada. El nombre se reconoce como lo escribiría quien lo ha visto en su registro de accesos: con o sin versión, con la cabecera entera pegada, con mayúsculas o separadores distintos.

**Para quien no pueda tocar su `robots.txt`, la alternativa es una petición escrita**, al correo del proyecto o abriendo una incidencia en su página. **Se cumple como mucho cinco días después de que llegue**, y ése es el plazo que se cumple en el peor mes, no en uno normal. Quien mantiene el observatorio mira el correo y las incidencias al menos cada tres días, y cada vez que mira queda escrito el día, aunque no hubiera nada. Cada petición pendiente queda escrita también, con el día en que llegó. **El vigía avisa**, igual que avisa de un día que falta: si pasan más de tres días sin mirar, si una petición pasa del plazo, o si una incidencia sigue abierta más que él. Cumplirla es añadir la dirección —un dominio, o una ruta dentro de un sitio, como una cuenta en un sitio de alojamiento— a una **lista declarada** que viaja con el código del instrumento, y contestar a quien la hizo. La lista lleva la dirección, el día en que llegó la petición, por dónde llegó y la huella del código de vuelta (abajo); **nunca quién la hizo**.

**La lista se lee al empezar cada pasada, antes de cualquier fuente**, y si no se puede leer, la pasada no empieza: no saber a quién no hay que mirar no es permiso para mirar a todos. Lo que cubre **no recibe ninguna petición** —tampoco la de su `robots.txt`, ni la que llegue por una redirección— **y no se apunta nada de ello**: ni altas, ni hechos, ni ausencias.

**La serie de un objeto que cubre la lista se cierra con una sola entrada.** El primer día que lo cubre, el objeto consta una última vez **no observable por política**, con su identificador, el día y el motivo «a petición»: ni la dirección, ni por dónde llegó la petición, ni cuándo. Nunca con un hueco, porque un hueco sin motivo no se distingue de un fallo nuestro. **Desde el día siguiente sólo se cuenta**: ya no está en la cobertura del día, y el rastro de la lista (apartado 11) sella cuántas series se cierran ese día y cuántas estaban ya cerradas, sin nombres. **Y cada día se sella, en su cobertura y sin nombres, cuántas direcciones están excluidas a petición**: sin esos números, la cobertura de un día podría ser más estrecha que la del anterior sin que se viera por qué. Lo sellado antes del cierre se queda, también lo que enlaza su identificador a su nombre, porque ningún día se resella. Hasta la versión 11 la cobertura del excluido se sellaba cada día con su identificador y el día en que llegó la petición, y cada día de más lo nombraba una vez más.

**Se puede volver, pero sólo quien pidió salir, y sin que guardemos quién es.** Quitar una dirección de la lista es lo único de este mecanismo que no se arregla después —observar lo que no se debía no se recupera—, y como la promesa es por dirección, cualquiera podría pedir que se reabra la de otro. Por eso, **al cumplir una petición de salida pedida por correo se le contesta con un código de un solo uso**, y **la lista guarda sólo su huella**: el resumen SHA-256 del código, nunca el código, ni quién lo pidió; de la vía guarda sólo su clase (correo, incidencia u otra), nunca una dirección. **El código no se escribe nunca en un sitio público: sólo se da por un canal privado, y hoy el único es el correo.** Una salida pedida por incidencia se cumple igual y en el mismo plazo, pero **sin código: es permanente**, y la contestación lo dice y dice por qué; quien quiera poder volver, que lo pida por correo. No se manda el código a un correo después —cualquiera podría escribir citando la incidencia antes que quien la abrió—, y una salida pedida otra vez para una dirección que ya está en la lista no da código nuevo. **Para volver, se manda el código por correo.** Si su huella es la guardada, la dirección sale de la lista ese día y queda anotada como vuelta —la dirección, el día en que llegó la salida y el día en que volvió, sin la vía ni la huella—, y el código ya no sirve para nada más. **Sin código, la salida es permanente** para esa dirección. El código no se guarda ni se sella en ninguna parte: sólo existe en la contestación. **La exclusión por el propio `robots.txt` no lo necesita: se deshace sola**, porque ese fichero lo controla el propio sitio y se vuelve a leer en cada pasada.

**Al volver, el objeto conserva su identificador**: nadie murió. Su serie se reabre con una entrada fechada, con el motivo «vuelta a petición» y el día del cierre que deshace —ni la dirección, ni la vía, ni el código—, y desde ese día vuelve a mirarse y a contar. La salida y la vuelta son dos entradas fechadas «a petición», y el código es la evidencia declarada de que es el mismo (apartado 5). **La vuelta no es nacimiento**, ni un alta, y **el tramo cerrado queda fuera de toda tasa**: esos días el objeto no estaba en la población, y **un episodio de ausencia abierto el día del cierre se cierra con él, sin desenlace** —ni reaparición ni baja—, y no cuenta para medir `N`: mientras la serie está cerrada no se apunta nada del objeto, y lo que se vea al volver no se puede fechar. Al volver, si ese día falta en las listas, abre un episodio nuevo desde ese día, que sí puede llevar a baja, y lleva sellado el día del cierre del que viene. Quien vuelva puede volver a pedir salir, y entonces es otro cierre, con otro código.

**Quien verifique el archivo con la lista en la mano comprueba que ninguna petición del día cae bajo ella** desde que vence su plazo: ni la dirección de un objeto al que se le pidió algo, ni a dónde llevó la petición, ni ninguna dirección de lo que se apuntó ese día. Es una comprobación más fuerte que una fila por objeto con una etiqueta, y no necesita nombrar a nadie. Una dirección que volvió sigue contando así para los días entre su plazo y su vuelta, y **cada serie reabierta tiene que tener en la lista una vuelta que cubra alguna dirección suya**: sin código no hay vuelta.

**Un directorio también puede pedir salir** (apartado 1). Es otra cosa que una dirección en esta lista: es dejar de leer una fuente, y por eso va en una versión del método, que la nombra.

**Nunca se observa nada tras credenciales de otro.** El instrumento no sabe mandarlas, y un rechazo es un bloqueo (arriba).

**De cada objeto se guarda lo que él mismo o la fuente que lo lista publican sobre él**: su nombre en esa fuente, la dirección pública donde está publicado —tal como la publican las fuentes—, los atributos que declara y el hash de su declaración. Esa dirección es a veces la de un repositorio bajo la cuenta de una persona, porque así nombran las cosas los sitios de alojamiento: el objeto es el repositorio, no la cuenta. **No se vinculan objetos por su propietario**: no se agrupan, no se cuentan y no se deriva nada por cuenta, autor, mantenedor ni organización. Y a quien sea dueño de una de esas direcciones le vale lo de arriba: puede pedir salir.

**Nada entra en el censo por otra puerta que las fuentes nombradas en el apartado 1.** La pasada se niega a dar de alta desde cualquier otra, y el verificador comprueba en cada día sellado que cada alta viene de una de ellas. Por eso nada llega por la relación de quien mantiene el observatorio con sus clientes, ni por ninguna otra vía.

---

## 3. Los estados de cobertura

Cada objeto, cada día, consta en uno de estos estados. **La cobertura es un dato de primera clase**: un hueco registrado es información, y un hueco callado sería una mentira que contaminaría el archivo entero.

| Estado | Qué significa |
|---|---|
| **Observado** | Se miró y se obtuvo respuesta |
| **No observado** | No se miró. Consta el motivo |
| **Fallo del observado** | Se miró y el objeto no respondió correctamente |
| **Bloqueado** | El objeto rechazó el acceso |
| **No observable por política** | Podría mirarse técnicamente, pero hacerlo incumpliría el apartado 2 |

Un periodo sin registro de cobertura no existe: si no consta, el archivo está incompleto y la verificación lo dice.
**Un objeto que falta consta `observado`, con su motivo**, y no en un sexto estado: se miró y no estaba, que no es lo mismo que no haberlo mirado. Vale para lo que falta de una lista recorrida entera y para lo que se mira en su propia dirección y falta de ella. Lo que se hace con esa ausencia está en el apartado 10.
**Y el estado de cada FUENTE cada día es parte del archivo sellado.** No es lo mismo que lo de arriba: aquello habla de un objeto, esto de una lista entera, y consta como *enumerada*, *excluida* o *ilegible*, nunca omitida en silencio (apartado 1). Va dentro del sello **porque es la evidencia de la que depende toda afirmación de nacimiento**: un objeto consta como nacido bajo observación porque la fuente que lo trae se recorrió entera el día anterior, y quien no pueda comprobar esa fila no puede comprobar el nacimiento. Un archivo que afirme lo segundo sin sellar lo primero está afirmando algo que no respalda.
**Un día que no se observó no lleva filas de fuente. Ninguna.** Si la pasada de un día no ocurre, ese día no se mide después —sería grabar el estado de hoy como si fuera el de entonces—: se sella como no observado, con cada objeto en *no observado* y su motivo, y **sin ninguna fila de fuente**. Las tres respuestas de una fuente describen un intento, y ese día no lo hubo; lo que pasó le pasó al día, no a las fuentes. Y la cabecera del día **lo dice**: `no_se_corrio` si la pasada no ocurrió, y entonces no hay ninguna fila; `corrio_sin_observar` si se intentó y no se pudo observar nada, y entonces cada fuente lleva su fila y ninguna consta *enumerada*. La distinción vive en un valor dicho, no en un hueco. No es un cuarto estado de fuente: el vocabulario cerrado es el de la fuente, y éste es el del día. **Un día perdido cuesta un día**: la pasada siguiente lo sella antes que el suyo, porque la cadena no admite huecos.

---

## 4. Qué se registra de cada objeto

**Un identificador propio**, asignado la primera vez y **nunca reutilizado**. Los nombres externos son alias con su fecha.

**Sus atributos**, que viven en el objeto y no se repiten en cada observación: clase, proveedor u organización responsable, tipo o dominio funcional declarado, protocolo y superficie técnica, alojamiento, licencia, procedencia, fuente que lo descubrió, objeto padre si vino por dependencia, y si **nació bajo observación** o ya existía cuando llegamos.

Los atributos **son series dispersas, no campos que se sobrescriben**: casi ninguno cambia nunca, y cuando uno cambia se añade una entrada con su fecha de validez. Sin eso no se podría preguntar cómo se comportaban en 2027 los objetos de un tipo, porque haría falta saber de qué tipo eran *entonces*.

**Lo que el objeto declara y lo que nosotros clasificamos se guardan separados y marcados.** Lo primero es una medición; lo segundo, una interpretación — y nuestra clasificación lleva su propia versión de método.

**Cómo llegamos a un objeto y qué declara ser son dos ejes, y no se mezclan.** Lo primero —por qué lista o mecanismo, con qué resolución de nacimiento— ya está en los atributos irreversibles del alta, y decide qué se puede calcular con él. Lo segundo decide de qué población forma parte, y **es un atributo, no una clase**: así se dan tasas por protocolo sin inventar clases, y un protocolo nuevo entra como un valor más. De cada servicio con ficha propia que admite la regla de la frontera (apartado 1) se clasifican dos, con la versión de este método y **con la fecha del día en que se anotan, no la del alta** —que lo sepamos desde hoy no quiere decir que fuera así desde que llegamos—:

- **`protocolo_de_agentes`**: el protocolo de agentes que declara hablar —`mcp`, `a2a` u `openai-plugin`—, según la ruta donde publica su ficha. No es la superficie técnica (`protocolo`, que es `https`): son dos ejes con dos nombres.
- **`cumple_minimo_de_formato`**: `si` o `no`, contra el mínimo de su formato. **La conformidad es un atributo, no una frontera**: lo que falla una comprobación estricta son, en proporción, los manifiestos descuidados y a medio hacer, que son los que más mueren, y exigirla para entrar sesgaría a la baja la mortalidad, que es la cifra que este archivo existe para publicar. Con el dato por objeto cualquier tasa se calcula de las dos maneras, y la diferencia es a su vez una medida. Se vuelve a juzgar cada vez que la declaración cambia, y se añade la entrada con su fecha. Mientras le falte a un objeto, su ficha se pide entera, sin la petición condicional del apartado 2: el cuerpo no se guarda, y una respuesta «no ha cambiado» no trae nada que juzgar. **Lo que no es un JSON con forma de objeto no se juzga**: no es una declaración mal hecha, es que ahí ya no hay declaración, y eso es una falta (apartado 10). La conformidad que tenía se queda como estaba.

Los mínimos, con su fuente:

| Formato | Mínimo | De dónde sale |
|---|---|---|
| `ai-plugin.json` | `schema_version`, `name_for_model` y el objeto `api` | el manifiesto oficial de ejemplo de su autor |
| A2A (`agent-card.json`, `agent.json`) | `name`, `skills` como lista, y `url` o `supportedInterfaces` | lo común a sus versiones: la vigente exige ocho campos, y exigirlos dejaría fuera a la mayoría |
| `mcp.json` | un nombre (`name`, `title` o `serverInfo`) y algún campo de conexión (`url`, `endpoint`, `endpoints`, `transport`, `transports`, `remotes`, `server`, `servers`) o de capacidades (`capabilities`, `tools`, `resources`, `prompts`) | **nuestro**: no hay estándar ratificado, y así se declara. Sólo describe; no decide quién entra |

Lo que no es un JSON con forma de objeto no cumple ningún mínimo. **Desde la versión 13.1 los servicios listados también llevan `protocolo_de_agentes`**, y por otra razón: no lo declaran ellos en su propia dirección, **lo declara la fuente que los lista**. Las cuatro listas enumerables son directorios de servidores MCP, así que a cada servicio listado vivo se le anota `mcp`, clasificado, con la versión de este método, **con la fecha del día en que se anota y no la de su alta** —que lo sepamos desde hoy no quiere decir que fuera así desde que llegamos—, con su fuente de alta como fuente del hecho mientras se siga leyendo ese día —si ya no, la primera de la tabla del apartado 1 que lo lista; un hecho ya escrito no cambia cuando su fuente sale después— y la procedencia dicha en él (`según la fuente`, frente a la ruta de lo que tiene ficha propia). No hay que deducir de dónde sale por la forma de un texto. **Vivos son también los que ese día faltan de su lista** con un episodio abierto: dejarlos fuera hasta que reaparecieran dejaría sin protocolo justo a los que van a morir, y una mortalidad por protocolo saldría baja. **A los muertos antes de ese día no se les anota nada.** Desde ese día, **cada alta de una lista lo lleva en su alta**, con la fecha de su alta. **Lo que vuelve a estar vivo después** —una baja o una retirada que se retracta, quien vuelve tras pedir salir— lo lleva desde el día en que vuelve, con la fecha de ese día y la misma procedencia; nunca hacia atrás: el tramo sin él se queda como está. Si un día una fuente listara otro protocolo, eso sería otra versión, no una excepción objeto a objeto. **Los cuatro directorios siguen sin protocolo**: un directorio no declara ser un servicio para agentes.

**La anotación es una entrada masiva, y la juzga la pasada que la sella** (R19r): cuenta las hojas que de verdad pone en el lote del día, y si con el último día ordinario pasa de la mitad de la capacidad, no entra —ni un solo hecho—, el día se sella igual y la cuenta del rechazo queda en el rastro de las listas. Entonces el calendario es éste, escrito aquí antes y declarado en el rastro: **una fuente por día, en el orden de la tabla del apartado 1** (el registro, Smithery, Glama, PulseMCP), con un día ordinario entero entre una y otra, y cada una juzgada contra el ordinario de después de la anterior. No se reintenta todo junto: la guarda ya ha dicho que no cabe, y repetir la misma entrada contra un día parecido sería probar a ver si cabe. Cada día de tanda entra solo: no es el de entrada de otra versión ni el siguiente, y ese día no entra nada más. La regla de las altas y la de lo que vuelve rigen en cada fuente desde el día de su tanda. **Si una fuente sola no cabe, no se reintenta**: el calendario se para, y su partición se decide aparte, con la medida. **La parada va dentro del sello** cada día que dura: qué fuente no cabe y con qué cuenta. Se cierra sólo con un hecho sellado: un calendario nuevo para esa fuente, escrito y declarado en el rastro de las listas el día en que rige, sin ningún intento ese día; o su retirada, que la saca de lo que queda por entrar, con su motivo, y entonces ninguna tasa por protocolo de las listas la abarca. El calendario sella cada día **lo que queda por entrar**, y quien verifique el archivo no se lo cree: lo rehace con lo escrito y lo sellado. **Ninguna tanda de las listas cae el día siguiente a uno en que entró una tanda de la primera vuelta** (una entrada no cae el día siguiente a otra): ese día no se intenta y se sella por qué. Vale también para el primer día de esta versión, que se sella igual y lo gobierna esta versión; lo que no es entrada masiva —la vuelta de diez en diez, la discontinuidad del apartado 8— rige desde ese primer día.

**Lo que halla el sondeo de rutas lleva en su alta un irreversible más**: la clase que tenía
su dominio en el momento del hallazgo, la V de esa clase, el día de su lectura de referencia
y, si no es un nacimiento, por qué. Se graba en el alta y sólo en el alta: no se puede
completar después.

Una ficha que halla el sondeo **nació bajo observación** si esa misma ruta, en esa misma
dirección, tiene una **lectura de referencia** de hace V días o menos. **Vale como lectura de
referencia sólo lo que valdría como falta** —la tabla de la ausencia del apartado 10: un 404
o un 410, un 200 sin un JSON con forma de objeto, o una declaración con el dominio en B′, que
es un 200 con otra cosa que no es la ficha—, y **sólo si esa visita está sellada**. Un 3xx
que no se siguió, un 204 o cualquier otra respuesta no prueban que la ficha no estuviera, y
lo que no se pudo leer —un fallo del observado, un bloqueo o una ruta que su `robots.txt`
prohíbe— tampoco. Su ventana de nacimiento va de esa lectura al día del alta, y se sella. Si
no nació, su motivo es el primero de esta tabla que se cumpla:

| Motivo | Por qué esa alta no es un nacimiento |
|---|---|
| `discontinuidad` | no nace: el día es una discontinuidad declarada sobre el sondeo de rutas (apartado 8) |
| `migracion_de_ruta` | no nace: es una ruta A2A y la otra ruta A2A de la misma dirección ya era un objeto del censo (apartado 5) |
| `primera_visita` | no nace: esa ruta de esa dirección no tiene ninguna lectura de referencia sellada |
| `sin_visita_en_v` | no nace: su última lectura de referencia es de hace más de V días, y su ventana sería más ancha que la que el método promete |

**Se sellan todas las visitas del sondeo, por dirección base**, dentro del sello del día de
la visita, en la cobertura de la fuente `frontera-rutas-estandar`. Una visita sellada no es un
dato de un objeto: es un hecho nuestro —qué pedimos, dónde, cuándo y qué contestó— y no trae
ninguna dirección nueva, porque cada base sale de una dirección que un objeto del censo ya
publica y que ya está sellada como suya. Por eso **nunca se liga a los objetos que traen la
base**: de cada ruta pedida se sella la ruta, su código y, si dio una declaración, su hash;
el día es el del sello; **nunca el cuerpo**, y nada más. La lectura de referencia de cada alta
es la última de esas visitas selladas en que su ruta contestó algo que la tabla de la falta
nombra, y quien tenga el archivo puede recontarla sin creernos: una visita que no está
sellada es nuestra palabra.

**La parte del día se sella entera, en tres grupos**: las bases pedidas (con sus visitas),
las que no se pidieron porque su `robots.txt` lo prohíbe (por su nombre) y **cuántas** no se
pidieron a petición. Una base que cae bajo la lista de exclusión **no se nombra**: entra sólo
en ese recuento, como la cobertura de un objeto excluido. Pedidas + no pedidas por
`robots.txt` + no pedidas a petición es la parte que el método asigna ese día al sondeo, y
el verificador lo recuenta.

**La guarda cuenta hojas** (apartado 4, R19r): las del lote que se va a sellar, contadas en
el propio lote, **incluidas las visitas tal como se sellen** —hoy, una hoja, la cobertura del
sondeo; una por base el día que vayan en una hoja cada una—, sin cifra por alta ni por
visita. De lo que añade la vuelta de un día se descuentan las hojas de visitas que el último
día ordinario ya llevaba, porque la vuelta las repite cada día. **La rechaza la propia
pasada**, y rechaza la entrada, nunca el día.

**Lo que la regla de la frontera deja fuera no se da de alta para darle después la salida.**
Una ficha que el sondeo halla en una ruta que la regla deja fuera, o en una visita que cae en
B′, nunca fue objeto: no recibe alta, y lo que queda de esas peticiones es la visita
sellada.

**El hash de la declaración completa**, cada día. El contenido, sólo cuando el hash cambia.

**La dirección a la que llevó la petición, cuando no es la pedida.** Si la dirección del objeto redirige a otra, se guarda a dónde acabó, ese día y junto a su observación. Es la evidencia de que una dirección vieja lleva a una nueva —lo que distingue un objeto que se mudó de uno que se murió—, y llegaba con cada petición y se tiraba. **Se guarda y no se usa**: no interviene en la identidad (apartado 5), ni en la ausencia (apartado 10), ni en ninguna otra regla hasta que se haya medido qué significa; usarla será otra versión de este método, y una discontinuidad. Se guarda desde el 2026-09-27: los días anteriores no la tienen, y eso no quiere decir que no hubiera redirecciones.

**Desde la versión 14 se guarda más de lo que el objeto declara de sí mismo, en tres familias.** Cada una es un atributo con origen `declarado`: es su palabra, no nuestra lectura. **Ninguna sale de una petición nueva**: lo del registro sale de la entrada que su listado ya da, y lo de la frontera, de la ficha que la pasada ya pide.

| Familia | De dónde | Qué se guarda, exactamente |
|---|---|---|
| `autenticacion_declarada` | registro | los **nombres** de las cabeceras de `remotes[].headers` y de las variables de `packages[].environmentVariables` **que el propio servidor marca `isSecret: true`**. Nunca un valor |
| | frontera | A2A: el `type` de cada esquema de `securitySchemes`; `ai-plugin.json`: su `auth.type` |
| `capacidades_declaradas` | frontera | `mcp.json`: los nombres de `tools`; A2A: el `id` de cada `skill`, o su `name` si no lo tiene |
| `conformidad_declarada` | registro | el valor de `$schema`, tal cual |

**Nombres y valores, nunca el cuerpo ni la prosa.** Una credencial del registro es lo que el servidor marca como secreta, **no lo que se llama así**: decidir que una cabecera es una credencial por su nombre sería clasificar un texto por las palabras que contiene. **Un campo que unas veces es un valor y otras una frase no se lee** mientras su formato no dé un vocabulario cerrado. Por eso no se lee la autenticación de `mcp.json`. **Ese vocabulario lo da el formato, nunca lo que observamos**: uno sacado de los valores más frecuentes sería una clasificación nuestra. Iría con origen `clasificado` y con su propio método, nunca como lo declarado. Los vocabularios que se usan son el de los esquemas de seguridad de A2A (`apiKey`, `http`, `oauth2`, `openIdConnect`, `mutualTLS` y sus variantes de la 0.3) y los cuatro de `auth.type` de `ai-plugin.json` (`none`, `user_http`, `service_http`, `oauth`).

**La forma del valor.** Cada familia se guarda como **una lista ordenada y sin repetidos**. Delante de cada elemento va de dónde sale (`cabecera:`, `entorno:`, `esquema:`, `plugin:`, `herramienta:`, `habilidad:`, `esquema_json:`), para que nadie tenga que deducir la procedencia por la forma de un texto. **Lo que no cabe se escapa, no se descarta.** Un nombre que no cabe en el alfabeto de los nombres, o un valor que no es del vocabulario de su campo, se guarda como `sha256:` y el hash de su texto (en NFC y UTF-8), detrás de su prefijo. Quien lea la misma fuente rehace el mismo valor. Descartarlo fabricaría un cambio que el objeto no ha hecho: un objeto cuyo `auth.type` no es de los cuatro del formato **sigue declarando autenticación**, y quitarlo lo anotaría como si hubiera dejado de hacerlo.

**Un cambio es un cambio de la lista entera.** Se anota el valor nuevo completo, con la fecha del día en que se ve, nunca un «añadido» o un «quitado». Eso ya sería una deducción, y de esto no se deduce nada. Un objeto que declaraba una familia y deja de declararla pasa a la lista vacía. Uno que nunca declaró nada no lleva ningún hecho de esa familia. **La lista vacía sólo se escribe cuando la ficha es una declaración de su ruta y no trae la familia.** El día en que la ficha no es un JSON con forma de objeto no se escribe nada en sus familias: ahí ya no hay declaración, y eso es una falta de la frontera (apartado 10), no un cambio de lo declarado. Lo que tenía se queda como estaba. Quien verifica el archivo lo comprueba: una lista vacía de la frontera el día en que su falta dice que no hubo ficha es un fallo.

**Ningún hecho de estas familias aparece sin un cambio de la declaración** ese día, salvo el primero de cada objeto. Se anota en el mismo sitio que lo demás declarado: en el alta y en el avistamiento de una lista, y en el cambio de hash de una ficha. Mientras a la frontera le quede una familia por entrar, su ficha se pide entera, sin la petición condicional del apartado 2. Es la misma petición, y una respuesta «no ha cambiado» no trae nada que leer.

**Nada de esto dispara ninguna caída.** Se guarda para poder decir después qué declaraba un objeto y desde cuándo. Qué significa que cambie se mide antes de usarlo, y usarlo será otra versión. **El `$schema` del registro, en particular, se guarda tal cual, sin juzgar si es el vigente**: juzgarlo sería clasificar, y la conformidad con un mínimo ya es otro atributo (`cumple_minimo_de_formato`). Antes de deducir nada de él hay que medir si sus cambios van con una versión nueva del objeto. Un `$schema` que cambia sin versión lo ha cambiado el registro, no quien publica, y no está medido quién lo escribe.

**La referencia en la fuente.** Desde la versión 14, cada versión del registro que se anota lleva en su contexto la ruta donde el registro la guarda, `/v0.1/servers/{nombre}/versions/{versión}`, para que cualquiera la compare con la fuente sin pasar por nosotros. Las versiones anotadas antes no se reescriben: volver a anotar una versión que no ha cambiado sería anotar un cambio que no ocurrió.

**La entrada es masiva, y la juzga la pasada que la sella**, como la anotación de la 13.1. El primer día cada objeto que declara una familia recibe su primer hecho. **Medido sobre una copia el 2026-11-13, por el código de la pasada: 79.416 hechos** —63.132 objetos del registro declaran conformidad y 16.367, autenticación—, que con las 246.960 entradas del último día ordinario suman 326.376, bajo el límite de 524.288. Las fichas de la frontera no entraron en esa medida: son 843 objetos, con dos hechos cada uno como mucho. La cifra del día en que entre queda en el rastro. La pasada cuenta las hojas que de verdad pone en el lote del día. **Si con el último día ordinario pasan de la mitad de la capacidad, no entra ni un solo hecho**, el día se sella igual y la cuenta del rechazo queda en el rastro de las listas. Entonces el calendario es éste, escrito aquí antes y declarado en el rastro: **una familia por día, en este orden: autenticación, capacidades y conformidad**. Entre una y otra pasa un día ordinario entero, y cada una se juzga contra el ordinario de después de la anterior. **Si una familia sola no cabe, no se reintenta**: el calendario se para.

**Una familia parada se cierra con un hecho sellado**, igual que una fuente del protocolo de las listas y con la misma orden. Hay dos decisiones posibles, y las dos se sellan el día en que rigen, dentro del rastro de la lectura declarada:

- **Un calendario nuevo**, que no lleva texto libre. Va en campos: la unidad (la familia), la partición si la hay, y la medida sobre copia que dice que ahora cabe, con su fichero, su commit entero y el SHA-256 del fichero en ese commit. El día en que se declara no se intenta: el primer intento es otro día. Sin la medida, un calendario nuevo sería repetir la misma entrada a ver si cabe.
- **Su retirada**, con su motivo. La familia sale de lo que queda por entrar, el calendario sigue con la siguiente, y **ninguna cifra sobre esa familia abarca los días en que no estaba**.

**Nunca hay dos calendarios de entrada abiertos a la vez, y parado no es cerrado.** Un calendario está abierto hasta que lo cierra un hecho sellado: su última entrada, o la retirada de lo que le queda. Por eso la lectura declarada no empieza mientras al protocolo de las listas le quede una tanda por entrar, aunque esté parado, ni el día de una tanda suya ni el siguiente. Y al revés: mientras la lectura declarada esté empezada y sin terminar, las listas no intentan ninguna tanda. La versión 14 entra sola: su primer día no es el de entrada de otra versión ni el siguiente. La 14.1 y la 14.2, igual.

**La primera vuelta de la frontera cede a este calendario igual que al de las listas** (apartado 1), con sus tres textos y «la versión 14»: el día en que una familia intenta entrar, «día de entrada»; el siguiente, «día siguiente»; y abierto sin intento, el tercero, con el motivo de la espera. El calendario sella lo que queda por entrar, y quien verifica lo rehace. Parado, la vuelta no cede por él. Y el día siguiente a una tanda de la vuelta ninguna familia intenta entrar: el aplazamiento se sella con su motivo.

---

## 5. Cuándo dos observaciones son del mismo objeto

Importa más de lo que parece: si un cambio de nombre se registra como una muerte y un nacimiento, la mortalidad que publicamos sería falsa.

**Hoy un objeto se reconoce por su nombre en la fuente, y no se funde ninguno.** El mismo nombre, venga de la lista que venga, es el mismo objeto, y cada lista que lo trae le suma un avistamiento. Pero cada directorio nombra con su propio espacio de nombres —el registro oficial `io.github.x/y`, Smithery `x/y`, PulseMCP `x-y`—, así que en la práctica ningún objeto tiene avistamientos en más de una lista: **un servicio listado en cuatro directorios son cuatro objetos** (apartado 10).

**Lo único que se graba entre listas es una nota de vínculo sospechado.** Al dar de alta un objeto, si otro de otra lista tiene el mismo nombre una vez quitado el prefijo de cada directorio, se anota la relación posible con esa evidencia. La nota no funde nada: permite reunirlos después.

> **Separar es recuperable; fusionar no.** Unir con evidencia débil deja de contar muertes y hace que la supervivencia salga optimista. Separar de más sobrestima algo la mortalidad, y la nota de vínculo permite reunirlas después. **Se asume ese sesgo pesimista a conciencia, y se dice.**

**Un objeto que cambia de nombre** consta como una ficha que deja de estar y otra que aparece, con nota sólo si sus nombres coinciden como arriba. Eso sobrestima la mortalidad de fichas, y se asume.

**Las dos rutas A2A de una misma dirección se relacionan.** Cuando un dominio que ya
publicaba una de las dos (`agent.json`, `agent-card.json`) empieza a publicar la otra, el alta
de la nueva lleva un vínculo con la primera y no es un nacimiento (`migracion_de_ruta`,
apartado 4): es la migración de una ruta a otra, no un servicio nuevo. El dominio es parte del
nombre que el propio objeto declara, así que relacionarlas **no es enlazar por propietario**:
el vínculo no funde nada, y **no se agrega ni se publica nada por dominio**.

**Nunca se une por propietario** (apartado 2): la cuenta, el autor o el mantenedor no son evidencia de identidad, y no se usan para nada.

Cada decisión de identidad se graba con su evidencia. Revisarla es añadir una entrada, nunca reescribir.

**Una escalera que funda con evidencia declarada o estructural está diseñada y no está conectada.** Su diseño está en el documento aparte del alcance. Conectarla cambiaría lo que se cuenta, así que será otra versión, y una discontinuidad.

La otra mitad de esto —cuándo un objeto deja de estar, y por qué eso no es lo mismo que una muerte— está en el **apartado 10**.

---

## 10. Ausencia y muerte

**Por qué este apartado lleva el número 10 y va aquí.** Porque los números de apartado **no se corren**. Los cierres del archivo y los comentarios del instrumento citan «apartado 5» o «apartado 8», y esas citas tienen que seguir significando lo mismo dentro de diez años. Es la misma regla que gobierna los identificadores propios del censo —el contador sólo sube, ni siquiera tras una muerte— y la misma que prohíbe reetiquetar una observación sellada. Va colocado detrás del apartado 5 porque es su continuación natural: aquél decide cuándo dos observaciones son del mismo objeto, y éste cuándo un objeto deja de estar.

Este apartado es **el espejo de la regla de nacimiento**, y hasta la versión 4 no existía. El método hablaba de mortalidad y de supervivencia en cinco sitios y el instrumento sólo marcaba una baja cuando una identidad se partía en dos: un objeto que dejaba de aparecer en una lista recorrida entera no se registraba en ninguna parte.

### Las tres puertas

Un objeto **falta** un día si se cumplen las tres:

1. la fuente que lo listaba se recorrió **entera y sin corte** ese día —enumerada, y sin corte declarado—;
2. el objeto no aparece en ese recorrido;
3. y eso vale para **todas** las fuentes que lo listaban.

La tercera es la que el nacimiento no necesita y ésta sí: un objeto puede estar en cuatro directorios y desaparecer de uno. **Si alguna de sus fuentes no se recorrió entera, no falta** — no llegamos a mirar, que es distinto de mirar y no encontrar. Una fuente cortada no puede matar a nadie.

### La ausencia de lo que se mira en su propia dirección

Las tres puertas de arriba son listas recorridas enteras, y de una lista que no lo lista no puede faltar quien se mira en su propia dirección. Desde la versión 11 **los servicios con ficha propia que admite la regla de la frontera** (apartado 1) tienen su propia regla, que se juzga cada día sobre lo que contestó su ruta:

| Motivo | Qué se vio ese día |
|---|---|
| `ruta_404_o_410` | falta: la ruta se pidió y contestó 404 o 410 |
| `respuesta_200_sin_objeto` | falta: la ruta contestó 200 con algo que no es un JSON con forma de objeto |
| `dominio_en_b_prima` | falta: la ruta dio una declaración, y su dominio da ese día el mismo cuerpo, byte a byte, en rutas de protocolos distintos |

**Falta sólo lo que la tabla nombra, y reaparece sólo una declaración admitida.** Lo demás no es una falta, y hay dos casos que no se confunden:

- **No falta, porque no se pudo mirar**, si fue un fallo del observado, un bloqueo o una ruta que su `robots.txt` prohíbe. Ese día ni confirma la ausencia ni la desmiente: es un día de calendario, no un día confirmado.
- **No se juzga** cualquier otra respuesta que se observa:

| Lo demás | Qué se vio ese día |
|---|---|
| `no_juzgado` | ni falta ni reaparece: la ruta contestó otra cosa que una de las tres faltas o una declaración admitida —un 204, un 304 de algo que no consta como declaración—, y se sella con su código |

Un día no juzgado tampoco confirma la ausencia ni la cierra: cuenta como día de calendario, no como día confirmado. **Se sella con su código** en la cobertura del objeto ese día, que sigue constando `observado` —se miró y contestó—, y **los días no juzgados se cuentan en el rastro** (apartado 11), porque si esa cifra crece es una sospecha sobre cómo miramos antes que un hecho del mundo. Una redirección se sigue; la que no se puede seguir consta como fallo del observado, y la que no dejan seguir nuestras exclusiones —la lista, el `robots.txt` del destino o su cortesía, apartado 2— consta no observable por política, con el motivo «destino de la redirección». En los dos casos no se pudo mirar.

- **Cada falta lleva su motivo, el de su día**, porque los tres casos se distinguen el día que se miran y no después. Si caben dos, manda el de la propia ruta: B′ se juzga sólo entre las rutas que ese día dieron una declaración.
- **B′ se juzga cada día**, sobre las rutas del dominio que se pidieron ese día, y cuando cae falta el dominio entero. Se sellan los dos objetos que lo muestran, y quien verifique lo recuenta con los hashes sellados ese día.
- **Reaparece** cuando la ruta vuelve a dar una declaración admitida. Mientras lo último que dio no conste como una declaración —un 404, un 200 sin objeto, o un día de antes de la versión 11—, su ruta se pide entera, sin la petición condicional: un «no ha cambiado» de algo que no era una declaración no puede decir que sigue ahí.
- Lo que la regla de la frontera todavía no ha admitido, o lo que salió por cambio de regla, no se juzga aquí.

**La migración de A2A no es una muerte.** A cada falta en una de las dos rutas A2A se le pregunta, ese mismo día, a la otra ruta A2A del mismo dominio, como otra puerta (abajo). Relacionar las dos rutas de un dominio no es enlazar por propietario: el dominio es parte del nombre que el propio objeto declara. **No se agrega ni se publica nada por dominio.**

**Sus magnitudes son suyas.** Las ausencias que entran y las reapariciones de la frontera (`ausencias_entran_frontera`, `reapariciones_frontera`) no se suman a las de las listas, ni en la serie ni en la cuarentena. **No tienen suelo, y no se retiene nada de ellas**: mientras no tengan su `N` no hay ninguna consecuencia que frenar. Su suelo se derivará de la misma ventana con la que se mida su curva, y se fijará a la vez que su `N`. Hasta entonces se publican aparte y diciendo que no tienen suelo.

### Ausencia y muerte son dos cosas distintas

| | cuándo | qué es |
|---|---|---|
| **Ausente** | desde el **primer** día que falta | un hecho **reversible**, que se graba y se puede deshacer |
| **Reaparecido** | si vuelve | **un dato, no un borrado**: mide cuánto ruido tiene la fuente |
| **Baja** | tras **N** días ausente | y **fechada en el primer día de ausencia**, no en el enésimo |

Que la muerte se **retrofeche al primer día de ausencia** es lo que hace funcionar todo lo demás: el archivo es un instrumento de fechas, y la fecha en que algo dejó de estar es el día en que dejó de estar, no el día en que nosotros nos convencimos.

**Se cuentan dos plazos, no uno.** Un día en que la fuente no se pudo recorrer entera no confirma la ausencia ni la desmiente: no cierra el episodio —no es una reaparición— pero tampoco cuenta. Por eso cada episodio lleva sus **días de calendario** y sus **días confirmados**, y son distintos.

### N está fijado

| Parámetro | Valor |
|---|---|
| N | `14` días confirmados |

**N es 14 días confirmados**, y la baja se fecha el primer día de ausencia. Los datos admitían de 3 a 28; el 14 es margen hacia «no ha muerto», y esperar no cuesta nada porque la fecha se retrofecha. Lo que no cambia de lo que este apartado ya decía: la ausencia es reversible, y una baja se retracta, entrada por entrada, si el objeto reaparece. La primera medición, sobre los cinco primeros días del archivo, dice por qué no puede ser 1: **270 episodios, de los que 156 ya se cerraron y los 156 reaparecieron al día siguiente.** *Esa medición se hizo sobre el archivo de entonces y no se puede recontar desde el sellado de hoy: queda como el motivo de no fijar N = 1, no como una cifra comprobable.*

### Lo que empieza en una discontinuidad

**Una ausencia que empieza el día de una discontinuidad declarada de su fuente no lleva nunca a baja.** Es el espejo de la regla del nacimiento: ese día la lectura cambió, y lo que deja de verse ese día puede ser cosa nuestra (R19x). Se lee de la misma tabla del apartado 8 que lee el nacimiento, y basta con que la tenga una de sus fuentes. Esos episodios se quedan abiertos y marcados —la marca se recalcula de lo sellado: el día en que empezó, sus fuentes y esa tabla— y **quedan fuera de toda tasa**. Así quedan los 25 de PulseMCP abiertos el 2026-09-08, el día en que pasó a leerse por su sitemap. Los 9 abiertos el 2026-09-09 (5 del registro y 4 de PulseMCP) no faltaron tras ningún corte ni cambio de lectura: siguen la regla de todos, aunque queden fuera de la serie con la que se midió N.

**El día en que una fuente deja de leerse porque pidió salir también es una discontinuidad declarada de esa fuente**, y la regla es la misma: el motor no da baja a un episodio cuyo primer día es el de la salida de alguna de las fuentes que listaban al objeto. Ese día y esa fuente se leen de lo sellado —la tabla de las fuentes que pidieron salir y la etiqueta que lleva la ausencia—, no de una lista en el código. El episodio sigue abierto, marcado y fuera de toda tasa; si reaparece, se cierra como cualquier otro. **El precio, dicho:** un objeto que ya faltaba en sus otras fuentes y sólo seguía presente por el directorio que salió no tendrá baja por ese episodio. Cuántos son se dice en la versión y junto a cada tasa.

### Los que se preguntan una vez

| Fuente | Episodios | Cuántos | Qué se hace |
|---|---|---|---|
| `registro-oficial-mcp` | ausencias que empezaron el 2026-09-08 | `33` | se pregunta una vez a la última versión, y no pasan a baja por N |

**Los 33 episodios del registro abiertos el 2026-09-08 no pasan a baja por N.** Faltaron el primer día entero tras un día en que el registro estuvo ilegible, y no se sabe si les pasó algo a ellos o a nuestra lectura. **Se pregunta una vez a su puerta**, y la respuesta se sella con lo que dice: si su ficha calla, son bajas con fecha **«no posterior a»** su primer día; si está retirada, retiradas con esa misma fecha; si responde de otro modo, fue cosa nuestra y se dice como tal, fuera de toda tasa. Antes de preguntar se cuentan: si los episodios válidos —sin los anulados por una retractación— no son 33, no se pregunta ninguno.

**«Una vez» quiere decir una respuesta, no un intento.** «No se pudo preguntar» no es una respuesta: se vuelve a preguntar cada día en la pasada, y cada intento se sella con lo que dio. **No hay plazo ni número de intentos**: uno elegido sin medir no valdría, y esperar no cuesta, porque la baja, si llega, va fechada «no posterior a» su primer día. Mientras no contesten siguen sin baja, marcados y fuera de toda tasa, como los 25 de PulseMCP, **y así se quedan si no contestan nunca**. Se deja de preguntar a cada uno cuando contesta, o a todos si el registro pierde esa puerta, que es además causa de reabrir N. Si fallan todos a la vez varios días seguidos, es una sospecha sobre la puerta o sobre nuestra lectura, no sobre ellos: el rastro de las otras puertas de cada día dice cuántos días seguidos se les ha preguntado sin que contestara ninguno, y el verificador lo recuenta de las preguntas selladas. Es una cifra que se enseña, no un umbral.

### El motor de las bajas y su retractación

**Cada día, después de las otras puertas y de la pregunta única, se aplica N a cada episodio abierto**: sólo a los consumidos —lo retenido en cuarentena no se acerca a ninguna muerte— y de objetos que siguen en la población. N se lee de este apartado, el del método sellado ese día. Lo que salga, una baja o una retirada, se sella ese día con lo que la sostiene, y sólo después del sello sale el objeto de la población: desde el día siguiente ya no es de ella. Un episodio tiene, como mucho, una disposición.

**Una baja por N no libera el nombre.** Se retracta si el objeto vuelve, así que quien vuelve con ese nombre es él, no un objeto nuevo.

**Lo que vuelve se retracta.** Si el objeto de una baja por N o de una retirada reaparece en el listado de una fuente recorrida entera —con la misma regla que cualquier reaparición—, su episodio se cierra ese día como una reaparición y su disposición se retracta: el día sella una corrección que apunta a la entrada que la dijo, y sólo después del sello el objeto vuelve a la población, desde el día siguiente. Lo retractado no se borra: el archivo dice las dos cosas, cada una con su fecha. Una disposición se retracta una vez y sólo cuando su objeto vuelve, y todo objeto que vuelve trae la retractación de la suya: el verificador lo recuenta en los dos sentidos.

**Una vuelta retenida en cuarentena no se retracta ese día.** La vuelta se inscribe siempre, porque es lo observado; deshacer una baja es una consecuencia, y la cuarentena retiene consecuencias. Si la cuarentena se levanta, la retractación se sella el día en que se sella el levantamiento y dice el día en que el objeto volvió a verse, que es el de la observación, no el del levantamiento. Si caduca sin levantarse, la vuelta sigue inscrita, no se consume y no se retracta.

**El rastro de las otras puertas de cada día cuenta lo que hizo el motor**: cuántas bajas, cuántas retiradas, cuántas vueltas y cuántas de ellas quedaron retenidas, la guarda de cada magnitud, y en qué fuentes está N reabierto y con qué techo. El verificador lo recuenta de lo sellado.

Las filas son **literales**: una por cada disposición que puede dar cada fuente cuya población tiene `N`, y la ventana de la serie. Sin la ventana el motor no da nada, y sin la fila de una magnitud no da nada en ella:

| Parámetro | Valor |
|---|---|
| Suelo de las bajas por N en `registro-oficial-mcp` | `0` |
| Suelo de las retiradas por N en `registro-oficial-mcp` | `0` |
| Suelo de las bajas por N en `directorio-smithery` | `8` |
| Suelo de las retiradas por N en `directorio-smithery` | `0` |
| Suelo de las bajas por N en `directorio-pulsemcp` | `41` |
| Serie de la que salen los suelos de N | del `2026-09-10` al `2026-10-24` |

**Cómo salen estos suelos, sellado con ellos para que se puedan rehacer.** De la serie de las disposiciones que habría habido cada día con `N` = 14, del 2026-09-10 —el primer día de la serie comparable, el mismo del suelo de las ausencias— al 2026-10-24, el último sellado antes de fijarse, recontada desde lo sellado con las reglas de este apartado. Las bajas de PulseMCP dan 41, su máximo, el 2026-09-30, y 231 en toda la ventana; las de Smithery, 8 el 2026-10-12, y 72 en toda la ventana; las del registro, cero, y ninguna retirada. Los días confirmados de antes de que una fuente tuviera puerta cuentan en esta serie como cuentan en el motor (abajo, «Lo que cumplió N antes de que su fuente tuviera puerta»). **El 41 es un solo suceso de la fuente**: el 2026-09-17 PulseMCP se recorrió entera, sin corte ni discontinuidad, y su listado trajo 41 fichas menos que la víspera; catorce días confirmados después habrían salido todas a la vez. Es lo que la serie dice, y se queda: el suelo se deriva, no se elige. **Y tiene un precio, dicho**: con ese suelo, un día de hasta 41 bajas en PulseMCP no dispara la cuarentena. **El cero de las retiradas del registro sale de no tener serie, no de lo que el registro es**: su puerta no se había preguntado ningún día de la ventana. Se queda, porque se deriva y no se elige, y su efecto se dice: el primer día ordinario con retiradas en el registro se retiene y se lee. Se vuelve a derivar al reabrir N. Quien verifique el archivo desde fuera recuenta esa serie con lo sellado y comprueba que da estos suelos. Cambiar un suelo, o la serie de la que sale, es una versión nueva del método.

**Cada disposición tiene su propia cuarentena, con su propia serie y su propio suelo, en cada fuente**: la baja por un lado y la retirada por la fuente por otro, y no se suman. Una serie común dejaría que cientos de retiradas subieran el suelo y taparan un disparate de bajas, y al revés; son dos sucesos distintos y se miden por separado. La retirada necesita cuarentena tanto como la baja: un fallo de lectura de la puerta del registro fabricaría cientos de retiradas falsas igual de deprisa. Una disposición de un objeto de varias fuentes cuenta en la guarda de cada una, y basta una que la retenga. **Una fuente recibe disposiciones por N el día que tiene a la vez su N y el suelo derivado y sellado de cada disposición que puede dar**, no antes. Una retirada sólo la dice una puerta que gobierna la baja: el registro y Smithery necesitan el de la baja y el de la retirada; PulseMCP, que no tiene otra puerta, sólo puede dar baja y sólo necesita ése. Glama, npm y la frontera no reciben nada por N porque no tienen N: una población nueva no hereda N.

**El primer día que se aplica N no es un día de bajas: es la puesta al día de lo ya sellado.** Ese día se juzga con lo sellado hasta el día antes, y cada disposición —las retiradas también— se compara, una por una, con la lista que se sacó de una copia del censo el día antes. Una que no cuadre retiene el día de su fuente, nunca el de todas; sin lista no cuadra ninguna. **En una fuente con otra puerta, la lista lleva quién puede tener disposición, no cuál**: los episodios que llegan a N con lo sellado hasta la víspera, y en el registro también los 33 que se preguntan una vez. Una copia no puede saber lo que contestará la puerta al día siguiente: cada disposición del día tiene que estar en la lista, baja o retirada lo dice la respuesta de la puerta de ese día, y que diga «presente» o no conteste no es un descuadre. Ese día no cuenta para el máximo de ninguna guarda: si contara, haría invisible a cualquier disparate posterior. **Lo mismo el día del N nuevo y el del techo, pero sólo en la fuente parada**: ese día salen de golpe las ausencias que llegaron a N durante la parada, y se comprueban una por una contra la copia. Las demás fuentes tienen ese día uno ordinario, con su cuarentena de siempre, y un descuadre retiene el día entero de esa fuente, no el de todas.

**Los demás días, lo que da el motor pasa por la cuarentena de siempre, en cada magnitud**: se retiene si pasa a la vez el múltiplo de la cuarentena por el mayor valor anterior ya consumido de esa magnitud y su suelo. **El suelo no se elige: se deriva** de la serie de las disposiciones que habría habido cada día con N en la ventana de la tabla, recontada desde lo sellado —el mayor valor de esa serie—, y se sella con su derivación antes de aplicar N. Un día de un solo publicador que retire cientos tiene que dispararla y leerse: es para lo que existe. **El suelo de las bajas del registro sale cero, y eso es correcto**: el registro no borra, retira, y una baja ahí —fuera del listado y la ficha callada aun pidiendo lo retirado— es antes una sospecha sobre nuestra lectura que un hecho; la cuarentena salta, se lee y se levanta o no.

**Lo retenido se sella con su marca y no saca a nadie de la población** hasta que una persona lo levanta o pasa el plazo de la cuarentena sin decisión; la resolución se sella, una entrada por objeto, y desde el día siguiente cuenta. Sólo se dispone de episodios consumidos: lo retenido en la cuarentena de las ausencias no se acerca a ninguna muerte, y el verificador lo recuenta desde su propio recuento de esa cuarentena.

**Mientras N está reabierto en una fuente por una prueba en contra, el motor no da en ella disposiciones nuevas por N.** Las pruebas en contra son dos: una baja que vuelve, y que la fuente gane o pierda una puerta de la tabla del apartado 2. Las ausencias siguen abiertas, sumando días, y se marcan. Parar no cuesta nada, porque la disposición se retrofecha; seguir con un N que acaba de fallar sellaría bajas que ya sospechamos. Las revisiones que no traen ninguna prueba en contra —los 90 días, la víspera de publicar una tasa— no paran nada: se mide con el motor en marcha. Se para sólo la fuente donde apareció la prueba, porque cada población tiene su N. La reapertura la abre el motor el día en que ve la prueba, y va en el rastro de ese día.

**El techo de lo que reabre el motor está escrito aquí: N días de calendario desde que se sella la reapertura.** Se puede declarar otro en el informe de corte, una vez y nunca después de vencido el escrito. Llegado el techo sin N nuevo, el motor vuelve con el N anterior y el retraso se inscribe como fallo, fechado: no se prorroga en silencio. Una vuelta retenida reabre N al consumirse, no al verse.

### Qué se mide: fichas listadas, no servidores

Lo que esta regla mide no es la mortalidad **de servidores**: es la mortalidad **de fichas listadas**. El apartado 5 no une las observaciones de dos directorios —ningún objeto del censo tiene avistamientos en más de una lista—, así que un mismo servicio listado en dos directorios son dos objetos. Si desaparece de uno y sigue en el otro, cuenta como una baja en el primero, y **está bien que cuente**: su ficha allí dejó de estar. Por eso la frase que se publique tiene que decir lo que se mide:

> *«De las N fichas listadas en el registro oficial del protocolo el 2 de septiembre de 2026, el X % ya no aparecía treinta días después.»*

Menos alcance del que sonaría con «servidores», y la precisión que esa otra frase no tendría. **Y una consecuencia sobre la tercera puerta:** mientras cada objeto lo liste una sola lista, faltar en *todas* sus listas es faltar en la suya. La puerta queda escrita igual, y el día que se conecte una escalera que una dos directorios, actuará sola.

**Lo que mide la ausencia de la frontera no son fichas listadas: son declaraciones publicadas en su propio dominio, en una ruta.** Su frase dice la ruta o el protocolo, el universo sobre el que corre y la conformidad de las dos maneras, por ejemplo: *«De las N declaraciones A2A publicadas en su propio dominio el día D, el X % ya no respondía con una declaración admitida treinta días después (Y % entre las que cumplían el mínimo de su formato).»* Un servicio listado que además tiene ficha propia son dos objetos: **nunca se suman en una misma tasa**.

### Otras puertas de una fuente

Una fuente puede tener **más de una puerta**, y no tienen por qué decir lo mismo. El 2026-09-10 salieron 33 ausencias del directorio Smithery que no eran de nuestra lectura —su listado, recorrido entero dos veces, ya no las enumeraba— y que seguían existiendo: su búsqueda las encontraba. Faltar del listado y seguir en la búsqueda **no es lo mismo que faltar de todas partes**, y tiene estado propio.

Por eso, a cada ausencia confirmada de una fuente con otras puertas se le pregunta, ese mismo día, a cada una, y **cada respuesta se sella como una observación aparte**: *presente*, *ausente* o *no se pudo preguntar*, que es un resultado y no un hueco.

| Fuente | Otra puerta | Qué gobierna |
|---|---|---|
| `directorio-smithery` | la ficha, por el nombre exacto | la baja: es determinista |
| `directorio-smithery` | la búsqueda, por el nombre exacto | nada: se sella como observación |
| `registro-oficial-mcp` | la última versión, por el nombre exacto (`/v0.1/servers/{serverName}/versions/latest`, con los retirados incluidos) | la baja: es determinista; de lo presente se sella su `status` |
| `frontera-rutas-estandar` | la otra ruta A2A del mismo dominio | la baja: exigirá silencio en las dos |

**Manda la ficha.** El listado sigue midiendo la ausencia; la ficha, que responde lo mismo cada vez que se le pregunta, gobierna la baja; la búsqueda ordena por relevancia —*ausente* ahí sólo quiere decir que no apareció entre los primeros resultados para su nombre exacto— y habla de un reordenador, no del objeto. Se guarda porque es un dato, y no decide nada.

**El registro oficial también tiene otra puerta.** Su documentación declara la ficha de la última versión de cada servidor por su nombre y un `status` que puede ser `active`, `deprecated` o `deleted`; lo retirado por moderación pasa a `deleted`, sale de sus listados y su ficha sigue respondiendo. Se le pregunta a cada ausencia confirmada del registro, cada día, **pidiendo también lo retirado** —sin eso, la documentación dice que una ficha retirada no se incluye, y su silencio se leería como una desaparición—. Se sella como la ficha de Smithery: *presente*, *ausente* o *no se pudo preguntar*; y de lo presente, **el `status` que declara su ficha**, tal cual, y **la fecha en que dice que cambió** (`statusChangedAt`), tal cual y como fecha **declarada**: es la palabra del registro, no la nuestra, y no fecha nada de lo que este método afirma.

**Una baja exige que callen todas las puertas que sepamos preguntar** (R19n). Una puerta que sólo se abre con un acuerdo con el observado, o contra su `robots.txt`, no es una que sepamos preguntar: consta en la tabla de abajo, no se pregunta, y la baja lo lleva dicho.

**En la frontera, la otra puerta es la otra ruta A2A del mismo dominio.** Se pregunta con la respuesta que ya dio ese día si es un objeto del censo, y si no lo es, con una petición, entera y con las mismas exclusiones que cualquier otra. **No da de alta nada**: lo que encuentre se sella como otra puerta y nada más.

### Las puertas conocidas que no se pueden preguntar

| Fuente | Puerta conocida | Por qué no se pregunta |
|---|---|---|
| `directorio-pulsemcp` | su API, por el nombre exacto (`/v0.1/servers/{serverName}/versions/latest`) | no se puede preguntar: exige una clave y un acuerdo con el directorio |

**PulseMCP tiene una puerta conocida que no se puede preguntar**: su API declara una ficha por servidor con su `status`, y sólo responde con una clave y un acuerdo con el directorio. Por eso en PulseMCP N se aplica sin otra puerta, y **cada baja suya lleva sellado que su fuente tiene una puerta conocida que no se preguntó**, para que la etiqueta no diga más que la observación. Sus tasas se publican con esa nota.

### Retirada por la fuente

**Una ficha del registro que la fuente retiró no es una baja: es una retirada por la fuente.** En un episodio con N días confirmados, si su ficha dijo `deleted` algún día y ninguno estuvo presente sin estar retirada, es una retirada; si calló (404) todos los días, es una baja. Los días en que la ficha calló cuentan como confirmados, porque son la puerta en silencio; un día en que no se pudo preguntar no cuenta. No se mira lo que dijo el último día: el 404 que llega después de un `deleted` es la fuente borrando el registro de algo que ya había retirado, y no dice nada nuevo del servicio; el `deleted` sellado no se desdice.

**Lo que cumplió N antes de que su fuente tuviera puerta.** Los días confirmados de un episodio de antes de que su fuente tuviera puerta cuentan para N; desde que la tiene, la puerta contesta los que falten hasta N, y **como mínimo uno**. N mide cuándo está confirmada la ausencia del listado, y se fijó midiendo el listado; la puerta dice qué pasó. Un episodio que ya llevaba N días fuera del listado cuando se abrió la puerta tiene su cuándo y le falta el qué: se decide con una respuesta, como los 33 que se preguntan una vez. Los que empiezan con la puerta abierta siguen necesitando N días con la puerta contestando. *El precio, dicho:* para esos episodios no se espera a ver si un `deleted` vuelve a `active` en los primeros días de puerta; si vuelve, la ficha reaparece en el listado y se retracta como una baja, con su fecha ya retrofechada. **Toda disposición de esos episodios es de puesta al día, caiga el día que caiga**: si el primer día no se pudo preguntar —que no es una respuesta—, se vuelve a preguntar, y cuando conteste su disposición no entra en la serie ordinaria ni en el máximo de ninguna cuarentena: se compara con la lista del primer día de N, que no cambia, y si no cuadra se retiene el día de esa fuente, lo ordinario también. Cada una lo lleva dicho, y toda tasa lo dice. El verificador lo rehace de lo sellado: el primer día de la puerta de una fuente es el primer día sellado en que consta preguntada.

Es su propia disposición, como la salida por cambio de regla, y se fecha como se fecharía la baja: el primer día de ausencia. La fecha que declara la ficha se guarda a su lado como fecha declarada, nunca como la nuestra. Cuenta como ficha que salió del listado —que es lo que mide este apartado— y **nunca como servicio muerto**: toda tasa de mortalidad del registro se da **de las dos maneras**, con las retiradas y sin ellas.

**La retirada saca al objeto de la población del censo**, como la baja y en su propia columna, igual que la salida por cambio de regla: cuenta el día en que se sella y desde el siguiente ya no es de la población. Dejarlo como ausente sería afirmar cada día que puede estar vivo y no lo vemos, cuando la fuente ha dicho que lo retiró. Ya fuera, no se le pregunta la ficha a diario. Un objeto retirado no puede ser también una baja ni una salida. Si reaparece en el listado, la retirada se retracta, como una baja.

**En el registro oficial, la salida observable es la retirada, no la desaparición.** El registro no borra: retira, y su ficha sigue respondiendo. Su mortalidad de fichas son retiradas declaradas por sus autores o por moderación, y toda tasa sale con y sin ellas. Que el registro dé cero bajas es un hallazgo sobre cómo funciona el registro, no un fallo de este método. La puerta dice **qué** pasó; N dice **cuándo** está confirmado, y por eso N sigue haciendo falta en el registro: una ficha que dice `deleted` puede volver a `active`.

### La cuarentena de lo que no tiene precedente

**Se retiene la consecuencia, nunca la inscripción.** Lo observado se sella siempre. Lo que se frena es lo que se **deduce** de ello —las ausencias que entran un día, las reapariciones de un día— cuando no tiene precedente: si el valor del día supera **a la vez** un múltiplo declarado del mayor valor anterior ya consumido de esa magnitud **y** un suelo absoluto declarado para ella, todo lo de esa magnitud ese día se sella **en cuarentena**. Queda en el archivo, con la cifra que lo disparó y el listón contra el que se midió; pero **no se consume**: no entra en la serie, no cuenta como abierto y no se acerca a ninguna baja.

| Parámetro | Valor |
|---|---|
| Múltiplo del umbral de cuarentena | `3` |
| Suelo absoluto de `ausencias_entran` | `42` |
| Suelo absoluto de `reapariciones` | `4` |
| Serie de la que sale el suelo | del `2026-09-10` al `2026-09-14` |
| Plazo de la cuarentena | `14` días |

El umbral tiene **dos términos, y hay que pasar los dos**. El múltiplo es **relativo a la propia serie**, para que no haya que reajustarlo al crecer la población; lo retenido no cuenta para ese máximo: si contara, el primer disparate haría invisible al segundo. El suelo es **absoluto**, para que una serie todavía corta, o de ceros, no retenga el movimiento ordinario de un día: contra ceros, el múltiplo solo lo dispararía cualquier cifra.

**Cómo sale el suelo, sellado con él para que se pueda rehacer.** El suelo de cada magnitud es el mayor valor diario de esa magnitud en la serie limpia: los días de la serie comparable —desde el 2026-09-10, el primero en que las fuentes que se pueden leer se leyeron enteras con la lectura de hoy— hasta el 2026-09-14, el último sellado antes de fijarse, contando lo que existe: sin lo anulado por una retractación y sin lo retenido. Día a día, las ausencias que entran fueron 42, 14, 11, 13 y 9, y las reapariciones 0, 2, 4, 0 y 0. Así el suelo queda por encima del mayor movimiento diario ordinario de la serie limpia y muy por debajo del incidente del 2026-09-08 (11.710). Quien verifique el archivo desde fuera recuenta esa serie con lo sellado y comprueba que da estos suelos. Cambiar un suelo, o la serie de la que sale, es una versión nueva del método.

**Sale de cuarentena de dos maneras, y las dos se sellan**, una entrada por objeto: **levantada**, cuando una persona decide que la cifra es del mundo y no del instrumento; o **caducada**, cuando pasa el plazo sin decisión —y entonces cuenta, con la marca de que nunca se resolvió, y el día que caduca se avisa como el día que se abrió—. Si lo que se decide es que la cifra era falsa, no se levanta: se retracta, entrada por entrada (apartado 8). Cuánto se tardó en resolver una cuarentena es a su vez un dato sobre el instrumento.

**Las bajas y las retiradas por `N`** también son magnitudes derivadas, con su propia cuarentena en cada fuente, su suelo y su día de puesta al día: van en «El motor de las bajas y su retractación», arriba.

### Salir por cambio de regla no es morir

Un objeto puede dejar de contar en el censo sin que le haya pasado nada: porque **nosotros** estrechamos la regla de inclusión. Eso no es una muerte —sigue vivo; lo que cambió fue la regla— y sellarlo como baja metería muertes falsas en la única serie que es el producto. Por eso tiene **su propia disposición, «salida por cambio de regla»**, fechada y dicha como nuestra, con la regla que cambió y su evidencia. Y la prueba para reconocerla en caliente: si a la pregunta *«¿qué le ha pasado al objeto?»* se contesta *«nada»*, lo que pasó fue nuestro, y no puede escribirse con el vocabulario del mundo.

- **Se sella el día en que se decide, y ese día todavía cuenta**; desde el siguiente ya no es de la población y no se le mira. Como una retractación, primero se sella y después se mueve la base.
- **No se borra nada**: el objeto, sus atributos y sus días sellados se quedan como estaban.
- **No entra en ninguna tasa, ni antes ni después del cambio**: no es una baja ni abre una ausencia, y quien calcule una tasa sobre días anteriores tiene que quitarlo también de esos días, porque con la regla de hoy no habría estado.
- Un objeto sale así una sola vez, y no puede constar a la vez como baja.

Los primeros son los servicios de `oauth-protected-resource` que halló la frontera (apartado 1).

**La salida por exclusión de su fuente es de la misma clase** (apartado 1): la de los objetos que sólo traía un directorio que pidió salir. Es nuestra —dejamos de leer esa fuente porque nos lo pidió—, va con su propio motivo, se sella el día que se decide, no es una baja y no entra en ninguna tasa. Y **de los objetos que también traía otra fuente**, una ausencia —y la baja que salga de ella— lleva sellado que una de sus fuentes ya no se lee a petición, y la tasa se da con y sin ellas (apartado 1).

**Cerrar la serie a petición tampoco es morir, y volver no es nacer** (apartado 2). El tramo entre el cierre y la vuelta queda fuera de toda tasa, y quien vuelve conserva su identificador: ni su salida es una baja ni su vuelta un nacimiento.

Una salida por cambio de regla sólo ocurre cuando cambia **nuestra** regla: al entrar una versión del método, una vez, sobre lo admitido antes. Si un objeto de la frontera deja de cumplir la regla porque **el mundo** cambió —su ruta deja de dar un JSON con forma de objeto, o empieza a dar el mismo cuerpo que otra ruta de otro protocolo—, eso no es un cambio de regla: va por su ausencia (arriba).

### Hacia dónde falla esta regla

**Hacia «no ha muerto».** Un nacimiento no declarado empobrece una cohorte nuestra; una muerte falsa es **una afirmación falsa sobre un tercero**: decir que algo dejó de existir cuando existe. Es la misma familia que «no se intentó» frente a «no nos dejaron», y en esa familia este método elige siempre el mismo lado.

Consecuencia declarada, como la sobrecuenta del apartado 7: **la mortalidad que se publique será una cota inferior.** Se dice, no se disimula.

**La mortalidad de la frontera no ve la muerte del dominio.** Un dominio que deja de resolver, o que no acepta conexiones, no falta nunca: consta como fallo del observado, o como no observable por política si lo que no contestó fue su `robots.txt`, y eso no se pudo mirar. Es probablemente el final más común de un servicio autoalojado. Así que su cota inferior es otra que la de las listas, donde una retirada sí se ve, y **las dos cotas no se suman ni se comparan sin decirlo**. Para poder medirlo, de cada fallo de transporte de la frontera se sella su clase:

| Clase | Qué pasó |
|---|---|
| `no_resuelve` | fallo del observado: el nombre del dominio no resolvió |
| `no_conecta` | fallo del observado: el nombre resolvió y la conexión no se abrió, o se cortó |
| `se_agota_el_tiempo` | fallo del observado: no contestó, o no terminó de contestar, a tiempo |

Es un dato, no un estado de cobertura: los cinco estados del apartado 3 no cambian. **Se guarda y no gobierna nada** hasta que se haya medido qué significa.

### Qué se sella, y qué estado de cobertura le toca

**Cada día confirmado de ausencia va dentro del sello**, atado al día en que empezó su episodio, y también la reaparición que lo cierra. Va dentro por lo mismo que el estado de cada fuente entró en la versión 4: es la evidencia de la que dependerá toda afirmación de mortalidad, y quien no pueda recontarla no puede comprobar la afirmación. Se sellan **todos** los días confirmados y no sólo el primero, porque lo que hay que poder recontar es cuántos días se confirmó, no cuántos pasaron.

**Un objeto ausente sigue constando `observado`**, con su motivo escrito. No hay un sexto estado de cobertura: los cinco del apartado 3 contestan *«¿conseguimos mirarlo?»*, y aquí se miró —se recorrió la lista entera, o se pidió su ruta y contestó—. *«¿Estaba?»* es otra pregunta, con otra forma —un intervalo, no el estado de un día—, y por eso se registra aparte. Meterlas en la misma columna sería repetir el error que el apartado 1 ya prohíbe expresamente: confundir «no nos dejaron mirar» con «miramos y no estaba».

---

## 11. Los mecanismos que este método declara, y su rastro

**Un documento no es prueba de un comportamiento.** Este método describe lo que el archivo hace, y esa descripción no se comprueba sola: durante cuatro versiones selladas declaró tres mecanismos —la frontera, el rastro de dependencia y la vigilancia de los registros de certificados— de los que uno había corrido una sola vez y otro ninguna, y se descubrieron de uno en uno y por casualidad. Por eso, desde la versión 10, **cada mecanismo que el método declara está nombrado en la tabla de abajo, con su cadencia, y cada día sellado lleva el rastro de cada uno**.

El rastro va **dentro del sello**, en la cobertura del día, y dice de cada mecanismo **de qué día habla**, **si corrió** y **qué miró**, con sus ceros: un mecanismo cuya única prueba de haber corrido es un cero no se distingue de uno que no corrió, así que se dice lo que se miró y no sólo lo que se encontró. Si no se pudo saber si corrió, el rastro lo dice, y dice por qué.

**Un mecanismo declarado sin rastro es un fallo, no una nota al pie.** La pasada no sella un día al que le falte el rastro de uno, ni uno que traiga rastro de algo que la tabla no declara; y quien verifique el archivo desde fuera comprueba, con la tabla del método sellado ese día, que el conjunto de los declarados es exactamente el de los que traen rastro. Que un rastro diga «no corrió» no es un fallo del archivo: es un dato sobre ese día, y como tal queda.

Tres cadencias:

- **`cada-pasada`**: corre dentro de la pasada que sella el día, y su rastro habla de ese mismo día.
- **`del-dia-anterior`**: corre después del sello —la atestación, la copia, el vigía, la mirada al correo, el vigía suplente—, así que su rastro lo sella la pasada del día siguiente, y habla del anterior. El día que no se corrió no sella rastro de nada, y lo que corrió después de él no queda rastreado: se dice aquí para que no se lea como que no corrió.
- **`no-se-ejecuta`**: el método lo declara y dice que no corre. No puede tener rastro.

| Mecanismo | Cadencia | Qué hace |
|---|---|---|
| `lista-de-exclusiones` | cada-pasada | lee la lista de lo que se deja de observar a petición, antes de cualquier fuente, y cuenta sin nombres las series que se cierran ese día, las ya cerradas, las que se reabren porque quien pidió salir volvió con su código y lo que sale por exclusión de su fuente (apartados 1 y 2) |
| `listas-enumerables` | cada-pasada | recorre las fuentes de la tabla del apartado 1 y anota el estado de cada una |
| `otra-vuelta-a-una-fuente-caida` | cada-pasada | vuelve a leer una fuente cuya lista no se mueve si se cayó por el transporte (apartado 1) |
| `tramos-de-glama` | cada-pasada | decide si ese día entra un tramo de Glama, con su guarda (apartado 1) |
| `paginacion-de-smithery` | cada-pasada | sella el total que declara cada página de Smithery y dónde cae cada repetido (apartado 1) |
| `control-semanal-de-pulsemcp` | cada-pasada | una vez por semana, recorre también la paginación de PulseMCP y lo apunta; registra y no decide (apartado 8) |
| `fichas-propias-a-diario` | cada-pasada | mira cada día, en su dirección, a los servicios con ficha propia que halló la frontera (apartado 1) |
| `regla-de-la-frontera` | cada-pasada | aplica la regla de inclusión de la frontera a lo que ya está en el censo, con su guarda (apartado 1) |
| `redirecciones` | cada-pasada | guarda a dónde llevó la petición cuando no es la pedida (apartado 4), y cuenta las que fueron a otro host como petición nueva y las que no se dejaron seguir (apartado 2) |
| `ausencias` | cada-pasada | aplica las tres puertas de la ausencia de las listas, y la ausencia de lo que se mira en su propia dirección, con sus magnitudes aparte (apartado 10) |
| `otras-puertas` | cada-pasada | pregunta a las otras puertas de una fuente por sus ausencias (apartado 10) |
| `cuarentena` | cada-pasada | retiene lo que no tiene precedente (apartado 10) |
| `retractacion` | cada-pasada | sella las retractaciones decididas antes de mover la base (apartado 8) |
| `atestacion` | del-dia-anterior | deposita el resumen del día en las capas que lo atestiguan (procedimiento de verificación) |
| `confirmar-anclas` | del-dia-anterior | confirma las anclas pendientes y trae la ficha pública de cada depósito (procedimiento de verificación) |
| `verificar-capas` | del-dia-anterior | comprueba las capas de atestación del archivo (procedimiento de verificación) |
| `copia-diaria` | del-dia-anterior | copia el archivo fuera de esta máquina y la comprueba |
| `vigia` | del-dia-anterior | revisa que la pasada ocurrió y avisa de lo que no cuadra, también del plazo de las peticiones (apartado 2) |
| `mirada-al-correo` | del-dia-anterior | mira el correo y las incidencias del proyecto y deja escrito el día (apartado 2) |
| `vigia-suplente` | del-dia-anterior | desde fuera de esta máquina, comprueba dos veces al día que el archivo ha sellado |
| `publicacion-del-metodo` | del-dia-anterior | publica cada versión del método después de sellarse su primer día, con la prueba de inclusión de su texto en ese día, y deja rastro fechado de su última ejecución; una versión que gobierna un día sellado sin estar publicada es un fallo que salta |
| `frontera-sondeo-de-rutas` | cada-pasada | la vuelta del día de la rotación de la frontera: la parte que el calendario asigna a ese día (apartado 1) |
| `frontera-registros-de-certificados` | no-se-ejecuta | vigilar los registros públicos de certificados (apartado 1): no se ha hecho nunca |
| `rastro-de-dependencia` | no-se-ejecuta | seguir dependencias desde un objeto censado (apartado 1): se intentó una vez, el 2026-09-02 |

**El vigía suplente vive en el alojamiento del repositorio testigo, y lo único que había de él caducaba allí.** Su historial de ejecuciones lo guarda el proveedor —noventa días, según su propia documentación, que es la afirmación de un tercero sobre sí mismo—. Por eso la pasada le pregunta cada día, por su interfaz pública y sin credencial, qué ejecuciones tuvo el día anterior, **lo sella en el rastro** y **lo publica en el repositorio testigo**, una línea por ejecución, en un fichero de sólo añadir (`vigia-suplente.txt`). La primera vez vuelca todo lo que el proveedor conservaba todavía, desde el 2026-09-05. Es el mismo proveedor que aloja al suplente, y por eso lo que contesta no se cree: se sella con su fecha, que es lo que se puede hacer con el testimonio de un tercero sobre sí mismo.

**Publicar el método es un mecanismo, y deja rastro.** Cada versión se publica, después de sellarse el primer día que gobierna, en el repositorio público del método —el sitio al que manda la cabecera de cada petición—, con los bytes sellados y **la prueba de inclusión de su texto en ese primer día**: con ella cualquiera comprueba, contra el resumen público del día, que ese texto es el que gobernó, sin tener el día entero. La prueba se saca y se comprueba con el verificador independiente antes de publicar, y otra vez en el destino; **si no cuadra, no se publica**. El guion deja rastro fechado de cada ejecución, con lo que encontró publicado, y la pasada lo sella cada día con la versión que gobernó el anterior; quien verifique el archivo recuenta si esa versión consta publicada. **Una versión que gobierna un día sellado sin estar publicada es un fallo que salta**: el vigía lo avisa. La 9, la 10 y la 11 gobernaron días sellados sin publicarse, y nadie lo vio hasta el 2026-10-19.

**La vuelta de la rotación deja su rastro cada día sellado**, con sus ceros: si hubo vuelta,
de cuántas bases era la parte del día, cuántas se pidieron, cuántas no por su `robots.txt`,
cuántas no a petición y cuántas faltaron por el techo; y, si tocaba, qué tanda de la primera
vuelta, si entró y el veredicto de su guarda. Desde la 13.1 dice también si la tanda que
tocaba se aplazó porque la vuelta cedió a una entrada, y por qué (apartado 1); si no, que no.
El verificador lo recuenta con lo que sella la cobertura del sondeo ese día, y la parte, la
tanda y el aplazamiento con los que el método asigna.

**La ausencia de lo que se mira en su propia dirección no es un mecanismo aparte**: deja su recuento dentro del rastro de `ausencias` —los objetos que juzgó, cuántos entran, continúan y reaparecen, por motivo, cuántos no se pudieron mirar, cuántos días no juzgados y con qué código, lo que dijo la otra ruta A2A, los abiertos y que sus magnitudes no tienen suelo—, y la pregunta a la otra ruta A2A la cuenta `otras-puertas`, como todas sus preguntas.

**La lectura declarada tampoco es un mecanismo aparte** (versión 14): corre dentro de las listas enumerables y de la mirada a la frontera, y su rastro va dentro del de las listas, con la clave `lectura_declarada`. Lleva qué familias entran ese día, cuántos hechos se escribieron, el calendario con lo que queda y lo decidido sobre una familia parada; y, si la guarda rechazó la entrada, la cuenta del rechazo. Lo lleva cada día de la 14 en que quede una familia por entrar o se decida algo sobre una.

**Desde la versión 14, el día dice con qué código corrió su pasada.** No es un rastro: los rastros son de mecanismos que observan, y esto no observa nada. Va en un campo propio de la cobertura del día, `codigo`.

**La pasada corre desde una copia del código, no desde la carpeta de trabajo.** Antes del primer paso, la tarea saca el código de un commit a una carpeta aparte, y la pasada y los pasos que la siguen corren desde ella. Lo que esté en la carpeta de trabajo sin commitear no corre. Dos cosas no son código y se siguen leyendo de la carpeta de verdad: la lista de lo que se deja de observar a petición (apartado 2) y las credenciales. Una exclusión vale desde que se escribe, se haya commiteado o no.

**Se sellan dos cosas.** El **commit**, completo, que sirve para encontrar el código. Y el **SHA-256 de lo que corrió**, que calcula la propia pasada sobre la carpeta de la que corre, con esta regla:

- se toman todos los ficheros de esa carpeta, salvo las carpetas `__pycache__` y los ficheros `.pyc`, que son lo que Python escribe al correr;
- de cada uno, su ruta relativa con `/`, en UTF-8; las rutas se ordenan por sus bytes;
- por cada ruta se escribe una línea: la ruta, un tabulador, el SHA-256 de los bytes del fichero en hexadecimal, y un salto de línea;
- el resultado es el SHA-256 de todas esas líneas, en hexadecimal.

Quien tenga el código lo rehace sin git.

**Es un compromiso fechado, no una comprobación.** Hoy un extraño no puede rehacerlo, porque el repositorio no es público. Quien verifica el archivo sólo exige que el campo esté y que tenga su forma desde la versión 14, y que no esté antes: eso es citar, no verificar. Vale el día en que se enseñe el código, y desde que se sella no se puede cambiar hacia atrás.

**Un día se termina con el commit con que empezó.** El commit se apunta al abrir la pasada, y si la pasada se cae y la tarea la reintenta, saca ese mismo commit, no el que haya entonces en la carpeta. Terminar un día con otro commit —porque el fallo estaba en el código— es un acto a mano y declarado. El día sella entonces los commits en orden, el motivo del cambio, y desde qué hoja del día escribió cada uno. La tarea sola no lo hace nunca, y un día que cambia de commit sin esa declaración no verifica.

**Si la copia no se puede hacer, el día no se pierde.** La tarea reintenta la copia. Si no sale, la pasada corre desde la carpeta de trabajo y el campo lo dice tal cual: `sin-copia`, con su motivo, sin hash, y con el commit sólo si se pudo leer. Un día sin observar no se recupera nunca, y correr desde la carpeta es como corrieron todos los días hasta la versión 13.1. Una pasada lanzada a mano desde la carpeta se sella igual, como `sin-copia`.

Añadir un mecanismo a esta tabla, quitarlo o cambiar su cadencia es cambiar lo que el método declara: una versión nueva, con su entrada en el historial.

---

## 7. Qué no está medido

Dicho entero, porque es lo que hace citable el resto.

- **El comportamiento real no se mide en esta versión.** Todo lo anterior compara lo declarado contra lo declarado antes. Que un servicio haga lo que dice **no se comprueba**: eso es la Capa 2 y no existe.
- **El censo no es completo.** Sólo alcanza lo que las fuentes del apartado 1 exponen, dentro del filtro declarado.
- **Un objeto puede cambiar y volver** entre dos observaciones diarias sin que lo veamos. La resolución es la cadencia.
- **De la población del primer día no se sabe cuándo nació, y no se sabrá nunca.** Que un objeto naciera bajo observación se afirma comparando la lista de hoy con la de ayer, no creyendo la fecha que el objeto declare —esa no se puede validar—. El primer día no hay ayer contra el que comparar, así que **todo lo censado ese día consta como ya existente** y queda fuera de cualquier cohorte de nacimiento para siempre. Sólo lo que aparece a partir del segundo día tiene una vida entera medible. Y **«entera ayer» quiere decir entera ayer con la misma lectura**: el día de una discontinuidad declarada sobre una fuente, ninguna de las altas que trae esa fuente es un nacimiento —su motivo es la discontinuidad—, porque lo que ese día aparece puede ser sólo lo que empezamos a ver. La fracción de la población que está en cada caso se publica con la serie.
- **No sabemos por qué cambió nada.** Registramos que cambió y cuándo.
- **Lo no observable por política puede estar cambiando** todo el tiempo, y consta que no lo miramos.
- **Nuestra clasificación es una interpretación nuestra**, no un hecho sobre el objeto, y va marcada como tal. Y el mínimo de formato de `mcp.json` (apartado 4) es nuestro: no hay un estándar con el que contrastarlo.
- **Los servicios con ficha propia pueden faltar desde la versión 11** (apartado 10), pero su mortalidad no ve la muerte de su dominio, y su cota no se compara con la de las listas sin decirlo. **Los directorios**, que también se miran en su propia dirección, **siguen sin poder constar ausentes**: esta versión no define su ausencia.
- **De lo que halla el sondeo, lo que nace y muere dentro de V no se ve nunca.** V es la vida
  más corta que el archivo puede ver de esa clase: una ficha que aparece y desaparece entre
  dos visitas a su dominio no consta. Quien calcule supervivencia sobre ella tiene la curva
  truncada por la izquierda en V días, y en cada alta tiene la clase y la V que regían y el
  día de la lectura de referencia. Lo que aparece en una ruta que nunca contestó algo que la
  tabla de la falta nombre no es un nacimiento hasta que lo haya contestado.
- **Que un mecanismo dejara rastro no prueba que hiciera bien su trabajo**: prueba que corrió y qué miró (apartado 11). Y lo que corre después del sello de un día que no se corrió no queda rastreado.
- **Del registro sólo se ve la versión que está en su listado cuando pasa la pasada.** Una versión publicada y sustituida el mismo día no se ve: en la muestra del 2026-10-17, el registro guardaba 1.463 versiones de los objetos de la muestra y la lectura vio 524. **Toda cifra de cambios de versión del registro es, por tanto, una cota inferior**, y lo lleva escrito. Leer todas las versiones pide peticiones nuevas, y eso sería otra lectura, en una versión propia.
- **Lo declarado no se contrasta con lo que el objeto hace.** Que declare una herramienta o una autenticación no dice que la tenga: eso es la Capa 2, y no existe.
- **Lo que no se lee, dicho.** Las capacidades de los servicios listados están en una ficha por objeto, no en el listado, y pedirlas sería otra lectura. La licencia no la declara ningún objeto de las listas. La autenticación de `mcp.json` no tiene vocabulario. **Una afirmación sobre lo que declaran «los servicios» en general no se puede hacer con este archivo**: sólo sobre las familias y las fuentes de la tabla del apartado 4.
- **No se sabe quién escribe el `$schema` del registro**: el que publica o el registro al migrar. Hay indicios de que el que publica, pero no está medido (apartado 4).
- **El código que corrió no lo puede comprobar un tercero.** El commit y el hash del apartado 11 son nuestra declaración, sellada el mismo día. No prueban qué código corrió: impiden decir más tarde que fue otro.

---

## 8. Versionado de este método

**Cada observación graba la versión del procedimiento que la produjo, y el texto del procedimiento se sella junto a los datos.** Un número de versión sin el texto que describía no prueba nada.

El test que separa las dos clases de cambio:

> **Si volviendo a medir lo de ayer el resultado pudiera salir distinto, es una discontinuidad. Si no, es una versión compatible.**

En una discontinuidad se solapan ambos procedimientos mientras sea posible, para dejar un puente de calibración; cuando el objeto ha cambiado de forma que el procedimiento antiguo ya no se puede ejecutar, se declara el corte y consta. Saltarse el solape es admisible **con excusa escrita**, nunca en silencio.

Una discontinuidad puede declararse **sobre una serie** y no sólo sobre un procedimiento, para el caso en que nadie toque el método pero el objeto cambie de forma que lo mismo pase a medir algo distinto.

**Las discontinuidades declaradas sobre una fuente**, con su día. Es la tabla que lee la regla del nacimiento —ese día, las altas de esa fuente no son nacimientos— y la que comprueba quien verifique el archivo desde fuera:

| Día | Fuente | Qué cambió en su lectura |
|---|---|---|
| 2026-09-08 | `directorio-pulsemcp` | se lee por el conjunto que declara su sitemap, no recorriendo su paginación |
| 2026-09-08 | `directorio-smithery` | se lee con una semilla que fija el orden, no por un orden que se mueve |
| 2026-10-09 | `directorio-glama` | tramo 1 de 3: entran los submapas 1–3 de su mapa del sitio, y se deja de intentar su interfaz |
| 2026-10-11 | `directorio-glama` | tramo 2 de 3: entran los submapas 4–6 de su mapa del sitio |
| 2026-10-13 | `directorio-glama` | tramo 3 de 3: entran los submapas 7 y siguientes de su mapa del sitio; desde ese día se lee entero |
| 2026-11-07 | `frontera-rutas-estandar` | primera vuelta de la rotación, por tandas: hoy la del grupo 0; las de los grupos 1 y 2, cada una tras un día ordinario (apartado 1) |

**El sondeo de rutas también declara sus discontinuidades aquí**, con la fuente
`frontera-rutas-estandar`. El primer día de la primera vuelta es una: entra una población
que ya existía, y ninguna de sus altas es un nacimiento. Las tandas siguientes no lo son: lo
que hallan sale por `primera_visita`, porque ninguna de sus bases tiene todavía una visita
sellada, y su día no se puede fijar aquí de antemano, porque una tanda que la guarda rechaza
se intenta al día siguiente (apartado 1); cada una consta en el rastro de la vuelta de su
día. Y la versión que recalcule V al tocar el techo declara la suya el día que entre.

**La versión 14.2 no declara ninguna discontinuidad.** No cambia qué se pide a cada base ni cómo se lee: cambia cuántas bases se visitan a la vez y que una redirección al mismo host espere su turno, y con ello cuántas bases alcanza la vuelta antes del techo. Volviendo a medir lo de ayer, cada base visitada daría lo mismo. Que se visiten bases que el techo dejaba fuera no son sucesos del mundo, y una base sin visita nunca dio nacimientos.

**La versión 14.1 no declaraba ninguna discontinuidad.** No cambia qué se pide a cada base ni cómo se lee: cambia cuánto puede durar la vuelta, y con ello cuántas bases alcanza antes del techo. Volviendo a medir lo de ayer, cada base visitada daría lo mismo; lo que el techo dejó sin visitar consta en el corte de su día, base a base, y no se rehace.

**La versión 14 no declaraba ninguna discontinuidad.** No cambia qué objetos se ven ni cómo se lee ninguna fuente, sino qué se guarda de ellos: volviendo a medir lo de ayer, lo que ya se guardaba saldría igual. La tabla de discontinuidades que lee el nacimiento no cambia. Lo que no tiene serie antes del día de entrada son las tres familias del apartado 4, y cada una empieza el día en que entra, que consta en el rastro. Sellar con qué código corrió la pasada (apartado 11) tampoco lo es: no observa nada.

**Nunca hacia atrás**: ni se reejecuta un método nuevo sobre datos viejos haciéndolos pasar por originales, ni se reetiquetan observaciones ya selladas. Un error se corrige **añadiendo** una entrada de corrección con su fecha, y el original queda intacto.

**Un error sistemático se retracta entrada por entrada.** Cuando un defecto del instrumento produce muchas afirmaciones falsas a la vez, cada una lleva su propia corrección, con el día y el identificador de la entrada que retracta: son afirmaciones sobre terceros con nombre, y cada uno merece su retractación con su nombre. Una corrección colectiva no existe en el formato, y no se inventa bajo la presión de un error. **Se sella el día en que se decide**, no el día en que el defecto se cerraría solo. Y **el orden es obligatorio: primero se sella la corrección, y sólo después se mueve la base del censo**; al revés habría un rato en que la base niega lo que el sello afirma, y si el sellado fallara, ese rato sería para siempre. Lo retractado queda **anulado**, que no es lo mismo que **reaparecido**: un episodio que abrió un defecto nuestro no dice nada del mundo, y no entra en ninguna medida del ruido de una fuente. Así se retractaron, en el sello del 2026-09-09, 11.652 ausencias falsas del 2026-09-08.

---

*Este método es público desde el 2026-09-15, con todas sus versiones. El archivo que produce, no. La razón es que el método es replicable y el histórico no lo es: publicarlo no regala nada, y a cambio permite que alguien desconfíe de nosotros y aun así pueda aceptar el dato.*

---

## 9. Historial de versiones de este método

| Versión | Qué cambió | Por qué |
|---|---|---|
| 14.2 | **Apartado 1**: la vuelta visita veinte bases a la vez; el techo sigue en 3 horas y los tres grupos de la rotación no cambian. Se dice la medida de veinte con el turno arreglado. **Apartado 2**: una redirección al mismo nombre de host guarda su turno como cualquier petición. **Apartado 8**: no declara ninguna discontinuidad | del 2026-12-12 al 2026-12-17 la vuelta tocó el techo todos los días, en días ordinarios. Veinte a la vez, con el turno medido con un reloj que ve las milésimas y guardado también en la redirección al mismo host, cupieron con el día entero en 1,64 horas sin ningún turno dentro de su espera |
| 14.1 | **Apartado 1**: el techo de la vuelta pasa de 2 a 3 horas, y el corte lo dice («techo de 3 horas»); la vuelta sigue visitando diez bases a la vez, con la misma cortesía por host compartida entre las bases, y los tres grupos de la rotación no cambian. Se dice la medida de veinte a la vez y por qué no entró. **Apartado 8**: no declara ninguna discontinuidad | el 2026-11-24 la vuelta del grupo 0, en un día ordinario, tocó el techo y dejó 86 bases sin visitar. Veinte a la vez se midieron antes y no cumplieron la cortesía turno a turno; cuatro grupos habrían alargado la vida más corta que se ve |
| 14 | **Apartado 4**: se guardan tres familias de lo que el objeto declara de sí mismo —autenticación, capacidades y conformidad—, con origen declarado, como lista ordenada con su procedencia en cada elemento, sólo nombres y valores, con lo que no cabe o no es del vocabulario escapado y nunca descartado; una lista vacía sólo de una declaración sin la familia; sin ninguna caída. Cada versión del registro lleva su referencia en la fuente. La entrada pasa por la guarda de capacidad, y si no cabe, una familia por día en el orden escrito; una familia parada se cierra con un calendario nuevo, en campos y con su medida, o con su retirada, con la misma orden que una fuente de las listas; nunca hay dos calendarios de entrada abiertos a la vez, y parado no es cerrado; la primera vuelta cede a este calendario como al de las listas. **Apartado 11**: la lectura declarada corre con su rastro dentro del de las listas; y el día sella con qué código corrió su pasada —el commit y el SHA-256 de la carpeta de la que corrió, con su regla—, la pasada corre desde una copia sacada de ese commit, un día se termina con el commit con que empezó, y si la copia no sale corre desde la carpeta y lo dice. **Apartado 7**: las versiones del registro publicadas y sustituidas el mismo día no se ven; lo declarado no se contrasta; lo que no se lee; el código que corrió no lo comprueba un tercero. **Apartado 8**: no declara ninguna discontinuidad. **Cabecera**: el alcance incluye esta parte de la Capa 1 | hasta la 13.1, de lo declarado sólo se guardaban la versión, el punto de acceso, el repositorio y la procedencia: no se podía decir con una fecha qué autenticación o qué herramientas declaraba un objeto, ni comparar una versión con la que guarda la fuente. Y el 2026-11-11 se fusionó código con la pasada corriendo: que un día corriera con un solo código era sólo nuestra palabra |
| 13.1 | **apartado 4**: los servicios listados llevan `protocolo_de_agentes` = `mcp`, según la fuente que los lista, anotado a todos los vivos el primer día de esta versión —también a los que ese día faltan de su lista—, con la fecha de ese día y su procedencia dicha en el hecho; a los muertos antes, nada; y desde ese día cada alta de una lista lo lleva en su alta. La anotación pasa por la guarda de capacidad de la pasada que la sella; si no cabe, entra por fuentes, una por día en el orden de la tabla del apartado 1, con un día ordinario entre una y otra. Lo que vuelve a estar vivo después lo lleva desde el día en que vuelve, y la fuente del hecho es la de su alta mientras se lea, o si no la primera de la tabla que lo lista. **Apartado 1**: la primera vuelta cede a las entradas —ninguna tanda el día de entrada de una versión ni el siguiente, ni mientras quede una tanda del calendario de entrada de la versión, y el día cedido sellado con su motivo—, y la vuelta visita diez bases a la vez, con la cortesía por host de destino y el `robots.txt` compartidos; se retracta lo que la 13 decía de la medida; la vuelta cede todos los días en que el calendario de entrada está abierto, con un tercer texto los días sin intento, y nunca hay dos calendarios abiertos. **Apartado 2**: el `robots.txt` que redirige a una página de otro host que no es su `robots.txt` no se sigue nunca, se sepa o no la política de ese host; hasta la 13 se seguía si ya se sabía. **Apartado 4**: la fuente parada va en el sello con su cuenta, y se cierra con un calendario nuevo o una retirada sellados; el calendario sella lo que queda, y se rehace al verificar; ninguna tanda de las listas el día siguiente a una tanda de la vuelta. **Apartado 8**: es discontinuidad declarada sobre la cobertura de los orígenes cuyo `robots.txt` redirige a una página de otro host, y sólo sobre ella | desde la versión 10 el protocolo era un atributo sólo de lo que tiene ficha propia, y el método decía que anotárselo a los objetos de las listas sería otra versión. Sin él no se puede dar una tasa por protocolo que incluya a los servicios listados, que son casi todo el censo. Y la primera vuelta, que va por tandas en días de entrada, no dejaba ningún día a otra versión; la pasada visitaba de una en una mientras la medida que dio por buenas las tandas iba de diez en diez, y el 2026-11-07 la tanda del grupo 0 tocó el techo (C25). Con diez a la vez, que la política de un host ya se supiera dependía de qué visita llegó antes, y lo sellado habría dependido de eso. Una regla de fechas que sólo cumple quien elige el día es nuestra palabra, y un `quedan` que el verificador no rehace movería la vuelta sin que se viera (C26) |
| 13 | **apartado 1**: la pasada diaria ejecuta el sondeo de rutas por una rotación declarada; El alta de lo que halla el sondeo lleva la clase de su dominio, su V, su lectura de referencia y, si no nace, su motivo; nace con una ventana de hasta V días, como clase aparte. Vale como lectura de referencia sólo lo que vale como falta, y sólo si su visita está sellada: se sellan todas las visitas del sondeo, por base y nunca ligadas a un objeto, con la parte del día en sus tres grupos (pedidas, no pedidas por `robots.txt`, no pedidas a petición, éstas sólo contadas). La guarda de capacidad cuenta las hojas del lote, las visitas tal como se sellan, y la pasada rechaza ella misma la entrada que no cabe. Lo que la regla de la frontera deja fuera no se da de alta. La migración de una ruta A2A a la otra lleva su vínculo y no es un nacimiento. La primera vuelta entra por tandas, los tres grupos de la rotación con un día ordinario entre una y otra, y su primer día es una discontinuidad declarada sobre el sondeo. La rotación visita cada día la clase 1 y uno de los tres grupos de la clase 2, con la partición escrita en el apartado 1 y un techo de 2 horas; la cobertura del sondeo se declara sobre esa parte, y el verificador la rehace con lo que lleva el archivo. **Apartado 1**: la vuelta se nombra en la tabla de fuentes, sin ser una lista. **Apartado 5**: las dos rutas A2A de una dirección se relacionan sin fundirse. **Apartado 7**: lo que nace y muere dentro de V no se ve. **Apartado 8**: el primer día de la primera vuelta es una discontinuidad sobre el sondeo. **Apartado 11**: el sondeo pasa a correr en cada pasada, con su rastro | desde el 2026-09-02 el universo sólo crecía por las listas: lo que publicaba una ficha propia después de ese día no podía entrar nunca, y la frontera era una foto de un día. Y lo que halla una vuelta que vuelve a cada dominio cada V días no se puede fechar al día: o se dice su ventana, o se mezclan dos resoluciones de nacimiento en una misma cifra |
| 12 | **apartado 10**: `N` = 14 días confirmados, con su motor: la baja y la retirada por la fuente —la ficha del registro que dice `deleted`—, cada una con su cuarentena y su suelo derivado en cada fuente, de las disposiciones que cada fuente puede dar; el primer día es la puesta al día de lo ya sellado, comprobada una a una contra una copia; lo que vuelve se retracta; `N` se reabre en una fuente por una baja que vuelve o una puerta que cambia, con su techo escrito; la otra puerta del registro, la ficha de su última versión con lo retirado; la puerta de PulseMCP que no se puede preguntar; lo que empieza en una discontinuidad —también el día en que sale una fuente— no lleva a baja; los 33 del registro se preguntan una vez. **Apartado 2**: el código de vuelta sólo por correo, y pedida por incidencia la salida es permanente; el episodio abierto el día del cierre a petición se cierra sin desenlace; una redirección no cierra la serie del origen | sin `N` la regla de ausencia no podía decir que nada hubiera muerto, y la mortalidad es la cifra que este archivo existe para publicar: `N` se midió —los datos admitían de 3 a 28— y se fija con margen hacia «no ha muerto». Y se corrigen dos afirmaciones de la 11.2: el código «por el mismo canal» se habría escrito en una incidencia pública, y un episodio que seguía abierto tras el cierre habría entrado en la medida de `N` con un silencio que fue nuestro |
| 11.2 | **apartado 1**: un directorio que pidió salir deja de contar como lista que listó al objeto desde el día de su salida; una ausencia de un objeto que también estaba en él lleva sellado que una de sus fuentes ya no se lee a petición, la tasa se da con y sin ellas, y el día de la salida es discontinuidad. **Apartado 2**: se puede volver con un código de un solo uso, que se contesta al cumplir la salida y del que la lista guarda sólo su huella; sin código, la salida es permanente; la exclusión por `robots.txt` se deshace sola; al volver el objeto conserva su identificador, la vuelta no es nacimiento y el tramo cerrado queda fuera de toda tasa; y el `robots.txt` va por esquema, host y puerto, mientras la cortesía y la lista siguen por nombre de host. **Apartado 10**: la etiqueta de esas ausencias, y que cerrar la serie a petición no es morir ni volver es nacer. **Apartado 11**: `lista-de-exclusiones` cuenta también las series que se reabren, y entra `publicacion-del-metodo`: publicar cada versión con la prueba de inclusión de su texto en su primer día, deja rastro fechado, y una versión que gobierna un día sellado sin publicarse salta | si un directorio que pidió salir siguiera contando como lista que listó al objeto, ese objeto no podría faltar nunca: se escondería una muerte por una decisión nuestra. Sin vuelta, quitar una dirección de la lista quedaba al arbitrio de cualquiera que la nombrara, y es lo único del mecanismo que no se arregla después. Y el `robots.txt` vale para un esquema, un host y un puerto, y de `http` a `https` se seguía sin pedir el suyo (C17). La 9, la 10 y la 11 gobernaron días sellados sin publicarse y la página pública dijo en falso cuál estaba en vigor: publicar el método era un mecanismo sin rastro, y lo que el repositorio afirmaba de cada huella sólo lo podía comprobar quien tuviera un día sellado entero (C18) |
| 11.1 | **apartado 2**: una redirección a otro host es una petición nueva —la lista de exclusión, el `robots.txt` y la cortesía del destino—, y si algo lo impide el origen consta no observable por política con el motivo «destino de la redirección»; la promesa de dejar de observar es por dirección, y se dice así; la serie de quien pidió salir se cierra con una sola entrada con su identificador, el día y «a petición», y después sólo se cuenta; y quien verifique con la lista en la mano comprueba que ninguna petición del día cae bajo ella. **Apartado 1**: un directorio puede pedir salir; la versión que lo atienda lo nombra, y sus objetos sin otra fuente salen por exclusión de su fuente. **Apartado 10**: la redirección que no dejan seguir nuestras exclusiones, y la salida por exclusión de su fuente, que no es una baja. **Apartado 11**: lo que cuentan `lista-de-exclusiones` y `redirecciones` | el apartado 2 decía que las señales de exclusión se respetan como norma absoluta y que lo que cubre la lista no recibe ninguna petición, y toda redirección a otro host se seguía sin pedir el `robots.txt` del destino, sin mirar la lista por él y saltándose la cortesía por host: era una afirmación falsa del método. Y la exclusión prometía más de lo que puede cumplir —sin enlazar objetos por propietario no se sabe que una ficha en otro sitio es del mismo proyecto—, y sellaba cada día el identificador del excluido, que los días anteriores enlazan a su nombre (C16) |
| 11 | **apartado 10**: la ausencia de lo que se mira en su propia dirección, para los servicios con ficha propia que admite la regla de la frontera —falta por tres motivos sellados, el de su día; lo que no se pudo mirar no cuenta; lo que contestó otra cosa es un día no juzgado, sellado con su código y contado en el rastro; reaparece sólo una declaración admitida; a cada falta A2A se le pregunta a la otra ruta A2A del dominio como otra puerta, que no da de alta nada; y sus magnitudes son propias, sin suelo ni retención—; la mortalidad de la frontera no ve la muerte del dominio, y de cada fallo de transporte se sella su clase, que no gobierna nada; qué mide su frase; y la salida por cambio de regla no es la de quien deja de cumplir porque cambió el mundo. **Apartado 3**: lo que falta consta `observado` también si se mira en su propia dirección. **Apartado 4**: lo que no es un JSON con forma de objeto no se juzga. **Apartado 7**: los servicios con ficha propia pueden faltar; los directorios, todavía no. **Apartado 11**: la fila de `ausencias`, y que la ausencia de la frontera no es un mecanismo aparte. **Y las frases del cuerpo que decían «esta versión» por la 2, la 9 o la 10 nombran ahora su número** | con la versión 10 lo que se mira en su propia dirección no podía faltar: la regla de ausencia se escribió para lo que enumera una lista y no alcanzaba a la frontera, así que lo malformado —que es lo que más muere— habría entrado en una serie cuya mortalidad no se registra, y una tasa por protocolo habría salido limpia por construcción. Y lo que se mira en su propia dirección no puede faltar como falta de una lista: lo que no se pudo mirar y lo que no se sabe leer tienen que decirse cada uno con su nombre, o el primero tapa al segundo. Las frases del cuerpo, porque copiadas a esta versión dirían que lo que trajo la 10 empieza hoy |
| 10 | **apartado 1**: la regla de inclusión de la frontera, como tabla que nombra todas las rutas —`oauth-protected-resource` queda fuera, por ser un metadato de infraestructura—; fuera también el dominio que da el mismo contenido en rutas de protocolos distintos; una ruta sin decidir para la pasada; lo que halló la frontera se juzga con ella una vez, con la guarda de capacidad de los tramos de Glama; y de Smithery se sella el total que declara cada página y dónde cae cada repetido, sin que gobierne nada. **Apartado 4**: `protocolo_de_agentes` y `cumple_minimo_de_formato`, dos atributos clasificados con la fecha del día en que se anotan, y los mínimos de cada formato con su fuente. **Apartado 10**: la salida por cambio de regla, que no es una baja y no entra en ninguna tasa. **Apartado 11, nuevo**: la tabla de los mecanismos que el método declara, y el rastro sellado de cada uno en cada día; el vigía suplente, sellado y publicado en el repositorio testigo | qué declara ser un objeto y cómo llegamos a él se estaban confundiendo, y la frontera había admitido documentos de metadatos que no declaran ser nada —dieciséis de treinta y cuatro—: sacarlos como bajas habría metido dieciséis muertes falsas en la serie. Smithery sale no recorrible un día de cada seis, y la evidencia que dice por qué llegaba y se tiraba. Y tres mecanismos estuvieron declarados en cuatro versiones selladas sin correr, y se descubrieron de uno en uno: lo que el método declara no se comprobaba solo, y el único rastro del vigía suplente vivía donde caduca |
| 9 | **apartado 1**: Glama deja de intentarse por su interfaz, que nos excluye, y se lee por el conjunto que declara su mapa del sitio, sólo sus servidores; entra **en tres tramos de submapas**, nunca en días seguidos, con una guarda en la misma pasada que rechaza el tramo si el último día ordinario sellado más su parte pasa de la mitad de la capacidad del día. **Apartado 8**: cada tramo, una discontinuidad declarada sobre la fuente | constaba cada día excluida, y lo que nos excluye es una superficie, no la fuente: el mismo sitio publica para ser enumerado un mapa con una ficha por servidor —96.340 el 2026-10-05—, un directorio entero que el censo no veía. Y es la mayor entrada que ha tenido el archivo: lo irreversible no se ejecuta con un tamaño estimado, así que se midió sobre una copia y entra por partes con su guarda |
| 8.4 | **apartado 1**: una fuente cuya lista no se mueve, si se cae por el transporte, se vuelve a pedir con esperas crecientes, se lee entera otra vez al acabar las demás y, si sigue caída, unas dos horas después dentro del mismo día; **de cada fuente se sella cuándo se leyó y en qué vuelta** | el 2026-09-30 una caída de minutos del registro oficial dejó sin observar 37.281 de 77.390 objetos —el 48 %—, la tercera caída en 29 días. No es una discontinuidad: una lista leída entera se lee igual a cualquier hora, y lo que cambia es cuántos días se consigue; por eso la hora se sella |
| 8.3 | **apartado 4**: se guarda la dirección a la que llevó la petición cuando no es la pedida, **sin que ninguna regla la use** | la evidencia de que un objeto se mudó llegaba con cada petición y se tiraba, y lo que no se guarda el día que llega no se recupera nunca |
| 8.2 | **correcciones**: el día pasa a fecharlo un sello de tiempo de dos autoridades independientes en vez del alojamiento del testigo, que se queda probando qué se publicó y en qué orden; con la obligación fechada de volver a sellar antes de que caduquen sus cadenas (2037 y 2040) | la capa que fechaba compartía proveedor con el repositorio testigo y con el vigía —tres capas que sólo valen si fallan por separado no pueden depender del mismo sitio— y además **sólo la podíamos comprobar nosotros**: un testimonio que el lector no puede verificar por su cuenta es indistinguible de uno inventado |
| 8.1 | **correcciones**: se declara la discontinuidad de la capa institucional —hasta el 2026-09-20 en el banco de pruebas, con identificadores que no son permanentes; desde el 2026-09-21 en el registro permanente— | los recibos de antes y de después del 2026-09-21 apuntan a servicios distintos, y quien los comparase sin esto no sabría por qué. Un identificador `10.5072` no es citable: decirlo es parte de no prometer más de lo que se tiene |
| 8 | **apartado 1**: el repositorio de paquetes sale de la tabla de fuentes con estado de cobertura y consta como **fuente declarada aún no incorporada**, con el día y el motivo; y se dice qué mecanismos de la regla de inclusión se ejecutan cada día y cuáles se ejecutaron una sola vez. **Alcance**: sólo la Capa 0, y **se quita el apartado 6** (afirmaciones), cuyo diseño pasa a un documento que no se sella. **Apartado 2**: se deja de observar a quien lo pida, por su `robots.txt` o por correo, con una lista declarada que la pasada lee antes de cualquier fuente, un plazo publicado de cinco días con rastro y aviso, y la cuenta diaria, sin nombres, de lo excluido; se dice qué se guarda de cada objeto y que no se vincula nada por propietario, y que nada entra por otra puerta que las fuentes nombradas. **Apartado 5**: lo que de verdad hace la identidad —nombre por fuente, nota de vínculo sospechado, ninguna fusión—. **Pie**: desde cuándo es público | constaba cada día `ilegible`, que no era cierto: se sabe qué permite. Lo que falta es un recorrido determinista, y eso no es un estado de la fuente sino una decisión nuestra. Y la regla de inclusión describía tres mecanismos cuando la pasada diaria ejecuta uno: los otros dos sólo corrieron el 2026-09-02. Y repasado todo lo que el método declaraba, cinco frases más describían algo que no ocurría: la Capa 1, dejar de observar a quien lo pida, el enlace a este documento, que el método fuera público y la escalera de identidad. Y quien pidiera no ser observado no tenía cómo, mientras la página del proyecto lo ofrecía. Y la única vía que sí paraba al agente, un `robots.txt` que lo nombrara, sólo lo paraba con el nombre escrito exactamente así: con versión u otra capitalización no, y quien lo intentara no se enteraba |
| 7 | **apartado 3**: un día que no se observó se sella sin filas de fuente y lo dice en su cabecera (`no_se_corrio` o `corrio_sin_observar`), y un día perdido lo sella la pasada siguiente. **Apartado 8**: un error sistemático se retracta entrada por entrada, se sella el día que se decide y la base se mueve después del sello. **Apartado 7**: «entera ayer» quiere decir con la misma lectura, y el día de una discontinuidad declarada sobre una fuente sus altas no son nacimientos; **apartado 8**: la tabla de esas discontinuidades. **Apartado 10**: lo que se mide es la mortalidad de fichas listadas, no de servidores, entra la cuarentena de las magnitudes derivadas, y las otras puertas de una fuente se preguntan y se sellan. Y **apartado 9**: vuelve la fila de la versión 4, que se había perdido, y la tabla recupera su orden. Y el preámbulo dice quién mantiene el método y dónde están sus datos de contacto al día | un día perdido bloqueaba todos los siguientes, y la única recuperación sellaba ese día de una forma que el verificador rechazaba. El 2026-09-08 se sellaron 11.652 ausencias falsas: el método no decía cómo se retracta un error así, y nada impidió que 11.710 ausencias contra una serie de ceros se trataran como reales. Y la frase de la tasa tenía que quedar escrita antes de que haya una tasa |
| 6 | **apartado 2**: se declaran las señales de uso —que se respetan, y cuál es el nuestro—. **Apartado 1**: se corrige la tabla de fuentes, que traía dentro una fila del historial. Y una **discontinuidad**: PulseMCP pasa a leerse por el conjunto que declara su sitemap, en vez de recorriendo su paginación | leer por posición es inestable por definición: si la lista se mueve mientras se recorre, un objeto que retrocede se lee dos veces y otro que avanza no se lee nunca. Medido, eso producía **247 de las 270 ausencias** del archivo, 242 de ellas de un solo día. Un conjunto no tiene posición |
| 5 | **apartado 10 nuevo**: la regla de ausencia y muerte, con sus tres puertas, la separación entre ausencia y muerte, la retrofecha de la baja al primer día de ausencia y `N` explícitamente sin fijar. **Apartado 3**: un objeto que falta de una lista recorrida entera consta `observado` con motivo, y no en un sexto estado | el método hablaba de mortalidad y supervivencia en cinco apartados y el instrumento **no tenía la regla**: 49.720 objetos, 0 con día de baja, y la única baja posible era la de una identidad partida en dos. El nacimiento se hizo y su espejo se quedó sin hacer, y la supervivencia necesita los dos. Se escribe **antes de que haya ninguna muerte que contar**, para que la regla no la escriban los datos |
| 4 | **apartado 3**: el estado de cada fuente cada día pasa a ser parte del archivo sellado, y el verificador exige que cada día traiga la fila de todas las fuentes que el método de ese día nombra | ese dato es del que depende la regla de nacimiento del apartado 7, y vivía sólo en una base local: no se sellaba, ningún verificador lo miraba y no viajaba en la copia. El producto entero descansaba sobre el único trozo del censo que nadie podía comprobar |
| 3 | **apartado 7**: se dice que la población del primer día está cortada por la izquierda y no puede entrar en ninguna cohorte de nacimiento, y que el nacimiento se afirma con nuestra cobertura y no con la fecha que el objeto declare | la versión anterior no decía nada de esto, y el instrumento estaba clasificando como «nacido bajo observación» a quien lo **declaraba**: 474 objetos del primer barrido, ninguno visto aparecer. Dejar que una declaración —que no se puede validar— decida una clasificación nuestra es lo que el apartado 4 prohíbe |
| 2 | **apartado 1**: las cinco listas enumerables pasan a estar **nombradas**, con su orden de recorrido, y se añade la regla de que cada una consta como *enumerada*, *excluida* o *ilegible*, nunca omitida en silencio | la versión 1 decía «registros y directorios públicos» sin nombrarlos. El instrumento implementó dos de cinco y las otras tres quedaron **ausentes**, no excluidas: no aparecían ni en los resultados ni en los descartes. Un universo que no se nombra no se puede auditar |
| 1 | — | primera versión |

**La versión 13.1 SÍ es una discontinuidad declarada, sobre la cobertura de los orígenes cuyo `robots.txt` redirige a una página de otro host, y sólo sobre ella.** Por el criterio del apartado 8: volver a medir un día anterior con esta versión podría dar «no observable por política» donde el archivo selló `observado`, el de un origen cuyo `robots.txt` llevaba a una página de otro host cuya política ya se sabía en esa pasada (apartado 2). Como la 11.1 y la 11.2, no va en la tabla de las fuentes: no cambia la lectura de ninguna fuente entera. **No se puede solapar**, y ésta es la excusa escrita: con diez visitas a la vez, lo que hacía la lectura de antes dependía de qué visita llegaba antes a ese otro host, y eso no es un procedimiento que se pueda repetir. Fuera de esa cobertura, volver a medir lo de ayer no da otro resultado: el protocolo de las listas no cambia ninguna lectura, ningún alta ni ninguna ausencia —añade una clasificación nuestra, fechada el día en que se hace—, y que la primera vuelta ceda y vaya de diez en diez cambia qué día se intenta una tanda y cuántas bases alcanza la vuelta antes del techo, no lo que una visita lee ni cómo se sella. **Una tasa por protocolo de las listas que abarque días anteriores a su primer día lo tiene que decir**: antes de ese día ningún servicio listado lo llevaba, y los que murieron antes no lo llevarán nunca. **Si entra por fuentes, hasta que haya entrado la última ninguna tasa por protocolo de las listas abarca las que faltan.** **Entra sola**: su primer día no es el de entrada de otra versión ni el siguiente, y ese día no entra nada más; si cayera el día siguiente a una tanda de la primera vuelta, su anotación espera al primer día que lo cumpla (apartado 4).

**Lo que la discontinuidad produce, dicho antes de que salga.** Se contó con `medidas/contar_robots_que_redirigen_c26.py` sobre copias:
- el 2026-11-07, sobre el único día sellado con la 13 hasta entonces;
- la víspera de la entrada, el 2026-11-11, sobre los cinco días sellados con la 13 (del 2026-11-07 al 2026-11-11) y sobre una copia del censo de ese día.

**Los que no se siguieron se cuentan exactos: 6 orígenes.** Constan «no observable por política» porque su `robots.txt` redirige a otro host y no se siguió: 3 el 2026-11-10 y 3 el 2026-11-11, de un solo host cada día. Ningún otro día de la 13 tiene ninguno. La 13.1 no los cambia: tampoco los sigue.

**Los que se siguieron**, porque la política del destino ya se sabía, **no dejan rastro propio en lo sellado**, y sólo se pueden acotar: entre 0 y, por día, 1.681, 778, 1.679, 1.764 y 991 hosts (del 2026-11-07 al 2026-11-11). Cada cota suma tres cosas:
- las bases que pidió ese día el sondeo (1.167, 264, 1.165, 1.250 y 477);
- los 4 directorios que se leyeron;
- 510 hosts de objetos que se miran en su propia dirección. Esta cifra sale de la copia del censo, no de lo sellado, y es una cota por encima: cuenta también los que ya no se miran.

Es una cota, no una cifra.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre el censo de producción tras la pasada sellada del 2026-11-02, sin escribir en él). **212.535 servicios listados vivos**, y ninguno con `protocolo_de_agentes` (por su fuente de alta, contando también los ya muertos, a los que no se anota nada: Glama 114.850, el registro 55.412, PulseMCP 21.975 y Smithery 21.193); los 18 servicios con ficha propia lo llevan desde el 2026-10-17 y no se tocan. Una hoja por servicio, unas 212.500, más un día ordinario de ahora (227.115 entradas el 2026-10-31) dan del orden de **440.000, por debajo de la mitad de la capacidad (524.288)**: cabría en un día. La cifra que lo autoriza la toma la guarda de la pasada que la sella, con la población de ese día, no ésta (R19r). Las cuatro fuentes no traen otro protocolo de agentes: los valores de `protocolo` que dan son transportes de MCP.

**La versión 13 SÍ es una discontinuidad declarada, sobre el sondeo de rutas (`frontera-rutas-estandar`), y sólo sobre él.** Por el criterio del apartado 8: volver a medir un día anterior con esta versión daría visitas, altas y nacimientos de la frontera donde el archivo no selló ninguno, porque ninguna versión anterior sondeaba cada día. **No se puede solapar**: el procedimiento anterior no sondea, así que no hay dos medidas que comparar. El puente es la propia primera vuelta, que entra por tandas declaradas y cuyo primer día consta en la tabla del apartado 8. Nada de lo que miden las listas cambia: ni su lectura, ni sus altas, ni sus ausencias.

**Lo que la entrada produce, dicho antes de que salga** (medido el 2026-10-16 sobre los 20.447 dominios conocidos ese día, con el recolector del censo, sin escribir en el archivo). Cada grupo de la rotación tarda unas 0,9 horas, por debajo del techo de 2; la vuelta entera, 2,71, por encima: por eso entra por tandas. La vuelta entera puso 86.718 entradas y halló 6.447 fichas que admite la regla —6.429 objetos nuevos y 18 que ya estaban en el censo—, así que **cada tanda pone del orden de 29.000 entradas y unas 2.150 altas**; con el día ordinario de ahora (227.115 entradas el 2026-10-31) suma del orden de 256.000, por debajo de la mitad de la capacidad (524.288). Ninguna alta de la primera tanda es un nacimiento (es la discontinuidad), y las de las tandas siguientes tampoco (`primera_visita`). La carga de un día ordinario, después, son unos 6.950 dominios y unas 35.000 peticiones. La cifra que autoriza cada tanda la toma la guarda de la pasada que la sella, no ésta (R19r).

**La versión 12 SÍ es una discontinuidad declarada, sobre la disposición de lo ausente, y sólo sobre ella.** Por el criterio del apartado 8: volver a medir un día anterior con esta versión daría bajas y retiradas donde el archivo no selló ninguna, porque hasta hoy ninguna versión las daba. **No se puede solapar**: el procedimiento anterior no da ninguna disposición, así que no hay dos medidas que comparar. El puente es la puesta al día del primer día, que dispone de una vez de lo que ya había llegado a `N` con lo sellado hasta la víspera y lo compara, una por una, con la lista sacada de una copia del censo. Ningún día sellado se reescribe: cada baja se sella el día en que se da, fechada el primer día de ausencia.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre una copia del censo del 2026-10-24, con lo sellado hasta ese día). Sobre una copia del 2026-10-24 el primer día de `N` daba **303 bajas** —231 de PulseMCP y 72 de Smithery— y ninguna en el registro, y ese cero no era un registro juzgado: era una puerta sin preguntar. Con lo que cumplió N antes de su puerta decidido con una respuesta, y medido otra vez sobre una copia del 2026-10-28 para el día siguiente, **la lista lleva hasta 731 disposiciones**: **245 bajas de PulseMCP**; **hasta 396 en el registro** —los 33 de la pregunta única entre ellas—, entre retiradas y bajas según conteste la ficha; y **hasta 90 en Smithery**, entre bajas y retiradas según su ficha. Es el 0,35 % de una población de 207.449. «Hasta» porque la puerta de ese día decide: si dice «presente» o no contesta, no hay disposición. El episodio más antiguo de PulseMCP empezó el 2026-09-09: los 25 abiertos el 2026-09-08 no están (la discontinuidad). Los de Glama que llevan catorce días fuera de su listado no reciben nada: Glama no tiene N. Al ser de puesta al día, ese día no cuenta para el máximo de ninguna guarda. La cifra exacta será la del día en que entre, con lo sellado hasta su víspera. **Lo de C19 no produce nada hoy**: la lista de exclusión está vacía y ningún directorio ha pedido salir, así que no hay código que dar, ni episodio que cerrar con un cierre, ni salida de una fuente que apartar; y ninguna petición de la pasada acaba en una dirección bajo la lista.

**La versión 11.2 SÍ es una discontinuidad declarada, sobre la cobertura de lo que redirige al mismo nombre de host con otro esquema o puerto, y sólo sobre ella.** Por el criterio del apartado 8: volver a medir un día anterior podría dar no observable por política donde el archivo selló `observado`, si el `robots.txt` de ese esquema y puerto lo prohíbe. **No se puede solapar**, por la misma excusa escrita que la 11.1: medir también a la manera anterior sería seguir haciendo la petición que el apartado 2 prohíbe. Que un directorio que pidió salir deje de contar como lista no cambia ninguna medida de hoy —ninguno ha pedido salir—, y el día que uno lo pida será su propia discontinuidad, en la versión que lo nombre. Volver no cambia ninguna medida: sólo cuándo vuelve a constar un identificador.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre el censo del 2026-10-19). **Ningún origen cambia de estado**: desde el 2026-09-27 ninguna petición de la pasada de cada día ha acabado en otra dirección, ni con otro esquema o puerto. La lista de exclusión está vacía, así que no hay ningún código que dar, ninguna serie que reabrir y ninguna vuelta que comprobar; ningún directorio ha pedido salir, así que ninguna ausencia lleva la etiqueta nueva y las dos tasas son la misma. **Y el rastro de la publicación del método empieza ese día**: ese primer día la 11.2 gobierna un día sellado y todavía no puede estar publicada —se publica después—, así que el vigía avisará de ella, y de cualquier versión anterior que siga sin publicar, hasta que el guion la publique con su prueba y deje su rastro.

**La versión 11.1 SÍ es una discontinuidad declarada, sobre la cobertura de lo que redirige a otro host y sólo sobre ella.** Por el criterio del apartado 8: volver a medir un día anterior con esta regla podría dar no observable por política donde el archivo selló `observado`, si el `robots.txt` del destino lo prohíbe. **No se puede solapar**, y ésa es la excusa escrita: medir también a la manera anterior sería seguir haciendo la petición que el apartado 2 prohíbe. Cerrar la serie de quien pidió salir no cambia ninguna medida —sólo cuándo deja de constar su identificador—, y la salida de un directorio será su propia discontinuidad, en la versión que lo nombre.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre el censo del 2026-10-18). En la pasada de cada día, **ningún origen cambia de estado**: desde el 2026-09-27, que es desde cuando se guarda a dónde llevó cada petición, ningún objeto mirado en su dirección ha acabado en otra —son 22 el 2026-10-18—, ni en otro host ni en el mismo. Donde sí cambiará es en la vuelta de la frontera, que no es de esta versión: el 2026-10-16, en una vuelta entera, 201 hosts pedidos acabaron en 198 destinos de otro host, y 3 de esos destinos se alcanzan desde dos orígenes; cuántos de ellos prohíbe su `robots.txt` no está medido. La lista de exclusión está vacía: ninguna serie se cierra ese día, y ningún directorio ha pedido salir.

**La versión 11 SÍ es una discontinuidad declarada, sobre la serie de ausencias y sólo sobre lo que se mira en su propia dirección.** Por el criterio del apartado 8: volver a medir un día anterior con esta regla daría ausencias donde el archivo no tiene ninguna. Antes del día en que entra, un servicio con ficha propia no podía faltar, así que **su cohorte de mortalidad empieza ese día**, y los que ya estaban entran en ella cortados por la izquierda desde el 2026-09-02, igual que la población del primer día en la de nacimiento. También cambia cómo se sella su ficha cuando ya no da una declaración: un 404 deja de sellar el hash de la víspera, y un 200 sin objeto deja de anotarse como conformidad `no`. No va en la tabla del apartado 8, por lo mismo que la 10: aquella tabla es la de las fuentes enumerables. **No se puede solapar**, por la razón que ya dio la versión 5: el procedimiento anterior no producía ninguna medida de esta ausencia con la que calibrar; ésa es la excusa escrita. Lo que se mide de las cuatro listas no cambia, y sus magnitudes y su cuarentena tampoco: las de la frontera van aparte. **La clase del fallo de transporte no es una discontinuidad**: se sella junto a lo de siempre y no cambia ninguna medida.

**Lo que la entrada produce, dicho antes de que salga.** Juzga a los 18 servicios con ficha propia que quedan tras la versión 10 —7 `mcp`, 8 `a2a` y 3 `openai-plugin`—, y a ninguno más: no se sondea nada nuevo. El primer día cada uno se pide entero, sin la petición condicional, porque ningún día anterior dice si lo que dio era una declaración; desde el siguiente, lo que dio una declaración vuelve a la carga cero. Cada uno que ese día conteste 404 o 410, un 200 sin objeto o una declaración en un dominio en B′ abre un episodio con su motivo —como mucho 18—, y cada falta en una ruta A2A pregunta a la otra ruta de su dominio —como mucho 8 preguntas, y una petición más por cada una que no sea un objeto del censo—. Ninguna baja: la frontera no tiene `N`. Unas pocas decenas de entradas más ese día, como mucho. **No está medido cuántos de los 18 faltarán**: se dirá el día que entre, con lo sellado.

**La versión 10 SÍ es una discontinuidad declarada, sobre la frontera y sólo sobre ella.** Por el criterio del apartado 8: volver a medir un día anterior con esta regla daría un censo con dieciséis objetos menos. No va en la tabla del apartado 8, porque aquella tabla es la de las fuentes enumerables —la que lee la regla del nacimiento— y la frontera no es una de ellas: ninguna de sus altas es de hoy, así que no hay nacimiento que proteger. Lo que se mide de las cuatro listas no cambia. **No se puede solapar**: el procedimiento anterior —admitir cualquier ruta— no puede correr a la vez sin volver a contar como objetos lo que esta versión dice que no lo es; ésa es la excusa escrita para saltarse el solape. Los días sellados hasta el día de la salida conservan a los dieciséis tal como estaban. **La serie de Smithery y el rastro de los mecanismos no son discontinuidades**: no cambian ninguna medida, se sellan junto a ellas.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre el censo del 2026-10-10): de los 34 servicios con ficha propia del 2026-09-02, 16 publican en `oauth-protected-resource` y salen por cambio de regla; ninguno de los otros 18 cae en el caso del contenido repetido, porque en ningún dominio dos rutas de protocolos distintos dan el mismo cuerpo; los 18 reciben `protocolo_de_agentes` —7 `mcp`, 8 `a2a` y 3 `openai-plugin`— y, en cuanto llegue su ficha entera, `cumple_minimo_de_formato`. Unas 52 entradas ese día, y la guarda decide con la cifra de ese día, no con ésta.

**La versión 9 SÍ es una discontinuidad declarada, sobre Glama y sólo sobre ella, y en tres días.** Por el criterio del apartado 8: volver a medir un día anterior con esta lectura daría un resultado distinto —ese día Glama constaba excluida y con cero objetos, y con esta lectura traería decenas de miles—. Cada tramo es su propia fila en la tabla, porque cada uno cambia lo que se lee de la fuente ese día. Lo que se mide de las otras tres fuentes no cambia. Y el día que entra un tramo, **ninguna de sus altas es un nacimiento**: lo que aparece es lo que empezamos a ver.

**Lo que la entrada produce, dicho antes de que salga** (medido sobre una copia del censo del 2026-10-05): ninguna de las fichas de Glama es el mismo objeto que uno ya censado; el tramo 1 trae 30.000 objetos nuevos y 243.320 entradas de Glama —3.320 de ellas, vínculos sospechados con otro directorio, que no funden—; el tramo 2, 30.000 nuevos y 272.223 entradas; el tramo 3, con los diez submapas de ese día, 36.340 nuevos y 356.257 entradas; y cada día ordinario después, una entrada por objeto de Glama ya entrado. El censo pasaría de unos 80.500 objetos a unos 177.000. Las cifras que deciden cada tramo no son éstas: las toma la guarda el mismo día, con el último día ordinario sellado.

**La versión 8 no es una discontinuidad**, por el criterio del apartado 8: la fuente que sale de la tabla no aportó ni un objeto ningún día —constaba `ilegible`, con cero—, así que volver a medir cualquier día anterior sin ella daría el mismo resultado. Cambia lo que se afirma de ella, no lo que se mide.

**Retractación, decidida el 2026-09-15 y sellada con esta versión, de lo que el apartado 1 afirmaba desde la versión 4.** Del 2026-09-02 al 2026-09-15 —catorce días sellados, con las versiones 4, 5, 6 y 7— el apartado 1 decía que un objeto entra en el censo, además de por las listas, por el «rastro de dependencia, hasta dos niveles desde un objeto ya censado» y por la «frontera: sondeo de rutas estándar sobre dominios conocidos, y vigilancia filtrada por patrón de nombre de los registros públicos de certificados». En un texto que describe cómo se observa, eso afirma que esos mecanismos funcionan. **Era falso.** El rastro de dependencia se intentó una vez, el 2026-09-02, y no dio nada. El sondeo de rutas estándar se hizo una sola vez, ese mismo día. Y la vigilancia de los registros de certificados no se ha hecho nunca. Esos textos no se editan: siguen sellados tal como estaban, cada uno en sus días. Se retractan aquí, añadiendo y con fecha, como se retractaron las 11.652 ausencias falsas del 2026-09-08. Lo que se afirma desde esta versión es lo que dice ahora el apartado 1.

**Retractación, decidida el 2026-09-15 y sellada con esta versión, de cinco afirmaciones más de las versiones 4 a 7.** La de la frontera no era la única. Repasado todo lo que el método declaraba, y buscado cada mecanismo en el código y en los catorce días sellados —del 2026-09-02 al 2026-09-15—, había cinco frases más que describían algo que no ocurría:

- «Cubre la Capa 0 (censo) y la Capa 1 (afirmaciones)», y en el apartado 6, «las afirmaciones se derivan de la observación del censo y sólo se escriben cuando caen». **Era falso.** Ninguna pasada ha derivado nunca una afirmación, ni ha detectado que cayera: no hay código que lo haga, y en los catorce días sellados no hay ni una entrada de ese tipo.
- «Si alguien pide dejar de ser observado, se deja de observar y se registra la petición con su fecha». **No existía el procedimiento**: ni un registro de peticiones, ni nada en la pasada que las cumpla. No llegó ninguna petición, así que no se observó a nadie contra su voluntad; pero el texto describía un mecanismo que no había.
- «El agente se identifica siempre, con un enlace a este documento». Se identificó siempre. **El enlace, no**: hasta el 2026-09-14 apuntaba a una dirección bajo un dominio reservado, que no puede resolverse nunca, y el 2026-09-15 a la página del proyecto, que no enlaza a este documento.
- «Este método es público». **No lo era** en ninguno de los catorce días: su dirección pública se abrió el 2026-09-15 a las 08:32, hora de Madrid, después del sellado de ese día.
- En el apartado 5, «la continuidad se establece por escalera de evidencia», con una evidencia estructural de «mismo repositorio, misma identidad de paquete, mismo mantenedor, misma clave», y «un objeto listado en cuatro directorios es una identidad con cuatro avistamientos». **No era así.** Ningún peldaño que funda estaba conectado: ninguna fuente aporta evidencia declarada, y la búsqueda por identidad de paquete existe en el código pero no se llama. El repositorio se descartó a propósito —uno solo contiene 127 servidores, y los habría fundido en uno— y el mantenedor no se ha usado nunca. Lo que corría era otra cosa: una nota de vínculo sospechado por nombre, al dar de alta. Y un servicio en cuatro directorios son cuatro objetos, como ya reconocía el apartado 10 desde la versión 7.

Esos textos no se editan: siguen sellados tal como estaban. Se retractan aquí, añadiendo y con fecha, igual que la frontera. Lo que se afirma desde esta versión es lo que dicen ahora el alcance, los apartados 2 y 5 y el pie.

**El apartado 6 se quita, y los demás no se renumeran.** Describía la Capa 1, que no se ha ejecutado nunca. Marcarlo «no implementado» seguía metiendo en el documento de registro lo que no se hace, y así se acumularon estas frases. Su diseño pasa, con el de la escalera de identidad, a un documento aparte que no se sella, no viaja en las copias y no se llama método. Los demás apartados conservan su número, como el 10 conservó el suyo: los cierres y el instrumento los citan.

**La versión 7 no es una discontinuidad**, por el criterio del apartado 8: volver a medir lo de ayer no daría un resultado distinto. La cuarentena no cambia ninguna medida: cambia qué se consume de lo que se deduce. Y el resto de lo que añade describe cómo se sella un día que **no** se midió —y hasta hoy no se ha perdido ninguno—, cómo se retracta un error —y la retractación del 2026-09-09 ya se hizo así, con la versión 6— y qué significa la tasa que un día se publique. Ninguna medida cambia.

**Corrección de lo que hizo la capa institucional, declarada aquí porque el método viaja dentro de cada paquete.** El 2026-09-02 y el 2026-09-03 la capa trimestral depositó dos paquetes etiquetados como el trimestre `2026-T3`, cuando el trimestre estaba recién empezado: eran **instantáneas a media vigencia**, no el depósito del trimestre, y contienen el ancla de un mes abierto que después se reescribió. Su contenido no es falso —era una foto verdadera de esos días—; lo que estaba mal era la etiqueta. Se dejan como están. **El depósito del trimestre cerrado está pendiente**: se hará una vez, después del 30 de septiembre, y su propia fecha dirá que se hizo después. Ninguna comprobación lo encontró —los recibos decían «depositado, T3, correcto»—; se encontró preguntando qué había dentro del paquete.

**Discontinuidad de la capa institucional, declarada con esta versión.** Hasta el 2026-09-20 los depósitos de esa capa se hicieron contra `sandbox.zenodo.org`, el banco de pruebas: sus identificadores empiezan por `10.5072` y **no son permanentes** —el servicio los borra cuando quiere, y quien cite uno puede encontrarse con nada—. Los dos que existen son del 2026-09-02 y del 2026-09-03, constan en `testigo/recibos-A.jsonl` con su base, y son los mismos que el párrafo anterior retracta por su etiqueta. **Desde el 2026-09-21 los depósitos se hacen contra `zenodo.org`**, el registro permanente, y el primero de verdad será el del trimestre cerrado, después del 30 de septiembre. Se declara aquí, y no en la tabla del apartado 8, porque aquella tabla habla de cómo se lee una fuente —la usa la regla del nacimiento— y esto no cambia ninguna medida: cambia dónde queda depositada la prueba. Quien compare los recibos anteriores al 21-09 con los siguientes verá dos servicios distintos, y ésta es la razón.

**Discontinuidad de método de la capa que fecha el día, declarada con esta versión.** Hasta el 2026-09-25 el día lo fechaba el **alojamiento de repositorios** donde se publica el testigo: se le empujaba el resumen y se guardaba la hora que decía haberlo recibido. Eso tenía dos defectos que no se arreglan escribiendo con más cuidado —compartía proveedor con el repositorio y con el vigía, y **sólo lo podíamos comprobar nosotros**, así que quien leyera el archivo tenía que creerse nuestro recibo—. **Desde el 2026-09-26 el día lo fechan dos autoridades de sellado RFC 3161 independientes**, en dos países y con dos raíces que no comparten camino de fallo; cada sello viaja entero dentro de su recibo y **cualquiera lo comprueba sin hablar con nosotros ni con la autoridad**. Cada día consta **cuántas de las dos sellaron**. El alojamiento **se queda** con el papel que de verdad sostiene: probar **qué** se publicó y **en qué orden**, nunca cuándo. **Los días anteriores al 2026-09-26 no se tocan**: su capa C es la que tuvieron, se juzga con la regla de entonces, y quien lea el archivo verá dos tramos distintos porque eso es lo que pasó; lo que existe para ellos es el sello de anterioridad del 2026-09-16 sobre la raíz de su cadena, que prueba que existían no más tarde de ese día. **Y la obligación que esto trae, con fecha y no como aspiración:** un sello sólo se puede validar mientras la cadena de su autoridad siga viva —2040 la de una, 2037 la de la otra—, así que **antes de que venza la primera hay que volver a sellar lo ya sellado** con una autoridad vigente, encadenando el nuevo sobre el viejo. Un sello caducado no cuenta como capa, y el verificador avisa antes de que ocurra. El detalle del mecanismo, en la especificación de sellado, que viaja dentro de cada depósito.

**Corrección de lo que el método afirmaba hasta la versión 14.1, declarada con la 14.2 el 2026-12-17.** El método afirma una petición por segundo por host, y nuestra conducta con los hosts no la cumplió en dos cosas. Nada de lo sellado describe lo observado de otra forma, así que ningún día sellado lleva nota: lo que falló fue la conducta, y se dice aquí.

- **El reloj del turno.** El turno se medía con un reloj de 15,6 milésimas de resolución. Con veinte a la vez, medido el 2026-11-30 sobre copia, hasta 16 milésimas de adelanto en 81 de 99.770 turnos. Con diez, que es como corrió la vuelta de la versión 13.1 a la 14.1, no está medido. Desde la 14.2 el turno se mide con un reloj que ve las milésimas, y el registro de la medida, con el mismo.
- **La redirección al mismo host, sin turno.** Desde que se siguen redirecciones, una redirección al mismo nombre de host se pedía sin esperar su turno: el apartado 2 lo decía para el salto de `http` a `https` («no guarda otro turno, porque es el mismo host») y callaba para el resto. En la medida con veinte del 2026-11-30 fueron 910 de 99.770 turnos: **una segunda petición al mismo host dentro de su segundo**, no unas milésimas. En producción no se contaba: **sin contar**.

**Los días que la vuelta tocó el techo antes de la 14.2**, en días ordinarios y contra el techo de 3 horas. Cada sello dice, base a base, lo que faltó, y la tanda que no entró, con su motivo; el orden de la vuelta cambia cada día, así que no son siempre las mismas bases. Los días siguientes hasta la entrada de la 14.2 lo dicen en su sello.

| Día | Bases que faltaron por el techo |
|---|---|
| 2026-12-12 | 707 |
| 2026-12-13 | 748 |
| 2026-12-14 | 134 |
| 2026-12-15 | 1.661 |
| 2026-12-16 | 1.863 |
| 2026-12-17 | 629 |

**Una retirada retenida cuyo objeto vuelve.** El 2026-12-16 volvió al listado del registro un objeto retirado por la fuente el 2026-12-06, mientras la cuarentena de las retiradas de ese día seguía retenida. Su retirada se retractó el día de su vuelta, sellada ese día, y el levantamiento de esa cuarentena no la aplica. Lo que dice el motivo sellado de su retractación, que el objeto «vuelve a la población desde el día siguiente», no es exacto en este caso: con la retirada retenida, el objeto nunca salió de la base. No se resella nada.

**La discontinuidad de Smithery del 2026-09-08 no se declaró entonces**, y se declara ahora en la tabla del apartado 8. Ese día Smithery pasó a leerse con una semilla que fija el orden; volver a medir el día anterior con esa lectura daba otro resultado —de 271 objetos a 11.814—, así que por el criterio del mismo apartado era una discontinuidad. No cambió ningún nacimiento: el día anterior Smithery se había leído cortada, así que ninguna de sus altas del 09-08 podía serlo.

**Corrección de un error del texto, declarada y no disimulada.** Al sacar de la tabla del apartado 1 la fila del historial que llevaba pegada (versión 6), esa fila —la de la versión 4— **no se devolvió a su sitio**, y el historial de la versión 6 perdió la entrada de la versión 4; ya en la 5 la tabla iba fuera de orden. Se restituye con su texto original y la tabla se ordena. Los días sellados con la versión 6 conservan el texto con el error, porque no se resella nada.

**La versión 6 declara una discontinuidad sobre una fuente, y sólo sobre ella.** PulseMCP se leía recorriendo unas 535 páginas de su web; pasa a leerse por el **conjunto** que el propio sitio declara en su sitemap, en una petición. El criterio del apartado 8 se cumple sin duda: volver a medir el mismo día por las dos vías da resultados distintos —el 2026-09-07, 21.957 por el conjunto frente a 21.912 por el recorrido—, y esa diferencia **no es ruido: es lo que la paginación se dejaba**.

**Se puede solapar, y se solapa.** Al contrario que en la versión 5, aquí sí hay dos procedimientos vivos: el recorrido sigue existiendo y se ejecuta como **control periódico**, de modo que la diferencia entre las dos vías quede medida en vez de supuesta. Ese control **registra y no decide**: hasta que haya semanas de esa medida, ningún número sacado de ahí manda sobre nada.

**Lo que la discontinuidad produce el primer día, dicho antes de que salga:** **18 ausencias de golpe**, que son los objetos que el sitio ya no lista y que la paginación seguía trayendo. De ellos, **14 tienen dos testigos independientes** —dejaron de salir por la paginación *y* el sitio los retiró de su conjunto—. Son correctas, y son las primeras bajas de esa fuente con respaldo.

**Y una consecuencia que no es de medida sino de método:** de 535 peticiones a 1. Eso es el apartado 2 —la carga que se le pone al observado— mejorando dos órdenes de magnitud, y es la razón por la que este cambio se hace aunque no arreglara nada más.

**El instrumento deja de parar por recuentos ajenos.** Hasta la versión 5, la enumeración de paquetes paraba cuando el total que declaraba la propia fuente decía que ya estaba. Un recuento de un tercero no se puede comprobar, y si venía corto la lectura quedaba a medias **sin declarar corte**. Ahora se para por un hecho que la fuente entrega —dejar de dar filas— y el recuento declarado se guarda **para contrastarlo**: si no cuadra con lo traído, eso es un corte con los dos números dentro. Es la tercera vez que aparece la misma clase de defecto —Smithery en la versión 2, PulseMCP en la 6— y las cinco fuentes quedan tratando esa dependencia igual.

**Corrección de un error del texto, declarada y no disimulada.** Desde la versión 4, la tabla del apartado 1 traía **una fila del historial de versiones pegada dentro**, entre Smithery y Glama. No cambió ninguna medida —el verificador lee las cinco fuentes por su identificador entre acentos graves, y las cinco salían bien— pero el documento que define el universo observado llevaba seis días sellado con un párrafo que no era suyo. Se corrige aquí. **Los días ya sellados conservan el texto con el error, porque no se resella nada**: quien compare las versiones verá la diferencia, que es justo lo que el apartado 8 pide.

**La versión 5 SÍ es una discontinuidad declarada**, y es la primera. El criterio del apartado 8 lo dice sin ambigüedad: *si volviendo a medir lo de ayer el resultado pudiera salir distinto, es una discontinuidad*. Aquí sale distinto — no porque se mida peor, sino porque **antes esto no se medía**: hasta el 2026-09-06 un objeto que desaparecía de una lista recorrida entera no dejaba rastro en ninguna parte, y desde el 2026-09-07 deja un episodio con su fecha. Volver a medir el 3 de septiembre con este método daría ausencias donde el archivo no tiene ninguna.

**Y no se puede solapar, porque no hay dos procedimientos que solapar: hay uno y ninguno.** El apartado 8 admite saltarse el solape con excusa escrita, y ésta es la excusa: el procedimiento anterior no producía ninguna medida de ausencia con la que calibrar. La consecuencia se declara en vez de disimularse — **los cinco primeros días del archivo (2026-09-02 a 2026-09-06) no tienen serie de ausencias y no la tendrán nunca**, porque sellar hacia atrás está prohibido. Toda cohorte de mortalidad empieza el 2026-09-07, y la población anterior entra en ella cortada por la izquierda, igual que la del primer día en la de nacimiento.

**`N` queda explícitamente sin fijar en esta versión, y ninguna muerte se declara por ausencia.** El día que se fije será otra subida de versión, con su medida delante.

**Sube también el formato del archivo: `strata-sello/4` → `strata-sello/5`.** No añade ningún tipo nuevo de primer nivel —una ausencia tiene objeto, así que entra como una forma más dentro de `observacion`, al revés que la cobertura de fuente, que no tenía ninguno—. Sube porque sin el número un día sin entradas de ausencia sería ambiguo entre *«no faltó nadie»* y *«el instrumento todavía no grababa ausencias»*, que es exactamente la ambigüedad que un número de formato existe para quitar.

**La versión 4 tampoco es una discontinuidad**, y por el mismo criterio del apartado 8: volver a medir lo de ayer no daría un resultado distinto, porque **no se mide nada nuevo**. El estado de cada fuente ya se calculaba y ya decidía quién constaba como nacido; lo único que cambia es que ahora se sella, de modo que pueda comprobarse desde fuera. Se declara igualmente porque cambia el formato del archivo —`strata-sello/3` → `strata-sello/4`— y un cambio de formato se anuncia aunque no mueva ninguna medida.

**Esta subida de versión no es una discontinuidad**, y se puede afirmar con el criterio del apartado 8: volver a medir lo de ayer no daría un resultado distinto, **porque no hay ningún ayer** — no había ni una observación real sellada cuando se hizo el cambio. Es la única ventana en la que ampliar el universo sale gratis.

Después del primer día del archivo, añadir una fuente **sí** sería una discontinuidad declarada: cambiaría lo que la población significa, y además todos los objetos de la fuente nueva entrarían como «ya existía cuando llegamos», empobreciendo para siempre la cohorte de nacidos bajo observación.
