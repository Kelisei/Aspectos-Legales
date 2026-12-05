# 03 — INTERNET, DOMINIOS Y RESPONSABILIDAD

## IDEA CENTRAL

Internet no tiene dueño único, pero sí gobernanza técnica y reglas jurídicas. Los problemas aparecen cuando el hecho ocurre en un lugar, el servidor en otro y las partes en un tercero: **jurisdicción, ley aplicable y responsabilidad de los intermediarios**.

## 3.1 QUÉ ES INTERNET

Red **descentralizada y redundante**: no hay un nodo central; si cae una ruta, hay otras. Se apoya en **TCP/IP**:

- **TCP**: divide el archivo en paquetes y los reordena al llegar.
- **IP**: rutea los paquetes; si un servidor no responde, busca otra ruta.

**Internet ≠ Web.** La Web es un subconjunto: documentos con **HTTP**, **HTML** e hipervínculos.

## 3.2 GOBERNANZA

No hay un dueño, pero hay organismos:

| Organismo | Función |
|---|---|
| ISOC | Organización no gubernamental que coordina políticas |
| IAB | Junta de Arquitectura; asesora técnicamente |
| IANA | Asigna nombres de dominio y números |
| IETF | Desarrolla protocolos |
| IESG | Dirección técnica de estándares |
| IRTF | Investigación técnica |
| ISTF | Aspectos sociales/acceso |

## 3.3 JURISDICCIÓN

Problema: partes, servidor y hecho pueden estar en países distintos.

- **Domicilio del servidor**: permite “servidores de conveniencia” (elegir jurisdicción mudando la máquina).
- **Domicilio del reclamante**: somete a las empresas a cualquier régimen.
- **Long Arm (EE.UU.)**: hay jurisdicción si el demandado causó daño en el estado, era previsible y obtuvo un beneficio sustancial del comercio.
- Los contratos suelen incluir prórroga de jurisdicción; en consumo, puede ser abusiva.

## 3.4 NOMBRES DE DOMINIO

**DNS**: traduce una IP a un nombre recordable (`204.162.80.183` → `www.cnet.com`).

Partes: nombre específico (`cnet`) + genérico (`.com`, `.ar`).

- **gTLD**: `.com`, `.net`, `.org`, `.info`, `.biz`, etc.
- **ccTLD**: `.ar`, `.br`; administrados localmente.

**Argentina:** NIC Argentina (Ministerio de Relaciones Exteriores). Registro por formulario web, declaración jurada, **primero en el tiempo, primero en el derecho**, sin examen de fondo de la legalidad. Dura **1 año renovable**. NIC puede rechazar casos de violación flagrante de marca o privacidad.

**Dominio vs marca:**

- La marca es territorial y por clase; el dominio es único global.
- La marca tiene identidad gráfica; el dominio no.
- El dominio no implica actividad comercial.

**Cybersquatting:** registrar un dominio ajeno para venderlo o bloquearlo. Se resuelve por:

- Acciones judiciales de marca (Argentina, medidas cautelares; pocas sentencias firmes).
- **Política Uniforme de Controversias (UDRP/IANA)**: procedimiento arbitral, voluntario al registrarse, obligatorio en el resultado.
- Requisitos: dominio idéntico/confundible con marca; el titular no tiene interés legítimo; mala fe (venta, bloqueo, competencia, atraer tráfico).

## 3.5 RESPONSABILIDAD DE INTERMEDIARIOS

| Sujeto | Responsabilidad |
|---|---|
| Proveedor de acceso | No controla contenidos; no responde (símil teléfono) |
| Caching | Exento si es automático, provisional y no modifica; pierde exención si controla |
| Proveedor de contenido | Responde por contenido propio y por enlaces de primer nivel; segundo nivel, en principio no |
| Hosting / ISP | No responde si no tiene conocimiento efectivo; si es notificado y no actúa, sí |

**Derecho comparado:**

- UE, Directiva 2000/31: no responsabilidad del hosting sin conocimiento; debe retirar al conocer.
- EE.UU., CDS sección 230: inmunidad; no son “editores”.
- Casos: Buffnet (pornografía infantil, no actuó tras aviso); Roommates.com (el sitio asumía rol de editor).

**Argentina — Jujuy.com (2004):** foro anónimo publicó una infidelidad; el sitio retiró el mensaje tras carta documento. La Cámara aplicó responsabilidad **objetiva** (art. 1113 CC) por riesgo. Crítica: doble estándar frente al medio tradicional y riesgo para los ISPs.

## TRAMPAS

- Internet no es una zona sin derecho.
- Dominio no es marca: la protección es distinta.
- NIC no examina legalidad: el riesgo es del registrante.
- El hosting responde desde que **conoce** el ilícito y no actúa.
- El caso Jujuy.com es aislado y criticado, no la regla general.
