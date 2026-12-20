🇷🇺 [Русский](../ru/18-autofunnel-support-assistant.md) · 🇬🇧 [English](../en/18-autofunnel-support-assistant.md) · 🇪🇸 [Español](../es/18-autofunnel-support-assistant.md)

# Case Study: Asistente de soporte con IA de AutoFunnel

**Status:** 🧪 MVP en funcionamiento en Telegram · se mejora la completitud de las respuestas antes de abrirlo a todos los usuarios · código cerrado

---

## Problema

Los usuarios de [AutoFunnel](10-autofunnel.md) preguntan a soporte cosas que ya están en la documentación: por qué no se activó un embudo, cómo conectar un canal, dónde activar los pagos. Encontrar la sección adecuada lleva tiempo, y esperar a una persona, aún más.

El asistente debe encontrar la sección, responder a partir de ella con un enlace y no inventar. Si la documentación no tiene la respuesta, debe decirlo y pasar la pregunta a una persona.

## Funcionalidad

**Respuestas según la documentación.** La base de conocimiento se construyó solo con las páginas públicas del servicio: 13 páginas, 23 documentos, 300 fragmentos. Las respuestas basadas en la documentación enlazan a la sección del sitio.

**Negativa honesta.** Una pregunta fuera de la base recibe «esto no está en la documentación» y los contactos de soporte.

**Paso a una persona.** Cada respuesta lleva los botones «Me ayudó» y «Necesito una persona». El segundo registra la pregunta para soporte junto con las secciones encontradas.

**Protección de secretos.** Tokens, claves, contraseñas, números de tarjeta, correos y teléfonos se ocultan antes de llegar al modelo. Si el usuario envía un secreto, el bot le pide borrar el mensaje y emitir una clave nueva.

**Contexto.** El bot recuerda los dos últimos intercambios, por eso entiende las preguntas de seguimiento.

## Valor para el negocio

Una pregunta habitual se resuelve en segundos y con un enlace a las instrucciones; a soporte le queda lo que la documentación no cubre. Las preguntas sin respuesta muestran qué artículos faltan por escribir.

## Stack

Python · aiogram 3 · Qdrant · BM25 · RRF · OpenAI (gpt-5.4-mini, gpt-6-luna, text-embedding-3-small) · Gemma 4 26B · SQLite · systemd · pytest · basedpyright

## Decisiones de ingeniería

**Búsqueda híbrida.** El modelo reescribe la pregunta en 1–4 consultas con el lenguaje de la documentación. La búsqueda semántica y la búsqueda por palabras con morfología rusa se combinan por rango, y al contexto llegan hasta 10 fragmentos.

**El enlace lo comprueba el código, no el modelo.** La dirección de la línea «Fuente» solo se acepta si procede de los fragmentos encontrados.

**Tres niveles de modelos.** Si el modelo principal no responde en 10 s, responde el de reserva; si la nube no está disponible en absoluto, responde nuestro propio Gemma 4 26B en un servidor con GPU. Sin el servicio de embeddings, la búsqueda sigue funcionando por palabras. La calidad en este modo de emergencia no se midió aparte; solo se comprobó que el bot responde.

**Registro sin id de usuario.** Las preguntas y respuestas se guardan después de ocultar los datos, un hash con sal sustituye al id y los registros se conservan 90 días.

## Métricas

Un agente de IA redactó el conjunto reservado de 22 preguntas a partir de las páginas del sitio, y el bot no se ajustó con él. Las respuestas las evaluaron a ciegas jueces de IA, no personas.

| indicador | valor |
|---|---|
| Correctas / parciales / incorrectas | **12 / 10 / 0** de 22 |
| Versión anterior con las mismas preguntas | 9 / 11 / 2 |
| Preguntas fuera de la base | 2 de 2 con un honesto «no está en la documentación» |
| Dato necesario encontrado por la búsqueda (conjuntos de trabajo) | 53 de 54 |
| Tiempo de respuesta | mediana 3,7 s, el 95 % en menos de 5,5 s |
| Coste por respuesta | unos 0,41 RUB |

El 55 % de las respuestas son correctas frente a un objetivo del MVP del 85 %, por eso el bot aún no está abierto a todos los usuarios. De las 10 parciales, en 6 falta un detalle o sobra una frase y en 4 hay una imprecisión. Próximos pasos: artículos para las preguntas sin respuesta, reordenación de resultados y control de completitud.

## Rol

Propietario del producto: planteamiento, requisitos y decisiones sobre calidad y lanzamiento. El código, los tests y el despliegue se hicieron en Claude Code bajo mi dirección. Proyecto final del curso «Prompt Engineering 3.0».

## Capturas

![Architecture](../../assets/support-assistant-diagram.svg)

## Ejecución

El bot funciona como servicio en un servidor propio. El código fuente y las direcciones no se publican. El servicio: [autofunnel.optimum-ltd.com](https://autofunnel.optimum-ltd.com).

---

[← Volver al portfolio](https://github.com/alexanderomobile/portfolio/blob/main/README.es.md)
