# Notas para Claude

## Asistente de fantasy NBA de Raymond (docs/nba-draft)

- El sitio es SOLO de lesiones (desde el 26-oct-2026): tablas de quién gana minutos por cada baja, quién
  pierde al regresar otro, lesionados actuales y ficha por jugador. El draft ya pasó; no hay UI de draft.
- Al cambiar app.js o styles.css, subir el `?v=` de ambos en index.html; si no, el celular de Raymond
  mezcla HTML nuevo con JS viejo en caché y la página se rompe (pasó el 26-oct-2026).

- Usuario de Sleeper: raymondesk. Liga: Benchwarmers (puntos, 10 equipos, alineaciones diarias,
  FAAB de 100). Su roster es el roster_id 7, equipo "White". Llamarlo Raymond.
- Raymond pregunta durante la temporada a quién startear y a quién agregar de los libres.
- Las alineaciones se le muestran SIEMPRE en el orden de Sleeper: PG, SG, G, SF, PF, F, C, UTIL (y luego la
  banca), incluyendo los slots ya fijados en su lugar (pedido de Raymond, 3-nov-2026).
- **Preferencia permanente para adds y starts: prioriza el techo, no el piso.** Quiere jugadores con
  posibilidad de anotar muchos puntos de fantasía aunque jueguen mal otras noches, porque puede
  decidir no lockear un juego si no le gusta el score. Mide techo con el promedio de sus 5 mejores
  juegos, el percentil 90 y la desviación de sus puntos de liga, no con el promedio.
- Puntuación y formato salen siempre de la liga en Sleeper (data/snapshot.json), nunca de supuestos.
- Datos: el relay de GitHub Actions (nba-draft-relay.yml) deja JSON en docs/nba-draft/data; el
  navegador de Raymond no alcanza Sleeper ni ESPN directo.
- Las semanas de la liga van de lunes a domingo (la semana 1 empezó el martes 20 de octubre de 2026 y
  cierra el domingo 25). Al contar juegos restantes, cortar siempre en el domingo.
- Regla de lock de la liga (explicada por Raymond el 22-oct-2026): cada slot titular fija UN juego por
  semana. Solo se puede fijar el juego de un jugador que estaba de titular cuando jugó; los puntos de la
  banca se pierden. Al fijarlo, el jugador queda en ese slot con ese puntaje toda la semana (no se puede
  cambiar de juego ni de posición). Un titular no fijado conserva como fijable solo su ÚLTIMO juego; si
  vuelve a jugar de titular, el fijable pasa a ser el nuevo juego. Si se le manda a la banca sin fijar,
  pierde la opción hasta que vuelva a ser titular y juegue otra vez. Sleeper no expone qué está fijado:
  Raymond lo dice. Verificado el 24-oct-2026: starters_points de los matchups de Sleeper NO refleja los
  locks (George estaba fijado en 62.5 y Sleeper mostraba 32.4), así que nunca inferir locks de ahí. Tampoco
  sirven los totales de la API (`points` de /matchups): el 28-oct-2026 la semana 1 de White salía 388.5
  y el real era 414.7 (la API mostraba el último juego de Randle, 27.9, en vez de su lock de 54.1), y
  Magic Wonder Year salía 267.3 contra 307.3 real. Los marcadores oficiales (con locks) están en
  los rosters: `settings.fpts` + `fpts_decimal`/100 es el acumulado de la temporada por equipo (y
  `fpts_against` el del rival); el total de una semana es la diferencia contra la semana anterior.
  Verificado con Raymond: White 414.7 y Magic Wonder Year 307.3 en la semana 1. Analizar cada slot abierto como parada óptima: fijar ahora vs EV de esperar los juegos
  restantes de la semana (hasta el domingo), incluyendo cambiar al jugador del slot.
- Regla de Raymond (28-oct-2026): un fijable que no se va a fijar no vale nada. Si el plan es esperar otro
  juego de un titular, no tiene sentido dejarlo en el slot los días que no juega para "conservar" su score:
  esos días se mete a otro jugador elegible que sí juegue, y si hace muchos puntos se fija; si no, el titular
  vuelve al slot (o a otro slot elegible) para su próximo juego. Mandar a la banca solo cuesta si ese score
  se iba a fijar. Planear cada slot abierto como una secuencia de juegos de distintos jugadores, día por día.
