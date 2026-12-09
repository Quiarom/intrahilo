# Bullao para cuentas por pagar · investigación y definición

Estado: **borrador en consolidación**, no implementación de pagos. Fecha de consulta: 2026-10-17. El radar actual se conserva. Las recomendaciones siguientes no convierten las capacidades propuestas en funciones existentes.

## Decisión de producto preliminar

Reutilizar la base de Bullao como **bandeja de decisiones sobre cuentas por pagar**, no construir un banco, una réplica de Deel ni un ERP. Flujo: factura ficticia → extracción con evidencia → normalización → comparación con acuerdo y reglas → aprobación para pago simulado / freno / revisión humana → registro explicable y consultable por MCP.

La diferencia propuesta es una decisión trazable y reproducible dentro de límites, no «una IA que paga». La originalidad y utilidad comercial todavía requieren validación; las aprobaciones de facturas ya existen en el mercado.

## Fuentes primarias ya revisadas por el padre

- Blinka producto: https://blinka.co/ — consulta con navegador además del extractor: el extractor pierde parte del footer y los SVG consumen presupuesto de texto.
- Centro legal canónico: https://docs.blinka.co/legal/overview
- Términos: https://docs.blinka.co/legal/terms-of-service
- Socios: https://docs.blinka.co/legal/partner-disclosures
- Índice documental: https://docs.blinka.co/llms.txt
- Evento: https://hackathon.30x.com/
- Consejos de jueces entrevistados por Devpost: https://info.devpost.com/blog/hackathon-judging-tips
- Requisitos de evaluación: https://info.devpost.com/blog/understanding-hackathon-submission-and-judging-criteria
- Demo de proyecto: https://info.devpost.com/blog/6-tips-for-making-a-hackathon-demo-video
- MLH, plan de evaluación: https://guide.mlh.com/general-information/judging-and-submissions/judging-plan
- Qdrant, alcance técnico: https://qdrant.tech/documentation/overview/

El reto específico y sus restricciones proceden de la ficha completa aportada por Daniel. La página pública del evento no expone aquí su rúbrica detallada; no inventar pesos, duración oficial del video ni hora/zona del cierre.

## Qué es Blinka y dónde encaja Bullao

Blinka se presenta como plataforma bancaria para empresas globales: cuentas USD, pagos, tarjetas, tesorería y back office. Legalmente es una fintech, no un banco. La landing identifica Portage Bank para servicios bancarios; su centro legal identifica Third National para tarjetas y Mural Pay para infraestructura de pagos y liquidación de stablecoins. No implica que Bullao tenga acceso a esos proveedores ni que deba integrarlos.

En back office, la landing anuncia invoicing para **crear facturas y cobrar**, gestión de proveedores y automatizaciones contables con referencia a QuickBooks. Eso no prueba por sí solo un flujo autónomo completo de revisión de facturas recibidas. Los términos mencionan APIs; el índice público consultado contiene documentos legales, no un contrato técnico de API de facturas/pagos. Conclusión limitada: no hay integración técnica verificada para esta demo, no que Blinka carezca de API.

Los términos generales y los de tarjetas incluyen diferencias de elegibilidad/geografía; no extrapolar que cualquier empresa de cualquier país puede abrir todos sus productos. Para el prototipo basta una sociedad estadounidense ficticia, conforme a la ficha del reto. No se abre una cuenta ni se hace KYB.

## Base real que sí podemos reutilizar

Inspección del checkout `/root/intrahilo`, commit `654b2f2` (la ruta es operativa, no identidad de marca). El repositorio público todavía se resuelve como `Quiarom/intrahilo` al consultar GitHub. No se ha renombrado desde esta investigación. Hay una modificación local previa en docs/HACKATHON.md que se conserva.

- `src/server.ts`: servidor Node loopback, validación de entradas/origen, actualización por SSE y evidencia navegable. Reutilizar la estructura, no las rutas de radar como si fueran finanzas.
- `src/core/index.ts`: SQLite nativo, transacciones de ingesta y rollback, IDs, procedencia y ejecuciones. Crear tablas de cuentas por pagar separadas; no convertir conversaciones en facturas mediante un cambio de etiquetas.
- `src/mcp.ts`: SDK oficial y herramientas acotadas de consulta. No migrar a FastMCP solo por el nombre. Todavía no hay herramientas de facturas.
- `web/`: React y componentes/estados de carga, error y evidencia; conservar un visor pequeño de reglas y decisiones porque lo pide el entregable, aunque el uso cotidiano sea assistant-native.
- CI, MIT, guías Open Source y pruebas siguen siendo reutilizables.

