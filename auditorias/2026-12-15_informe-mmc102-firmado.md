# Auditoría · Informe MMC102 firmado · 15 de diciembre de 2026

**Objeto:** `origin/main`, commit `1bb4dcb`, carpeta `tesis/informe_mmc102/` (`00` a `06` en `.md`, PDF y
DOCX entregables). **Modo:** solo lectura, sobre un *worktree* separado de `main`; los programas se
corrieron en copias temporales. No hay dictamen previo de este informe.

**Auditor:** agente auditor (independiente). Los mensajes de commit, las notas y los planes de otros
agentes no se tomaron como evidencia de cifras. Decisiones aplicadas: D1–D19 según `decisiones.qmd` de
`main`.

**Convenciones.** Las rutas sin carpeta son de `tesis/informe_mmc102/`. Las líneas del capítulo 4 son
las de `04_plantilla.md`, que es la fuente; el mismo texto está en `04_resultados_discusion.md`.
`RES` = `data/results/final/mmc102/`.

## Dictamen: **OBSERVADO**

Las cifras centrales del análisis lineal (PCA, HFC, EPCA, RV, partición, fases) son correctas y
reproducibles. El informe no puede darse por aprobado por cuatro motivos: el PDF entregado no contiene
las fórmulas; la sección de autoencoders combina el texto de un análisis con las figuras de otro; tres
referencias no tienen ficha, y la regla para elegir el número de regímenes se aparta de D12 y D17 sin
decisión registrada.

| Severidad | N.º | IDs |
|---|---|---|
| Bloqueante | 4 | B-01 a B-04 |
| Mayor | 9 | M-01 a M-09 |
| Menor | 10 | m-01 a m-10 |

## Hallazgos bloqueantes

