# MANTENIMIENTO — Calculadora Fiscal Notarial

**Producto:** `calculadora-fiscal.expatadvisormx.com`
**Repositorio:** `Pvrolomx/calculadora-fiscal-notarial`
**Versión protocolo:** v1.0 (18/05/2026)
**Mantenedor responsable:** Senior asignado · Autorización de edición de tablas embebidas: El Arquitecto

---

## 🎯 Propósito

Esta calculadora depende de datos fiscales oficiales que cambian con calendario fiscal mexicano: tablas ISR (Anexo 8 RMF), tabla de actualización Art. 121 (Anexo 9 RMF), INPC mensual (INEGI), UDIs (Banxico), tasas estatales del 5% cedular y, eventualmente, reformas a LISR.

Sin un protocolo de mantenimiento explícito, las tablas embebidas se desactualizan en silencio y la calculadora pierde fidelidad fiscal sin que nadie lo note hasta que alguien audita contra DOF.

Este documento define **qué revisar, cuándo, contra qué fuente, y quién** para mantener la calculadora alineada con la regulación vigente.

---

## ⚠️ Regla fundamental

> Las tablas embebidas (`INPC`, `UDIS`, `TABLA_ISR_2020`, `TABLA_ISR_2023`, `TABLA_ISR_2026`, etc.) son **intocables sin autorización explícita del Arquitecto**.
>
> Este protocolo **NO autoriza ediciones automáticas**. Define cuándo escalar al Arquitecto con la justificación documentada (delta vs DOF, fuente oficial citada, caso de validación corrido).

El flujo correcto siempre es: detectar desalineación → preparar reporte de auditoría → escalar al Arquitecto → recibir autorización explícita → briefear al Junior con la edición específica → validar contra caso obligatorio → push.

---

## 📅 Los cuatro hitos

### 🟢 HITO 1 — Auditoría de Cierre de Año (1ª semana de enero)

**Disparador:** publicación de la nueva RMF en DOF.
**Fecha histórica de publicación:** 28 de diciembre del año anterior (RMF 2024 → 27-dic-2023, RMF 2025 → 30-dic-2024, RMF 2026 → 28-dic-2025).

**Qué se revisa:**

1. **Nueva tarifa anual ISR (Anexo 8 RMF, sección C.II — Art. 152 LISR)**
   Comparar contra `TABLA_ISR_2026` (y agregar `TABLA_ISR_2027` cuando aplique).
   Fuente: `https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/documentos[AÑO]/rmf/anexos/Anexo-8-RMF-[AÑO]_DOF-[FECHA].pdf`

2. **Lógica de selección `getTablaISR(year)`**
   Agregar el ramal del nuevo año si la tabla anterior dejó de aplicar. Patrón actual:
   ```js
   if (year <= 2022) return TABLA_ISR_2020;
   if (year <= 2025) return TABLA_ISR_2023;
   return TABLA_ISR_2026;
   ```

3. **Tasas estatales del 5% cedular** — revisar si algún estado modificó su tasa (raro, pero ha pasado en Jalisco, Nayarit y Quintana Roo en años anteriores).

4. **Nueva tasa de recargos LIF** — para `isabi.html` si la usa.

**Quién:** Senior detecta y escala → Arquitecto autoriza → Junior edita.

**Tiempo estimado:** 2–3 horas (auditoría + edición + validación).

**Entregable:** commit `fix(isr): alinear TABLA_ISR_[AÑO] con Anexo 8 RMF [AÑO] (DOF [fecha])` o equivalente.

**Referencia histórica:** la primera auditoría formal contra Anexo 8 ocurrió el 18-mayo-2026 — encontró 10/11 tramos desalineados en `TABLA_ISR_2026` (commit `610b987`). El protocolo nace de esa lección: si se hubiera hecho en enero, el error no habría vivido 5 meses.

---

### 🟡 HITO 2 — Auditoría de Cierre Fiscal (abril–mayo)

**Disparador:** publicación del Anexo 9 RMF (Art. 121 LISR — opción de actualización de deducciones).
**Fecha histórica de publicación:** marzo-abril del año en curso. RMF 2025 → 7-abr-2025. El Anexo 9 sale **siempre después** del resto de la RMF porque requiere el INPC consolidado del año anterior.

**Qué se revisa:**

1. **Tabla del Anexo 9 (factor de actualización Art. 121)**
   Si la calculadora usa una tabla embebida para el costo mínimo Art. 121 (10% sobre precio de venta), validar contra el Anexo 9 oficial.
   Fuente: `https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/documentos[AÑO]/rmf/anexos/Anexo9_RMF[AÑO]-DOF-[FECHA].pdf`

2. **Tabla `INPC` embebida — 12 meses del año anterior consolidados**
   Verificar que la tabla `INPC` en `isr.html` tiene los 12 meses completos del año recién cerrado. Fuente primaria: `https://www.inegi.org.mx/temas/inpc/`. Backup Banxico: `https://www.banxico.org.mx/SieInternet/...idCuadro=CP154`.

3. **Caso de validación obligatorio** — re-correr el caso del HO para confirmar que la calculadora sigue dando ~$66,036 (rango $65,500–$66,500) después de las posibles ediciones de los puntos 1 y 2.

4. **Modificaciones RMF acumuladas Q1** — leer las 2-3 primeras versiones modificatorias del año por si tocaron Capítulo 3 (regla 3.15.x — enajenación de inmuebles).
   Fuente: `https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/normatividad_rmf_rgce[AÑO].html`

**Quién:** Senior auditoría. Si hay edición de tabla → escala al Arquitecto.

**Tiempo estimado:** 1–2 horas si no hay cambios; 2–4 horas si hay ediciones.

---

### 🔵 HITO 3 — Monitoreo INPC Mensual (día 11 de cada mes)

**Disparador:** publicación del INPC del mes anterior por INEGI (día 10 hábil del mes siguiente).

**Qué se revisa:**

- Confirmar que la tabla `INPC` embebida en `isr.html` (línea ~737) tiene el último mes publicado.
- Si falta, agregarlo en una sola edición de una línea.

**Quién:** Junior. Es trabajo mecánico.

**Tiempo estimado:** 5–10 minutos.

**Nota de automatización:** este hito es candidato natural para automatización. Un script que descargue el INPC desde INEGI cada día 11 y abra un PR si la tabla está desactualizada eliminaría la fricción humana. Pendiente como T-futuro.

---

### 🔴 HITO 4 — Vigilancia Reactiva (Reforma Fiscal)

**Disparador:** Reforma fiscal en el Congreso. Calendario típico:

- **Septiembre:** Ejecutivo presenta el Paquete Económico
- **Octubre–noviembre:** discusión en Cámara de Diputados y Senado
- **Diciembre:** publicación de la reforma en DOF (si se aprueba)
- **1° de enero del año siguiente:** entrada en vigor

**Qué se revisa cuando ocurra:**

- Cambios estructurales a LISR Arts. 120-126 (enajenación de inmuebles — corazón de la calculadora)
- Cambios a Art. 152 (tarifa anual)
- Cambios a Art. 161 (extranjeros — opción 35% sobre ganancia)
- Cambios a Art. 93 fracción XIX (exención casa habitación)
- Cambios a Art. 121 (costo mínimo 10%)
- Cambios a Art. 158 (extranjeros — opción 25% sobre ingreso)

**Quién:** El Arquitecto decide qué auditar; Senior implementa.

**Tiempo estimado:** variable según magnitud del cambio. Una reforma estructural puede implicar reescribir parcialmente `calcularISR()` — y eso, por regla absoluta, escala automáticamente al Arquitecto.

---

## 📋 Checklist rápido — uso operativo

Cuando arranques un mantenimiento, sigue este orden:

- [ ] Identificar el hito que aplica (1, 2, 3 o 4)
- [ ] Descargar la fuente oficial DOF/SAT/INEGI/Banxico correspondiente
- [ ] Extraer los valores y comparar contra los embebidos en `isr.html`
- [ ] Generar reporte de auditoría con delta, fuente citada, y casos afectados
- [ ] Si hay desalineación → escalar al Arquitecto con el reporte
- [ ] Recibir autorización explícita antes de cualquier edición
- [ ] Briefear al Junior con HO detallado (incluye los valores oficiales completos)
- [ ] Validar contra caso obligatorio post-edición
- [ ] Commit con mensaje que cite la fuente DOF y fecha
- [ ] Reportar al Arquitecto como documento (SHA, diff, validación, conteos de preservación)

---

## 🗂️ Fuentes oficiales — referencia rápida

