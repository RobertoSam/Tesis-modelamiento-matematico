# Adenda al plan de cierre de la iteración 3c · 15 de diciembre de 2026

**Autor:** asesor de tesis (agente). **Rama:** `iteracion-3c`, HEAD `573163e`. **Comparación:** `origin/main`, `1bb4dcb`.
**Complementa** `asesoria/2026-11-26_plan-cierre-iteracion-3c.md` (el «plan»), que no usó como fuente lo ocurrido en `main` entre el 8 y el 18 de noviembre. La fase 0 está ejecutada; R-1 a R-8 siguen sin respuesta registrada.

**Convenciones.** `T:` = `tesis_latex/capitulos/` (rama). `I:` = `origin/main:tesis/informe_mmc102/` (`01` = `01_introduccion.md`, `02` = `02_marco_teorico.md`, `03` = `03_metodologia_modelo.md`, `04` = `04_resultados_discusion.md`, `05` = `05_conclusiones.md`, `00` = `00_preliminares.md`). `LT` = `origin/main:linea_temporal.qmd`. `mmc102/` = `origin/main:data/results/final/mmc102/`. Lo no marcado como *inferencia* se verificó en los archivos.

## 1. Diagnóstico

El informe firmado (commit `bb850ed`) no es un resumen de la tesis: es un documento con otro marco y con cálculos propios (`mmc102/`, que no existe en la rama). `CLAUDE.md` dice que el informe se deriva de la tesis y no puede afirmar lo que ella no sostiene; hoy ocurre lo contrario. Integrar el cap. 5 como pide el plan, sin resolver esto, produciría una tesis que contradice un documento ya firmado. Tres contradicciones son de **resultado**, no de vocabulario:

1. **Fases con signo opuesto** para los mismos regímenes (fila 7).
2. **Bloques de la HFC** «estables» en la tesis y «sensibles» en el informe (fila 9).
3. **HFC evolutiva** inexistente en la literatura según la tesis; citada, aplicada y con objetivo propio en el informe (fila 10).

**Lo que no es divergencia.** (a) Los cinco cortes de posición coinciden (`T:05_resultados.tex:431-432`; `I:04:432`). (b) Las «cargas» de la tesis ya son correlaciones serie–eje: crédito empresarial, 0,986 en `data/results/final/05_pca_cargas.csv` y 0,99 en `I:04`, tabla del PCA; cambia el nombre, no el número. (c) La lectura del contraste de tendencias es la misma: solo el eje de tasas lo supera. (d) Ninguno usa el índice CH como selector. (e) La tesis tampoco plantea hipótesis contrastables en sentido estricto (`T:01_introduccion.tex:149`).

## 2. Divergencias de fondo