| ID | Archivo:línea | Evidencia | Acción requerida | Responsable |
|---|---|---|---|---|
| B-01 | PDF entregable, caps. II a IV (p. ej. págs. 10, 11, 16 y 30 a 35) | **El PDF no muestra las fórmulas.** El DOCX tiene 323 objetos de ecuación y 21 ecuaciones en bloque (`word/document.xml`). En el PDF aparecen como espacios en blanco, tanto al renderizar la página como al extraer el texto. Pág. 10: «es multiplicar la amplitud por [vacío] que tiende a cero cuando crece». También faltan los símbolos en línea y cifras escritas en modo matemático: $\chi^2=10\,492$, $p=0{,}007$, $\hat p=0{,}065$ en el texto (solo queda en la tabla), los umbrales $m$ y $s$. La tabla de notación (págs. 7 y 8) sale sin símbolos. El PDF no tiene incrustada ninguna fuente matemática. | Regenerar el PDF con un conversor que represente las ecuaciones y comprobar cada página antes de volver a compartirlo. Avisar a quien ya lo recibió. | Editor del informe |
| B-02 | `04_plantilla.md:400, 407, 418, 450`; `00_preliminares.md:21, 27`; `05_conclusiones.md:15` | **El texto y las figuras del autoencoder son de dos análisis distintos.** Las cifras del texto (13,6 % y 40,7 %; «siete veces»; la mitad de la pandemia y ninguno del *taper tantrum*) salen de `data/results/08_ae_cv_bloques.csv` y `09_discriminacion_episodios.csv`, es decir, de las series **transformadas** (`notebooks/08_autoencoder.ipynb` lee `dataset_transformado_mensual.csv`). Las Figuras 29 y 30 son las de las series **en niveles** (md5 idéntico a `reports/figures/niveles/08_*.png`). En niveles, el error del autoencoder es 202 % mayor con $d=3$ y 563 % mayor con $d=5$ (`data/results/niveles/08_ae_cv_bloques.csv`). Además, los modelos señalan el 100 % de la pandemia **y** del *taper tantrum*, pero con 56 % a 90 % de falsas alarmas. El texto no menciona la transformación, y la Figura 29 contradice a simple vista el 13,6 %. Los dos `LEEME.md` de esas carpetas dicen que son antecedente y «no se consumen […] en el informe», y D17.4 deja el AE y el LSTM pendientes con 16 series. | Retirar el resultado del resumen, el *abstract* y la conclusión 5, o declararlo como antecedente de 17 series transformadas. Alinear texto y figuras con un solo análisis. | Editor del informe (texto); desarrollador (corrida con 16 series) |
| B-03 | `01_introduccion.md:36, 60`; `02_marco_teorico.md:9, 11, 46`; `03_metodologia_modelo.md:43` | **Tres referencias citadas no tienen ficha** en `papers/` del commit auditado: `borio_2014`, `alcaraz_cabello_nivin_2024` y `winkelried_2017`. Sostienen la definición del ciclo financiero, su duración (8 a 30 años, media de 16), la brecha del caso peruano y la justificación práctica. El comentario oculto de `02_marco_teorico.md:3` reconoce que las cifras de las dos últimas están «verificadas solo por resumen»; el entregable no lo dice. Incumple la regla 2 de `CLAUDE.md`. | Completar y verificar las tres fichas, incluidas las cifras atribuidas, y registrar lo pendiente. Al cierre de esta auditoría, la rama `iteracion-3c` ya tiene una ficha `borio_2014`, que no se evaluó. | Bibliotecario |
| B-04 | `03_metodologia_modelo.md:145-155`; `04_plantilla.md:281, 305, 320` | **La regla para elegir $K$ contradice D12 y D17.1, y no hay decisión que la cambie.** D12 y D17.1 fijan como especificación principal la regla del 10 % con respaldo en la mayor caída (maxcl = 10). El informe la degrada a «especificación de trabajo» y adopta como principal una regla nueva: el percentil 95 simulado, con media centrada y sin estandarizar. `decisiones.qmd` termina en D19 y no registra este cambio ni el estadístico de mínimo RV, la regla de fases ($c=1$; 0,5) o los dos tipos de régimen. Además, D17.1 obliga a informar maxcl = 15 y 20. El informe lo omite, y el resultado cambia: con ambos, la misma regla da **11 regímenes, no 6** (`data/results/final/R_datacion_criterios.csv`; recálculo propio: con $K$ hasta 15 la primera reducción menor que 10 % es $\Delta_{12}=0{,}087$). | Someter a decisión y registrar el cambio de regla, o volver a D12. Informar en el texto que los seis regímenes dependen de la cota $K\le 10$. | Orquestador (decisión del tesista); editor del informe |

## Hallazgos mayores

