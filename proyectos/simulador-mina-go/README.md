# Simulador concurrente de una mina a rajo abierto (Go · Elixir · Prolog · AWK)

Proyecto semestral de **Lenguajes de Programación** (Ingeniería Civil Informática, Universidad de Valparaíso, oct–nov 2026), en equipo con **Pablo Medina** y **Alonso Venegas**.
🔗 **Repositorio original:** [github.com/Pab1oMed1na/ici425-medina-soto-venegas](https://github.com/Pab1oMed1na/ici425-medina-soto-venegas)

## Resumen

Construimos en Go un simulador concurrente de una mina a rajo abierto: cada camión, pala y el despachador son **goroutines que se coordinan solo con canales**, durante un turno de 720 ticks. Diseñamos un protocolo que **previene el deadlock** en las rampas de un solo sentido y lo comparamos con uno ingenuo en **36 corridas experimentales**. Después procesamos los logs del simulador con tres paradigmas: **AWK** (texto), **Prolog** (lógico, verificación de invariantes) y **Elixir** (funcional, consolidación y métricas).

## Arquitectura

| Componente | Qué hace |
|---|---|
| Camión (una goroutine por camión) | Ciclo completo: pide destino, recorre tramos, reserva lugar en la pala, sube la rampa, carga, baja y descarga. Es un `for` con un `select` con guardas. |
| Pala y stockpile (goroutine servidora) | Es dueña de sus lugares y de su cola: revisar y reservar un lugar ocurre en un solo paso. |
| Despachador | Reparte palas y stockpiles con round robin y calcula rutas con Dijkstra, excluyendo los sentidos de tramo con falla permanente. |
| Rampas | Sentido único: varios camiones en el mismo sentido, nunca en sentidos opuestos. |
| Tramos | Colas FIFO por sentido: nadie adelanta. |
| Logs | Un CSV de 13 columnas por entidad, con número de secuencia global atómico, pensado para que otros lenguajes reconstruyan la simulación. |

## El problema del deadlock

Las rampas son de un solo sentido y cada pala tiene 3 lugares. Con el protocolo ingenuo, camiones suben a una pala llena mientras otros cargados quieren bajar: se forma una espera circular y la mina se bloquea. **Con 10 y 15 camiones, el protocolo ingenuo produce 0 toneladas.**

Nuestra prevención rompe la **espera circular** (una de las cuatro condiciones de Coffman): el camión **reserva su lugar en la pala antes de subir la rampa**, y la pala es la única dueña de su estado.

**El bug que encontró `go run -race`:** la primera versión usaba un contador compartido que la pala escribía y el camión leía. El detector lo marcó como *data race*, y además "mirar si hay lugar" no es lo mismo que "reservarlo" (una carrera lógica que `-race` no detecta). Lo resolvimos quitando la variable y enviando el pedido de lugar como mensaje a la pala.

## Robustez

- **Fallas temporales y permanentes** de camiones. Con una falla permanente, el despachador excluye solo ese sentido del tramo de las rutas siguientes.
- **`panic` inyectado** en un camión: un `defer` con `recover` lo atrapa, libera lo que tenía retenido y lo convierte en falla permanente. El resto de la simulación sigue.
- **Fin de turno:** un canal que se cierra en el tick 720 avisa a todas las goroutines a la vez.

## Resultados (36 corridas: 4 escenarios × 3 tamaños de flota × 3 semillas)

| Resultado | Valor |
|---|---|
| Esperas prolongadas con prevención | **0 en 27 corridas** |
| Protocolo ingenuo con 10 y 15 camiones | 0 toneladas (deadlock) |
| Fallas temporales vs sin fallas | −2,4 % de toneladas como máximo |
| Fallas permanentes (p_perm 0,5) | −40 % a −50 % de toneladas |
| De 5 a 10 camiones | +89 % de toneladas |
| De 10 a 15 camiones | +34 % (las palas se saturan) |

**Benchmark de GOMAXPROCS (1 a 16 hilos, 48 corridas):** el tiempo se mantuvo en unos 0,74 s, pegado al mínimo teórico de 0,72 s. El simulador está limitado por el reloj de la simulación, no por la CPU: más hilos no lo aceleran.

## Los mismos logs en tres paradigmas

| Parte | Paradigma | Qué hicimos |
|---|---|---|
| AWK | Procesamiento de texto | Convertir el CSV en hechos Prolog (25 predicados), resúmenes por entidad y tabla comparativa entre ejecuciones |
| Prolog | Lógico | Verificar las 6 invariantes del sistema mostrando cada violación con su `seq`, y consultas como qué camiones quedaron en deadlock |
| Elixir | Funcional | Consolidar los logs verificando el orden de `seq`, y calcular utilización de palas y tiempo en cola |
| Validación cruzada | — | Prolog y Elixir encontraron las mismas métricas y los mismos deadlocks |

Para comprobar que las invariantes detectan errores usamos un log alterado a propósito: Prolog encontró las violaciones introducidas.

## Mi aporte

- Reescribí el **ciclo del camión** como `for` + `select` con guardas (canales `nil` que desactivan casos), con rampa no bloqueante y el **protocolo de prevención** elegible por línea de comandos.
- Resolví el **data race** del contador compartido detectado con `-race` y unas esperas prolongadas falsas causadas por un temporizador que no se apagaba.
- Implementé la **concurrencia base** (camiones como goroutines, palas con lugares limitados, `sync.WaitGroup`), el **despachador round robin**, los **logs CSV** con número de secuencia global (`atomic.AddInt64`), los **flags** de línea de comandos y el corte de descargas al fin del turno.
- Importé el algoritmo de **Dijkstra** (generado con IA, con permiso del curso y declarado en `AI_USAGE.md`) y propuse adaptarlo con tramos en ambos sentidos, pesos vacío/cargado y exclusión de sentidos con falla.
- Escribí la primera versión de **`invariantes.pl`** en Prolog (invariantes 3 y 6 y el predicado `verificar`), comparando por `seq` en vez de `tick` para evitar falsos positivos.
- Automaticé las corridas con **`correr.sh`** y calculé las métricas del análisis experimental en **Elixir**.

El resto (lectura de la mina, adaptador de Dijkstra, despachador como goroutine, tramos FIFO, `resumen.awk` y gran parte del análisis final) fue trabajo de Pablo y Alonso.

## Cómo ejecutar

```bash
cd simulador
go run -race . -camiones 6 mina.txt
go run . -camiones 8 -semilla 3 -protocolo ingenuo mina.txt
go run . -camiones 5 -fallas con_fallas -p_perm 1 mina.txt
go run . -camiones 6 -panic C03 mina.txt
```

**Stack:** Go (goroutines, canales, `select`, `sync`, `atomic`) · Elixir · Prolog (SWI-Prolog) · AWK · Bash · Python (visualizador) · Git con ramas y Pull Requests