No reutilizar ciegamente:
- `sanitizeText` del radar elimina patrones similares a teléfonos y nombres propios: podría alterar importes, referencias y beneficiarios. Las facturas ficticias necesitan campos íntegros y una política de visualización específica.
- La deduplicación de mensajes está acotada por fuente/procedencia. Una misma factura recibida por correo y chat debe cruzar canales dentro de la misma empresa; un hash de archivo no detecta un PDF regenerado.
- La taxonomía y comparación temporal editorial no son un motor de autorización.
- El registro de runs actual no es un audit log financiero inmutable, ni registra todavía versiones de reglas y autorizaciones.

## Qdrant: contexto, no autoridad

Estado observado: no respondieron `127.0.0.1:6333/healthz` ni `127.0.0.1:11434/api/tags`. `src/providers.ts` tiene un adaptador opcional de embeddings Ollama y búsqueda Qdrant, con fallback textual comprobado. No se verificó recuperación vectorial real. Las búsquedas de historial/vault no aportaron evidencia de otro ETL Qdrant ya operativo; esta observación es acotada, no un inventario universal de todos los proyectos.

Qdrant puede sugerir acuerdos y documentos relacionados. No es un ETL, un ledger ni la fuente de verdad de presupuesto, identidad del beneficiario o aprobación. La coincidencia semántica no autoriza nada. Toda referencia recuperada se resuelve contra el registro canónico y su versión/vigencia; un acuerdo no encontrado o ambiguo exige revisión, no un permiso implícito.

La implementación actual indexa durante la consulta y conserva hashes sincronizados en memoria. Para un pipeline de facturas conviene indexar después de persistir, con trabajo reintentable y referencias a versión/hash de contenido. SQLite conserva estados y hechos; el índice es reconstruible y su caída no debe habilitar aprobaciones. No hace falta añadir una cola externa al MVP.

## Mindset de hackathon aplicado, no promesa de ganar

La página del evento anuncia cierre de subida el 18 de octubre y exige repositorio público durante revisión e inicio después del kickoff. No publica en la extracción una hora/zona concreta; confirmarla con la organización. La historia Git local empieza el 17 de octubre; conservar y declarar la reutilización de la base, sin presentarla como trabajo financiero ya terminado.

Devpost recomienda cumplir los criterios completos, mostrar un producto utilizable y evitar un video bonito sin código real. MLH recomienda que el video sea una demo del hack, no solo una presentación. Son consejos generales, no reglas específicas de 30X ni garantía de premio.

Aplicación concreta al reto Blinka:
1. Seguridad es puerta de entrada: según la ficha, aprobar un pago indebido descalifica. No sacrificarla para aumentar autonomía.
2. La escena protagonista no es una factura normal: son dos facturas válidas por separado que compiten por el mismo presupuesto, un reenvío duplicado y una autorización humana que llega cuando las reglas ya cambiaron.
3. El jurado tiene que ver qué decidió el sistema, qué evidencia usó y qué regla lo explica, sin abrir código.
4. Demostración y re-ejecución determinista desde instalación limpia, sin depender de un servicio externo no disponible.
5. Reservar tiempo explícito para video, instrucciones y enlaces accesibles. No añadir una integración solo para enumerar más logos.

## Estado de verificación de la base

Ejecutado durante esta investigación: `npm run typecheck`, `npm test`, `npm run test:mcp`. Resultado: types correcto, **42 pruebas aprobadas y cero fallos**, `MCP_SMOKE_OK` con cuatro herramientas de radar y argumentos inválidos rechazados. Esto verifica el producto anterior, NO un motor de facturas todavía inexistente. Qdrant/Ollama siguen sin servicio local comprobado.

## Pendiente de consolidación

Resultados de investigación comercial (Blinka/Ramp/BILL/Mercury/Deel/comparable regional), licencias/categorías Open Source, definición de estados/políticas y alcance final de implementación. Los subagentes Luna están investigando estas partes; no se cuentan resultados hasta recibirlos y contrastarlos.