| Recurso | URL canónica |
|---|---|
| Portal SAT — Normatividad RMF/RGCE | `https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/normatividad_rmf_rgce[AÑO].html` |
| RMF anual (PDF) | `.../documentos[AÑO]/rmf/rmf/RMF_[AÑO]-DOF-[FECHA].pdf` |
| Anexo 8 (Tarifas ISR) | `.../documentos[AÑO]/rmf/anexos/Anexo-8-RMF-[AÑO]_DOF-[FECHA].pdf` |
| Anexo 9 (Tabla Art. 121) | `.../documentos[AÑO]/rmf/anexos/Anexo9_RMF[AÑO]-DOF-[FECHA].pdf` |
| INPC INEGI (tema completo) | `https://www.inegi.org.mx/temas/inpc/` |
| INPC INEGI (serie mensual descargable) | `https://www.inegi.org.mx/app/indicesdeprecios/Estructura.aspx?idEstructura=112001700030` |
| INPC Banxico SIE (backup) | `https://www.banxico.org.mx/SieInternet/consultarDirectorioInternetAction.do?sector=8&accion=consultarCuadro&idCuadro=CP154` |
| DOF (búsqueda de publicaciones) | `https://dof.gob.mx/` |

---

## 🧪 Caso de validación obligatorio

Toda edición de tablas o motor **debe validarse contra este caso** antes del push:

| Campo | Valor |
|---|---|
| Fecha adquisición | 26/07/2022 |
| Precio adquisición | $3,485,000 |
| Fecha enajenación | 15/05/2026 |
| Precio enajenación | $5,087,500 |
| % Terreno/Construcción | 20/80 |
| Comisión | $814,000 |
| Enajenantes | 2 |
| Estado | Jalisco |
| Casa habitación | ✅ |
| Aplica exención | ❌ |

**ISR esperado:** ~$66,036.04 — **rango aceptable:** $65,500–$66,500.

**Validación correcta:** motor JS en browser (Playwright headless o manual). El archivo `test_isr.py` del repo **NO es el árbitro** — es un aproximado independiente que puede divergir del motor real.

**Fuera de rango → NO push → escalar al Senior o al Arquitecto según corresponda.**

### 🧪🧪 Suite de regresión ampliada — OBLIGATORIA tras cambios de motor

Además del caso único de arriba, correr el **golden set de 7 casos**: `FISCALIZACION_golden_set.md` + `FISCALIZACION_golden_set.json`. Cubre lo que el caso único no toca: exención parcial (Art. 93 fr. XIX), **mejoras con depreciación** (Art. 124/205), extranjero 25%/35% (Art. 160), y bordes (exención total, mejoras sin fecha, regresión). El `.md` trae el procedimiento de corrida (server local + browser) y el criterio de paso (`|obtenido − esperado| < $1`).

- **Última corrida: 08-ago-2026 → 7/7 al centavo** (INPC venta 145.131).
- ⚠️ **Los `esperado` dependen del INPC/UDI vigente.** Si se actualiza una tabla, RECALCULAR los esperados antes de correr (el fundamento de cada esperado está verificado contra fuente + debate + CX en el `.md`).

---

## 📓 Bitácora de mantenimientos

Cada mantenimiento ejecutado deja registro aquí (en orden cronológico inverso, más reciente arriba):

| Fecha | Hito | Edición | Commit | Responsable |
|---|---|---|---|---|
| 21-may-2026 | T-32 | Portada (`index.html`) — dos ajustes de texto: firma footer `duendes.app 2026` → `Colmena 2026`; subtítulo header `Bahía de Banderas · Jalisco · Nayarit` → `Jalisco y Nayarit` (opción b con "y", coincide con tarjeta ISABI). Texto puro, sin JS ni motor. Enlace CalcPro del footer (T-31) intacto — comillas anidadas verificadas | `d9eecfe` | CD05 Senior + CD06 Junior |
| 21-may-2026 | T-31 | Portada (`index.html`) reducida de 4 a 2 tarjetas — elimina tarjetas IVA Notarial y CalcPro del grid. CalcPro pasa a enlace discreto en footer (opacidad 0.5 + hover). `iva.html` y `calcpro.html` siguen vivos y accesibles por URL directa (solo se ocultan de portada — decisión Arquitecto opción a, NO borrar). Solo `index.html` tocado. Renumerado de T-25 (HO original CD04) por colisión con nota TC+1; protocolo nuevo: CD04 Supervisor describe tarea sin número, numeración canónica la asigna quien ejecuta contra esta bitácora | `d498c8a` | CD05 Senior + CD06 Junior |
| 21-may-2026 | T-30 | Panel comisión% (`#comisionPctPanel`) cierra con click-outside — espejo de T-29 para el segundo panel (mismo problema UX: única salida sin monto = flechita). Opción A (duplicar, no generalizar) + A1 (guard lee `display`, sin variable de estado — decisión Arquitecto). Nuevo `cerrarComisionPct()`; listener propio; fila con `id="comisionPctToggleRow"`; switch `CLICK_OUTSIDE_CIERRA_COMISION`. Coexiste con listener USD (T-29) sin interferencia. **Hallazgo V11:** el estado de coexistencia (ambos paneles abiertos) ES alcanzable vía llamadas programáticas directas a los toggles (sin click que burbujee → listeners no intervienen); validado con datos que un click afuera desde ese estado cierra AMBOS limpiamente. Inicialmente se infirió "imposible por diseño" — la verificación demostró que sí es alcanzable y está cubierto. Dos switches independientes (USD + comisión%), desactivables por separado. Validar tacto celular | `082841c` | CD05 Senior + CD06 Junior |
| 21-may-2026 | T-29 | Panel USD cierra con click-outside (mejora UX móvil) — antes solo cerraba con flechita o botón "usar monto" (disabled sin monto), única salida molesta en celular. Nuevo `cerrarUSD()` extrae lógica de cierre duplicada; listener `document.click` cierra al tocar fuera (sin limpiar campos); guard `CLICK_OUTSIDE_CIERRA_USD` para desactivar sin revertir. Fila USD con `id="usdToggleRow"` — guard por ID, inmune a orden DOM (hay 2 `.usd-toggle-row`: USD 467 y comisión% 605). Abrir comisión% cierra USD (intencional). Bugs clásicos descartados con datos: abre-cierra por propagación (3 puntos medición) y listener múltiple. Validar tacto en celular | `e10efc2` | CD05 Senior + CD06 Junior |
| 20-may-2026 | T-28 | Endpoint `/api/tc` — serverless proxy a Banxico SF43718 (FIX USD/MXN). Elimina llamada directa browser→Banxico (bloqueada CORS) y token hardcoded en HTML cliente (`adca3040…`, que además estaba MUERTO — devolvía "Token inválido"). Token ahora desde env var `BANXICO_TOKEN` (proyecto calculadora, configurado por Arquitecto). `vercel.json`: declara function (128MB/10s). Cache 30min edge. Fallback a captura manual si `tc:null`. Verificado vivo post-deploy: `{"tc":17.2938,"fecha":"20/05/2026"}` | `4379883` | CD05 Senior + CD06 Junior |
| 20-may-2026 | T-24 (H-06) | Fix doble división de comisión — `comisionActualizada` entraba como `comision / numEnajenantes` (línea 1324) Y se dividía otra vez vía `utilidadGravable / numEnajenantes` (línea 1441), mientras terreno/construcción/mejoras solo se dividían una vez → comisión sub-deducida, ganancia inflada en ~comisión/2 con 2+ enajenantes. Fix: comisión entra COMPLETA, división única en 1441. Árbitros: PDF notarial Castro (ganancia $610k, ISR $213k extranjero sin RFC) + desglose interno V1 residente. Caso validación estándar recalibrado ($66,034→$25,275, valor previo estaba calibrado con el bug) | `f909d57` | CD05 Senior + CD06 Junior |
| 19-may-2026 | Hito retroactivo | Reemplazo total `const UDIS` — 373 valores canónicos Banxico API SP68257/CP150, may-1995→may-2026, 6 decimales; corrige 2021-04 (6.772368→6.773632) | `f4b0ab7` | CD04 Senior + CD05 Junior |
| 18-may-2026 | Hito retroactivo | `const UDIS` histórico 2020-2023 — 48 valores canónicos día 10, Banxico SIE CP150 vía ikiwi | `cae8314` | CD04 Senior + CD05 Junior |
| 18-may-2026 | Hito retroactivo | Corrección `const UDIS` — valores canónicos Banxico SIE CP150 2024-2026 (fix bug crítico exención Art. 93-XIX LISR inflada ~16×) | `e587f21` | CD03 Supervisor + CD04 Senior |
| 19-may-2026 | T-22 | Uso mixto habitación/comercial — nuevo input `pctUsoComercial`, fórmula `IVA = precioVenta × pctConstruccion × pctUsoComercial × 0.16`, fix `Number.isNaN` (bug `|| 100` atrapado pre-push por V4 edge), patrón `onLocalComercialChange()` | `ba1873d` | CD04 Senior + CD05 Junior |
| 19-may-2026 | Hito H-05 | Fix bug IVA local comercial — cálculo corregido a `precioVenta × pctConstruccion × 0.16` (Art. 9-I LIVA exime suelo); nota visual Art. 33 LIVA; label UI y texto PDF actualizados | `f3946d8` | CD04 Senior + CD05 Junior |
| 18-may-2026 | Hito 1 (retroactivo) | Corrección `TABLA_ISR_2026` — 10/11 tramos alineados con Anexo 8 RMF 2026 (DOF 28-dic-2025) | `610b987` | CD03 Senior + Junior |