| ID | Archivo:línea | Evidencia | Acción requerida | Responsable |
|---|---|---|---|---|
| M-01 | `03_metodologia_modelo.md:107` | **La afirmación «se implementaron en ambos lenguajes […] resultados idénticos hasta $10^{-12}$» no es cierta para los resultados propios del informe.** `R/informe_mmc102_corridas.Rmd` lee de los CSV de Python diez tablas o figuras (líneas 238 a 599) y no las calcula. No existe prueba de paridad de `RES`. Ver el cuadro «Réplica en R». | Reescribir la frase con el alcance real, o implementar en R lo que falta y registrar la paridad. | Editor del informe (texto); desarrollador (réplica) |
| M-02 | `03_metodologia_modelo.md:107` | El informe dice que hay «una versión etiquetada que corresponde a los resultados de este documento». En el remoto solo existen `v0.1-transformadas` y `v0.2-niveles`, anteriores a las 16 series. | Crear la etiqueta o corregir la frase. | Orquestador |
| M-03 | `00_preliminares.md:21, 27`; `04_plantilla.md:281, 426`; `05_conclusiones.md:11` | **«Ninguna partición supera a las series de referencia» no concuerda con los resultados guardados.** En `RES/exploracion_niveles_*.csv`, la partición por tendencias segmentadas, también en niveles, da $K^*=8$ en las dos versiones con la propia regla de 3.2.4 ($\hat p$ = 0,004 y 0,002). La línea 426 da los $\hat p$, pero no dice que la regla del informe elige ocho tramos. La misma línea afirma que la segunda alternativa «no supera las series de referencia»; con desviación lineal e indeterminadas como TS sí lo hace, en el límite ($K=2$: 0,28361 frente a 0,28335; $\hat p=0{,}0499$). Recalculado: mismos valores. | Acotar el resumen, el *abstract* y la conclusión 3 a la partición por medias. Corregir la línea 426. | Editor del informe |
| M-04 | `04_plantilla.md:424-426` | **Se omite una exploración con resultado contrario.** `exploracion_interanual.py` repitió la cadena con variaciones interanuales. Los tres ejes superan la referencia ($\hat p=0{,}002$) y la trayectoria de posición da $K^*=6$ con y sin suavizado ($\hat p$ de 0,008 a 0,028, con bloques de 24 y 48 meses; `RES/exploracion_interanual*.csv`). La sección 4.6, «Especificaciones evaluadas», no la menciona. | Informar la exploración y su carácter, o justificar por qué se excluye. | Editor del informe |
| M-05 | `03_metodologia_modelo.md:70`; `04_plantilla.md:385, 446` | **«La lista se fijó antes de examinar los cortes» no se sostiene en el repositorio.** `asesoria/2026-10-20_plan-iteracion-3.md:161-162` ya discute el corte de 2014-04. Las fechas de los episodios se fijaron en D7 (24-10-2026) y en `episodios_referencia.csv` (26-10-2026). Ese corte es uno de los tres que coinciden, por el episodio de materias primas (2014-06). El plan del 21-10-2026 todavía buscaba fuente para la fecha de fin de ese episodio. | Corregir la frase: los episodios se fechan con fuentes externas, pero la lista se cerró después de conocer cortes preliminares. Declararlo como límite de la probabilidad de 0,12. | Editor del informe |
| M-06 | `03_metodologia_modelo.md:155`; `04_plantilla.md:305-316` (Tabla 12) | **Seis filas de la Tabla 12 no son resultados.** Las variantes «media causal», «estandarizada», $d=2$, $d=4$, $w=36$ y $w=60$ muestran $K=1$ porque `calculos_cap4_segmentacion.py` les impone el $K^*$ del caso principal («sin simulación para cada ancho»). El lector las entenderá como sensibilidad favorable. Faltan también los anchos de 24 meses anunciados. | Calcular $K$ y los cortes de cada variante con su propio contraste o con la regla de trabajo, o retirar las filas. | Desarrollador; editor del informe |
| M-07 | `04_plantilla.md:333`; Tabla 13 | **La precisión de los cortes se presenta sin la evidencia contraria.** El informe da 99 % para 2014-04. El bootstrap de la datación, con los mismos cinco cortes y la misma tolerancia, da **40 %** (`data/results/final/09a_estabilidad_cortes.csv`; macro `\datacionFrecMin` de la tesis). El procedimiento del informe conserva la media de cada tramo, por lo que tiende a reproducir el corte. Pasa algo similar con la HFC: Rand mediano de 0,50 en el informe y de 1,00 en `07c_hfc_bootstrap.csv`. | Informar ambos procedimientos y explicar la diferencia en la tesis y en el informe. | Redactor LaTeX; editor del informe |
| M-08 | `04_plantilla.md:212`; `05_conclusiones.md:9` | **Fechas de la evolución que no corresponden a `RES/epca_correlaciones_eje1_seguido.csv`.** «Desde 2020, el crédito empresarial, M1 y M3 dejan de correlacionarse»: en todas las ventanas de 2020 su correlación está entre 0,90 y 0,98, y cae durante 2021. «Entre 2015 y 2020, el PBI se desacopla»: hasta 2017 está entre 0,93 y 0,97; el cambio es de 2018. «Hasta 2014 […] mayores que 0,8»: la demanda interna baja a 0,63 y el índice de precios parte de 0,74. | Corregir las fechas y los umbrales, y la frase equivalente de la conclusión 2. | Editor del informe |
| M-09 | `01_introduccion.md:42, 58`; `02_marco_teorico.md:25, 100`; `04_plantilla.md:436`; `03_metodologia_modelo.md:133, 135, 151, 163` | **Verificaciones y compromisos pendientes que el entregable no declara.** (a) Se atribuye a `atoche_murrieta_2022` elegir los cortes con Caliński-Harabasz y no validar la partición. Su ficha no menciona ninguna partición de Fisher ni ese índice, y declara lectura parcial, sin las conclusiones. Dos comentarios ocultos lo reconocen como pendiente. (b) La forma de la fórmula de `pyper_peterman_1998` también está sin verificar. (c) El entregable no tiene ninguna marca `[VERIFICAR]`, y el registro no cubre este informe. (d) La metodología anuncia resultados que el capítulo 4 no trae: el índice de Caliński-Harabasz (exigido por D11), la lectura multiescala con 24, 36 y 60 meses, y la repetición del contraste de estructura con las series TS sin tendencia. | (a) y (b): leer las fuentes o atenuar la atribución; (c): marcar y registrar; (d): presentar los resultados o retirar el compromiso. | Bibliotecario (a, b, c); editor del informe y desarrollador (d) |

