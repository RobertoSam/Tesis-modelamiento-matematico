# Nota del bibliotecario — 16-12-2026 (B-03 y M-09 a, b, c)

Rama `iteracion-3c`. Informe auditado: `origin/main` (`1bb4dcb`), `tesis/informe_mmc102/`. Ningún `.bib`
modificado. Sin commit ni push.

**Resultado:** no se pudo leer ninguno de los tres textos. B-03 y M-09 (a) y (b) siguen abiertos; M-09 (c)
queda cubierto en el registro, pero faltan las marcas en el informe.

## 1. Fuentes consultadas

| Obra | Fuente | Resultado |
|---|---|---|
| `borio_2014` | PDF del BIS (work395.pdf) | Permiso no respondido; no se reintentó |
| | Página del WP 395 (BIS) y EconPapers | Solo resumen; sin cifras, países, crisis ni precios bursátiles |
| `drehmann_borio_tsatsaronis_2012` | work380.pdf (BIS) | Solo devolvió el resumen; el resto se tomó de la ficha |
| `atoche_murrieta_2022` | PDF en tesis.pucp.edu.pe | Bloqueo antirrobots (Anubis) |
| | Handle del repositorio | Permiso no respondido |
| | Registro en repositorio.pucp.edu.pe | Metadatos y resumen; sin Fisher ni Caliński-Harabasz |
| `pyper_peterman_1998` | doi.org; Crossref | Permiso no respondido; host fuera de la red de la sesión (403) |
| | Boehme et al. (2014), repositorio de St Andrews | Secundaria: volumen, páginas e indicio sobre $n/5$; ecuaciones ilegibles |
| | arXiv:2401.02387 | Secundaria: mismo volumen y páginas; sin truncamiento |
| | openagrar.de (dn065708.pdf) | Dos intentos sin respuesta útil |

No se buscaron copias alternativas de los textos bloqueados. WebFetch resume mediante un modelo, a menudo sobre
copias almacenadas: nada de lo anterior debe usarse como cita literal.

## 2. Veredicto por afirmación

| Afirmación del informe | Veredicto |
|---|---|
| Borio: siete economías; 8 a 30 años; máximos y crisis bancarias; precios bursátiles excluidos | **No comprobable** en Borio. Respaldada por la ficha de Drehmann et al. (2012) |
| Borio: media de unos 16 años | **No comprobable**, y tampoco consta en la ficha de Drehmann et al. |
| Atoche: Fisher y Caliński-Harabasz para los cortes | **No comprobable.** Consta en Camiz et al. (2026) |
| Atoche: la partición no se contrasta ni se valida | **No comprobable** |
| Pyper y Peterman: forma de la fórmula | **No comprobable.** El informe y el código usan formas distintas |
| Pyper y Peterman: truncamiento $n/5$ | **No comprobable**; indicio secundario a favor |
| Pyper y Peterman: volumen y páginas | Coinciden dos fuentes secundarias; falta la editorial. Fe de erratas no localizada |

## 3. Hallazgo nuevo

`02_marco_teorico.md:97` escribe la suma de $n_{\mathrm{ef}}$ sin el peso $(n-j)/n$; `src/series_tiempo.py`
(`n_efectivo`) y `R/ciclo_financiero_final.Rmd` lo aplican. El informe tampoco da $J$ ni la cota
$n_{\mathrm{ef}}\le n$. Corresponde al editor y al desarrollador.

## 4. Pendiente

- PDF que faltan: Atoche Murrieta (2022), Borio (2014, o el WP 395), Pyper y Peterman (1998) con su fe de
  erratas, y Alcaraz et al. (2024).
- Releer el manuscrito de Camiz et al. (2026): si contrasta o valida la partición.
- Sin ficha: Glorfeld (1995) y Paparoditis y Politis (2002). El informe no las cita.

## 5. Archivos modificados

`papers/borio_2014.qmd`, `papers/atoche_murrieta_2022.qmd`, `papers/pyper_peterman_1998.qmd`,
`papers/ciclo_economico.qmd` (Winkelried, resuelto) y `tesis/registro_verificacion.md` (sección del
16-12-2026 y tres filas existentes). Creado: esta nota.
