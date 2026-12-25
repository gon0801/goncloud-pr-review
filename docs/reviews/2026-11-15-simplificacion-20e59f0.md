# Revisión integrada D1–D4 — requiere cambios

Fecha: 2026-11-15. Revisor: Codex.
Base: `bad212f5056427ddbd23909e3856cf4a014b23f3`.
Head revisado: `20e59f0ae0d46331ae97282fbac7b622ea226507`.
Worktree: `/Users/dn/dev/goncloud-pr-review-simplificacion`.
Puente D3: `4db77cc5ff984d54d7e0ed450456837204ed72af`.

**REQUEST_CHANGES.** Los cuatro commits existen y las pruebas del proyecto pasan,
pero seis casos reproducibles incumplen comportamiento o contratos del diseño.
El rechazo del push por permiso OAuth `workflow` es un bloqueo de entrega aparte;
resolver la credencial no resuelve estos defectos. No se cambió la implementación,
no se publicó una revisión remota y no se modificaron credenciales.

Contrato: [diseño](../reviewer-simplification-design.md) y
[plan](../plans/2026-11-15-reviewer-simplification.md). Revisión de código,
contratos, regresiones, secretos y mantenibilidad; dos lectores especializados
apoyaron la revisión y Codex reprodujo los seis hallazgos aceptados. No existe
`spec.md` raíz en el alcance revisado; estos documentos y AGENTS.md son el contrato.
No se observaron pruebas con un proveedor real o escrituras reales en GitHub.

## Hallazgos que deben corregirse

### R1 · P2 · El descarte explícito de un resuelto se consume sin aplicarse

Ubicación: `review.py:740–743`; también adaptación de descartes en preparación.

Caso: memoria antigua con F1 resuelto, comentario autorizado 10
`ai-review: descartar F1`, reporte que reclama F1 abierto y un cambio pertinente
en `a.py`. La nueva llamada a `aplicar_descartes` solo modifica abiertos. El cursor
avanza a 10 y F1 termina abierto. El motor anterior dejaba F1 descartado.

Impacto: se pierde el efecto de una decisión explícita del usuario y reaparece el
hallazgo; el mismo comentario ya no se procesa. La tabla del diseño no autorizó
este cambio de comandos directos.

Corrección: conservar el descarte explícito por ID también para resueltos en el
modo directo, con una operación de dominio común. `descartar todo` debe seguir
limitado a abiertos y la política del modo coordinado conservarse. No recuperar
el motor legado como solución.

Comprobación: prueba de comando/cursor/estado final y una revisión posterior que
intente reabrirlo; F1 debe seguir descartado y el cursor consumir el comando una
sola vez. Reproducción: `test_explicit_dismiss_resolved_finding_wins_over_reopen`.

### R2 · P2 · El seed legado incremental entrega el diff completo

Ubicación: `review.py:257–258`, integrado con la selección de snapshot en `370–378`.

Caso: repo base → previo añade `previo.py` → head añade `cabeza.py`; prev.json
legado con SHA previo y completion complete. La memoria migrada tiene
`revision=None`: `prepare_review` prepara todo, aunque `cmd_prepare` conserva la
etiqueta incremental calculada aparte.

Resultado actual: `mode=incremental`, `changed_files=[cabeza.py]`, pero
`reviewed=[cabeza.py, previo.py]` y diff de 298 bytes. En la base el mismo caso
entregaba solo `cabeza.py`, 149 bytes. Los 19 tests E1 actuales no detectan el
problema porque comprueban changed_files, sin validar el contenido entregado.

Impacto: revisión repetida y consumo adicional de contexto; la comparación
full/delta E1 deja de medir lo que dice. Un presupuesto acotado puede recortar
archivos que sí importaban al push actual.

Corrección: mantener el contexto confiable del SHA previo en la preparación sin
inventar una revisión persistida en la migración; hacer que modo y alcance salgan
de la misma decisión. Actualizar E1 y el camino de comentarios antiguos.