## Hallazgos menores

| ID | Archivo:línea | Evidencia | Acción requerida | Responsable |
|---|---|---|---|---|
| m-01 | `fig/c3_esquema_modelo.png` (Figura 12); `figuras_cap3.py:40` | El esquema dice «regla K* (reducción < 10 %)»; la sección 3.2.4 define $K^*$ con el percentil 95 simulado. | Alinear la figura con la regla que se adopte (B-04). | Desarrollador |
| m-02 | `03_metodologia_modelo.md:143` | El texto dice que el EPCA se recalcula «excluyendo» marzo a junio de 2020; el programa **interpola** esos meses, como dice la nota de la Figura 19. El criterio de mes atípico (tercer cuartil más tres rangos intercuartílicos de una norma robusta) no está en el texto. | Corregir y definir el criterio. | Editor del informe |
| m-03 | `04_plantilla.md:281, 446` | «Producen reducciones mayores que las observadas para todo $K$»: es cierto para el percentil 95, no para el conjunto de réplicas ($K=5$: solo el 30 % las supera). «Series que solo comparten su tendencia»: las series simuladas son independientes y cada una tiene su propia tendencia. | Precisar ambas frases. | Editor del informe |
| m-04 | `04_plantilla.md:167`; Tabla 10 | El EMBIG figura como serie más representativa de la clase de riesgo. En una clase de dos series, ambas tienen la misma correlación absoluta con el representante: es un empate. | Declarar el empate. | Editor del informe |
| m-05 | `RES/exploracion_niveles_resumen.csv` | La columna `umbral10` de la primera variante dice 2; el programa versionado da 8. El CSV no corresponde a la última versión del código. El informe no usa ese valor. | Regenerar el CSV. | Desarrollador |
| m-06 | `04_plantilla.md` (prosa) | Las tablas se generan desde los CSV, pero todas las cifras de la prosa están escritas a mano (regla 3 de `CLAUDE.md`). B-02 y M-08 muestran el riesgo. | Pasar las cifras de la prosa a valores leídos. | Desarrollador; editor del informe |
| m-07 | `referencias.bib`, `referencias_extra.bib` | El informe usa una copia del `.bib` y un segundo archivo con 21 entradas fuera de `tesis/referencias.bib`, que debe ser el único. Tres claves están duplicadas, y las entradas no citadas incluyen un informe de curso. | Integrar las entradas citadas en el `.bib` único y eliminar los duplicados. | Bibliotecario |
| m-08 | `06_anexos.md:10-84` y lista de referencias | **APA 7.** Fechas en formato «2013, mayo 22» (en español, «22 de mayo de 2013»). Guion en vez de raya en los rangos de páginas. Faltan los DOI de Josse et al., Granger y Newbold, y Lorenzo-Seva y ten Berge (este último está en el `.bib` único). Dos tesis de la misma universidad con formato distinto. El URL de la OMS está roto: `---11-march-2020` se convirtió en `—11-march-2020`. | Corregir. Escribir los URL como literales. | Editor del informe; bibliotecario |
| m-09 | PDF y DOCX, preliminares | El índice de contenidos y las listas de tablas y de figuras **no tienen números de página**. Los encabezados usan otra tipografía (Carlito) que el cuerpo. Varias tablas se cortan entre páginas. | Generar los índices con página y unificar la tipografía. | Editor del informe |
| m-10 | `06_anexos.md:100`; carpeta versionada | El Anexo 2 dice que los programas de los capítulos 3 y 4 están en `tesis/informe_mmc102/`; una parte está en `notebooks/`, `src/` y `R/`, con salidas en `data/results/final/` e `informe_uni/`. La carpeta incluye archivos temporales (`_tmp_informe.*`). También incluye, en un repositorio declarado público, la **imagen suelta de una firma**, y la carátula trae un código de identificación. | Corregir el anexo y retirar los temporales. Decidir si la firma y el código deben seguir publicados; borrarlos del último commit no los quita del historial. | Editor del informe; orquestador (decisión del tesista) |