| # | Tema | Tesis (rama) | Informe (`main`) | ¿Consta como decisión? |
|---|---|---|---|---|
| 1 | Objetivos | 12 firmes y 4 condicionales (`T:01:92-143`). OE4 = ancho de ventana | 5 (`I:01:43-47`). OE4 = caracterizar regímenes. El criterio de ventana por RV, ya calculado en la tesis (`T:05:277-324`), figura como variante futura (`I:05:32`) | No. La revisión del 8-11 pidió alinearlos (`origin/main:asesoria/2026-11-08_revision-informe-preliminar.md:278-292`) |
| 2 | Hipótesis | HT1–HT4, de trabajo, con «en contra» declarado (`T:01:156-175`); ordenan la discusión (`T:05:547-576`) | «No se formulan hipótesis» (`I:01:51`) | No. Solo `LT:45-46`. D7 (`decisiones.qmd`) sigue nombrando HT3 |
| 3 | Terminología | «Datación» (`T:03_marco_teorico.tex:1208-1222`; `T:05:424`) y «nulo» (`T:03:1464-1468`) | «Segmentación temporal» (`I:03:116`) y «series de referencia simuladas» (`I:02:278`) | No. La revisión del 8-11 pedía *definir* «datación» (N1, l. 68-102), no retirarla. `LT:53` usa el término nuevo |
| 4 | Tipos de régimen | Uno: estructura aproximadamente constante (`T:03:79-90`) | Dos: estructura, λ₁(t), y posición, coordenadas F1–F3 (`I:01:9`; `I:02:50`; `I:03:118-123`) | No. Constan en `LT:47-48` y en el comentario `I:03:3` |
| 5 | Número de tramos | Regla K con máximo 10 (D12, D17.1): 6 regímenes (`T:04_metodologia.tex:305-307`; `T:05:427-433`) | Mayor K cuya reducción supera el p95 simulado (`I:03:145-151`): K\* = 1 en ambas trayectorias (`I:04:357`). Los 6 regímenes salen de una «especificación de trabajo» que equivale a D12 (`I:03:153`) | **D12 y D17.1 siguen vigentes en ambas ramas.** El contraste como criterio principal no consta; solo el comentario `I:03:3` |
| 6 | Uso del CH | Informado, no selecciona (`T:05:272-275`) | Igual (`I:03:151`) | **Sí:** D11 |
| 7 | Regla de fases | Nivel medio de los créditos estandarizados, umbral ±0,25 (`notebooks/09a_datacion_pca.ipynb:113-116`). 2010-03 a 2014-03: contracción; 2022-11 a 2025-12: expansión (`09a_regimenes_pca.csv`) | Crecimiento interanual real del crédito (`I:03:173-191`). Los mismos tramos: transición con c = 1 o expansión con c = 0,5; y **contracción** con ambos (`mmc102/preliminar_caracterizacion.csv`) | No. `LT:54` y `I:03:3`. El propio informe deja c por fijar con el asesor (`I:05:28`) |
| 8 | Contrastes | Mixto de tendencias (D8) y estructura constante con RV de **tres** ejes y proporción de pares (D17.2; `T:05:280-315`). La datación no se contrasta | Mecanismos equivalentes, pero RV de **dos** ejes y mínimo del período (`I:03:163`; `I:04:312`); además contrasta la partición (`I:03:159`) y los episodios frente al azar (`I:03:70`) | D8, sí. El RV de dos ejes **se aparta de D17.2** sin registro; los dos contrastes nuevos no constan |
| 9 | Estabilidad | Remuestreo de **filas** en niveles: Rand ajustado mediano 1,00 (`07c_hfc_bootstrap_resumen.csv`); «bloques estables» (`T:05:392-394, 562`; `T:06_conclusiones.tex:56`). Corte de 2014-04: 0,400 (`09a_estabilidad_cortes.csv`) | Remuestreo de **incrementos** acumulados: 0,50 (`mmc102/estabilidad_hfc.csv`); «sensible a la trayectoria» (`I:04:256`). Cortes: 0,99 o más, condicional en su existencia (`I:04:445`) | No. Solo el comentario `I:03:3` |
| 10 | HFC evolutiva | «No existe […] publicado» (`T:02_estado_arte.tex:491-492, 522-523`); condicional OC1 (`T:01:133-135`) | Camiz y Spada ya la extienden a la HFC (`I:02:15, 222`); es parte del OE2 (`I:01:44`), con resultados (`I:04:325-351`) sin verificar contra el programa original (`I:04:596`; `I:05:26`) | No. El paso de OC1 a objetivo firme solo se lee en el informe |
| 11 | Indicadores del PCA | Solo cargas en el cap. 5 (`T:05:95-110`); cos² y contribución definidos (`T:03:424-456`) y ya calculados (`05_pca_cos2.csv`, `05_pca_contribuciones.csv`) | Correlación, cos² y contribución por eje (`I:03:127`; `I:04:87-121`) | No como decisión. `LT:58-64` lo atribuye a una observación del **Dr. Camiz** |
| 12 | Autoencoders | Pendientes con 16 series; los de 17 no se usan (`T:05:534-541`) | El cuerpo muestra la corrida de 17 series con salvedad (`I:04:542`; `I:05:15`); el **resumen afirma sin salvedad** (`I:00:21` y el *abstract*) | D17.4. El cuerpo es compatible con «antecedente»; el resumen, no |
| 13 | Distancia a episodios | Al **intervalo** del episodio (`T:03:148-161`) | Al **inicio o al fin** (`I:03:70`) | D7 no lo precisa (`T:03:157-160`). Con h = 3 hay tres cortes compatibles en ambos, pero la cobertura de F0-3 y la línea de azar del informe no son comparables entre sí |

## 3. Qué consta como decisión y qué no

