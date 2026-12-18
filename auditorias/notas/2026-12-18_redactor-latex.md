# Nota del redactor LaTeX — 18-12-2026 (iteración 3c, tarea acotada)

Fuente: `auditorias/notas/2026-12-17_bibliotecario.md` (§ 3) y `papers/camiz_diblasi_2013.qmd`.
Independiente de R-1 a R-11; no se tocaron el capítulo 5, `decisiones.qmd`, el `.bib` ni el vacío 2
de `02_estado_arte.tex`.

## Cambios

1. `tesis_latex/capitulos/03_marco_teorico.tex`:783-788 (tras \cref{eq:pesos}). Se sustituye «no se
   identifican con la parametrización de esa ponencia» por: $\nu$ corresponde al parámetro $k$ de
   Camiz y Diblasi (2013); los pesos publicados de su ejemplo ($n=15$, $k=4$, datos de la ponencia)
   se reproducen con la ecuación de pesos y $\nu=4$ dentro del redondeo publicado. Se aclara que la
   equivalencia descansa en esos pesos y no en la descripción verbal ($[-k,k]$ pondría los extremos a
   $k$ desviaciones; en la ecuación de la tesis quedan a $\nu/\sqrt2$). Se mantiene `\verificar` de la
   cita.
2. `tesis_latex/capitulos/02_estado_arte.tex`:310. «una ventana de 15 días» pasa a «con datos
   diarios y una ventana de 15 observaciones» (el original escribe «15 years», probable errata).

Grep en `tesis_latex/`: no quedan otras apariciones de «15 días» ni de la no identificación de $\nu$.

## Compilación

`latexmk -lualatex -cd tesis_latex/tesis.tex`: sin errores, 136 páginas, sin citas ni referencias
indefinidas, sin cajas desbordadas. En el entorno faltaban `babel-spanish`, `biblatex` y `biber`;
se instalaron (`texlive-lang-spanish`, `texlive-bibtex-extra`, `biber`, `texlive-luatex`).

## Pendientes e inconsistencias

- `papers/camiz_diblasi_2013.qmd`:51 aún dice «ventana de 15 días» (la línea 76 ya dice
  «15 observaciones»). Corresponde al bibliotecario.
- Sin inconsistencias código–teoría nuevas.