## Réplica en R de los cálculos del informe

| Cálculo | Réplica real en R | Evidencia |
|---|---|---|
| PCA, KMO, Bartlett, HFC global | Sí | `R_paridad_python.csv` (55 de 55 filas; diferencia máxima $2{,}7\times10^{-13}$); el Rmd del informe los recalcula |
| EPCA ($\lambda_1$ a $\lambda_3$, signo) y partición de Fisher | Sí | Paridad y `R/validacion_port_camiz.csv` |
| Regímenes de trabajo, perfil y fases | Sí, en el código del Rmd; sin prueba de paridad registrada | `informe_mmc102_corridas.Rmd:464-580` |
| HFC evolutiva, seguimiento de ejes, clase C1 | Sí, en el código del Rmd; sin prueba de paridad registrada y sin contrastar con `claede` (el informe lo declara) | `informe_mmc102_corridas.Rmd:336-460` |
| Referencia con tendencia (Tabla 7) | No para esta versión. Existe una réplica de la versión de la iteración 3b, con otro sorteo | Lee `referencia_tendencia_ejes.csv` |
| Estabilidad de los ejes y de la HFC por incrementos (Tabla 8; 5,6 %, 0,50, 0,64, 48 %) | **No** | Lee `estabilidad_*.csv` |
| Contraste de la partición (Tabla 11; $\hat p=0{,}065$) | **No** | Lee `contraste_particion.csv` |
| Cambio de estructura por mínimo RV ($\hat p=0{,}37$) | **No** (sí el perfil RV de la iteración 3b) | Lee `cambio_estructura_*.csv` |
| Sensibilidad, precisión de cortes, azar de episodios (Tablas 12, 13 y 16) | **No** | Lee los CSV |
| Tendencias segmentadas y exploración interanual (sección 4.6) | **No** | Solo en Python |
| Autoencoders | No; el texto los excluye de la afirmación | Solo PyTorch |

## Verificaciones realizadas

**Cifras**