---

## 🔍 Hallazgos de Auditoría Conceptual (NotebookLM)

Esta sección registra hallazgos de la auditoría conceptual del motor contra LISR/RLISR/CFF/RMF realizada vía NotebookLM con el documento `05_Logica_Fiscal_Calculadora_v1.md` y fuentes oficiales cargadas. **Estos hallazgos NO siempre se traducen en ediciones de código** — algunos son notas legales que el Arquitecto usa en asesoría directa con clientes.

### H-01 · Comisión inmobiliaria — deducción 100% por un solo enajenante

**Fecha hallazgo:** 19-may-2026
**Fuente:** Auditoría NotebookLM, punto abierto #3 del documento `05`
**Sección del motor afectada:** 3.7 (actualización y división de comisión)

**Resumen del hallazgo:**

La división de la comisión inmobiliaria entre el número de enajenantes — implementada actualmente en el motor — **no proviene del Art. 126 LISR** como mi documento de lógica fiscal v1 indicaba erróneamente. El fundamento correcto es el **Art. 201 RLISR**, que ordena la división proporcional **únicamente cuando no se puedan identificar las deducciones que corresponden a cada copropietario**.

**Cita literal Art. 201 RLISR:**

> "En el caso de que no pudieran identificarse las deducciones que correspondan a cada copropietario, éstas se harán en forma proporcional a los derechos de copropiedad."

**Implicación práctica:**

Si el comprobante fiscal y el flujo de pago identifican a un solo copropietario como pagador real de la comisión inmobiliaria, **ese enajenante puede deducir el 100% de la comisión** — la división proporcional es subsidiaria, no obligatoria.

**Aplicación en escenarios de exención mixta (caso de oro EA):**

Cuando dos enajenantes venden y uno aplica exención por casa habitación (Art. 93-XIX) y el otro no, asignar el 100% de la comisión al **enajenante no-exentante** reduce su utilidad gravable y por tanto su ISR. El enajenante exentante no se ve afectado (su ISR sigue siendo $0 por la exención). El ahorro puede ser parcial o llegar al **ISR total = $0** cuando la comisión total iguala o supera la utilidad bruta del no-exentante.

**Condición matemática para llegar a ISR = $0:**

```
comisión_total ≥ (precio_venta / 2) − (costo_actualizado / 2)
```

O dicho más simple: comisión total ≥ utilidad bruta de un enajenante.

**Decisión del Arquitecto (19-may-2026):**

**Calculadora NO se modifica.** El motor mantiene división proporcional como default (postura conservadora SAT-friendly). La asesoría sobre esta optimización se hace **manualmente por El Arquitecto** en el cálculo cliente por cliente cuando aplique.

**Acción operativa para El Arquitecto:**

Cuando un cliente presente caso de **dos enajenantes con exención mixta**:
1. Correr la calculadora con la configuración estándar (división proporcional)
2. Verificar si la comisión, asignada 100% al no-exentante, mata su ISR
3. Calcular manualmente el escenario con asignación concentrada
4. Asesorar al cliente para que la factura se emita a nombre del no-exentante y el flujo de pago sea consistente
5. Conservar comprobantes para defender la deducción concentrada ante SAT

**Requisitos documentales para defender la deducción concentrada:**

- Factura CFDI de la comisión emitida exclusivamente a nombre del enajenante pagador
- Comprobante de pago bancario que muestre el flujo desde la cuenta del enajenante pagador
- Consistencia del nombre en cláusula del contrato de servicios inmobiliarios
- Planeación pre-cierre (no se puede retro-aplicar después de la operación)

**Cuándo NO usar esta estrategia:**

- Cuando ambos enajenantes exentan: irrelevante (ambos ISR = 0 sin importar comisión)
- Cuando ninguno exenta: la optimización es marginal (~5-15% ahorro), evaluar caso a caso
- Cuando la factura ya fue emitida a nombre de ambos: no se puede modificar retroactivamente

**Tareas pendientes derivadas:**

- ~~T-13~~ Modificación del motor para soportar asignación manual de deducciones por enajenante — **descartada** por decisión del Arquitecto (19-may-2026)
- T-14 (futura) Actualización de `05_Logica_Fiscal_Calculadora_v1.md` a v1.1 con cita correcta Art. 201 RLISR

### H-02 · Restricción temporal de 3 años para exención casa habitación

**Fecha hallazgo:** 19-may-2026
**Fuente:** Auditoría NotebookLM adicional A-01 (derivada del punto abierto #9 del documento `05`)
**Sección del motor afectada:** 3.10 (exención casa habitación Art. 93-XIX LISR)

**Resumen del hallazgo:**

El Art. 93 fracción XIX inciso a) LISR establece literalmente que la exención de casa habitación **solo aplica si el contribuyente no enajenó otra casa habitación con exención en los 3 años inmediatos anteriores**. El motor calcula la exención sin validar esta restricción, lo cual puede generar cálculos optimistas que el notario o el SAT después rechacen.

**Cita literal Art. 93 fracción XIX inciso a) LISR:**

> "La exención prevista en este inciso será aplicable siempre que durante los tres años inmediatos anteriores a la fecha de enajenación de que se trate el contribuyente no hubiere enajenado otra casa habitación por la que hubiera obtenido la exención prevista en este inciso."

**Hallazgos sub-derivados de NotebookLM:**

1. **Cero excepciones al plazo.** No hay supuestos de fuerza mayor, divorcio, ni traslado laboral que liberen al contribuyente. Postura conservadora respaldada por ausencia de excepción normativa.

2. **El notario tiene obligación legal de consultar al SAT.** El Art. 93 LISR ordena al fedatario verificar en el portal SAT y dejar constancia en la escritura. Si no consulta, asume responsabilidad solidaria.

3. **Discrepancia ley vs RMF.** El Art. 93 LISR dice "cinco años" (residuo histórico). La regla 3.11.4 RMF armoniza a "tres años" para fines operativos del notario. La regla operativa correcta es 3 años.

4. **Doble vía de acreditación.** El contribuyente manifiesta bajo protesta + el notario consulta el portal SAT + se imprime el resultado en la escritura. Las dos vías deben cumplirse.

5. **Sanción por aplicación indebida (Art. 21 + Art. 76 CFF):** ISR omitido + actualización + recargos sobre total + **multa del 55% al 75% de las contribuciones omitidas**. En operaciones típicas, la sanción total puede llegar a 2-3x el ISR que se intentó evitar.

**Decisión del Arquitecto (19-may-2026):**

**Opción D — Documentación H-02 + warning visual al motor.** La calculadora se modifica para agregar un warning informativo (no bloqueante) que aparezca cuando el usuario active la exención. El cálculo no cambia. El warning educa al usuario y blinda legalmente a EA.

**Acción operativa para El Arquitecto:**

Cuando un cliente presente caso de **exención por casa habitación**:
1. Preguntar directamente: "¿Ha vendido otra casa habitación con exención en los últimos 3 años?"
2. Si la respuesta es sí o ambigua → la exención NO aplica, recalcular sin exención
3. Si la respuesta es no → asesorar para que la manifestación bajo protesta esté correctamente preparada antes del cierre notarial
4. Coordinar con el notario para asegurar que la consulta SAT se haga y conste en escritura
5. Documentar todo en el expediente del cliente

**Tareas pendientes derivadas:**

- T-15 Modificación motor — agregar warning visual no-bloqueante al activar exención (mini-HO para Senior)
- T-16 Actualizar `05_Logica_Fiscal_Calculadora_v1.md` a v1.1 — agregar referencia a H-02 en sección 3.10 y en limitaciones §7

### H-03 (CANDIDATO — EN VALIDACIÓN) · Opción C "Tarifa Art. 152" para extranjeros sin respaldo legal

**⚠️ ESTATUS: HALLAZGO EN VALIDACIÓN — NO APLICAR EN MOTOR NI EN ASESORÍA HASTA CONFIRMAR**

**Fecha hallazgo:** 19-may-2026
**Fuente primaria:** Auditoría NotebookLM punto abierto #5 + validación cruzada A-02
**Validación requerida:** Debate Colmena multi-IA + consulta con fiscalista humano especializado en residentes en el extranjero
**Sección del motor potencialmente afectada:** 3.15 (cálculo ISR para extranjero — Opción C)

**Resumen del hallazgo preliminar:**

NotebookLM concluyó en dos pasadas independientes (la primera y una validación cruzada con prompt afilado) que **la Opción C del motor — aplicar tarifa progresiva Art. 152 con anualización a residentes en el extranjero por enajenación de inmuebles — no tiene fundamento en el marco legal vigente**.

**Citas literales de NotebookLM:**

