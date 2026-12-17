# Nota del bibliotecario — 17-12-2026 (Camiz y Spada; Winkelried)

Rama `iteracion-3c`. Informe cotejado: `origin/main` (`1bb4dcb`). Ningún `.bib`, capítulo ni decisión modificados.

## 1. Qué se leyó

| Obra | Alcance | Límite |
|---|---|---|
| `camiz_spada_2024` | Texto completo, versión de la editorial | Sin figuras ni animación; la fórmula de los pesos (p. 15) salió ilegible |
| `winkelried_2017` | Texto completo, versión del BCRP | Sin gráficos |
| `camiz_diblasi_2013` | El agente, solo un resumen; la sesión principal leyó el texto extraído completo | Sin figuras |

## 2. Veredictos

**Metadatos de Camiz y Spada: comprobados.** El número es de 2024 y la publicación en línea, del 16-10-2023:
eso explicaría la fecha de DOAJ (inferencia). Se retiró la marca de la ficha.

**EHFC (informa R-4).** Es la HFC completa en cada ventana, con lectura conjunta posterior (pp. 13, 16 y 19). El
texto no describe un algoritmo unificado. La partición se hace sobre el primer valor propio del EPCA (p. 17) y no
se contrasta ni se valida.

| Documento | Respaldadas | Imprecisas | No respaldadas |
|---|---|---|---|
| Tesis (no cita la obra; afirmaciones que alcanza) | `02_estado_arte.tex`:501–502 (compatible) | `01_introduccion.tex`:133–135 | `02_estado_arte.tex`:491–492 y 522–523 |
| Informe, Camiz y Spada | `02`:15, 150, 220 y 222 | `02`:190 | Ninguna |
| Informe, Winkelried | `02`:11 (cifras; orden fechar y agregar) | `02`:11 (relación con el producto) | `02`:11 (fases obtenidas del índice de difusión) |

En la tabla, `02` es `02_marco_teorico.md`. El detalle, con páginas, está en el registro (sección del 17-12-2026).

**Ficha de Winkelried.** Sin errores en fases, duraciones, indicadores ni metadatos. Se precisaron la ventana de
Bry y Boschan, el papel del PBI y las dos versiones del índice de difusión.

## 3. Observaciones

- **Parámetro de los pesos.** Camiz y Spada dan dos descripciones de $k$: la fórmula de la p. 15, compatible en lo
  legible con la de `aede`, y «hasta 3 desviaciones estándar» (p. 17). No parecen equivalentes.
- **Camiz y Diblasi: $k=\nu$ (comprobado por la sesión principal con el texto extraído del PDF).** El texto habla
  de $n$ valores equiespaciados de la normal en $[-k,k]$ y publica los 15 pesos de su ejemplo ($n=15$, $k=4$). Esos
  pesos coinciden, con los cinco decimales publicados, con la fórmula de `aede` y de la tesis,
  $\exp\{-\tfrac12[\nu(u-(n+1)/2)\sqrt2/(n-1)]^2\}$ reescalada a suma 1, con $\nu=4$ (diferencia máxima menor que
  $5\times10^{-6}$, atribuible al redondeo). La lectura literal, con extremos en $\pm4$ desviaciones, daría 0,00008 en
  los extremos y no el 0,00296 publicado. Se descarta, por tanto, la relación $\nu=\sqrt2\,k$ que se había supuesto.
  `03_marco_teorico.tex` (tras la ecuación de pesos) dice que $\nu$ «no se identifica» con la parametrización de la
  ponencia: puede actualizarse (redactor LaTeX). La ficha hablaba de «ventana de 15 días»; el original escribe
  «15 years» en un ejemplo diario, probable errata. `02_estado_arte.tex`:310 repite «15 días».
- **Actas de Camiz y Diblasi.** Camiz y Spada (p. 23) citan CD-ROM, pp. 680–685. Es dato secundario: falta verlo
  en las actas.
- **Inconsistencias internas de Camiz y Spada**, sin explicación en el texto: búsqueda de 2 a 10 intervalos
  (p. 16) o de 1 a 12 (p. 17); los pares de dendrogramas suman 70 y deberían ser 69 (p. 20).
- **Winkelried como referencia externa.** Su base comparte variables con la de la tesis (índice bursátil, liquidez y
  crédito); no se cotejaron los códigos.

## 4. Qué falta

- PDF de Atoche Murrieta (2022), Borio (2014), Pyper y Peterman (1998) y Alcaraz et al. (2024).
- Releer Camiz, Cerda y Atoche (2026), para saber si contrastan o validan la partición. El PDF está en la carpeta de
  Roberto, pero supera el límite de 5 MB del conector: hace falta una versión reducida o el texto.
- Ver en el PDF la fórmula de los pesos de Camiz y Spada (p. 15).
- Política de arbitraje de la *Revista Estudios Económicos*; que el DOI de Camiz y Spada resuelva en doi.org.

## 5. Archivos modificados

`papers/camiz_spada_2024.qmd`, `papers/winkelried_2017.qmd`, `papers/ciclo_economico.qmd` (una línea),
`papers/camiz_diblasi_2013.qmd` (parametrización de los pesos) y `tesis/registro_verificacion.md`. Creado: esta nota.
