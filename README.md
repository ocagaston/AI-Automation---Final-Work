# Agente autónomo Telegram

Proyecto final del curso de automatización con n8n. **Autor:** Eduardo Gaston Ocaña.

<!-- editar esta seccion | desde aca -->
<!-- | Archivo | Contenido |
|---|---|
| `workflow-agente-rag.json` | Flujo de n8n exportado, sin credenciales |
| `data/conocimiento.json` | Base de conocimiento; cada push a este archivo la reindexa |
| `sql/supabase.sql` | Tabla `documents` y función `match_documents` |
| `capturas/` | Canvas y ejecuciones exitosas | -->
<!-- editar esta seccion | hastas aca -->


---

## 1 - Caso de negocio y ROI

### Proceso manual actual
La empresa Ferreteria "San Luis", ofrece un servicio de soporte al cliente, pre y post venta, respondiendo a los clientes diversas preguntas, tanto frecuentes como de reclamos.
En esta implementacion se automatizara la interaccion con los clientes.

### Estimacion de costos 
Se simulara un escenario en donde la empresa de soporte a 150 clientes activos teniendo en cuenta las siguientes variables.

|Variable	| Valor |
|---|---|
| Clientes activos | 150 |
| Reclamos mensuales	| 53 |
| Interacciones por reclamo | 4 |
| Interacciones mensuales | 212 |


### Cálculo de ejecuciones servicio n8n
En esta arquitectura no contrataremos un servicio hosteado por n8n. Por lo que no se generan un cargo por consumo.

### Costo de tokens del servicio de IA

En esta arquitectura no contrataremos una API externa. Por lo que no generan un cargo por consumo.

### Costo eléctrico de la infraestructura local
Para calcular el costo operativo de n8n y Ollama debemos estimar el consumo eléctrico del equipo que ejecutará ambos servicios.

Se considerara un servidor local encendido las 24 horas, los 30 días del mes, para garantizar que el chatbot de Telegram esté disponible permanentemente.


Estimación de consumo eléctrico
Suponemos un consumo promedio de 100 W para el equipo completo.

$$
0,1 \text{ kW} \times 24 \times 30
=72 \text{ kWh/mes}
$$

Para estimar el costo energético utilizaremos como referencia el cuadro tarifario de EDESAL de noviembre de 2026, que establece un cargo variable de aproximadamente $145,87 por kWh.

$$
72 \times 145,87 = \$10.502,64
$$

### Costo de mantenimiento de la infraestructura
Al tratarse de una instalación Self-Hosted se requiere que la empresa administre su propia infraestructura.
Para contemplar este aspecto, podemos reservar una hora mensual de mantenimiento técnico.

|Concepto | Valor|
|---|---|
|Tiempo de mantenimiento | 1 hora |
|Costo horario | $13.473 |

Por lo tanto, el costo operativo ampliado sería:
| Concepto | Valor |
|---|---|
| Electricidad | $10.503 |
| Mantenimiento | $13.473 |
| Internet | $80.586 |
| Total mensual | $104.562 |

### Costo de atención manual por un analista de soporte
Para calcular el costo de atención manual utilizaremos como referencia salarial el informe de Randstad Argentina de enero de 2026, tomamos la categoría Soporte Técnico / Help Desk.

El informe presenta los siguientes salarios brutos mensuales para una posición semisenior: *$2.371.328*


Costo por hora

Consideramos una jornada de 176 horas mensuales.
| Concepto | Valor |
|---|---|
|Salario mensual | $2.371.328 |
|Horas mensuales | 176 |
|Costo por hora | $13.473 |

Tiempo requerido

Consideramos 30 minutos para resolver cada reclamo, incluyendo análisis, consultas, respuesta y registro.
$$
53 \times 30 = 1.590 \text{ minutos}
$$

$$
1.590 / 60 = 26,5 \text{ horas}
$$

Esto equivale aproximadamente a 3,3 jornadas laborales.

Costo mensual de atención manual

| Concepto | Valor |
|---|---|
| Horas requeridas | 26,5 |
| Costo por hora | $13.473 |
| Costo total | $357.047 |


### Comparación de costos
Esta es la comparación consolidada de ambas alternativas.
| Concepto | Valor |
|---|---|
| Costo automatización mensual | $37.389 |
| Costo Manual | $357.047 |


### Ahorro potencial de la automatización
Si suponemos que el agente logra resolver autónomamente todos los reclamos, sin necesidad de intervención humana, podemos estimar el siguiente ahorro:
| Concepto | Resultado |
| --- | --- |
| Costo manual | $357.047 |
| Costo automatizado |$104.562 |
| Ahorro | $252.485 |

Esto representa una reducción teórica del costo operativo de un 70,71%.