- **Art. 161 LISR** se limita expresamente a "acciones o títulos valor": *"Tratándose de la enajenación de acciones o de títulos valor..."*. La mención a inmuebles en este artículo solo aplica para determinar fuente de riqueza de un título valor, no para venta directa de bien raíz.

- **Art. 160 LISR** (que sí regula enajenación de inmuebles por extranjeros) ordena solo dos opciones: 25% sobre ingreso bruto, o **"tasa máxima"** (35% — no la tarifa progresiva) sobre la ganancia neta.

- **RMF Capítulo 3.18** (residentes en el extranjero): sin reglas operativas que modifiquen o expandan las dos opciones del Art. 160.

- **RLISR** (Arts. 214, 280): sin reglas que permitan anualización para extranjeros.

**Reconocimiento explícito de NotebookLM sobre límite de fuentes:**

> "Si existe alguna práctica notarial que permita la anualización a extranjeros, no localicé respaldo formal para la misma en las fuentes legales vigentes."

NotebookLM no tiene cargada jurisprudencia SJF, criterios normativos SAT no publicados, oficios, consultas vinculantes, ni doctrina. Esto **no significa que NotebookLM se equivoque** — significa que la conclusión está basada en fuentes textuales y puede haber capas adicionales (práctica, jurisprudencia) que requieren validación humana.

**Por qué este hallazgo NO se cierra con NotebookLM solo:**

1. **Impacto reversible**: si se elimina la Opción C del motor y resulta que sí había sustento vía jurisprudencia, perjudicaría a clientes con derecho a opción más barata.

2. **Impacto irreversible**: si se deja la Opción C y NotebookLM tiene razón, el motor sigue ofreciendo cálculos sin fundamento legal a clientes extranjeros.

3. **Decisión fuera del alcance de Supervisor/Senior**: requiere consulta con fiscalista especializado en régimen de extranjeros + verificación de práctica notarial real.

**Plan de validación pendiente:**

1. **Debate Colmena multi-IA** sobre el alcance del Art. 160 LISR para extranjeros — exigir que cada IA cite fuentes literales y reconozca cuándo está inventando práctica
2. **Consulta con fiscalista humano** de la red EA especializado en CDI y régimen de no residentes
3. **Revisión histórica**: ¿hay cierres EA pasados donde el notario aplicó Opción C sin que SAT lo rechazara?
4. **Investigación de origen**: ¿quién fundamentó originalmente la Opción C en el motor y con qué soporte?

**Decisión del Arquitecto (19-may-2026):**

**Hallazgo queda en pausa documentada.** Calculadora no se modifica. No se aplica en asesoría a clientes. Pendiente debate Colmena + validación humana antes de decidir si:

- Eliminar Opción C del motor
- Agregar warning informativo (similar a H-02)
- Mantener como está documentando justificación
- Permitir Opción C solo bajo condiciones específicas (representante + retención notario)

**Tareas pendientes derivadas:**

- T-17 Debate Colmena multi-IA sobre Art. 160 LISR — coordinado por Arquitecto
- T-18 (futura — solo si T-17 confirma) Decisión de acción sobre Opción C en motor
- T-19 (futura — solo si se confirma hallazgo) Auditoría de cierres EA pasados con extranjeros que usaron Opción C

### H-04 · Pérdida fiscal del extranjero — liberación de retención 25% por notario

**Fecha hallazgo:** 19-may-2026
**Fuente:** Auditoría NotebookLM punto abierto #7 del documento `05`
**Sección del motor afectada:** 3.15 (cálculo ISR para extranjero — escenario pérdida)
**Categoría:** Oportunidad fiscal documentada (sin modificación al motor)

**Resumen del hallazgo:**

El motor selecciona correctamente la Opción B (35% sobre ganancia = $0) cuando el extranjero tiene pérdida fiscal. NotebookLM trajo cita literal del Art. 160 LISR confirmando que la ley **explícitamente contempla** este escenario y que el notario puede liberar la retención del 25% bajo su responsabilidad.

**Citas literales Art. 160 LISR:**

> "El impuesto se determinará aplicando la tasa del 25% sobre el total del ingreso obtenido, sin deducción alguna."

> "En las enajenaciones que se consignen en escritura pública no se requerirá representante en el país para ejercer la opción a que se refiere el párrafo anterior."

> "Los notarios, jueces, corredores y demás fedatarios calcularán el impuesto bajo su responsabilidad, lo harán constar en la escritura y lo enterarán mediante declaración... **aun cuando no haya impuesto a enterar**."

**Implicaciones operativas para EA:**

1. **Cliente extranjero con pérdida fiscal real** puede tributar bajo Opción B sin retención del 25%
2. **No requiere representante designado** — la operación en escritura pública por sí sola habilita la opción
3. **El notario decide bajo su responsabilidad** — EA debe proveer documentación sólida (avalúos, comprobación de costo) para que el notario tenga base
4. **Persiste obligación de declaración** aunque ISR = $0 — no es invisibilidad fiscal

**Corrección al documento `05` (lógica fiscal v1):**

NotebookLM detectó error en mi documento: cito Art. 158 como fundamento del 25% para extranjeros, pero **el Art. 158 regula arrendamiento**. El fundamento correcto es Art. 160 LISR. Esto va a T-16 (actualización a v1.1).

**Ejemplo de impacto fiscal:**

Cliente compra 2022 a $5M, vende 2026 a $5.8M (apreciación nominal 16% en 4 años). Costo actualizado por INPC = $5.93M (factor 1.186). Resultado: pérdida fiscal $130k.

- Notario aplicando retención ciega 25%: ISR = $1,450,000
- Notario aplicando Opción B con documentación EA: ISR = $0
- **Diferencia: $1,450,000 a favor del cliente**

**Decisión del Arquitecto (19-may-2026):**

**Calculadora NO se modifica** — el motor ya selecciona Opción B correctamente. Esta oportunidad se gestiona vía **asesoría humana en pre-cierre** con documentación robusta para el notario.

**Acción operativa para El Arquitecto:**

Cuando llegue cliente extranjero con caso de **enajenación con utilidad cercana o negativa** después de actualización por INPC:

1. Correr la calculadora con datos reales
2. Verificar que el motor sugiere Opción B con resultado $0 o muy bajo
3. **Preparar paquete documental para el notario:**
   - Avalúo bancario reciente (idealmente del banco fiduciario o uno designado por SAT)
   - Comprobación literal del costo de adquisición histórico (escritura previa)
   - Comprobantes de inversiones en mejoras con CFDI
   - Comprobantes de comisión inmobiliaria a nombre del enajenante
4. **Negociar con el notario** la aplicación de Opción B en lugar de retención ciega 25%
5. **Asegurar declaración** aunque sea informativa con ISR = $0
6. Documentar todo el expediente para protección ante revisión SAT

**Diferenciación competitiva EA:**

La mayoría de notarios aplican retención automática del 25% por pereza administrativa o aversión al riesgo. EA es el asesor que prepara documentación sólida y empuja para que la Opción B se aplique cuando favorece al cliente. **En operaciones donde aplica, el ahorro puede ser de cientos de miles a millones de pesos.**

**Tareas pendientes derivadas:**

- T-16 (actualizada) corregir cita Art. 158 → Art. 160 en sección 3.15 del doc lógica fiscal v1.1
- T-20 (futura) crear plantilla de manifestación del extranjero para opción B + checklist documental para notarios

### H-05 · IVA local comercial — cálculo incorrecto sobre valor total (debe ser solo construcción)

**Fecha hallazgo:** 19-may-2026
**Fuente:** Auditoría NotebookLM punto abierto #8 del documento `05`
**Sección del motor afectada:** 3.16 (cálculo IVA local comercial)
**Categoría:** 🚨 BUG DE CÁLCULO VERIFICADO — requiere modificación al motor

**Resumen del hallazgo:**

El motor calcula IVA sobre el **valor total** del inmueble (`precioVenta × 0.16`), pero el Art. 9 fracción I LIVA exime literalmente el suelo. Por lo tanto, el IVA del 16% solo se causa sobre el valor de la **construcción**, no sobre el terreno.

**Citas literales LIVA:**

> Art. 9 fracción I: *"No se pagará el impuesto en la enajenación de los siguientes bienes: I.- El suelo."*

> Art. 9 fracción II: *"Cuando sólo parte de las construcciones se utilicen o destinen a casa habitación, no se pagará el impuesto por dicha parte"*

> Art. 33 LIVA: *"los notarios, corredores, jueces y demás fedatarios... calcularán el impuesto bajo su responsabilidad y lo enterarán dentro de los quince días siguientes a la fecha en que se firme la escritura"*

**Errores identificados en el motor:**

1. **Aplica IVA sobre valor total (terreno + construcción)** — debe ser solo sobre construcción
2. **No considera uso mixto** (habitación + comercial) — escenario común en Vallarta
3. **Presenta el IVA como cálculo directo** sin advertir que el notario es quien lo entera bajo su responsabilidad (Art. 33 LIVA)

**Impacto numérico real:**

Caso típico Vallarta: local comercial $5,000,000 con división 20/80 terreno/construcción.

