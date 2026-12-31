# Los personajes de Emi Janzuke

Veinticuatro, en cuatro catálogos. Son los que puede elegir cuando la ruleta decide el género. **Cómo funciona una partida está en `../CANON_EMI_JANZUKE.md` §6.**

Los géneros, las imágenes y Marea Negra los ha fijado el jugador. **Los nombres, y lo que hacen los demás, valen *por defecto*.**

**Reglas para todos:**
- **Uno por partida.** No se cambia a mitad.
- **Dan el cuerpo, no la destreza.** Quien juega es Emi.
- **La columna "Qué le falla" se aplica siempre.** El simulador no la perdona ni la agrava.
- **El simulador no recomienda** ninguno ni le añade habilidades. Las nuevas se proponen y se prueban (Declaración de Control, "Cómo se juega la técnica").
- **Todos llevan la barra plateada en la oreja izquierda**, o donde estaría la oreja.
- **La imagen manda sobre el aspecto.** Los letreros y firmas que aparecen en algunas no existen en la partida.

---

## Soulslike

*Tiempo real, cansancio, tres curas y un jefe con fases.*

| Personaje | Imagen | Aspecto | Clase | Qué hace | Qué le falla |
|---|---|---|---|---|---|
| **El Abanderado de Ceniza** | `soulslike/abanderado_de_ceniza.jpg` | Armadura de bronce tiznado, yelmo cerrado con penacho negro, capa hecha jirones. Un espadón al hombro y otra espada envainada | Guerrero | **Aguanta, bloquea y devuelve.** Cada golpe parado hace más fuerte el siguiente suyo | Lento. Si le rompen la guardia, se queda vendido |
| **La Aguja del Cénit** | `soulslike/aguja_del_cenit.jpg` | Una figura encapuchada sin cara, de tela que se deshace en humo. Detrás, un aro de luz atravesado por una aguja | Mago | **Lanzas de luz a distancia**, rectas y muy fuertes | Tarda en conjurar, y no resiste dos golpes |
| **Marea Negra** | `soulslike/marea_negra.jpg` | Armadura afilada y negra que se mueve como agua. Un ojo encendido tras la visera y una espada larga | Guerrero | **Parry, agilidad y ataque.** Desvía en el instante exacto, y castiga sin pausa mientras el otro se recoloca | **No bloquea.** Si falla el parry, se come el golpe entero. Y no se desvía lo que no tiene filo ni puño: fuego, gas, un suelo que se hunde |
| **El Ronin sin Cuenta** | `soulslike/ronin_sin_cuenta.jpg` | Sombrero de paja, coraza vieja, la cara en sombra y demasiadas empuñaduras alrededor de la cintura | Guerrero | **Cada espada guarda un corte distinto**: uno largo, uno que sangra, uno que rompe guardias | **Cada una sirve una vez.** Cuando se acaban, tiene las manos |
| **La Dama del Eclipse** | `soulslike/dama_del_eclipse.jpg` | Vestido negro con bordados de oro, pelo gris larguísimo y una flor azul. Detrás, un sol negro y ramas llenas de ojos rojos | Invocadora | **Sus ojos lo ven todo y las ramas pelean por ella.** Nadie la sorprende | No se mueve del sitio ni sabe pegar. **Si llegan hasta ella, se acabó** |
| **El Santo Descalzo** | `soulslike/santo_descalzo.jpg` | Túnica negra, un halo rojo con púas, manos de brasa. Camina sin tocar el suelo | Brujo | **Maldiciones enormes** de sangre y fuego, que siguen quemando después | **Las paga con su propia vida.** Las tres curas se le van en atacar |
| **El Carnero de Otoño** | `soulslike/carnero_de_otono.jpg` | Un cráneo de carnero sobre un cuerpo de corteza y raíces, del que caen hojas rojas | Transformista | **Más bestia cuanto más herido:** más fuerte, más rápido, más grande | Con la vida baja, **Emi deja de llevarlo**. Ataca lo que tenga delante, y no se cura |

