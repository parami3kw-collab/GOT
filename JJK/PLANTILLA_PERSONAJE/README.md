# PLANTILLA DE PERSONAJE — JUJUTSU KAISEN

De aquí sale la carpeta de cada personaje. **No es una partida.**

| Archivo | Pasa a llamarse | Qué es |
|---|---|---|
| `CANON_PLANTILLA.md` | `CANON_<PJ>.md` | Quién es, su técnica, a quién conoce, qué se calla y cómo lo trata el simulador |
| `PUNTO_DE_ENTRADA_PLANTILLA.md` | `PUNTO_DE_ENTRADA_<PJ>.md` | Dónde y cuándo puede empezar |
| `plantilla_ficha.html` | `<pj>_ficha.html` | La ficha visual |
| Este `README.md` | `README.md` | El texto de abajo, relleno |

## Lo que hace falta para crear uno

**Imprescindible:**
1. **Nombre y edad.**
2. **De dónde sale:** clan, familia de hechiceros, casa civil, otra época.
3. **Dónde está:** alumno de Tokio o de Kioto, titulado, por libre, al otro lado.
4. **Su técnica**, aunque sea en una frase. Los límites se afinan después. Vale también "ninguna".

**Ayuda mucho:**
5. Imagen de referencia: cara, cuerpo, ropa, armas.
6. Grado, en el papel y de verdad.
7. Carácter, y una cosa que se le dé mal.
8. A quién del canon conoce, y de qué.
9. Un secreto. O que no lo tenga.
10. En qué momento de la historia apetece empezar.

Lo que no se diga queda como *(sin fijar)*.

---

## Texto para el README de cada personaje

```markdown
# PARTIDA [NOMBRE DEL PJ]

Partida propia de **[PJ]**, único personaje jugador.

**[PJ]**, [edad], [quién es en dos o tres frases].

## Orden de carga para la IA
1. `../SISTEMA/PROMPT_MAESTRO_JJK.md`: las reglas del simulador, la Declaración de Control y el Bloque de Contenido.
2. `../SISTEMA/ENERGIA_MALDITA_JJK.md`: cómo funciona el poder, los grados y las misiones.
3. `../SISTEMA/CANON_MUNDO_JJK.md`: el mundo, quién es quién y lo que viene.
4. `CANON_<PJ>.md`: el personaje. Su §11 completa las reglas del prompt.
5. `PUNTO_DE_ENTRADA_<PJ>.md`: elegir la opción A (…), la B (…) o la C (…).

## Material de apoyo
- `referencia_<PJ>`: …
- `<pj>_ficha.html`: ficha visual (resumen del canon).

Los datos marcados *(sin fijar)* en el canon los decide el jugador. Los marcados *(por defecto)* valen mientras el jugador no diga otra cosa.
```
