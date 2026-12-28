# La Conducción — simulador de mundo laboral

Un simulador de un solo archivo, mobile first, sin dependencias. El jugador entra a un sindicato que ya existe y dirige una corriente interna: no se crea nada desde cero, se hereda un tablero en movimiento.

## Mundo vivo

- Cinco corrientes con ejes, agenda, líder, fuerza electoral, base, caja, medios, cuadros, legitimidad, cohesión y riesgo.
- Nueve atributos del sindicato: afiliados, caja, delegados, movilización, personería, infraestructura, legitimidad, cohesión y burocratización.
- Cuatro canchas simultáneas: empresa, movimiento sindical, sociedad civil y Estado. Cada una tiene control, tensión y poder.
- Coyuntura: inflación, desempleo, ventana de reforma, interna, paritaria y congreso.
- Las corrientes y las canchas se mueven cada semana aunque el jugador no intervenga. Hay internas cada dos años y congresos cada cuatro.
- Al cerrar el ciclo se evalúa poder institucional, hegemonía, legitimidad y cohesión; el modo de juego puede cambiar a oposición, escisión, cooptación o base.

## Sistema de pantallas

La interfaz mobile jerarquiza para no saturar:

- **Tablero**: una sola barra apilada (vos, conducción, rivales, patronal), cuatro chips de canchas con tensión, tres barras críticas (legitimidad, caja, cohesión) y la fecha/próximo hito. Los números exactos están en fichas, no en el tablero.
- **Corrientes**: ficha de la corriente del jugador y una lista de rivales; cada una abre su ficha completa. Incluye personajes bajo demanda.
- **Canchas**: las cuatro canchas en acordeón, cerradas por defecto.
- **Boletín**: últimas crónicas, expedientes judiciales y un acordeón de historial completo.

Navegación: 4 íconos inferiores. Una decisión por pantalla. El turno pasa por Informe → Decisión → Resultado. La decisión ofrece tres opciones (Conflicto, Negociación, Disputa interna), un slider de recursos 0-100 y botones de confirmar/volver. El resultado muestra titular generado, tres barras antes/después y una reacción de la base; “Ver consecuencias” vuelve al tablero actualizado.

## Crónica y casos

La crónica se genera desde las acciones de personajes y entidades, no está escrita de antemano. Cada registro tiene titular, lead, cuerpo, actores y efectos. Los cierres semanales y mensuales resumen el sistema. Las causas judiciales tienen detonante, demanda, partes, representantes, historia, reacciones, audiencia y veredicto. Los expedientes se abren desde la pestaña Boletín.

La lista se mantiene en los últimos 800 registros; la Crónica muestra los últimos 300 agrupados por día.

## Archivos

- `index.html` y `sindicato.html`: build actual.
- `sindicato-completo.html`: build anterior de tiempo eterno.
- `sindicato-anterior.html`: build de campaña de 10 años.
- `sindicato-observador.html`: build observador con crónicas preescritas.

## Verificación

Tests con Node y DOM simulado: 17 entidades, 34 personajes, 5 corrientes, 4 canchas, 120 meses, 800 crónicas con estructura completa, modo de juego, plan de jugada y legado sin `NaN`.

## Verificación de interfaz

Test de flujo con DOM simulado: tablero, chips/canchas, corrientes y ficha, boletín y expedientes, informe, decisión con tres opciones y slider, resultado con barras y cita, y vuelta al tablero. También 120 meses con 800 crónicas y legado sin `NaN`.