Comprobación: assert sobre modo, reviewed y diff.patch, no solo changed_files.
Reproducción: `test_incremental_legacy_seed_delivers_only_new_push`.

### R3 · P2 · El libro de cobertura omite el borrado de secretos

Ubicación: `review_document.py:634–653`, serialización de covered en `_render`.

Caso: `CoverageBook` contiene una ruta con `FAKE_AUDIT_SECRET_123456789` y ese
valor se suministra en `secrets`. La publicación es válida, pero conserva el
valor en la línea oculta covered. Se sanean otros campos, no las claves del libro.
La publicación directa anterior aplicaba redacción al cuerpo final.

Impacto: se incumple la garantía de no publicar valores conocidos como secretos
si aparecen en ese metadato. La prueba usa únicamente un valor ficticio; no es
evidencia de una filtración real de producción.

Corrección: antes de serializar y calcular hashes, omitir el libro cuando la
redacción afectaría la identidad de sus rutas, o aplicar una política segura que
no fabrique rutas revisadas. No volver a redactar el cuerpo después de hashearlo.

Comprobación: ningún secreto ficticio en cuerpo completo/metadata; cuerpo releíble;
libro omitido no acredita cobertura adicional. Reproducción:
`test_known_secret_not_published_in_coverage`.

### R4 · P2 · `--!>` cierra el comentario HTML de los metadatos

Ubicación: `review_document.py:340–344`, `_json`.

Caso: una exclusión contiene la ruta `a--!><h1>Injected title</h1>`.
El preparador produce un documento válido. Al interpretar únicamente su línea
view con `html.parser.HTMLParser`, aparece una etiqueta h1 fuera del comentario
oculto. `_json` escapa `-->`, pero no el terminador alternativo `--!>`.

Impacto: rutas controladas por el PR pueden romper la presentación e introducir
contenido visible desde metadatos que debían ser ocultos. No se afirma ejecución
de JavaScript ni se ensayó una publicación real. El diseño exige expresamente
escapado reversible de ambos cierres y el codec de dominio ya lo contempla.

Corrección: reutilizar el escapado reversible completo al codificar view.
Comprobación: roundtrip exacto del dato y ausencia de etiquetas/texto visible al
parsear la línea oculta. Reproducción:
`test_view_json_cannot_end_its_html_comment`.

### R5 · P2 · Un reporte inutilizable elimina el histórico importado

Ubicación: `review_document.py:293–300`, `document_from_result`.

Caso: importar comentario antiguo con detalle y explicaciones útiles; llega una
respuesta sin bloque válido, `model_ok=False`. El constructor pone
`historical=None` incondicionalmente y la publicación resultante pierde ese texto.
Ambos publicadores alcanzan este constructor con resultados inutilizables.

Impacto: pérdida permanente de detalle/explicaciones durante la migración. El
contrato permite reemplazar el histórico únicamente con un reporte nuevo utilizable.

Corrección: conservar histórico en esta rama y mantenerlo en comandos/fallos;
reemplazarlo cuando la revisión utilizable autorice el cambio.
Comprobación: importación → respuesta inválida → reinicio conserva histórico;
posterior reporte utilizable lo reemplaza. Reproducción:
`test_unusable_report_keeps_imported_history`.

### R6 · P2 · Tres avisos bloquean la publicación aunque sobre capacidad

Ubicación: `review_document.py:599–605`, `_with_notice`, y sus callers de reducción.

Caso: documento con tres avisos de comandos y libro de 401 entradas. Omitir el
libro opcional exige añadir `book-omitted`; `_with_notice` devuelve
`CapacityExceeded(limit=3, needed=4)` en lugar de conservar los últimos avisos.
Con dos avisos la misma publicación cabe en 2.113 bytes; no falta capacidad del
comentario. Los avisos previos se conservan entre revisiones, por lo que el caso
puede seguir bloqueando nuevas revisiones.