- Mover antes de fijar (confirmado por Raymond, 10 y 14-nov-2026): el score fijable viaja con el jugador; antes de
  fijarlo se le puede mover a cualquier slot elegible y fijarlo ahí. Fijar siempre en el slot MENOS flexible
  posible (UTIL se deja abierto al final). Táctica de cobertura que Raymond quiere que le RECOMIENDE siempre
  que aplique: si un titular tiene un score decente (no una locura) y NO juega el día de la prueba (puede que ya
  no juegue más en la semana, o simplemente no juegue mañana/pasado), se deja SIN fijar en su slot (ej. Clingan
  40.2 en UTIL); su fijable no cambia mientras él no juegue. Si vuelve a jugar más adelante, hay que decidir
  (fijar o sacarlo) antes de que empiece ese juego; otro jugador prueba suerte en otro slot (ej. Jenkins en el G de Dončić); si supera al guardado, se le
  mueve al slot del guardado y se fija ahí, y si no, se fija al guardado. El slot de prueba vuelve a su dueño
  (Dončić el domingo). Así se gana una oportunidad extra sin arriesgar nada.
- En esta liga los jugadores NO se congelan al empezar su partido (confirmado por Raymond, 29-nov-2026): se
  pueden cambiar de slot o mandar a la banca aunque ya hayan jugado ese día; solo el LOCK los congela. Por eso
  el mismo día se puede ver el score final de uno (ej. 6 PM) y, si fue bajo, meter en su slot a otro que juega
  más tarde (ej. 9 PM); el score del primero se pierde al sacarlo. Usarlo como opción gratis el último día.
- Free agents (pedido de Raymond, 13-nov-2026): SIEMPRE que pregunte si hay alguien bueno disponible, disparar
  el relay (workflow_dispatch) y esperar el snapshot nuevo ANTES de armar la lista; nunca usar un snapshot viejo.
  Los rosters cambian en minutos (Jalen Smith se lo llevaron entre dos corridas). Decir la hora del snapshot usado.
- Raymond dice qué jugadores fijó cada semana; esos quedan inmóviles en su slot hasta el domingo y no se
  tocan en ninguna recomendación.
- Raymond está en Panamá (UTC-5, sin horario de verano). El relay corre dos veces al día: 8:00 AM y 5:30 PM de
  Panamá. Los crons de GitHub (13:00 y 22:30 UTC) llegan con horas de retraso (verificado 27-30 oct: 3 a 5.5 h),
  así que el disparo puntual lo hacen dos tareas programadas de Claude a las 7:57 AM y 5:27 PM con
  workflow_dispatch (la de la tarde con baseline=true, que cierra el reporte de 24 h); los crons quedan de
  respaldo y no mueven la línea base si tiene menos de 6 h. Las tareas de disparo son trig_01Mq3e8FsQd7hCNzB6vG6Miz (mañana) y
  trig_01XN7Vu9NsKy9C4413uzfyqS (tarde) y despiertan la sesión session_01VfQVu3iqeDSSEphn8S8JBU, que solo
  llama a workflow_dispatch. Ojo (6-nov-2026): esa sesión se archivó sola el 3-nov y las tareas pasaron a abrir
  sesiones nuevas SIN la herramienta de GitHub, así que no disparaban y mandaban avisos de falla. Si vuelve a
  pasar: unarchive_session, borrar y recrear las dos tareas con persistent_session_id de esa sesión. Hay crons
  de respaldo extra a las 10:00 y 19:00 UTC. La tarea programada de
  lesiones le notifica a las 5:42 PM de Panamá por push y correo
  (trigger trig_01MFQi4UpVq8sQ4ANuJYMKbm). Desde el 15-nov-2026 hay también un reporte matutino a las 8:12 AM
  de Panamá, solo push (trigger trig_01AxhpoFkbEx6DdkUyvg1pQy), con lo nuevo desde la tarde anterior.
