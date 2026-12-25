# Cierre de merge y despliegue de TN1–TN7

**Implementación aprobada y desplegada en el central y sus seis consumidores.**

Codex aprobó `dfbf47f8a846bd79d5e31f53c2b85f30d6c947b4` con `pstack:thermo-nuclear-code-quality-review`. El [PR #173](https://github.com/gon0801/goncloud-pr-review/pull/173) quedó fusionado en `5381ed0582cf98dde8a7863486a775992af62c76`, que es el CLI desplegado. Su árbol es idéntico al aprobado.

El [PR #174](https://github.com/gon0801/goncloud-pr-review/pull/174) activó el central; el [PR #175](https://github.com/gon0801/goncloud-pr-review/pull/175) publicó los informes y corrigió las menciones a revisión pendiente. El cierre documental recibió revisión independiente APPROVE y los cinco checks de su merge `167ea7b42538e92af915d842f449d33809be47b9` pasaron.

| Repositorio | PR de activación | Merge |
| --- | --- | --- |
| goncloud-pr-review | [#174](https://github.com/gon0801/goncloud-pr-review/pull/174) | `73112da2ae5e403122bdec78747429d596761f9f` |
| goncloud-openclaw | [#385](https://github.com/gon0801/goncloud-openclaw/pull/385) | `3abd5a2d9befa619aa5520b4157f2fcf47fbec34` |
| goncloud-hermes | [#110](https://github.com/gon0801/goncloud-hermes/pull/110) | `9ecbc3beba4019d0610f0b324f42949dc9307c3a` |
| goncloud-motor-conf | [#41](https://github.com/gon0801/goncloud-motor-conf/pull/41) | `ecfdbf923cbf66cf976714bdc370431ece1f5211` |
| motor-sandbox | [#39](https://github.com/gon0801/motor-sandbox/pull/39) | `b0f101372aabefa2c85a5758d06e93a2ba6ea660` |
| goncloud-motor | [#498](https://github.com/gon0801/goncloud-motor/pull/498) | `566bfd1e4d9f18eaee6f4492de6046d112afe5fe` |
| goncloud-Orbit | [#622](https://github.com/gon0801/goncloud-Orbit/pull/622) | `ff03ed61f7a847ab190b1695c2efe8d785baa364` |

## Comprobaciones

- 854 pruebas, secretos, actionlint y partición correctos; revisión independiente de los catorce workflows y de los siete cambios de pin.
- CI de los PR correcto antes de integrar. Se comprobó identidad de árbol para los seis merges consumidores, la implementación y la activación central. Los nuevos runs automáticos de CI tras un merge no cambian esa evidencia sobre árboles idénticos; no se presentan como terminados si todavía siguen ejecutándose.
- Admisión pausada durante cada corte, sin workers/publicadores activos al cambiar los pins; ambos workflows reactivados en todos los repositorios.
- Verificados los catorce pins en las ramas por defecto. Todos apuntan a `5381ed0582cf98dde8a7863486a775992af62c76`.
- Siete workers reales de la versión desplegada terminaron correctamente. Cada artifact contiene exclusivamente `result.json`, con `model_ok=true` y el head esperado.
- Se releyeron los siete comentarios: documento v1 íntegro, memoria schema 3, SHA correcto y cobertura completa. Sin solicitudes pendientes en los PR de despliegue.
- Los seis despachos de reconciliación posteriores al despliegue terminaron correctamente. No se cambiaron permisos, credenciales ni configuración de las aplicaciones consumidoras.

| Repositorio | Worker verificado | Artifact |
| --- | --- | --- |
| goncloud-pr-review | [43779552707](https://github.com/gon0801/goncloud-pr-review/actions/runs/43779552707) | `14187996366` |
| goncloud-openclaw | [43779568739](https://github.com/gon0801/goncloud-openclaw/actions/runs/43779568739) | `14188305193` |
| goncloud-hermes | [43779570539](https://github.com/gon0801/goncloud-hermes/actions/runs/43779570539) | `14188020655` |
| goncloud-motor-conf | [43779582868](https://github.com/gon0801/goncloud-motor-conf/actions/runs/43779582868) | `14187349519` |
| motor-sandbox | [43779580726](https://github.com/gon0801/motor-sandbox/actions/runs/43779580726) | `14188046269` |
| goncloud-motor | [43779635213](https://github.com/gon0801/goncloud-motor/actions/runs/43779635213) | `14187976573` |
| goncloud-Orbit | [43781330621](https://github.com/gon0801/goncloud-Orbit/actions/runs/43781330621) | `14188860150` |

## Observaciones Low y límites

La aprobación de C1–C7 se mantiene. No quedaron bloqueadores operativos. Se registran estas observaciones; no se declaran corregidas:

- **F2 del PR central #175:** la captura histórica de 201 runs y la sonda posterior permanecen locales, por lo que aquella evidencia no puede regenerarse íntegramente con los archivos versionados. Las regresiones de historial mixto y recuperación sí están versionadas y pasaron.
- **F3 del PR central #175:** los comandos de reproducción históricos contienen rutas absolutas del checkout del revisor. Es una limitación de portabilidad de la documentación.
- **F4 del PR central #175:** un texto histórico sobre la ubicación local de los informes puede resultar ambiguo después de incorporarlos en #175. No describe un problema de activación.
- **OpenClaw #385 y motor-conf #41:** recomendación preventiva de añadir un guard permanente de igualdad de pins. En este despliegue ambos pins fueron comprobados iguales, de forma independiente y tras integrar.

La segunda revisión independiente mantuvo APPROVE y clasificó F2/F3 como limitaciones documentales aceptadas, F4 como ambigüedad histórica y los guards como recomendaciones no bloqueantes. La revisión funcional del despliegue no afirma que no exista ninguna observación.

## Estado al cierre

Los nueve PR de esta entrega están fusionados. El checkout principal está en `167ea7b42538e92af915d842f449d33809be47b9`; se conservaron los archivos locales preexistentes y copias de los informes idénticos que pasaron a estar versionados.

Al comprobar la actividad había un worker de Motor para el PR #499, ajeno a este despliegue. Se dejó continuar. No hay solicitudes pendientes en los siete PR comprobados; no se confunde la actividad de otros PR con trabajo pendiente de esta entrega.

La espera más larga fue el [gate de Orbit](https://github.com/gon0801/goncloud-Orbit/actions/runs/43778235559), que terminó en éxito antes del merge. Los dos Low documentales descritos arriba permanecen como limitaciones conocidas.

Evidencia detallada: [JSON de cierre](2026-11-15-tn-deploy-evidence.json). Informes publicados: [aprobación de C1–C7](2026-11-15-tn-fixes-rereview.md) y [registro](../evidence/reviewer/tn-fixes-approval.md).
