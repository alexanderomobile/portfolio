🇷🇺 [Русский](../ru/19-birthday-cards-bot.md) · 🇬🇧 [English](../en/19-birthday-cards-bot.md) · 🇪🇸 [Español](../es/19-birthday-cards-bot.md)

# Case Study: Bot de tarjetas de cumpleaños para RR. HH.

**Status:** 🧪 MVP con documentación, en presentación al cliente · funciona en Telegram en nuestro servidor (grupo de prueba) · MAX cubierto por tests con una API simulada; el bot real de MAX lo conecta el cliente · código cerrado

---

## Problema

Encargo de prácticas en ZeroCoder para un grupo de empresas. El departamento de RR. HH. felicita a los empleados con tarjetas de cumpleaños en el chat corporativo común. En ruso la tarjeta exige el nombre completo en acusativo y el cargo en genitivo («felicita a Irina Serguéievna Bélova, ingeniera principal de seguridad laboral»: cada palabra cambia su terminación), además de un poema, un fondo y el logotipo de la empresa correspondiente.

RR. HH. escribe los avisos de cumpleaños como le resulta cómodo: un formulario, una línea separada por comas o una frase normal con saludo y firma. El bot tiene que entender ese mensaje, no equivocarse en el nombre, la fecha y la edad, y no dejar pasar al chat común ninguna tarjeta errónea.

## Funcionalidad

**Mensaje en formato libre.** Un formulario («Nombre: …», «Fecha de nacimiento: …»), una línea («Gromov Serguéi Petróvich, 23.12.1979, almacenero mayor, almacén central») o una frase («Hoy es el cumpleaños de Irina Serguéievna Bélova, ingeniera principal de seguridad laboral»). Un mensaje puede nombrar a varias personas. El bot entiende «hoy» y «mañana», la edad y los aniversarios redondos, desarrolla las abreviaturas de los cargos y omite saludos, agradecimientos y firmas.

**Declinación.** El nombre en la tarjeta va en acusativo; el cargo y el departamento, en genitivo. Donde el bot no está seguro de una declinación o de cómo entendió el mensaje, el pie del borrador dice «⚠️ … revise». Si por el nombre no se sabe si es hombre o mujer, el bot lo pregunta con botones.

**Borrador para revisar.** Es el modo por defecto: cada tarjeta la ve una persona. RR. HH. recibe la imagen exacta que irá a los grupos y los botones: publicar, otro texto, otro fondo, corregir, cancelar. Tras publicar, la tarjeta se puede retirar de los grupos durante 48 horas.

**Modo «al instante».** Se activa en los ajustes; recomendamos hacerlo tras un periodo de prueba. Una tarjeta sale sola solo si el bot reconoció el mensaje entero y no tiene ninguna duda, y RR. HH. recibe una copia con el botón «Retirar de los grupos». Una tarjeta con cualquier duda espera a una persona, y el pie indica qué revisar.

**Planificador.** Una tarjeta se puede programar para una fecha futura. A partir de la lista de empleados (.xlsx o .csv) el bot prepara solo las tarjetas de cumpleaños: preparación por la mañana, publicación a la hora fijada y, tras una caída, recupera los días perdidos de la última semana.

**Grupos y acceso.** La tarjeta va a la vez a los grupos de Telegram y MAX; cada grupo tiene su propio filtro de empresas. El acceso es por invitaciones de un solo uso, con roles de administrador y de RR. HH.

## Valor para el negocio

A RR. HH. le basta un mensaje y pulsar «Publicar»: la tarjeta con el nombre y el cargo bien declinados llega a tiempo al chat común, con el diseño de la empresa del empleado. Si la generación no está disponible, la tarjeta sale igualmente: el poema y el fondo se toman de una biblioteca revisada.

## Stack

Python 3.12 · asyncio · aiohttp · httpx · SQLite (WAL) · pymorphy3 · pytrovich · Playwright (Chromium) · Jinja2 · Pillow · openpyxl · OpenAI · Gemma 4 26B · Z-Image Turbo (ComfyUI) · systemd · pytest · basedpyright

## Decisiones de ingeniería

**Tres modos de generación y reserva.** «Nuestro servidor»: Gemma 4 26B escribe el poema y Z-Image Turbo dibuja el fondo en nuestro propio servidor con GPU; nada sale fuera para generar. «Externo»: primero OpenAI. «Auto»: para los poemas primero OpenAI, para los fondos primero nuestro servidor. El orden sale de mediciones: el modelo externo dio unos 32 poemas buenos de 36, el local aproximadamente 1 de cada 4–6, y los fondos locales resultaron tan buenos como los externos, más rápidos y gratuitos. Si ningún proveedor responde, el poema y el fondo salen de la biblioteca: 203 cuartetas revisadas y 54 fondos de nueve temas.

**Privacidad.** La API externa recibe solo el género, la edad del aniversario redondo, el mes, el tono y la profesión limpia de departamento y nombres: «ingeniero principal de seguridad laboral» → «ingeniero principal». Si el bot no está seguro de haber limpiado el cargo, no lo envía. Nombres, fechas, teléfonos, empresa y departamento no salen de nuestro lado. El análisis de mensajes con un modelo usa solo el local.

