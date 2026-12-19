# Nota del bibliotecario — 2026-12-19 (iteración 3c, seguimiento diario)

Tarea acotada: coherencia interna de la ficha `papers/camiz_diblasi_2013.qmd` con el cotejo del
17-12-2026 (`auditorias/notas/2026-12-17_bibliotecario.md`, § 3), a pedido de la nota
`auditorias/notas/2026-12-18_redactor-latex.md` («Pendientes»).

## Qué cambió

- `papers/camiz_diblasi_2013.qmd:51` (§ 4, resumen analítico): «ventana de 15 días y pesos en
  [−4, 4]» pasa a «datos diarios y una ventana de 15 observaciones (el original escribe «15 years»,
  probable errata) y pesos gaussianos con $k=4$ (equivalente a $\nu=4$ de la tesis; el texto los
  describe en $[-4,4]$, pero los pesos publicados corresponden a la escala $(n-1)/\sqrt2$, ver § 6)».
  Todo lo afirmado ya constaba en la ficha (§ 5 y § 6) y en la nota del 17-12.
- `papers/camiz_diblasi_2013.qmd:47` (§ 4): la aclaración «sin cambios de contenido» se sustituye
  por la constancia de esta corrección.
- `papers/camiz_diblasi_2013.qmd:62` (§ 5): la etiqueta «Pesos en [−4, 4]» pasa a «Pesos gaussianos
  con $k=4$ (descritos en $[-k,k]$)»; la equivalencia $k=\nu$ no cambia.

## Búsqueda de otras apariciones

`grep` de «15 días» en `papers/` y `tesis/registro_verificacion.md`: no quedan apariciones (la
única era la línea 51). No se tocaron `tesis/referencias.bib`, `tesis_latex/`, el informe ni
`decisiones.qmd`.

## Pendiente

- Sin cambios en lo ya registrado: actas de la ponencia no localizadas (cita con `\verificar`) y
  sin establecer que el *k* = 3 de Atoche Murrieta (2022) use la misma parametrización.
- Si la tesis o el informe repiten «15 días» o «[−4, 4]» para esta obra, lo corrige el redactor
  LaTeX o el editor del informe (fuera del alcance de esta tarea; no se revisó).
