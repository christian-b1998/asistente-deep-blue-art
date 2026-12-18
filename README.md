# Asistente de Artesanías Deep Blue Art

Maqueta: https://christian-b1998.github.io/asistente-deep-blue-art/

## Caso de uso
Una persona que visita la página de la joyería quiere saber el precio de una pieza o si está disponible. El asistente responde con la información del catálogo y muestra la fuente. Si no tiene el dato, lo envía con un asesor.

Decisiones de uso responsable: [decisiones.md](decisiones.md)

## Flujo de interacción
```mermaid
flowchart TD
  A["Vacío: preguntas sugeridas"] -->|Precio o disponibilidad| B[Cargando]
  B --> C["Respuesta con fuente"]
  C -->|Otra pregunta| A
  A -->|Grabado de nombre| D[Cargando]
  D --> E["Error: dato no disponible"]
  A -->|Pregunta escrita| F["Error: no puedo responder texto"]
  E -->|Reintentar| A
  F -->|Reintentar| A
  E --> G[Asesor]
  F --> G
  A -->|Hablar con una persona| G
  G --> H["WhatsApp o chat en la página (simulado)"]
```

## Conversación de ejemplo
**Persona:** ¿Cuánto cuesta el anillo Marea?

**Asistente:** $85.000. Disponible. *Fuente: catálogo de esta página, Anillo Marea.*

**Persona:** ¿Pueden grabar un nombre en un anillo?

**Asistente:** Para darte información segura, prefiero que un asesor te confirme este dato.

*Opciones en pantalla: botón "Hablar con un asesor" y botón "Reintentar".*

## Prueba con mi célula
| Qué pasó | Qué corregí |
|---|---|
| El aviso de límites ocupaba mucho espacio del chat | Reduje la letra y los espacios |
| El mensaje de error sonaba poco confiable | Lo cambié por uno que da más seguridad y prioriza al asesor |
| La animación de carga quedaba encima de la respuesta | La carga desaparece antes de mostrar la respuesta |

## Cómo usé la IA
Usé Claude para organizar la entrega y escribir los prompts, y Lovable para generar la maqueta en HTML y CSS. Probé el resultado y pedí correcciones.

## Qué hice
Hice una maqueta navegable de una joyería con un chatbot que muestra los estados vacío, cargando, respuesta y error, el aviso de límites y la salida a una persona. Las respuestas y los productos son simulados.

## Qué aprendí
Aprendí que un asistente no solo tiene que responder bien: también debe mostrar de dónde sale la información, reconocer cuándo no la tiene y permitir hablar con una persona o asesor. Al probarlo con mi célula vi detalles que yo no había notado. Además, entendí que los mensajes generados por IA pueden servir, pero necesitan revisión humana para que suenen mejor o más amigables con el usuario final.