**Poemas revisados por código.** Exactamente cuatro versos, sin tuteo, género gramatical acorde con el de la persona, sin palabras del nombre ni de los nombres de las empresas, sin versos repetidos de tarjetas recientes. Para el modelo local y la biblioteca, además, rima y métrica regular obligatorias.

**Dos verificaciones antes de la publicación automática.** Las reglas de análisis no cubren todas las formulaciones: cada nueva revisión encontraba algunas que las reglas no conocían, y en el modo «al instante» un error llega al chat común sin que intervenga nadie. Por eso, antes de que una tarjeta hecha a partir de un mensaje de RR. HH. pueda salir sola, la revisan dos módulos independientes. La verificación parte de la tarjeta y funciona con lista blanca: todo lo que está en la tarjeta debe encontrarse en la parte del mensaje de esa persona, y el cargo debe estar en la lista de profesiones. La aceptación parte del mensaje: todo él debe componerse de partes conocidas (nombre, cargo, fecha, edad, líneas de formulario, saludo, firma, deseos), y cada campo de la tarjeta debe salir de un fragmento que corresponde a esa persona. Las palabras que cambian el sentido («o», «no», «pronto», «ayer») y todo lo no reconocido son una duda: la tarjeta espera a RR. HH., y el pie indica el motivo y cita la parte del mensaje que el bot no entendió.

**Fondo apto para el texto.** El código comprueba que el centro del fondo sea claro y tranquilo y que cada bloque de la tarjeta tenga sitio libre de decoración. El renderizado ajusta el tamaño de letra a nombres y cargos largos, y el encabezado y el poema esquivan la decoración según el mapa del fondo.

**Entrega fiable.** Un envío que pudo llegar no se repite a ciegas, para que no haya duplicados en los grupos; el bot pide a RR. HH. que revise el grupo. Una publicación cortada por un reinicio se completa en los grupos que faltaban. Si una plataforma calla más de 3 minutos, los administradores reciben un mensaje, y otro cuando vuelve la conexión.

**Despliegue.** Antes del reinicio se ejecuta en el servidor el conjunto completo de tests y se copia la base de datos; si la nueva versión no se mantiene en marcha, vuelve la anterior. El servicio funciona en un sandbox de systemd. Las imágenes y los datos personales de las tarjetas de más de 90 días (plazo configurable) se borran.

## Métricas

El corpus de aceptación del modo «al instante» son 3925 mensajes de RR. HH. con personas ficticias: formularios, líneas, frases, mensajes reenviados y deliberadamente confusos. Las expectativas se escribieron según el sentido de cada mensaje, no copiando la salida del programa. Cada mensaje pasa por el núcleo real del bot (análisis por reglas, declinación, verificación, aceptación, planificador); mensajería, generación, renderizado y el modelo de análisis son simulados en esta ejecución. Además, el bot se probó con conjuntos nuevos: mensajes que no vio durante el desarrollo.

| indicador | valor |
|---|---|
| Corpus de aceptación: 3925 mensajes | **2843 tarjetas salieron solas, erróneas entre ellas: 0** |
| Conjunto nuevo: 355 mensajes | 402 tarjetas, **370 salieron solas, erróneas entre ellas: 0** |
| Conjunto nuevo: espera innecesaria | de 398 tarjetas correctas, 23 (5,8 %) esperaron confirmación sin necesidad |
| Conjunto nuevo: 325 mensajes deliberadamente confusos | en el modo «al instante» habrían salido solas **12 tarjetas erróneas**; las demás erróneas el bot las retuvo |
| Tests automáticos (ejecución en el servidor) | 16 418: 16 248 pasan, 86 omitidos, 84 fallos esperados (xfail) |

Las doce tarjetas erróneas con mensajes confusos se deben a un nombre cariñoso, la numeración «2/2:» tomada por fecha, una fecha dentro de un nombre propio y un mensaje cortado. Por eso, por defecto la tarjeta sale tras la confirmación de RR. HH., y el modo «al instante» se activa después de un periodo de prueba.

## Rol

Encargo de prácticas: análisis de los requisitos del cliente, especificación para el desarrollo, decisiones sobre calidad y privacidad. El código, los tests y el despliegue se hicieron en Claude Code bajo mi dirección.

## Capturas

Mensaje de RR. HH. → tarjeta: análisis, declinación y renderizado reales del bot; las personas y el logotipo son ficticios.

![Tarjetas hechas a partir de mensajes de RR. HH.](../../assets/bday-cards-examples.jpg)

![Architecture](../../assets/bday-cards-diagram.svg)

## Ejecución

El bot funciona como servicio en un servidor propio con un grupo de prueba de Telegram: desde el 22.12.2026, la versión final desde el 24.12.2026. El MVP se presenta al cliente junto con la documentación: la especificación, una guía para RR. HH., una guía del administrador para la instalación y la configuración, y las instrucciones paso a paso para trasladar el bot al servidor del cliente. El código fuente, el nombre del bot y las direcciones no se publican.

---

[← Volver al portfolio](https://github.com/alexanderomobile/portfolio/blob/main/README.es.md)