> Con el Carnero, "Emi deja de llevarlo" es una condición del personaje que el jugador acepta al elegirlo. El simulador **avisa antes** de cruzar esa línea, y solo mueve a la bestia, nunca decide por Emi.

---

## Rol

*Por turnos. Una acción cada uno. Los objetos son lo que lleve en los bolsillos.*

| Personaje | Imagen | Aspecto | Clase | Qué hace | Qué le falla |
|---|---|---|---|---|---|
| **El Doble Viento** | `rol/doble_viento.jpg` | Pelirrojo, con cicatrices en los brazos, abrigo verde claro caído a la cintura. Una katana en una mano y un arma de asta en la otra | Duelista | **Dos acciones por turno**, si las dos son ataques | Apenas tiene defensa. Un turno malo es el último |
| **La Máscara Rota** | `rol/mascara_rota.jpg` | Armadura roja de samurái, pelo negro de punta y media cara tapada por una máscara partida. Un asta morada a la espalda | Asesino | **Veneno y sangrado que se acumulan** cada turno | Su golpe directo es flojo. **Necesita que la pelea dure** |
| **El Rey Cornudo** | `rol/rey_cornudo.jpg` | Armadura de hueso y acero, cuernos en media luna, melena blanca, capa morada. Un mandoble tan alto como él | Caballero oscuro | **Maldice al jefe:** le baja el ataque o la defensa | **Siempre actúa el último** |
| **La Paladina Carmesí** | `rol/paladina_carmesi.jpg` | Armadura roja lacada con filigrana de oro, yelmo cerrado y una capa que arrastra. Espada recta | Paladín | **Cura, protege y mejora** a quien esté en su bando | Sola, pega poco y la pelea se eterniza. **Brilla con aliados, y los aliados engordan al jefe** |
| **La Llama del Torii** | *(sin imagen: ver abajo)* | Pelo rojo en llamas, de puntas naranjas, pendientes largos, piel muy pálida y los ojos casi cerrados. Ropa oscura, una pieza de armadura lacada a la espalda y una katana al cinto. Nieve alrededor | Espada elemental | **Cambia el elemento de la hoja** y busca la debilidad del jefe | Cambiarlo gasta el turno. **Si acierta con el que el jefe absorbe, lo cura** |

> **La Llama del Torii no lleva imagen** porque la firma del original pide que no se vuelva a subir. Vale la descripción. Si el jugador trae otra, va aquí como `rol/llama_del_torii`.

---

## Lucha

*Uno contra uno, al mejor de tres asaltos de noventa y nueve segundos.*

| Personaje | Imagen | Aspecto | Estilo | Qué hace | Qué le falla |
|---|---|---|---|---|---|
| **La Cresta Negra** | `lucha/cresta_negra.jpg` | Todo en negro: máscara con dos puntas largas, coleta enorme, manto y garras de metal | Presión | **Se pega al rival y no lo suelta.** El más rápido del catálogo | Poca vida y nada a distancia. Si lo separan, vuelve a empezar |
| **El Oni Azul** | `lucha/oni_azul.jpg` | Un demonio azul, enorme, de melena eléctrica y marcas rojas en la cara. Hombrera de oro y un arma gigante a la espalda que no usa | Agarrador | **Agarres que no se pueden bloquear.** Tres buenos y se acabó el asalto | Tiene que **llegar a tocar**. Contra quien salta o huye, sufre |
| **La Estela** | `lucha/estela.jpg` | Un cuerpo pálido y sin ojos, doblado en el aire. Dos colas largas que acaban en garra, cada una con un orbe y un aro de luz | Distancia | **Pega desde la otra punta** haciendo pasar las colas por los aros | Con el rival encima, no tiene casi nada |
| **El Enterrador** | `lucha/enterrador.jpg` | Encapuchado, con máscara blanca. Lleva un ataúd con cadenas cargado al hombro | Pesado | **El ataúd es arma y escudo.** Recibe un golpe sin inmutarse y contesta | Lentísimo. **Todo lo que hace se ve venir** |
| **El Maestro de Ceremonias** | `lucha/maestro_de_ceremonias.jpg` | Un esqueleto con chistera roja y capa, asaeteado. Dos cuchillas enormes unidas por una cadena | Tramposo | **Cambia de distancia con la cadena** y engaña: amaga alto, pega bajo | Hace poco daño por golpe. **Cada truco funciona una vez** con alguien listo |
| **El Cuatro Manos** | `lucha/cuatro_manos.jpg` | Alto, blanco, tatuado, con cuatro brazos y una calavera negra por cabeza. Un cetro en media luna | Posturas | **Ataca y se cubre a la vez**, según la postura que tenga puesta | La postura se elige antes. **Si se equivoca, está abierto.** Es el más difícil de llevar |

