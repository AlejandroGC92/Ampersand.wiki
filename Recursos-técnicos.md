El entorno agreste:
Que toda la trama suceda en un desierto no es algo elegido al azar. Observemos la las líneas que redacté en su momento al respecto: “La idea de utilizar un escenario como un planeta alternativo nos da completa libertad a la hora de crear escenarios sin ninguna relevancia histórica conocida, ni ningún estilo arquitectónico concreto (a pesar de que la historia se base en estas disonancias). A parte de eso, el hecho de que sea un escenario desértico, nos da la oportunidad de crear espacios grandes, abiertos, sin gran complejidad o exceso de modelaje”. Obviando el hecho de que en algún momento he intentado hacer un sandbox (gracias a dios he madurado hasta despreciar el mundo abierto), el juego está planteado desde sus inicios como un juego bien optimizado (algo importante para VR), y reformulado de nuevo por completo para poder ser más inmersivo (o directamente serlo) y para aventurarme a hacer algo que no se haya hecho nunca, no solo limitarme a copiar un género.

La milicia uniformada:
De nuevo, ya en su momento se decidió que el protagonista aparecería en este planeta cuando la historia de estas facciones ya estuviera consolidada. El por qué es muy sencillo. Es la típica situación en que la pelota de nieve va creciendo y las cosas empiezan a desmadrarse. En el punto en que se habla de guerra, se habla de bandos, y no puedes pertenecer a un bando sin un uniforme que te represente.

Guerra > Bando > Uniforme > Mismo Modelo > Instancias

Así fue como se planteó todo de buen principio. Pero no solo eso:

Desierto > Tormenta de arena > Máscaras < Caras no instanciables

Todo se ha tenido en cuenta y se ha probado en numerosas ocasiones para constatar que es optimo.

Los mapas seccionados:
El VR consta, entre sus características no mencionadas, con los siguientes factores: Aunque si los colores, las formas no se acaban de distinguir en la distancia. Nunca hay detalle lo suficientemente logrado como para evitar que el personaje se acerque tanto a un objeto y no perciba el facetado de su geometría y los pixeles de su textura.

Lo que ya no es un secreto para nadie es que andar se le antoja incómodo a todo el mundo, así que las bastas extensiones quedan descartadas y el desplazamiento... pues muy a mi pesar se hace mediante teleport (aunque pienso solucionarlo).

Si combinamos estos tres factores obtenemos lo siguiente: Mapas Fraccionados.

Al igual con juegos como “Beyond Good & Evil” o “Monster Hunter” dónde los mapas son enormes y están plagados de detalles, estos mapas están fraccionados por secciones. El jugador puede desplazarse por una parcela limitada (que es un escenario pequeño lleno de detalle), mirando a lo largo del paisaje (que es un objeto enorme muy simple o un skybox). El jugador puede comprender de un vistazo como es la inmensidad del escenario, y cuando quiere desplazarse de una parcela a otra, y debe cruzar largos y tediosos pasillos carentes de contenido, el juego introduce un fundido a negro y apareces en el fragmento próximo. Sin tiempos de carga, y sin excesos en la geometría del escenario. El jugador puede comprender en todo momento la cartografía del escenario simplemente observando, y va a desplazarse únicamente entre las zonas que le puedan suponer un mínimo interés, obviando el resto del viaje.


Luz previamente renderizada:
Aunque creo que esto finalmente se ha establecido como un requisito para las VR, tenía pensado hacer un render de la luz sobre los objetos. De momento he hecho pruebas renderizando la oclusión ambiental que generan los objetos entre sí en un entorno con iluminación PBR, y he quedado gratamente sorprendido. No descarto terminar por renderizar directamente toda la iluminación sobre el Albedo y desactivar las luces y el Ambient Oclusion de todo el juego para hacerlo más fluido, porque el resultado que estoy obteniendo es excelente. Esto ya se ha hecho muchas veces, y existen un montón de herramientas al respecto en todos los programas: Surface Baking Cameras, Render to Texture, Prepare Objects... Pero ante las posibilidades que ofrece la última versión de Unity, creo que le voy a dar una oportunidad para que me demuestre de qué es capaz, porque eso mejorará mucho mis tiempos.
