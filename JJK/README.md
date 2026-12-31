# JJK — Partidas de rol de Jujutsu Kaisen

El sistema es común a todo el universo y cada personaje tiene su carpeta.

## El sistema

| Archivo | Qué es |
|---|---|
| [`SISTEMA/PROMPT_MAESTRO_JJK.md`](SISTEMA/PROMPT_MAESTRO_JJK.md) | Las reglas del simulador, las catorce Reglas de Oro, la Declaración de Control del PJ y el Bloque de Contenido |
| [`SISTEMA/ENERGIA_MALDITA_JJK.md`](SISTEMA/ENERGIA_MALDITA_JJK.md) | Cómo funciona el poder: reserva, técnicas, votos, Destello Negro, energía inversa, dominios, grados, combate, progresión, misiones y glosario |
| [`SISTEMA/CANON_MUNDO_JJK.md`](SISTEMA/CANON_MUNDO_JJK.md) | El mundo: quién manda, cronología, reparto, quién sabe qué, verdades ocultas y lo que viene si nada lo cambia. **Cuenta el final del manga** |
| [`SISTEMA/PUNTOS_DE_ENTRADA_JJK.md`](SISTEMA/PUNTOS_DE_ENTRADA_JJK.md) | Ocho arranques, de la A a la H, que valen para cualquier personaje |
| [`PLANTILLA_PERSONAJE/`](PLANTILLA_PERSONAJE/) | De donde sale cada personaje nuevo, y la lista de lo que hace falta para crearlo |

## Orden de carga para la IA

1. `SISTEMA/PROMPT_MAESTRO_JJK.md`
2. `SISTEMA/ENERGIA_MALDITA_JJK.md`
3. `SISTEMA/CANON_MUNDO_JJK.md`
4. `<Personaje>/CANON_<PJ>.md`
5. `<Personaje>/PUNTO_DE_ENTRADA_<PJ>.md`, o una opción de `SISTEMA/PUNTOS_DE_ENTRADA_JJK.md`

## Partidas

| Carpeta | Personaje | Contenido |
|---|---|---|
| [`Takumi_Rensuke/`](Takumi_Rensuke/) | Takumi Rensuke (la chica sin voz que toma prestada la de los personajes de ficción) | Canon, puntos de entrada A–D, ficha y referencia |
| [`Emi_Janzuke/`](Emi_Janzuke/) | Emi Janzuke (la alumna sin energía que convierte en jefe final a quien pega cerca de ella) | Canon, puntos de entrada A–E, veinticuatro personajes en cuatro géneros, ficha y referencias |

## En qué se diferencia de `GOT/`

- **Un solo prompt maestro para todos.** En `GOT/` cada carpeta lleva su copia. Aquí, un arreglo en `SISTEMA/` vale para todas las partidas. Lo particular de cada personaje va en su canon, §11.
- **Hay un sistema de poder.** En Poniente bastaba con la lógica de las armas.
- **El Bloque de Contenido es otro.** Violencia y horror, sí; contenido sexual, no: casi todo el reparto va al instituto.
