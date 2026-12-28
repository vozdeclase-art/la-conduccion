# La Conducción — simulador de mundo laboral

Un simulador de un solo archivo, mobile first, sin dependencias. El jugador entra a un sindicato que ya existe y dirige una corriente interna: no se crea nada desde cero, se hereda un tablero en movimiento.

## Mundo vivo

- Cinco corrientes con ejes, agenda, líder, fuerza electoral, base, caja, medios, cuadros, legitimidad, cohesión y riesgo.
- Nueve atributos del sindicato: afiliados, caja, delegados, movilización, personería, infraestructura, legitimidad, cohesión y burocratización.
- Cuatro canchas simultáneas: empresa, movimiento sindical, sociedad civil y Estado. Cada una tiene control, tensión y poder.
- Coyuntura: inflación, desempleo, ventana de reforma, interna, paritaria y congreso.
- Las corrientes y las canchas se mueven cada semana aunque el jugador no intervenga. Hay internas cada dos años y congresos cada cuatro.
- Al cerrar el ciclo se evalúa poder institucional, hegemonía, legitimidad y cohesión; el modo de juego puede cambiar a oposición, escisión, cooptación o base.

## Jugada

El tablero muestra la Fase 1 (Informe), la Fase 2 (Jugada) y la Fase 3 (Resultado). Antes de avanzar se elige una línea: conflicto, negociación, institucional, movilización o alianza. Se asignan recursos de caja, delegados y medios. Cada jugada sube algo y baja algo: costo de caja y cohesión, cambios en movilización, personería, tensión y apoyo público. Luego se resuelven 7 o 28 días y el mundo genera crónicas.

## Crónica y casos

La crónica se genera desde las acciones de personajes y entidades, no está escrita de antemano. Cada registro tiene titular, lead, cuerpo, actores y efectos. Los cierres semanales y mensuales resumen el sistema. Las causas judiciales tienen detonante, demanda, partes, representantes, historia, reacciones, audiencia y veredicto. Hay una pestaña Casos para abrir cada expediente.

La lista se mantiene en los últimos 800 registros; la Crónica muestra los últimos 300 agrupados por día.

## Archivos

- `index.html` y `sindicato.html`: build actual.
- `sindicato-completo.html`: build anterior de tiempo eterno.
- `sindicato-anterior.html`: build de campaña de 10 años.
- `sindicato-observador.html`: build observador con crónicas preescritas.

## Verificación

Tests con Node y DOM simulado: 17 entidades, 34 personajes, 5 corrientes, 4 canchas, 120 meses, 800 crónicas con estructura completa, modo de juego, plan de jugada y legado sin `NaN`.
