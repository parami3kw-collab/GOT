# PLANTILLA DE PERSONAJE — DC, UNIVERSO DE SNYDER

De aquí sale la carpeta de cada personaje. **No es una partida.**

| Archivo | Pasa a llamarse | Qué es |
|---|---|---|
| `CANON_PLANTILLA.md` | `CANON_<PJ>.md` | Quién es, qué sabe hacer, qué pone en la carpeta de Waller y qué no pone |
| `PUNTO_DE_ENTRADA_PLANTILLA.md` | `PUNTO_DE_ENTRADA_<PJ>.md` | Dónde y cuándo puede empezar |
| `plantilla_ficha.html` | `<pj>_ficha.html` | La ficha visual, con forma de expediente |
| Este `README.md` | `README.md` | El texto de abajo, relleno |

## Lo que hace falta para crear uno

**Imprescindible:**
1. **Nombre y edad.** Adulto: en Belle Reve no hay menores.
2. **Qué sabe hacer**, aunque sea en una frase. Un poder o un oficio. Cuatro de los seis presos de 2016 no tienen poderes.
3. **Qué hizo** para acabar encerrado. O por qué está fuera, si no es un preso.
4. **La palanca:** la persona, la cosa o la promesa con la que Waller puede obligarlo. Vale también "ninguna", y entonces por qué.

**Ayuda mucho:**
5. Imagen de referencia: cara, cuerpo, ropa, armas.
6. Qué hay en su baúl.
7. Quién lo cogió: Batman, Flash, ARGUS, la policía. O se entregó.
8. Carácter, y una cosa que se le dé mal.
9. A quién del canon conoce, y de qué.
10. Un secreto que no esté en la carpeta. O que no lo tenga.
11. En qué momento de la historia apetece empezar.

Lo que no se diga queda como *(sin fijar)*.

---

## Texto para el README de cada personaje

```markdown
# PARTIDA [NOMBRE DEL PJ]

Partida propia de **[PJ]**, único personaje jugador.

**[PJ]**, [edad], [quién es en dos o tres frases].

## Orden de carga para la IA
1. `../SISTEMA/PROMPT_MAESTRO_DC.md`: las reglas del simulador, la Declaración de Control y el Bloque de Contenido.
2. `../SISTEMA/ESCUADRON_Y_PODERES_DC.md`: la escala de poder, la bomba, la condena, Belle Reve y las misiones.
3. `../SISTEMA/CANON_MUNDO_DC.md`: el mundo, quién es quién y lo que viene.
4. `CANON_<PJ>.md`: el personaje. Su §11 completa las reglas del prompt.
5. `PUNTO_DE_ENTRADA_<PJ>.md`: elegir la opción A (…), la B (…) o la C (…).

## Material de apoyo
- `referencia_<PJ>`: …
- `<pj>_ficha.html`: ficha visual (resumen del canon).

Los datos marcados *(sin fijar)* en el canon los decide el jugador. Los marcados *(por defecto)* valen mientras el jugador no diga otra cosa.
```
