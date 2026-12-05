# 09 — EL PERITO INFORMÁTICO

## IDEA CENTRAL

El perito es un **auxiliar del juez**: no decide, informa. Su trabajo es obtener, preservar y explicar prueba técnica de manera **procesalmente sostenible**. En informática, la prueba es volátil, dispersa y fácil de contaminar: la **cadena de custodia** es la mitad del trabajo.

## 9.1 PODER JUDICIAL

Régimen federal: justicia **federal** y **local/provincial**, con la **CSJN** arriba.

**Competencia federal** (art. 108, 116, 117 CN):

- Por **materia**: Constitución, leyes federales, tratados.
- Por **territorio**: hechos en jurisdicción federal (ej. universidades nacionales).
- Por **personas**: Estado federal, provincias, extranjeros, vecinos de distintas provincias.

Caracteres: excepcional, excluyente e improrrogable (salvo competencia por personas).

**Justicia local:** derecho común (civil, comercial, laboral, penal no federal). En PBA se divide por **lugar** (departamentos judiciales) y **materia** (fueros: civil y comercial, familia, trabajo, criminal, menores, paz, notarial, contencioso administrativo).

La competencia por materia es **improrrogable**; por lugar, prorrogable por acuerdo o consentimiento.

## 9.2 FUNCIONARIOS

- **Juez**: decide; debe fundar; en civil no actúa de oficio (principio dispositivo).
- **Ministerio Público**: fiscal (acusa), pupilar (menores/incapaces), defensor de pobres y ausentes.
- **Secretario**: custodia expedientes, confiere vistas y traslados.
- **Ujier/oficial**: notifica y ejecuta embargos.

## 9.3 PROCESO

Conjunto de actos reglados que conducen a una norma individual.

| Clasificación | Tipos |
|---|---|
| Por contenido | Voluntarios / contenciosos |
| Por finalidad | Conocimiento / ejecución / cautelar |
| Conocimiento | Ordinario / sumario / sumarísimo |

**Etapas del conocimiento:** demanda → traslado → contestación/excepciones → prueba → sentencia.

- Ordinario: traslado 15 días; prueba 40 días.
- Sumario: contestación 10 días; prueba con la demanda; plazos más cortos.

## 9.4 PRUEBA

Medios que aportan datos sobre la existencia de hechos. Recae sobre **hechos controvertidos y conducentes**, no sobre el derecho. La proponen las partes; excepcionalmente el juez (medida de mejor proveer).

**Pericial (art. 457 CPCC):** admisible cuando para apreciar los hechos se requieren conocimientos especiales en ciencia, arte o técnica.

## 9.5 PERITO VS TESTIGO

| Testigo | Perito |
|---|---|
| Cuenta lo que percibió | Formula conclusiones técnicas |
| Hechos anteriores al proceso | Hechos posteriores, producidos para el proceso |
| No necesita conocimiento especial | Es experto |
| Único e irremplazable | Reemplazable por otro experto |

## 9.6 RÉGIMEN DEL PERITO (PBA)

Requisitos:

1. Título habilitante.
2. Inscripción en la lista de la Cámara de Apelaciones.
3. Domicilio en la ciudad asiento del juzgado.
4. Cursos de la Suprema Corte bonaerense.

Designación por **sorteo**. Aceptación en 3 días; puede ser recusado.

## 9.7 ACTUACIÓN

1. **Proposición**: puntos de pericia, clase de perito.
2. **Designación** por el juez.
3. **Aceptación** del cargo.
4. **Realización**: fecha y hora fijadas por el perito; notificación a las partes (si no, nulidad).
5. **Presentación del informe**.
6. **Observaciones** de las partes; traslado al perito; respuesta.
7. **Honorarios** al final, sobre porcentaje del monto; obligados al pago las partes, con excepciones.

**Sede penal:** la pericia la ordena el fiscal; no hay listas, los peritos son de las fuerzas o del Poder Judicial; las partes pueden proponer puntos y peritos de parte; notificación con 5 días hábiles.

## 9.8 PRUEBA DIGITAL

Características: **volátil**, **dispersa geográficamente**, necesita **colaboración** para recolectarse.

Límites: art. 18 CN (domicilio, correspondencia, privacidad); datos en poder de la víctima, de terceros (tráfico) o del imputado (expectativa de privacidad).

Objetivo: prueba **procedente, eficaz y procesalmente sostenible**.

## 9.9 TRABAJO DE CAMPO

**Preparación:** características del inmueble, redes, equipos, elementos a secuestrar (equipos, telefonía, almacenamiento, periféricos), cámara, guantes, sobres, cajas, precintos y cadena de custodia.

**En el lugar:**

- Separar a quienes operan equipos e identificarlos.
- Fotografiar todo antes de mover; pantalla si está encendido.
- Guantes; no buscar en directorios ni mirar información.
- Secuestrar documentación de referencia (manuales, claves).
- Apagar correctamente; si está destruyendo datos, desenchufar por urgencia.
- Secuestrar notebooks, discos, teléfonos y cargadores; retirar batería de notebooks.
- No hace falta secuestrar mouse, teclado, monitores, routers, cables, etc. (salvo indicación).

## 9.10 ASEGURAMIENTO E IDENTIFICACIÓN

- Precintar **todos los puertos** del equipo, frente al testigo.
- Desktop: faja delantera (USB, lectoras, botón) y trasera (alimentación, video, red).
- Portátiles: bloquear conectores, batería y apertura.
- Identificar CPU/notebook/discos por **número de serie, marca y modelo**; celulares por **IMEI**, chip y memoria.
- Agrupar DVDs/CDs en bultos de hasta 25, ensobrados y numerados.
- Consignar ambiente de origen.
- **Cadena de custodia** por cada elemento; firmar entrega/recepción.

## 9.11 LABORATORIO

- Recepcionar precintado y con cadena de custodia.
- Documentar con fotos cada manipulación.
- **Nunca trabajar sobre el original**.
- Usar **bloqueador de escritura** (hardware/software).
- Obtener imagen forense con EnCase, Guymager, FTK Imager.
- Verificar hash de la imagen.

## TRAMPAS

- El perito no decide: informa.
- Sin notificación a las partes, la pericia puede ser nula.
- La falta de cadena de custodia debilita o destruye la prueba.
- No se trabaja sobre el original: siempre imagen/copia.
- En penal no hay lista de peritos; los designa el fiscal.
- La prueba digital es volátil: primero preservar, después analizar.