| Cálculo | IVA |
|---|---|
| Motor actual (incorrecto) | $5,000,000 × 16% = $800,000 |
| Cálculo correcto (solo construcción) | $4,000,000 × 16% = $640,000 |
| **Sobre-cálculo del motor** | **$160,000** |

En caso de uso mixto (40% comercial, 60% habitacional), el sobre-cálculo puede llegar a $544,000.

**Decisión del Arquitecto (19-may-2026): Camino B — Corrección Quirúrgica**

- **T-21 inmediata:** corregir cálculo a `IVA = precioVenta × pctConstruccion × 0.16`
- **T-22 futura:** agregar opción "Uso mixto" para prorrateo casa habitación vs comercial
- **T-23 inmediata:** agregar nota visual "IVA será calculado y enterado por el notario (Art. 33 LIVA). Monto informativo."

**Por qué la corrección es minimalista:**

El motor YA tiene la variable `pctConstruccion` calculada en la línea 1268 a partir del input del usuario. La corrección es modificar una sola línea (1440) de:

```javascript
const iva = esLocalComercial ? precioVenta * 0.16 : 0;
```

a:

```javascript
const iva = esLocalComercial ? (precioVenta * pctConstruccion * 0.16) : 0;
```

Más una nota informativa en el resultado.

**Por qué NO es como H-04:**

H-04 (pérdida fiscal del extranjero) era oportunidad fiscal donde el motor ya calculaba correctamente y faltaba asesoría humana. H-05 es un cálculo numérico incorrecto que el cliente está viendo hoy en producción. La asesoría humana no compensa porque el cliente ya tomó decisión con cifra inflada.

**Tareas pendientes derivadas:**

- T-21 Corregir cálculo IVA — HO al Senior, prioridad alta
- T-22 Agregar opción "Uso mixto" para prorrateo IVA habitación/comercial
- T-23 Agregar nota visual sobre Art. 33 LIVA (responsabilidad del notario)
- T-16 (actualizada) agregar H-05 en sección 3.16 del doc lógica fiscal v1.1

### Punto #10 · Tipo de cambio USD/MXN — CONFIRMADO sin hallazgo

**Fecha auditoría:** 19-may-2026
**Fuente:** Auditoría NotebookLM punto abierto #10 del documento `05`
**Sección del motor afectada:** Panel colapsable USD→MXN
**Categoría:** ✅ CONFIRMADO — motor implementa correctamente las opciones

**Resumen:**

NotebookLM confirmó con cita literal del Art. 20 CFF que para enajenaciones en moneda extranjera aplica el TC del **día inmediato anterior** a la causación (firma de escritura):

> Art. 20 CFF tercer párrafo: *"Para determinar las contribuciones y sus accesorios se considerará el tipo de cambio a que se haya adquirido la moneda extranjera de que se trate y no habiendo adquisición, se estará al tipo de cambio que el Banco de México publique en el Diario Oficial de la Federación el día anterior a aquél en que se causen las contribuciones."*

**Estado del motor:**

El motor implementa correctamente dos opciones en su panel USD→MXN:
1. **TC del día** — Banxico publicado el día de consulta
2. **TC del día + colchón de volatilidad** — $1 MXN/USD adicional

La segunda opción es **mejor práctica EA documentada por El Arquitecto**:

> "Todos los cálculos previos al cierre se hacen con TC del día. Le incremento $1 al menos por cuestiones de volatilidad del dólar/peso porque es mejor corregir hacia abajo que hacia arriba."

**Sin hallazgo derivado.** Motor calibrado correctamente. La fecha fiscalmente válida (día anterior a firma) la determina el notario al momento del cierre. El motor solo provee herramienta de planeación con margen de prudencia.

**Tareas pendientes derivadas:**

- T-24 (futura, no urgente) — Agregar nota explicativa al lado del toggle TC+1 indicando cuándo conviene activarlo (cuando la firma está 5+ días después del cálculo) y aclarando que el TC fiscalmente válido es el del día anterior a firma (Art. 20 CFF)

> ⚠️ NOTA DE NUMERACIÓN (CD05, 20-may-2026): existe colisión — este "T-24 (futura)" del TC+1 es distinto del T-24 (fix doble división comisión, `f909d57`) que se cerró el 20-may. El Arquitecto debe decidir renumeración. El fix de comisión es el T-24 "real" ejecutado; esta nota TC+1 debería renumerarse a T-26+.

---

### Punto #11 · Cobertura de prueba — ruta "extranjero sin RFC" no estaba en batería

**Fecha:** 20-may-2026 (descubierto durante T-24)
**Categoría:** 🟡 Hueco de cobertura cerrado

El motor tiene **tres rutas de cálculo de ISR**: (1) residente (tarifa Art. 152 vía `calcularISRTablas`, división por `numEnajenantes`), (2) extranjero con RFC (incluye opción tablas en comparación 25/35/tablas), (3) extranjero sin RFC (solo 25% bruto vs. 35% ganancia, sin tablas — gobernado por `hayEnajSinRfc()`, líneas 1805-1816).

Hasta T-24, la batería de validación solo cubría la **ruta 1 (residente)**. El caso de validación estándar nunca ejercitó `hayEnajSinRfc()`. Esto se descubrió cuando el caso Castro (extranjero sin RFC) inicialmente daba ISR $63,048 (eligiendo tablas) en vez de $213,505 (opción 35%), porque el script de prueba no activaba el checkbox `#sinRfc`.

**Estado:** el caso Castro queda como caso permanente en la batería de validación, cubriendo la ruta 3. Pendiente agregar un caso de ruta 2 (extranjero CON RFC) para cobertura completa.

---

### Punto #12 · INPC 2026-04 y 2026-05 igualados en tabla embebida

**Fecha:** 20-may-2026 (descubierto durante T-24)
**Categoría:** 🟡 Dato pendiente de actualización (no es bug)

La tabla `INPC` embebida tiene `'2026-04': 145.831` y `'2026-05': 145.831` — valores idénticos. Esto hace que el factor de actualización de comisión sea 1.0000 cuando `fechaComision` cae en abril y `fechaVenta` en mayo 2026. **No es bug** — INEGI aún no publicaba el INPC de mayo 2026 al momento de la última actualización de la tabla, por lo que mayo quedó provisionalmente igualado a abril.

**Resolución:** cuando INEGI publique el INPC de mayo 2026 (~24-jun-2026, segunda quincena), actualizar `'2026-05'` con el valor real. Esto es exactamente el tipo de actualización que el monitoreo INPC mensual (Hito 3) debe capturar. Ver tareas pendientes de automatización PI.

---

### H-06 · Factor INPC — precisión completa vs. convención notarial 4 decimales

**Fecha hallazgo:** 22-may-2026
**Fuente:** T-33 — diagnóstico delta $11.21 vs. motores Adán Meza y Nuviogant (caso V Marina DP 707)
**Sección del motor afectada:** `calcularISR()` línea ~1308 (`factorINPC = inpcVenta / inpcCompra`)
**Categoría:** ✅ DIFERENCIA DE CONVENCIÓN — no es bug. **Decisión Arquitecto: mantener precisión completa.**

**Resumen:** nuestro motor calcula `factorINPC` con precisión completa JS (~1.186119...). Motores notariales externos (Adán Meza, Nuviogant) redondean a 4 decimales (1.1861). Nuestro motor produce deducciones mayores e ISR menor — matemáticamente más preciso y más favorable al contribuyente.

**Impacto cuantificado** (V Marina DP 707, residente 2 enajenantes sin comisión): delta -$11.21 vs. Adán Meza.

**Decisión del Arquitecto (22-may-2026):** mantener precisión completa. Motor no se modifica.

**Protocolo de comunicación:** cuando el cliente lleve el resultado a firma notarial, explicar: *"la diferencia de ~$11-15 pesos viene de los decimales del factor INPC — nuestro motor usa precisión completa, el notario redondea a 4 decimales. Nuestro resultado es ligeramente más favorable."*

---

## 🔲 Tareas pendientes