- **Las decisiones de ambas ramas terminan en D19.** D1–D17 son iguales; solo difieren D18 (redacción) y D19 (contenido). Ningún cambio de marco del informe tiene entrada en `decisiones.qmd`.
- **Indicios de aprobación, que no equivalen a una decisión registrada:** los comentarios HTML `I:01:3` («aprobado por el tesista el 8-11-2026») y `I:03:3` («aprobadas por el tesista»), el mensaje del commit `e11a5cf`, la línea temporal y la firma (`bb850ed`). Todos esos textos los escribió un agente. La firma respalda el documento, pero no dice si Roberto quiso cambiar también la tesis.
- **Auditoría:** en `main` no hay dictamen posterior al 31-10-2026; el informe firmado no tiene auditoría registrada.
- **Paridad:** `I:03:107` afirma que todo se implementó en R y en Python con resultados idénticos. Los cálculos de estabilidad, contraste de la partición y cambio de estructura solo los encontré en `I:calculos_cap4_*.py`; `R/informe_mmc102_corridas.Rmd` (l. 238, 248, 317, 401, 496) lee sus CSV. D6 no se cumple en esa parte.
- **Corrección al plan:** decía que el informe «ya se firmó y se compartió». La firma consta; el envío no: `LT:27-32` dice que se preparó el correo y deja el envío como pendiente.

## 4. D19: qué versión se registró primero (R-2)

| | `23c0f8e` (hoy en `main`) | `605803a` (rama 3c) |
|---|---|---|
| Fecha del commit | 7-11-2026, 14:28:30 −05:00 = **19:28:30 UTC** | 7-11-2026, **20:06:50 UTC** |
| Padre | `b893b23` | `b893b23` (el mismo) |
| Contenido | Convención en la 3b; corregir en la fase 0 de la iteración 4 | Corregir el código ahora |
| A quién la atribuye | A nadie: «se mantiene como convención» | «Roberto decidió»; mensaje: «tomadas por Roberto» |

- **Primero fue la de `main`, por 38 min 20 s**, y ya estaba integrada (`20429f3`, 19:29:15 UTC) cuando se registró la otra. Vienen de dos sesiones distintas que partieron del mismo commit. *Inferencia:* la segunda no vio la primera, porque no la menciona.
- **No hay constancia literal de Roberto para ninguna.** Las auditorías de la 3b solo piden que él decida (`auditorias/2026-10-31_iteracion-3b_vuelta2.md:40, 82`). La atribución explícita de `605803a` es un indicio a su favor, no una prueba; el orden de los commits tampoco decide.
- **Coinciden en el fondo** (el sorteo se corrige) y difieren en el momento. Además, el programa del informe ya sortea los residuos TS en el rango corregido (`I:calculos_cap4_segmentacion.py`, función `bloques`, con m = n).
- Se mantiene **R-2 (a)**. D20 debe decir que adelanta la corrección que `main` fijaba para la iteración 4, no que una versión era errónea.

## 5. Efecto sobre el plan

| Ítem | Cambio |
|---|---|
| R-1 | El entregable de MMC102 fue el informe de `main`, no el borrador LaTeX. Aprobar la sección 1 del plan **con ese ajuste** de objetivo. El conforme de Roberto que consta en `LT:56-57, 71-72` cubre las corridas en R, no el cap. 5 de la tesis |
| R-2 | Sin cambio de recomendación; se corrige el fundamento (sección 4) |
| R-3 / **W-3** | **No ejecutar W-3 como está.** Pide reescribir HT3 cuando el informe ya no usa hipótesis y sí tiene una línea de azar. Nuevo contenido: compatibilidad como resultado descriptivo, con cobertura (F0-3) y línea de azar (`mmc102/preliminar_episodios.csv`: 3 compatibles, 1,42 esperados, p = 0,12), sin hablar de evidencia a favor. Añadir cos² y contribuciones. Las figuras y el empate de C3 no cambian. Las macros de fase de F0-2 solo sirven si R-10 se resuelve con (b) |
| R-4 / **W-5** | Pasa de recomendable a **ineludible**: el informe firmado cita a Camiz y Spada como extensión a la HFC. W-5 debe además decidir el rango de OC1 (R-9) |
| R-5 / **W-4** | Se mantiene (a) para el CH. La opción (b), un contraste de la datación, **ya existe en `main`** con otro estadístico: W-4 debe informar que ninguna partición lo supera. Es **necesario**: omitirlo en la tesis sería ocultar un resultado conocido |
| R-6 / **W-6** | El problema se reduce al resumen y al *abstract*. Corregir en una versión nueva, sin sustituir en silencio la firmada. Añadir la afirmación de paridad (`I:03:107`) |
| R-7 / W-7 | Sin cambio. Dos obras citadas en el informe firmado siguen sin ficha (T-1) |
| R-8 | Añadir: programa original de la HFC evolutiva, valor de c en la regla de fases y trayectoria que define el régimen. Conservar las cuatro preguntas del plan |
| W-1, **W-2** | W-1 registra también R-9 a R-11 (D21 en adelante). Tras W-2, réplica en R de lo que se adopte de `mmc102/` (desarrollador) **antes** de W-3 y W-4 |
| W-8 | Nuevo criterio: ninguna afirmación del informe contradice la tesis en las filas 1 a 13 |