1. Recálculo propio desde `dataset_niveles_mensual.csv`, sin usar `src/`. Coinciden al redondeo
   publicado:
   - valores propios, inercia y correlaciones de los tres ejes; KMO global y por serie; $\chi^2$;
   - $\lambda_1(t)$ con $w=48$, su rango (8,4 a 12,1) y su mínimo (6,20 en 2021-05); tamaño efectivo (37,0);
   - reducciones $\Delta_K$ y cortes de las dos trayectorias, incluidos los cinco de cada régimen;
   - mínimo del RV (0,089, en 2020-06); $m=6{,}2$ y $s=8{,}1$.
2. Simulación propia de la estructura constante, con 400 réplicas y otra semilla: $\hat p=0{,}077$ para
   $K=2$ (el informe da 0,065) y 0,34 para el mínimo RV (el informe da 0,37). Las conclusiones se
   mantienen.
3. Se ejecutaron en copia los cinco programas que producen las tablas del capítulo 4 y el de la exploración en
   niveles. Reproducen los CSV con diferencias menores que $10^{-13}$, salvo m-05, y
   `04_resultados_discusion.md` sale idéntico.
4. Los cinco md5 de D4 coinciden. Tamaño: 228 × 16, sin datos faltantes.
5. También coinciden los multiplicadores de las series, las congruencias con logaritmos y primeras
   diferencias, los umbrales del análisis paralelo, los intercambios de ejes, las cinco ventanas con
   congruencia menor que 0,9, el conteo de clases de la HFC evolutiva y su composición en las cuatro
   ventanas descritas.

**Citas**

6. 27 claves citadas, todas con entrada en los `.bib` del informe. La lista de referencias tiene esas 27,
   sin sobrantes ni faltantes. 24 tienen ficha (B-03).
7. Las 11 fuentes de episodios coinciden con la Tabla 3 y con `episodios_referencia.csv`.
8. Atribuciones contrastadas con su ficha: Camiz, Cerda y Atoche (2026), Camiz y Spada (2024), Camiz et
   al. (2020), Purizaca (2023) y Tuhin et al. (2025) están respaldadas; Atoche Murrieta (2022), en parte
   (M-09).

**Documento y decisiones**

9. El ensamblado de los `.md` es idéntico a `_tmp_informe.md`, y el texto del DOCX entregado coincide con
   él, salvo carátula, índices y matriz. El PDF coincide en el texto, pero no en las fórmulas (B-01).
10. El resumen y el *abstract* son equivalentes entre sí. Frente al cuerpo, difieren en el autoencoder
    (B-02) y en el alcance de «ninguna partición» (M-03).
11. Se respetan D1, D3, D4, D7 (fechas y tolerancia), D9, D15, D16 y D18. Se apartan D11 (M-09), D12 y
    D17.1 (B-04) y D17.4 (B-02).
12. El capítulo 4 de `tesis_latex/` en `main` está por redactar, por lo que los resultados del informe no
    están sostenidos por la tesis, como exige `CLAUDE.md`. Además, las cifras equivalentes difieren:
    $\hat p$ del primer eje, 0,773 en el informe y 0,783 en `cifras.tex`, por un sorteo distinto.

## No verificado

- **Rmd del informe:** no se renderizó, porque R no está instalado en este entorno. Su contenido se revisó
  por lectura, y la paridad se tomó de los CSV versionados.
- **Autoencoders:** no se volvieron a entrenar (falta PyTorch). Se contrastaron texto, figuras y CSV
  versionados. La frase sobre la trayectoria del autoencoder LSTM no se verificó.
- **HFC evolutiva frente a `claede`:** el programa original no está en el repositorio.
- **Fuentes originales y enlaces:** no se consultaron textos completos ni se abrieron los URL o DOI; las
  atribuciones se contrastaron con las fichas.
- **Formato del curso:** la guía de estructura de MMC102 no está en el repositorio.
- **Figuras del capítulo 4:** no se regeneraron las de `figuras_cap4.py`.
- **Visualización del DOCX en Word:** se comprobó que contiene las ecuaciones, no su aspecto en pantalla.