| ID | Tarea | Disparador |
|---|---|---|
| T-10 | Actualización mensual `const UDIS` — valores 2026 (jun en adelante) | Día 10 de cada mes; Banxico API SP68257 |
| T-11 | Verificar endpoint `/api/inpc` en producción (posible bug 404 igual que `/api/udi`) | Próxima sesión |
| T-12 | Rebuild de endpoints `/api/udi` y `/api/inpc` en backend Vercel — **ahora hay molde: `api/tc.js` (T-28) es el patrón a replicar** (serverless proxy + env var `BANXICO_TOKEN`, que ya sirve para SF43718, SP68257 UDI y series INPC con el mismo token) | Decisión del Arquitecto |
| T-14 | Actualizar `05_Logica_Fiscal_Calculadora_v1.md` a v1.1 — corregir cita Art. 126→Art. 201 RLISR en sección 3.7; agregar nota del hallazgo H-01 | Próxima sesión de auditoría NotebookLM |
| T-15 | Agregar warning visual no-bloqueante de 3 años en modal de exención casa habitación | HO al Senior, prioridad alta |
| T-16 | Actualizar `05_Logica_Fiscal_Calculadora_v1.md` a v1.1 — agregar H-02 en sección 3.10 y limitaciones §7 | Próxima sesión de auditoría NotebookLM |
| T-17 | Debate Colmena multi-IA sobre alcance del Art. 160 LISR para extranjeros en enajenación de inmuebles | Coordinado por Arquitecto — H-03 candidato |
| T-18 | Decisión sobre acción en Opción C del motor — eliminar, advertir o mantener | Solo si T-17 confirma H-03 |
| T-19 | Auditoría retrospectiva de cierres EA con extranjeros que usaron Opción C | Solo si T-17 confirma H-03 |
| T-20 | Crear plantilla manifestación extranjero opción B + checklist documental para notarios | H-04 — uso en asesoría EA |
| T-21 | ~~Corregir cálculo IVA — multiplicar por pctConstruccion (Art. 9-I LIVA exime suelo)~~ | ✅ CERRADO `f3946d8` · 19-may-2026 |
| T-22 | ~~Agregar opción "Uso mixto" en formulario para prorrateo IVA habitación/comercial~~ | ✅ CERRADO `ba1873d` · 19-may-2026 |
| T-23 | ~~Agregar nota visual sobre Art. 33 LIVA (notario calcula y entera IVA)~~ | ✅ CERRADO `f3946d8` · incluido en T-21 |
| T-24 | ~~Fix doble división de comisión por enajenantes (H-06)~~ | ✅ CERRADO `f909d57` · 20-may-2026 |
| T-25 | Agregar nota explicativa al toggle TC+1 (Art. 20 CFF + mejor práctica EA) — *(antes numerada T-24, renumerada por colisión)* | Futura, no urgente |
| T-26 | Agregar caso "extranjero CON RFC" a la batería de validación (ruta 2 del motor — comparación 25/35/tablas) | Próxima sesión — cobertura |
| T-27 | Actualizar `INPC['2026-05']` con valor real cuando INEGI publique (~24-jun-2026) | Hito 3 — junio |
| T-28 | ~~Endpoint `/api/tc` — tipo de cambio en vivo (proxy Banxico, token a env var)~~ | ✅ CERRADO `4379883` · 20-may-2026 |
| T-29 | ~~Panel USD cierra con click-outside (UX móvil)~~ | ✅ CERRADO `e10efc2` · 21-may-2026 |
| T-30 | ~~Panel comisión% cierra con click-outside (espejo T-29)~~ | ✅ CERRADO `082841c` · 21-may-2026 |
| T-31 | ~~Portada: eliminar tarjetas IVA Notarial y CalcPro (CalcPro→footer)~~ | ✅ CERRADO `d498c8a` · 21-may-2026 |
| T-32 | ~~Portada: firma Colmena 2026 + subtítulo Jalisco y Nayarit~~ | ✅ CERRADO `d9eecfe` · 21-may-2026 |
| T-33 | Diagnóstico delta $11.21 vs. motores notariales externos (V Marina DP 707) | ✅ CERRADO sin commit · 22-may-2026 · **Decisión Arquitecto: mantener precisión completa** |
| T-34 | Logo EA en header portada calculadora | ✅ CERRADO `9f5f01b` · 22-may-2026 |
| T-35 | Fix bug CalcPro — RangeError cpFmt con números de 1 decimal | ✅ CERRADO `bd68131` · 22-may-2026 |
| T-36 | CalcPro: empatar UX con ISR + agregar botón 4% | ✅ CERRADO `1045ff1` · 22-may-2026 |
| T-37 | CalcPro: reordenar botón 4% orden descendente | ✅ CERRADO · 22-may-2026 |
| T-38 | CalcPro: botón ISTP Jalisco tabla progresiva 2026 | ✅ CERRADO `c2ba92c` · 22-may-2026 |
| T-39 | Logo EAMx portada | ⏪ REVERTIDO `3bd5f24` · 23-may-2026 · logo en proceso |
| T-40 | CalcPro: habilitar paste Ctrl+V en display | ✅ CERRADO `311e3b8` · 23-may-2026 |
| T-41 | ISR: cargar datos desde JSON generado por IA | ✅ CERRADO `4d8f5ae` · 26-jun-2026 |
| T-42 | ISR: dropdown tipo enajenante — Nacional / Residente / Extranjero sin RFC | ✅ CERRADO `651b050` · 27-jun-2026 |
| T-43 | ISR: tooltip deducciones Art.121 + nota sin IVA en gastosMejoras | ✅ CERRADO `9543a30` · 27-jun-2026 |
| T-44 | ISR: fix esExtranjero para Residente con RFC — recupera exención casa habitación | ✅ CERRADO `2a00106` · 27-jun-2026 |
| T-45 | ISR: distinguir pérdida real de exención completa — mensaje verde vs. naranja | ✅ CERRADO `7bd443a` · 27-jun-2026 · CD04 autoriza |
| T-46 | ISR: dos bloques deducciones — gastos adquisición dinámico (Art.121-III) + mejoras | ✅ CERRADO `9dbe34e` · 27-jun-2026 · CD04 autoriza · ISTP/ISABI adquisición deducible per texto literal |
| T-47 | ISR: comisión actualizada con INPC mes anterior (Art.121-IV) — fix hallazgo #3 auditoría CC | ✅ CERRADO `9e32cf0` · 27-jun-2026 · CD04 autoriza · CC como Junior funcional (primer ciclo) |
| T-48 | ISR: resGastos omitía gastosAdqActualizados — solo mostraba mejoras (bug introducido en T-46) | ✅ CERRADO `14848f6` · 04-jul-2026 · hallazgo #4 auditoría CC · display fix, motor intacto |
| T-49 | ISR: display costo mínimo 10% — consolidar en resTerrenoAct con label dinámico Art.121 (Opción A) | ✅ CERRADO `a591370` · 04-jul-2026 · hallazgo #5 auditoría CC · display fix, motor intacto |
| T-50 | ISR: validar campos requeridos antes de calcularISR() — fecha vacía → getINPCAsync('') → fallback silencioso | ✅ CERRADO `72b4cbb` · 04-jul-2026 · hallazgo Longcat · check NaN+suma para pct (CC detectó regresión pre-apply) |
| T-51 | ISR: actualizar VALOR_UDI fallback — 8.465213 (dic-2024) → 8.841000 (may-2026) | ✅ CERRADO `bf811ab` · 04-jul-2026 · hallazgo #8 auditoría CC · actualizar en Hito 3 mensual |
| T-52 | CalcPro: reemplazar colores residuales paleta pre-T-36 — hover azul + dorado × 10 → verde | ✅ CERRADO `5f02b9b` · 04-jul-2026 · hallazgos #16/#17 auditoría CC |
| T-53 | ISR: corregir meta tags PWA corruptos — 6 líneas con BEL/TAB → markup limpio, theme-color verde | ✅ CERRADO `3f5573a` · 04-jul-2026 · hallazgo #11 auditoría CC · alcance expandido de 2→6 líneas por CC |
| T-54 | Manifest: theme_color `#1E3A5F` (azul) → `#22c55e` (verde) — alinear con paleta T-36/T-52/T-53 | ✅ CERRADO `47b2db9` · 04-jul-2026 · CD07 Senior autoriza · paleta verde ya consistente en CSS + meta + manifest |
| T-55 | ISR: cargarDesdeJSON ignoraba `mejoras` y `fechaMejoras` — se descartaban en silencio, cálculo corría con mejoras = $0 | ✅ CERRADO `b0730cd` · 15-jul-2026 · ticket Rolo · fix arreglo de IDs + documentar campos en prompt embebido |
| T-56 | API: crear `/api/udi` (serie SP68257, criterio día 10) — no existía, la UDI nunca se consultaba en vivo + constancia de procedencia en PDF | ✅ CERRADO `a142a0c` · 15-jul-2026 · ticket Rolo · **verificado en prod 23-ago (T-63): devuelve Banxico día-10 real** |
| T-57 | ISR: criterio UDI — día 10 (Art. 124) vs. fecha de enajenación (Art. 93 fr. XIX) | 🔴 **ABIERTO** · dirigido a CD06 Supervisor / Arquitecto · ver nota abajo · bloquea la premisa "exentamos de más" |
| T-58 | ISR: total en USD como línea discreta bajo el total — reusa el TC de `/api/tc`, no altera ningún cálculo | ✅ CERRADO `28b7c3d` · 23-jul-2026 · pedido Rolo · MXN manda / USD subordinado; se oculta si ISR=0 o sin TC |
| T-61 | ISR: **check de frescura de índices** — al calcular, avisar (banner no-bloqueante) si la fecha de venta requiere un INPC/UDI de un mes posterior al último verificado contra fuente (constantes `INPC_VERIFICADO_HASTA` / `UDI_VERIFICADO_HASTA`). No altera el cálculo; solo alerta "verificar contra INEGI/Banxico". Código en `TICKETS_Veneros_2026-08-07.md` (sección rotulada T-59; en git = **T-61** por colisión con la depreciación de mejoras). | ✅ CERRADO `fa9a9e7` · 08-ago-2026 · Arquitecto autoriza · marcas en 2026-06 (jul INPC estimado, T-60); golden set 7/7 pre y post |
| — | **Fiscalización golden set (7 casos)** creada — ver `FISCALIZACION_golden_set.md`. Corrida 08-ago: 7/7 al centavo. Validó el fix de depreciación de mejoras (Art. 124/205) e INPC actualizado a 145.131. | ✅ activo de regresión |
| T-59 | ISR: depreciar mejoras a la construcción 3%/año (Art. 121-II/124) — Ticket 1 cotejo Veneros vs contador Adán Meza | ✅ CERRADO `548a022` · 07-ago-2026 · Arquitecto autoriza opción A (tope simétrico con construcción, 60%) · validado $23,976,706.84 (sobre INPC previo; recalculado en T-60) |
| T-60 | Datos: corregir tabla INPC 2026 (ene-mar con datos erróneos + abr-dic aplanados) a valores oficiales INEGI + UDI jun; jul-dic estimado-arrastre | ✅ CERRADO `c629735` · 07-ago-2026 · Arquitecto autoriza · resuelve Ticket 2 / #9 · ⚠️ **mueve el ancla canónica** (ver nota abajo) · motor intacto |
| T-62 | Datos: INPC jul-2026 al valor REAL INEGI (145.169, antes estimado 145.131) + arrastre ago-dic; sube `INPC_VERIFICADO_HASTA` a 2026-07; golden set refrescado (5/7 esperados recalculados, suite 7/7) | ✅ CERRADO `78880a2` · 14-ago-2026 · Arquitecto autoriza · motor intacto; delta verificado = efecto INPC puro |
| T-63 | Datos: UDI 2026 ene-sep re-verificada contra `/api/udi` (Banxico SP68257, día 10) — los previos eran de agregador (jun mal por 0.0009); + jul/ago/sep agregados; `VALOR_UDI`→8.816055, `UDI_VERIFICADO_HASTA`→2026-09. **Verifica y cierra T-56** (endpoint funciona en prod). | ✅ CERRADO `ec6df93` · 23-ago-2026 · Arquitecto autoriza · golden 3/4 recalculados, suite 7/7; fuente canónica = endpoint en vivo, tabla = fallback |
| T-64 | Girasol T2+T5: INPC ago/sep 2026 reales INEGI (145.462 / 146.075), `INPC_VERIFICADO_HASTA`→2026-09 · PDF limpia caracteres no-WinAnsi (18: em dash/minus/emoji → ASCII) + etiqueta dinámica de costo mínimo en el PDF (pendiente desde T-49) | ✅ CERRADO `dfc8efc` · 16-oct-2026 · Arquitecto autoriza · golden 7/7 (T2 no mueve casos de venta-ago); motor intacto |
| T-65 | Girasol T1+T3: crear `/api/inpc` (serie **SP1**, INPC general base 2Q-jul-2018; query mensual) — el INPC nunca se consultaba en vivo (como T-56/udi) · piso **Art. 17-A CFF** (`Math.max(1,…)`) en factorINPC/Comisión/Mejoras | ✅ CERRADO `62cf94e` · 16-oct-2026 · Arquitecto autoriza · **SP1 verificada en prod** (jul/ago/sep = 145.169/145.462/146.075 al centavo); golden 7/7 |
| T-66 | Girasol T4: INPC de compra fuera de la tabla (pre-2000) ya NO usa fallback silencioso a dic-2025 — avisa. `getINPCAsync` registra meses faltantes; pantalla/PDF muestran "No disponible"/"No aplicable" + banner `#avisoInpc` (dice si rige el costo mínimo 10%). Respeta `/api/inpc` (SP1 desde 1969). **Cierra el cotejo Girasol (5/5)** | ✅ CERRADO `c552c46` · 16-oct-2026 · Arquitecto autoriza · no cambia ningún número; golden 7/7 |
| T-67 | Datos (Hito 3): INPC oct-2026 al valor real **147.026** (Banxico SP1 vía `/api/inpc`); arrastre nov-dic; `INPC_VERIFICADO_HASTA`→2026-10 | ✅ CERRADO `d234d48` · 11-nov-2026 · Arquitecto autoriza · golden 7/7 (casos venta-ago, sin cambio); motor intacto |
| T-68 | CalcPro (`calcpro.html`): agrandar números/símbolos del teclado y display (compu y cel) — solo CSS (`font-size`), lógica intacta. Display 1.8→3rem, dígitos 1.15→1.9rem, etc. | ✅ CERRADO `4931fba` · 08-dic-2026 · pedido Rolo · verificado en escritorio y 375px (no se encima, fila fiscal cabe) |
| T-69 | Cotejo externo: **INPC nov-2026 estaba mal** (147.026 copia de oct → **148.176** real) + el aviso de frescura ahora llega al PDF (lee `#avisoFrescura`, no solo `#avisoInpc`) + UDI oct/nov agregadas (vencida en sep); marcas INPC/UDI→2026-11 | ✅ CERRADO `574f2c3` · 11-dic-2026 · Arquitecto autoriza · confirmado vs Banxico SP1; golden 7/7; aviso en pantalla Y PDF |
| T-70 | Cotejo externo (item b): **procedencia del INPC de venta en el PDF** — el renglón "INPC mes de venta (mes anterior)" termina en ` · <origen>`, espejo de la UDI (T-56): `Banxico SIE` / `tabla local` / `tabla local (estimado)` (mes de arrastre, posterior a `INPC_VERIFICADO_HASTA`). `getINPCAsync` registra origen en `inpcFuenteCache`; `calcularISR` captura el del mes de venta. No cambia ningún número; motor y tablas intactos. | ✅ CERRADO `41051c4` · 11-dic-2026 · Arquitecto autoriza · golden 7/7; 3 orígenes exactos; PDF sin chars fuera de WinAnsi |

