# 04 — FIRMA DIGITAL

## IDEA CENTRAL

La firma digital resuelve dos problemas del documento electrónico: **autoría** (¿quién lo mandó?) e **integridad** (¿fue alterado?). Se apoya en criptografía asimétrica, hash y un tercero confiable que emite **certificados**. La Ley 25.506 le da efectos jurídicos.

## 4.1 EL PROBLEMA

La firma ológrafa (puño y letra) permite identificar al autor por rasgos caligráficos. En un documento digital no hay papel ni trazo: hace falta otro método.

Formas de autenticación electrónica:

- **PIN/código** + tarjeta.
- **Biometría** (huella, retina, voz).
- **Criptografía** (firma digital).

## 4.2 CÓMO FUNCIONA

1. El emisor calcula un **hash** del mensaje (huella digital).
2. Cifra el hash con su **clave privada**.
3. El receptor descifra con la **clave pública** del emisor.
4. Recalcula el hash del mensaje y compara: si coincide, no fue alterado.
5. Un **certificado digital** vincula la clave pública con la identidad del firmante.

**Hash:** número que cambia si cambia cualquier carácter del mensaje.
**Certificado:** documento firmado por un certificador que vincula los datos de verificación con el titular.

## 4.3 LEY 25.506

**Firma digital (art. 2):** resultado de aplicar un procedimiento matemático que requiere información de conocimiento exclusivo del firmante, bajo su control; verificable por terceros, permite identificar al firmante y detectar alteraciones.

**Firma electrónica (art. 5):** cualquier conjunto de datos electrónicos usado como medio de identificación que **no cumpla** los requisitos de la firma digital. Es una definición residual.

**Equivalencia (art. 3):** cuando la ley exige firma manuscrita, se satisface con firma digital.

**Excepciones (art. 4):** disposiciones por causa de muerte, derecho de familia, actos personalísimos y los que exijan formalidades incompatibles.

**Documento digital (art. 6):** representación digital de actos o hechos, con independencia del soporte; satisface el requisito de escritura.

## 4.4 EFECTOS PROBATORIOS

| | Firma digital | Firma electrónica |
|---|---|---|
| Autoría | Se **presume** del titular del certificado (art. 7) | Hay que probarla |
| Integridad | Se **presume** (art. 8) | Hay que probarla |
| Carga de la prueba | Quien niega debe probar la falsedad | Quien alega debe probar |
| Requisito | Certificado de certificador licenciado | Ninguno específico |

Las presunciones son *iuris tantum*: admiten prueba en contrario. Solo valen para firmas digitales emitidas por certificadores **licenciados**.

**Copias:** no hay diferencia técnica entre original digital y copia; el art. 11 equipara la segunda generación. El art. 12 permite conservar documentos digitalizados si son accesibles y se puede establecer origen, fecha y hora.

## 4.5 CERTIFICADOS Y AUTORIDADES

**Certificado (art. 13):** documento digital firmado por un certificador que vincula los datos de verificación al titular.

**Requisitos (art. 14):** emitido por certificador licenciado; formato estándar; identificar titular y certificador; permitir verificar revocación; distinguir información verificada; incluir datos de verificación; indicar política de certificación.

**Vigencia y revocación:** válido dentro del período indicado; se revoca por solicitud, información falsa, fallas de seguridad, política, orden judicial, muerte, mandato revocado, etc.

**Estructura:**

- Autoridad de Aplicación: Jefatura de Gabinete (hoy Subsecretaría de Gestión Pública).
- Comisión Asesora.
- ENTE Administrador → luego ONTI.
- Certificadores licenciados y Autoridades de Registro (validan identidad).

**Certificados extranjeros:** reconocidos por acuerdo de reciprocidad o validación de la autoridad de aplicación.

## TRAMPAS

- Firma electrónica no es sinónimo de firma digital.
- La presunción de autoría/integridad es solo para firma digital con certificador licenciado.
- Un certificado vencido o revocado no sirve.
- La firma digital no se usa para testamentos, familia o actos personalísimos.
- El hash no cifra el mensaje: detecta alteraciones.
