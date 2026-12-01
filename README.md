# Pruebas de documentos y modelos en el GB10

Mediciones de lectura de documentos y de inferencia en el GB10. Cada informe describe la carga, los parámetros del ensayo y los resultados observados.

En las pruebas de conversación, cada ficha indica el límite configurado de solicitudes activas y cuántas se observaron durante la ejecución.

## Resultados por modelo

| Modelo | Máximo por conversación | Informe |
|---|---:|---|
| Qwen3.8-27B-NVFP4 | 262.144 tokens | [Resultados y configuración](modelos/nvidia-qwen3.8-27b-nvfp4/README.md) · [Conversaciones con varios usuarios](modelos/nvidia-qwen3.8-27b-nvfp4/conversaciones-recurrentes/README.md) |

## Pruebas de documentos

| Comparación | Qué responde |
|---|---|
| [Lector OCR: PP-OCRv6 frente a Unlimited OCR 2](comparaciones/ocr-pp-ocrv6-vs-unlimited-ocr-2/README.md) | ¿Cuántos importes, fechas e identificadores reconoce cada lector en cuatro calidades de escaneo? |
| [Servicio completo: nube (Azure + Claude) frente al GB10 (PP-OCRv6 + Qwen)](comparaciones/documentos-azure-claude-vs-pp-ocrv6-qwen/README.md) | ¿Cuánto texto y cuántos datos de factura acierta cada uno según la calidad del escaneo? Incluye dos fallos del servicio local encontrados y corregidos. |
| [DocIntel original frente a Offline del 27 de noviembre](comparaciones/docintel-original-vs-offline-27-noviembre/README.md) | ¿En qué mejoró Offline sobre las mismas imágenes? Cuatro series comparadas en campos de factura, palabras y cifras. |
| [Tiempos de procesamiento en la nube y en el GB10](comparaciones/tiempos-documentos-nube-vs-gb10/README.md) | ¿Cuánto cambia la espera según el formato, la longitud y los envíos simultáneos? |
| [Concurrencia entre documentos en el GB10](comparaciones/concurrencia-documental-gb10/README.md) | ¿Cuántos ficheros terminan por hora y cuánto espera una factura detrás de un escaneado de 300 páginas? |
| [OCR en CPU, GPU y con GLM-OCR](comparaciones/ocr-cpu-gpu-y-glm/README.md) | ¿Cuánto acelera la GPU y qué errores quedan en las páginas que pasan sin revisión? |

<!-- conclusiones-inicio -->
## Personas que pueden conversar hasta llenar el contexto

La [comprobación por presupuesto de memoria](modelos/nvidia-qwen3.8-27b-nvfp4/capacidad-de-conversacion/README.md) sigue conversaciones desde unos 512 tokens hasta casi 262.144, conservando todos los mensajes y las respuestas reales.

| Memoria configurada | Personas que completaron todo el recorrido útil | Resultado con dos personas |
|---:|---:|---|
| 35% | 1 | Caché llena y plazos de espera agotados |
| 40% | 1 | Caché llena y un plazo de espera agotado |
| 50% | 1 | Dejó de cumplir los tiempos establecidos |
| 60% | 1 | Dejó de cumplir los tiempos establecidos; repetición completada |
| 70% | 1 | Dejó de cumplir los tiempos establecidos |
| 85% | 1 | Dejó de cumplir los tiempos establecidos |
| 92% | 1 | Dejó de cumplir los tiempos establecidos |

**Esta tabla usa razonamiento desactivado**, respuestas solicitadas de hasta 100 palabras, mensajes simultáneos y al menos 30 segundos de pausa entre rondas. Se exige primer texto visible en un máximo de 5 segundos para el 95% de las peticiones, ninguna espera superior a 10 segundos, al menos 5 tokens/s para el 95% y respuesta completa en 120 segundos para el 95%. Debe cumplirse en todo el recorrido y en cada tramo de hasta 16 rondas.

Es la capacidad comprobada bajo esa referencia, no un máximo universal de personas conectadas. Una prueba detenida por lentitud no demuestra que las conversaciones no puedan terminar si se aceptan esperas mayores. Los controles siguientes comprueban otras cargas.

**El límite del servidor fue cuatro solicitudes activas en estos recorridos de una y dos personas.** No obligó a las dos conversaciones a ejecutarse de una en una. Los perfiles con una persona completaron 257 rondas y terminaron naturalmente a menos de 160 tokens del máximo; no se forzó una respuesta para rellenar exactamente el contexto.

[Comparar los tiempos cerca del límite, la memoria realmente ocupada y cada intento](modelos/nvidia-qwen3.8-27b-nvfp4/capacidad-de-conversacion/README.md).

## Controles anteriores con 20 personas

Estos controles usaron **70% de memoria y un límite de 32 solicitudes activas**. Cada persona conservó su historial entre mensajes.

| Carga de 20 personas | ¿Terminaron? | Espera al continuar, p95 |
|---|---|---:|
| Chat con unos 8.192 tokens, razonamiento desactivado y hasta 2.048 de salida | 60/60 respuestas visibles y terminadas naturalmente | 2,0 s |
| El mismo control con unos 32.768 tokens | 60/60 respuestas visibles y terminadas naturalmente | 7,4 min |
| Crecimiento sintético hasta 262.144 tokens | Las 20 personas llegaron al máximo; 40/40 respuestas completas | 172,9 min |

En el chat corto, el primer turno fue más lento: 103,2 s de espera visible p95. La prueba del contexto máximo pidió 512 tokens de salida por turno y tardó 346,5 minutos en total. **Poder terminar no significa poder conversar con rapidez.**

El 70% es una referencia medida, no un mínimo demostrado. El 60% obtuvo resultados cercanos en algunas cargas sintéticas, y subir al 85% no mejoró las dos comparaciones iniciales frente al 70% en estas ejecuciones. [Comparar las mediciones por presupuesto de memoria y número de personas](modelos/nvidia-qwen3.8-27b-nvfp4/README.md#resultados-por-configuración).
<!-- conclusiones-fin -->

## Qué puedes comprobar

- **Si todas las conversaciones terminaron:** cuántas recibieron la respuesta completa solicitada.
- **Si llegaron al máximo de tokens:** se comprueba la suma real de historial y respuesta. También se distingue un límite reducido por falta de memoria.
- **Si respondieron a la vez o por turnos:** se muestran el solapamiento, las colas y los recálculos.
- **Cuánto tardaron y cuánta memoria usaron:** cada prueba incluye los tiempos y velocidades de cada conversación.

Un ejemplo: **262.016 tokens de historial + 128 de respuesta = 262.144 tokens en la conversación**. Llegar a ese límite no significa generar 262.144 tokens de respuesta nueva.

## Dónde está cada cosa

Entra en **modelos → nombre del modelo**. Para saber cuántas personas pueden conversar hasta el límite, elige **capacidad de conversación**. Las comparaciones iniciales y las conversaciones recurrentes conservan las otras cargas ensayadas. Cada prueba reúne su explicación en `README.md`, sus mediciones y sus parámetros en la misma carpeta.

- [Guía de lectura](GUIA-DE-LECTURA.md): significado de las medidas y cómo se hicieron las pruebas.
- [Herramientas de prueba](scripts): sondas para medir un servidor compatible con vLLM.

## Licencia

El contenido de este repositorio se publica bajo [CC BY 4.0](LICENSE): puedes reutilizarlo y adaptarlo citando la fuente.