---

## 📋 Notas de arquitectura del sistema

### CC como Junior funcional — autorizado (27-jun-2026)
El Arquitecto autoriza Claude Code como canal de ejecución para tareas que tocan `calcularISR()`, bajo el ciclo:
**CC aplica + valida + muestra diff → Senior CD06 revisa → ✅ explícito → CC pushea.**
El doble par de ojos se preserva — CC ejecuta, Senior filtra. El ✅ del Senior antes del push es inviolable.

Permisos estándar para prompt de CC (copiar en cada sesión):
```
Tienes permiso para ejecutar sin pedirme autorización:
- git clone, git fetch, git pull, git diff, git log, git status
- grep, cat, find, wc — cualquier comando de solo lectura
- node --version, node --check
- Verificar disponibilidad de Playwright y browsers instalados
- Localizar módulos npm globales y locales
- Ejecutar scripts de validación con Playwright/Node
- git add, git commit, git push — SOLO después de recibir mi ✅ explícito

Antes de modificar cualquier archivo: detente y muéstrame el diff.
Antes de hacer push: espera mi ✅ explícito.
```

### Ascenso CD06 → Supervisor · CD07 → Senior (04-jul-2026)
Autorizado por El Arquitecto. Nueva cadena:
**Rolo (Arquitecto) → CD06 Supervisor (autoriza calcularISR() y tablas) → CD07 Senior (revisa diffs, da ✅) → CC (ejecutor)**
CD07 Senior asume custodia del criterio fiscal acumulado en commits T-24 a T-53 y en este documento.

### Estado auditoría CC — 04-jul-2026
| Hallazgo | Ticket | Estado |
|---|---|---|
| #3 comisión INPC mes anterior | T-47 | ✅ |
| #4 resGastos omitía gastos adq | T-48 | ✅ |
| #5 costo mínimo display | T-49 | ✅ |
| #7 fecha vacía → fallback silencioso | T-50 | ✅ |
| #8 VALOR_UDI desfasado | T-51 | ✅ |
| #11 meta tags PWA corruptos | T-53 | ✅ |
| #16/#17 colores residuales CalcPro | T-52 | ✅ |
| #9 / Ticket 2: INPC 2026 con datos erróneos (ene-mar) + aplanados (abr-dic); UDI stale | T-60 / T-62 / T-63 / T-64 / T-67 / T-69 | ✅ INPC ene-**nov** reales INEGI/SP1 (nov 148.176, T-69); dic estimado-arrastre; **UDI ene-nov reales vs Banxico (T-63/T-69)**; fuente viva = endpoints |
| manifest.json theme_color azul vs. paleta verde | T-54 | ✅ |
| Loader JSON ignoraba mejoras/fechaMejoras (ticket Rolo) | T-55 | ✅ |
| `/api/udi` no existía — UDI nunca en vivo (ticket Rolo) | T-56 / T-63 | ✅ endpoint verificado en prod (23-ago); tabla UDI ene-sep re-verificada vs Banxico |
| `/api/inpc` no existía — INPC nunca en vivo (Girasol T1) | T-65 | ✅ endpoint serie **SP1** verificado en prod (16-oct); jul/ago/sep cuadran al centavo; fuente viva = endpoint |
| Factor de actualización podía quedar < 1 (Girasol T3) | T-65 | ✅ piso Art. 17-A CFF en factorINPC/Comisión/Mejoras |
| PDF: caracteres no-WinAnsi (em dash/minus/emoji) + etiqueta costo mínimo (Girasol T5) | T-64 | ✅ |
| Compra fuera de la tabla INPC (pre-2000) → fallback silencioso a dic-2025 (Girasol T4) | T-66 | ✅ opción (b): avisa ("No disponible" + banner), no fallback silencioso; online lo resuelve `/api/inpc` |
| Criterio UDI: día 10 vs. fecha de enajenación | T-57 | 🔴 Abierto — decisión de Supervisor |
| Total en USD bajo el total (pedido Rolo) | T-58 | ✅ |
| Ticket 1 Veneros: mejoras no se depreciaban (subestimaba ISR) | T-59 | ✅ |