**Importante**: este ahorro es un escenario ideal. En la práctica, los reclamos críticos que requieran intervención humana seguirán generando costos de soporte. Tampoco se incluyen cargas patronales, mantenimiento de la automatización, Supabase u otros servicios adicionales, por lo que el margen de ahorro podria variar.


### Conclusión para justificar el proyecto
Para el escenario en donde se realicen 53 reclamos mensuales, la implementación de un agente de IA utilizando n8n presenta un costo mensual estimado de $104.562 ARS, frente a un costo $357.047 ARS para la atención manual equivalente.

La automatización permite absorber un incremento considerable de consultas sin necesidad de incrementar proporcionalmente las horas de trabajo del personal de soporte.

Teniendo en cuenta una perspectiva económica y operativa, la implementación resulta conveniente, especialmente si el agente puede resolver automáticamente consultas frecuentes, registrar reclamos, consultar información de clientes y realizar derivaciones selectivas a operadores humanos.

### Cuándo deja de tener sentido
Existen varias situaciones principales en donde el proyecto no tendria sentido:
- **Bajo volumen de reclamos**: si la empresa recibe muy pocos reclamos mensuales, el costo fijo de la plataforma puede superar el costo de atenderlos manualmente.
- **Alta intervención humana**: si el agente deriva la mayoría de los reclamos a un operador, el ahorro de tiempo será reducido.
- **Alta complejidad**: si los reclamos requieren investigaciones, autorizaciones o decisiones comerciales, la IA tendrá una capacidad limitada de resolución autónoma.
- **Costos adicionales elevados**: si se incorporan servicios externos, mantenimiento, almacenamiento, monitoreo y desarrollo, el costo total de la solución puede incrementarse.


## 2 - Elección del modelo: Ollama local

### Costos
La implementación local permite reducir los costos operativos a largo plazo, ya que evita depender de servicios de IA que cobran por consumo de tokens o cantidad de solicitudes. 
Si bien requiere una inversión inicial en hardware, infraestructura y mantenimiento, el costo por consulta disminuye considerablemente a medida que aumenta el volumen de interacciones.

### Privacidad
Al ejecutarse dentro de una infraestructura propia, los datos de clientes y reclamos no necesitan enviarse a proveedores externos de inteligencia artificial, esto proporciona un mayor control sobre la información procesada y reduce los riesgos asociados a la exposición de datos personales.

### Conclusión
La implementación local representa una alternativa adecuada para el proyecto, ya que permite mantener el control sobre la infraestructura, 
reducir los costos recurrentes y proteger la información de los clientes. 

Si bien requiere asumir responsabilidades adicionales de mantenimiento, actualización y disponibilidad de los servicios, ofrece una arquitectura flexible y escalable que permite adaptar los recursos a las necesidades del negocio, manteniendo un equilibrio entre eficiencia operativa, calidad de respuesta y seguridad de la información.

### Vector store y embeddings
- **Supabase pgvector:** Postgres administrado, plan gratuito, nodo nativo en n8n.
- **`qwueen3-embedding:0.6b` (1024 dimensiones):** se usa el **mismo** modelo en la ingesta y en la consulta, que es requisito para que la similitud tenga sentido.
- **Idempotencia:** antes de reindexar, el flujo (**Actualizar documents para RAG**) borra en Supabase el documento y genera un nuevo asi evita generar duplicados.


## 3 - Agente con RAG vs Nodo de IA simple

- Con RAG vs Sin RAG
**Sin RAG:**, el modelo responde con su conocimiento general: inventa datos desactualizados o los inventa. 
**Con RAG:**, la respuesta sale solo de los documentos que actualiza el equipo.


- Nodo IA simple vs AI Agent
**Un nodo de IA simple:** recibe un texto y devuelve otro: no decide si buscar ni qué hacer después. 
**El AI Agent:** decide si llama a la herramienta RAG (no lo necesita, por ejemplo, para un saludo o una consulta fuera de alcance), usa la memoria para entender seguimientos y toma una decisión.





## 4 - Arquitectura de Workflows

### Actualizacion de DB para RAG
Flujo de actualizacion de DB con consultas frecuentes, esta automatizacion se ejecuta cuando el archivo es actualizado en Google Drive.

![UML]("Capturas/UML%20-%20Actualizacion%20de%20DB%20para%20RAG.png")


### Agente Telegram + RAG + respuesta
Flujo de agente de Telegram, involucra un agente de IA




**Entrada 2: GitHub (API con token).** GitHub Trigger con evento push → IF que revisa si el push modificó `data/conocimiento.json` → descarga del archivo por la API → decodificación y validación de cada documento → Data Loader, Splitter y Gemini Embeddings → **Supabase insert**.