> **El Cuatro Manos** tiene cuatro brazos y marcas por todo el cuerpo. **Quien conozca los dibujos antiguos de Sukuna va a torcer el gesto.** Es casualidad *(por defecto)*.

---

## Supervivencia

*Un mapa cerrado, munición contada y un jefe que no muere: hay que reunir tres piezas y salir.*

| Personaje | Imagen | Aspecto | Papel | Qué hace | Qué le falla |
|---|---|---|---|---|---|
| **El Agente** | `supervivencia/agente.jpg` | Flequillo rubio oscuro sobre un ojo, cazadora marrón con forro de borrego, mitones y una pistola plateada | Tirador | **No falla.** Un disparo bien puesto hace hincar la rodilla al jefe y da unos segundos | **Doce balas** ⚙. Cuando se acaban, corre como todos |
| **El Carroñero** | `supervivencia/carronero.jpg` | Capucha, máscara de gas con una lente encendida, placas de armadura desparejadas y bolsas por todas partes. Dos hojas a la espalda, un machete y un pico | Saqueador | **Encuentra el doble de cosas** y abre paso donde no lo hay, con el pico. El gas no le afecta | **Hace ruido** al andar, y todo lo que carga pesa |
| **El Vendado** | `supervivencia/vendado.jpg` | Grande, con barba, tirita en la cara y vendas en los brazos. Camiseta con una diana, chapas al cuello y una tubería | Cuerpo a cuerpo | **Es el único que puede plantarle cara al jefe:** lo empuja, lo tumba y aguanta varios golpes | **Deja rastro de sangre**, y el jefe lo sigue |
| **El Sin Rostro** | `supervivencia/sin_rostro.jpg` | Camisa blanca remangada, chaleco y guantes negros. Donde va la cara hay un hueco con aristas. Una pistola | Sigilo | **A oscuras y quieto, no existe.** El jefe pasa por su lado | **Un solo disparo.** Con luz, es el más frágil de todos |
| **El Ciervo** | `supervivencia/ciervo.jpg` | Un cráneo de ciervo con toda la cornamenta, capa parda hecha tiras, huesos en el cinturón y un arco de madera retorcida | Cazador | **Sabe por dónde ha pasado el jefe** y le pone trampas. Las flechas no suenan y se recogen | Tensar lleva su tiempo, y **en un pasillo no cabe** |
| **El Repetidor** | `supervivencia/repetidor.jpg` | Pelo castaño, chaqueta verde de universidad con un 2 en la manga, máscara de gas colgada, un receptor naranja en la correa y una tubería | Corredor y manitas | **El más rápido**, y arregla las cosas en la mitad de tiempo. Por el receptor se oye al jefe cuando está cerca | **No pelea.** La tubería aturde una vez y se dobla. Y el receptor también suena |

> **El Agente** se parece mucho a **Leon, de *Resident Evil 4***. En la partida es un arquetipo, no él *(por defecto)*: **no trae su historia ni sus frases**. Pero el juego es de 2005, y cualquiera que lo haya jugado se lo dirá a Emi.

---

## Sin fijar

- **De dónde salen los personajes**, y si Emi los eligió, los heredó o los soñó.
- **Con cuál derrotó a Ino.** Fue uno de los de lucha.
- **Los catálogos que faltan:** ritmo, plataformas y los que quiera el jugador. **Hasta que existan, no están en la ruleta.**