Impacto: la reducción segura del libro o una explicación termina impidiendo
confirmar y publicar trabajo válido, pese a sobrar espacio en el presupuesto.

Corrección: separar las advertencias derivadas de reducción de los últimos tres
avisos de comandos, o aplicar una política acotada que mantenga la advertencia
necesaria sin rechazar toda la publicación. No aumentar límites globales.
Comprobación: tres avisos + reducción de libro/prosa/explicación producen un
comentario íntegro publicable; memoria y solicitudes permanecen intactas.
Reproducción: `test_three_notices_do_not_block_optional_book_omission`.

## Observaciones adicionales

- `publish_checkpoint`, líneas 1106–1109, coteja el trabajo solo por ID vivo. Una
  WorkRequest con el mismo ID pero otro target obtiene recibo confirmado. El
  contrato pide coincidencia de la solicitud completa. Es una brecha del
  contrato defensivo reproducida en la función; no se demostró un caller de
  producción que genere ese target incorrecto. Comparar el contenido persistido
  completo y añadir una prueba con mismo ID/target distinto.
- `review_document.py` nace con 1.167 líneas y contiene codec, render completo,
  presupuesto y transporte de publicación. El diseño asignaba el render a
  `review_render.py`. Tras corregir los comportamientos, devolver el render puro
  a su dueño evita que el nuevo módulo se convierta en otro archivo central.
  El total de Python raíz es 8.656 frente a 8.548 en la base (+108); esto no es
  un fallo por sí mismo ni una medida de calidad.
- Una advertencia `capacity-exceeded` puede sobrevivir a una revisión nueva que
  sí se publica: el constructor conserva notices. Revisar su ciclo de vida y
  comprobar que el éxito no afirme que conservó el checkpoint anterior.

## Evidencia y alcance de comprobación

Ejecutado sobre el head revisado:

- `bash scripts/check.sh`: **831 pruebas OK**, gitleaks, conflictos, actionlint
  y partición. Registro local: `/tmp/goncloud-simplificacion-review-check.log`.
- Suite adicional de casos del contrato: **6 pruebas, 6 fallos esperados** sobre
  la implementación actual. Ningún error de setup. Script y log:
  `/tmp/goncloud-review-20e59f0/repros.py` y `repros.log`.
- Lectura de diffs, evidencias D1–D4 y tablas del diseño; fixtures externos de
  Glee sin modificaciones. El worktree de implementación permaneció limpio.
- D1 quedó correctamente acotado a result.json en workflow y plantilla.
  Se retiraron el motor legado y los callbacks antiguos. Esas mejoras se
  reconocen; no compensan las regresiones reproducidas.

Ejecutar desde el worktree con Python >=3.10 (aquí 3.14.7):

```bash
python3.14 /tmp/goncloud-review-20e59f0/repros.py
```

Los ejemplos usan fixtures locales, repos temporales y secretos ficticios;
no requieren credenciales ni llamadas pagadas. El script fija la ruta local del
worktree; al usar otro equipo, ajustar ROOT antes de ejecutarlo.

Las evidencias de Devin describen algunos rojos previos, pero no todos incluyen
la salida original. Esta revisión aporta reproducciones nuevas verificadas;
no atribuye una cobertura de pruebas mayor a la observada.

## Corrección y nueva revisión

Devin puede corregir R1–R6 de corrido en la misma rama, con commits revisables y
pruebas discriminantes. Conservar SHA D3; no modificar el fixture Glee ni retirar
workflows para sortear el permiso de push. Incluir las reproducciones en las
suites dueñas y ampliar solo por riesgos concretos. Ejecutar `check.sh` en el
nuevo head y entregar SHA/diff/evidencia; Codex volverá a revisar el delta y los
contratos afectados. No desplegar ni migrar comentarios reales.

La entrega remota sigue pendiente por la credencial Git según el informe de
Devin. Esta revisión no habilita permisos OAuth ni autoriza merge/despliegue.
