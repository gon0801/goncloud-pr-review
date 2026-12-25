# Revisión de correcciones R1–R6

Head revisado: `ce33dc393cdf38b9a3992a128204689cd0a3a4c5`.
Delta: `20e59f0..ce33dc3`, seis commits en `refactor/reviewer-simplificacion`.
Worktree: `/Users/dn/dev/goncloud-pr-review-simplificacion`.

**R1–R6 corregidos; sin nuevos hallazgos bloqueantes en este delta.**
Esta conclusión cierra los seis hallazgos funcionales del
[informe anterior](2026-11-15-simplificacion-20e59f0.md); no convierte las
observaciones arquitectónicas adicionales en trabajo completado ni confirma
la entrega remota. No se modificó código de implementación ni credenciales.

## Resultado por hallazgo

| Hallazgo | Commit | Resultado verificado |
| --- | --- | --- |
| R1: descarte explícito de resueltos | `b54e752` | El modo directo descarta el ID resuelto y conserva ese estado ante otro reporte. El cursor consume el comando una sola vez. |
| R2: alcance incremental legado | `1499ea6` | La preparación recibe modo/SHA previos sin inventar una revisión persistida; reviewed y diff excluyen el archivo del push anterior. |
| R3: secretos en cobertura | `101cf42` | Se omite el libro cuando redactar una ruta cambiaría su identidad, antes de serializar y calcular hashes. |
| R4: cierre HTML alternativo | `b29ad38` | El escape de `--!>` evita contenido visible desde el comentario oculto y conserva el dato al decodificar. |
| R5: histórico ante reporte inválido | `889d93a` | Se conserva con model_ok falso, sobrevive a la relectura y se reemplaza con un reporte utilizable. |
| R6: avisos y reducción | `ce33dc3` | Las advertencias de reducción van a la revisión cuando existe; sin revisión se aplica una política acotada. Tres avisos ya no impiden publicar. |

## Evidencia ejecutada por Codex

- `bash scripts/check.sh`: salida 0; **839 pruebas OK**, revisión de secretos,
  conflictos, actionlint y partición determinista. Registro:
  `/tmp/goncloud-simplificacion-ce33dc3-check.log`.
- Las seis reproducciones independientes del informe anterior ahora pasan:
  `python3.14 /tmp/goncloud-review-20e59f0/repros.py`.
- Comprobaciones adicionales sobre los límites de las correcciones:
  - `descartar todo` conserva los resueltos incluso con la opción del modo
    directo; el descarte explícito coordinado mantiene su política anterior.
  - Una memoria legada parcial con cobertura entrega solo pendientes tanto
    con un head nuevo como al continuar en el mismo head.
  - Libro excesivo, tres avisos e histórico grande permiten publicar juntos;
    releer y preparar de nuevo produce exactamente el mismo cuerpo.
- Lectura del delta completo y de los callers afectados. `git diff --check`
  limpio. Worktree de implementación limpio al terminar y mismo head.
- El puente D3 `4db77cc5ff984d54d7e0ed450456837204ed72af` sigue siendo ancestro.
  No se alteraron fixtures externos ni workflows en los seis commits de fixes.

## Alcance y pendientes

No se probaron llamadas reales al proveedor ni escrituras reales en GitHub.
Las pruebas de publicación simulan ese transporte. La revisión no volvió a
comprobar el estado remoto del push/PR, y no intentó resolver el permiso OAuth.

Las observaciones adicionales del informe anterior siguen fuera del alcance
acordado para estos fixes: cotejar solicitudes completas en publish_checkpoint,
separar responsabilidades de review_document.py y revisar el ciclo del aviso
capacity-exceeded. El archivo ahora tiene 1.187 líneas; el tamaño y la mezcla de
codec, render y transporte siguen siendo deuda de mantenibilidad, no una tarea
resuelta por estos commits. No se reabren R1–R6 por esa deuda ya documentada.

El siguiente paso de entrega es publicar la rama y el PR borrador con una
credencial autorizada para workflow, conservando los workflows. Esta revisión
no realizó push, merge ni despliegue.