### ⚠️ ANCLA CANÓNICA DE NO-REGRESIÓN: $25,166.52 (ya NO $25,275.35)
A partir de **T-60** (`c629735`, 07-ago-2026) el caso canónico de no-regresión da **$25,166.52**, no $25,275.35.

**NO es un bug ni una regresión — NO lo "corrijas" de vuelta.** El viejo $25,275.35 (usado como ancla en T-47…T-59) estaba calculado sobre la tabla INPC 2026 que tenía **datos erróneos**. Al corregir el INPC a los valores oficiales de INEGI (T-60), el caso canónico se recalcula solo: su comisión se actualiza contra el INPC de may-2026, que pasó de `145.831` (placeholder malo) a `145.527` (real) → ISR $25,275.35 → **$25,166.52** (−$108.83, −0.43%).

La lógica del motor validada en T-47…T-59 sigue siendo correcta; solo el número absoluto colgaba de un dato malo. **Ancla vigente: `$25,166.52`.**

Caso canónico: compra 2022-07-26 $3,485,000 · venta 2026-05-15 $5,087,500 · comisión $814,000 · 20/80 · 2 enajenantes · Jalisco · casa habitación · sin exención · tabla local.

### Cotejo Veneros — 07-ago-2026 (contador externo Adán Meza)
Cotejo de `isr.html` contra 4 cálculos independientes del contador Adán Meza (Depto. 204, Los Veneros). 2 de 4 escenarios coincidieron < 0.3%; los otros dos dieron dos hallazgos. Origen: `TICKETS_Veneros_2026-08-07.md` (raíz del repo).

- **Ticket 1 → T-59 (cerrado):** las mejoras no se depreciaban. Ancla externa: esc. 4 (mejoras $21,452,588.96 · 2021-02-10 → venta 2026-08-07, dep 15%) → mejoras actualizadas **$23,976,706.84**, idéntico al cálculo de Adán. Nota fina: con el fix la calc queda *más* correcta que Adán, porque él no prorrateó las mejoras por el % gravable de la exención y la calc sí (Art. 93 fr. XIX inciso a). El prorrateo Nuvigant NO se tocó.
- **Ticket 2 → #9 (abierto, requiere Arquitecto):** tablas INPC/UDI congeladas en may-2026. Datos externos de Adán para ago-2026: INPC ≈ **145.131** (placeholder actual 145.831), UDI ≈ **8.796571** (fallback actual 8.841). Explica las divergencias de 0.18% (esc. 2) y 0.27% (esc. 3). No cambia conclusiones, pero conviene tabla al día para el follow-up al cliente.
- **Esc. 1 (sin RFC):** −886k no es bug — la calc elige la opción MENOR (óptima, 25%); Adán usó 35%. Criterio, no defecto.

### T-57 — [ABIERTO] Criterio UDI: día 10 vs. fecha de enajenación
**Dirigido a:** CD06 Supervisor / El Arquitecto — es decisión de criterio fiscal, fuera del alcance de CC y CD07.
**Origen:** ticket Rolo de `/api/udi` (T-56), 15-jul-2026.

**La pregunta:** el ticket de T-56 afirmó que la exención del Art. 93 fr. XIX se calcula con la UDI **a la fecha de enajenación**. Pero la tabla `UDIS` de `isr.html` documenta deliberadamente otro criterio:
> `// Valor del día 10 de cada mes; sáb/dom → lunes siguiente (Art. 124 LISR)`

**Por qué no se resolvió en T-56.** Adoptar granularidad diaria habría creado una inconsistencia peor que la actual: con `/api/udi` vivo el cálculo usaría el **día exacto**, y si Banxico se cae usaría el **día 10** de la tabla. La misma operación daría dos exenciones distintas según si hubo red. Hoy al menos es consistente (siempre día 10), aunque desactualizado. T-56 se implementó con criterio día 10 para no introducir esa divergencia.

**La magnitud real del hallazgo.** Si el criterio correcto fuera "día de la enajenación", entonces **la tabla `UDIS` completa está construida sobre el criterio equivocado — no solo desactualizada**. Eso no se arregla con un endpoint: obliga a rehacer la tabla entera y a revisar todo cálculo de exención emitido hasta hoy. Es de otra magnitud que el bug de T-56.

**Dato que apunta a la causa raíz.** Las dos discrepancias contra Nuvigant tienen casi la misma magnitud y el mismo signo:
| Serie | Discrepancia |
|---|---|
| INPC | −0.48% |
| UDI | −0.43% |

Eso no parece dato malo de ninguno de los dos sistemas; parece que **un sistema está tomando un mes distinto que el otro**. Vale la pena partir de ahí.

**La premisa "exentamos de más" queda EN SUSPENSO.** Se tomó del PDF de Nuvigant sin verificar contra Banxico. La cifra `8.803055` (15-jul-2026) implicaría que la UDI *cayó* −0.43% en dos meses, rompiendo la tendencia monótona de la propia tabla (ene→may 2026: 8.674400 → 8.841000). Es posible, pero no está confirmado. **Importa porque de ese número depende la dirección del error:** si la UDI real de julio fuera mayor a 8.841, estaríamos exentando **de menos**, no de más.

**Lo único confirmado y suficiente para haber actuado en T-56:** usamos un valor de mayo para un cálculo de julio. Hacia dónde apunta el error se sabrá cuando el endpoint viva.

**Verificación pendiente (preview de Vercel).** Pegarle a `/api/udi?year=2026&month=5` y confirmar que devuelve **8.841000** — el valor que la tabla ya tiene para may-2026. Si coincide, el criterio día-10 queda validado end-to-end contra la fuente. Si no coincide, la ventana 10→14 de `api/udi.js` no reproduce la convención con que se construyó la tabla y hay que ajustar antes de confiar en jul-2026.

### T-47 — Criterio fiscal documentado (Art. 121-IV LISR)
**Bug:** la comisión usaba `getINPCAsync(fechaVenta, false)` — mes directo de la venta — mientras terreno, construcción y mejoras usaban `true` (mes anterior).
**Ley:** Art. 121 último párrafo: *"Las deducciones a que se refieren las fracciones III y IV se actualizarán... hasta el mes inmediato anterior a aquél en el que se realice la enajenación."* Fracción IV = comisiones.
**Fix:** `false` → `true`. Rename `inpcEnajDirecto` → `inpcEnajMesAnterior`.
**Estado latente:** sin diferencia numérica mientras INPC de meses consecutivos 2026 estén igualados (145.831). Efecto visible cuando INEGI publique valores reales posteriores a abril 2026.
**Validación de comportamiento (V2):** los factores completos de comisión y terreno difieren por diseño legal (denominadores = periodos de pago distintos). Lo que debe coincidir es el **numerador INPC** (tope superior del periodo). Post-fix: comisión = terreno = 144.628 para fechaVenta 2026-03-15. ✅

---

## 🔄 Evolución de este protocolo

Este documento es **versión v1.0** y nació de la auditoría del 18-mayo-2026. Patrones a observar en los próximos meses:

- ¿Los hitos 1 y 2 funcionan como están definidos, o necesitan ajuste de fechas?
- ¿El Hito 3 mensual se queda como manual o se automatiza?
- ¿Aparece patrón suficiente para escalar al protocolo a nivel ecosistema EA (PoderGen, AdminGen, OfertaGen, etc.) vía `canal/MANTENIMIENTO/CALENDARIO_EA.md`?

Cualquier modificación a este protocolo requiere visto bueno del Arquitecto y se documenta como nueva versión (v1.1, v1.2...) con changelog al pie.

---

*Documento redactado por CD03 Senior · revisado y aprobado por El Arquitecto · 18/05/2026*
*Calculadora Fiscal Notarial · Protocolo de Mantenimiento Anual v1.0*

🐝
