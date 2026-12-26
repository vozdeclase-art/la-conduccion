# La Conducción — simulador de mundo laboral

Un solo archivo HTML, mobile first. El humano observa y avanza el tiempo. No hay botones de decisión: el mundo se simula.

## Qué hay

- **17 entidades**: sindicatos (metal, docentes, camioneros), empresas (Metalúrgica Sur, Concesión de Transporte), partidos (izquierda, centro, conservador), cámaras (Diputados, Senadores), central sindical, medios (La Voz de la Provincia, Radio La Base), tribunales (Laboral, Supremo), comunidad (Barrio Alto) y el Gobierno / Ministerio de Trabajo.
- **34 personajes** con rol, edad, tono, postura, rasgos (liderazgo, agresividad, pragmatismo, lealtad), ánimo, energía y una agenda propia.
- **Simulación continua**: todos los personajes y todas las entidades actúan cada día. Cada 7 días pasa una fase semanal; al cambiar de mes pasa una fase mensual. Hay temporadas y elecciones cada 4 años en octubre.
- **Mundo**: inflación, desempleo, tensión, tono de prensa, apoyo público y confianza cambian con las acciones. Las cámaras pueden crear leyes y los tribunales casos.
- **Casos judiciales reales**: el tribunal abre y trata causas con detonante, partes, representantes, demanda, historia, reacciones, audiencia y veredicto. Hay una pestaña **Casos** para abrir cada expediente.
- **Cada acción coherente**: cada personaje y entidad solo puede ejecutar acciones propias de su tipo y rol. Cada crónica incluye detonante, partes y reacciones; las causas judiciales incluyen expediente, partes y reacciones.
- **Crónica generada y extensa**: las entradas no están escritas de antemano. Se producen de las acciones simuladas y incluyen titular, lead, cuerpo, actores y efectos sobre el mundo. Hay también cierres semanales y mensuales que resumen el estado del sistema. La lista se mantiene en los últimos 800 registros y la Crónica muestra los últimos 300 agrupados por día.
- **Fichas**: cada entidad muestra sus personajes y actos recientes; cada personaje muestra sus actos recientes y sus rasgos.

## Controles

- **1 día**, **1 semana** o **1 mes** para avanzar la simulación.
- **Hoy**: estado del mundo, entidades y últimas crónicas.
- **Crónica**: registros generados por las acciones.
- **Actores**: entidades y personajes; abrí una ficha para ver sus actos.

La interfaz es de observación: no se elige táctica, formación ni casilla. El jugador solo mira y avanza el tiempo.

## Verificación

Probado con Node y DOM simulado: 17 entidades, 34 personajes, avance de días/semanas/meses, apertura de fichas, 120 meses y run largo sin `NaN`; la crónica se mantiene acotada. El build se publica en GitHub Pages.

## Archivos

- `index.html` / `sindicato.html`: esta versión de simulación.
- `sindicato-observador.html`: versión móvil anterior de observación con crónica escrita.
- `sindicato-completo.html`: versión anterior con planificación y eventos.
- `sindicato-anterior.html`: versión anterior de campaña de 10 años.

## Nota

Los textos de crónica se generan con plantillas a partir de los resultados de las acciones; la simulación de acciones, actores y efectos es el motor, no un guion fijo.