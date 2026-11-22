# Contexto de la hackathon 30X

Proyecto preparado para el reto Radar de contenido de [30X Hackathon](https://hackathon.30x.com/). La web del evento indica que el repositorio debe ser público durante la revisión. El proyecto es una propuesta independiente; no es un producto oficial ni implica respaldo de 30X o de sus aliados. No se copian sus logotipos.

## Objetivo rector de Bullao

¿Cómo puede un equipo de contenido descubrir, de forma confiable y sin gastar una fortuna, qué temas y formatos están despegando en redes, por qué funcionan y si encajan con su audiencia?

La comunidad es un sensor de necesidades y un filtro de relevancia, no el universo completo del producto ni un sustituto de observar contenido público en redes. Una comunidad puede organizarse sobre Telegram o WhatsApp; eso no convierte sus mensajes en datos públicos accesibles ni autoriza importar grupos privados, exportaciones privadas, cookies personales o contenido tras login.

Entra contenido público accesible mediante mecanismos permitidos. No entran datos privados, contenido detrás de login de terceros, evasión de controles ni técnicas contrarias a términos de servicio. La mención de JEV en los caminos opcionales del reto no revoca la restricción previa de este proyecto de no usarlo. No se activarán facturación ni nuevas APIs pagas.

## Flujo objetivo, aún no implementado completo

Pieza pública y observaciones fechadas → señal temprana de tema/formato → explicación de rasgos observables → contraste con necesidades de la audiencia → oportunidad editorial con evidencia, límites y propuesta diferenciada de hechos.

- Distinguir formato (por ejemplo, tutorial o comparativa) de soporte (video, carrusel o texto).
- Analizar gancho, estructura y contexto solo cuando el contenido permitido esté disponible. No inferir un gancho desde el título si no se vio la pieza.
- Sin observaciones temporales comparables, describir una pieza encontrada, no crecimiento demostrado. Popularidad acumulada no equivale a tendencia emergente.
- «Por qué pudo funcionar» es una hipótesis apoyada en rasgos y comparaciones, no causalidad probada. No atribuir rendimiento al autor, al momento o al formato sin evidencia suficiente.
- El encaje con ejecutivos y equipos de Latinoamérica aprendiendo IA requiere un perfil editorial explícito y evidencia de necesidades. No deducir preferencias de toda la audiencia desde una muestra pequeña.
- Interfaz principal: consultas MCP desde el asistente del usuario. Panel existente como visor opcional. No implica integración ya verificada con cuentas de Claude/ChatGPT/Hermes.

## Estado real y brecha

El flujo actual comprobado es: necesidad observada en conversaciones → evidencia → pregunta posiblemente pendiente → novedad externa relacionada → propuesta editorial. Hay importación, métricas por conversación, RSS/Atom, GitHub y MCP local de consulta. La comunidad de la demo es sintética; no se ha analizado Asilo Digital. Los recursos externos reales están separados.

Todavía no hay un radar verificado de crecimiento de publicaciones sociales, ni análisis persistido de formatos/ganchos, ni explicación causal de rendimiento. RSS y GitHub aportan contexto externo, pero no prueban por sí solos qué despega en redes. La próxima ampliación debe cerrar esta brecha con una fuente social pública permitida y un caso completo, no añadir conectores sin señal verificable.

Guion: [DEMO.md](DEMO.md). Reglas: [METRICS.md](METRICS.md). Comprobaciones registradas: [VERIFICATION.json](VERIFICATION.json). Estas comprobaciones locales no deben confundirse con el estado actual de CI, visible en la pestaña Actions.

El nombre actual del repositorio es provisional y está en revisión de marca. La referencia 30X se utiliza para identificar la participación prevista en el evento, no como atribución de propiedad del organizador.