## 6. Decisiones que necesita Roberto

Tres nuevas; R-1 a R-8 se mantienen con los ajustes de la sección 5.

- **R-9 · Marco común.** (a) La tesis adopta el del informe: dos tipos de régimen, su terminología, HFC evolutiva como objetivo y tabla de correspondencia de objetivos; conserva D12 y D17.1 como especificación descriptiva y añade el contraste como validación; (b) la tesis no cambia y se rehace el informe; (c) conviven con una tabla de equivalencias. **Recomiendo (a).**
- **R-10 · Regla de fases.** (a) Crecimiento real del crédito, con c = 1 principal y c = 0,5 como sensibilidad, provisional hasta consultar al Dr. Camiz; (b) mantener la del notebook 09; (c) no asignar fases hasta la consulta. **Recomiendo (a).**
- **R-11 · Medidas que difieren.** (a) Informar las dos estabilidades (filas e incrementos) y retirar «estable» sin calificación; distancia al intervalo en ambos documentos, con la línea de azar recalculada; (b) elegir una sola estabilidad. **Recomiendo (a).**

**Fundamento.**

- *R-9.* La tesis define el régimen por la estructura, pero su datación parte coordenadas, es decir, posición (`T:03:79-90` frente a `T:03:1211-1222`). La distinción del informe corrige esa incoherencia, y es lo que preguntaría el jurado. **Reserva:** HT1 salió desfavorable (`T:05:550`). Retirar las hipótesis después de ver los resultados parecería una supresión a conveniencia; si se convierten en preguntas, deben conservarse su criterio «en contra» y su resultado, con la fecha del cambio.
- *R-10.* La regla del 09 mide el nivel del crédito, que crece con la tendencia: por construcción tiende a dar contracción al comienzo y expansión al final. No conviene elegir c = 0,5 porque «da una secuencia con sentido» (`I:05:13`): sería elegir el parámetro por el resultado.
- *R-11.* Los dos remuestreos responden preguntas distintas. El de filas mide la sensibilidad a qué meses se observan; el de incrementos, a qué trayectoria siguieron las series. Mostrar solo el favorable no resiste una pregunta del Dr. Camiz.

**La que más desbloquea es R-2:** sin ella no hay fusión, y `mmc102/` no llega a la rama. La sigue R-9, de la que dependen W-3 a W-6.

**Paquete para una sola respuesta.** *«Conforme al paquete de la adenda del 15-12»* equivale a: R-1 (a) con el ajuste de objetivo; R-2 (a); R-3 (a) con el nuevo contenido de W-3, en la rama y sin publicar; R-4 (a) y (c); R-5 (a); R-6 (a); R-7 (a); R-8 (a) ampliada; R-9 (a); R-10 (a); R-11 (a). Cualquier ítem puede exceptuarse por su número. Respuesta mínima útil: *«R-2 (a) y R-9 (a)»*, que permite W-1, W-2 y la réplica en R.

**Orden tras el conforme:** W-1 → W-2 → réplica en R → W-3, W-4 y W-5 → W-7 → W-6 → W-8. La consulta al Dr. Camiz (R-8) va en paralelo.

## 7. Tareas que no dependen de ninguna decisión

Solo dos. Ninguna toca la tesis, el informe, `decisiones.qmd` ni los `.bib`.

- **T-1 · Bibliotecario.** Fichas en `papers/` de `alcaraz_cabello_nivin_2024` y `winkelried_2017`, citadas en `I:01:7, 31` e `I:02:11` sin ficha (`auditorias/notas/2026-11-27_bibliotecario.md`, § 2). La regla 2 las exige con cualquier opción de R-7. *Aceptación:* dos fichas en formato estándar, sin metadatos supuestos, con `[VERIFICAR]` donde corresponda. *Riesgo:* el BCRP ha bloqueado el acceso automático; si persiste, quedan preliminares y se pide el PDF a Roberto.
- **T-2 · Auditor.** Auditoría de solo lectura del informe firmado, sobre `origin/main`: cifras frente a sus CSV, citas frente a fichas, afirmación de paridad y resumen frente al cuerpo. *Aceptación:* dictamen nuevo en `auditorias/`, sin editar el informe. Sirve con cualquier opción de R-6 y R-9.

Todo lo demás (réplica en R, cap. 5, reformulación del vacío 2, fusión) depende de R-2, R-3, R-4 o R-9 y no debe adelantarse.
