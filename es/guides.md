<!-- breadcrumb -->
[Home](Home) › Guías

‹ Anterior: [Reglas](rulers) | Siguiente: [Imágenes de referencia](reference-images) ›

# Anotación

<!-- /breadcrumb -->

# Guías

*Arrastra líneas de referencia al lienzo para alinear y ajustar tu construcción contra ellas.*

<p align="center"><a href="../images/es/diagrams/rulers-guides-guides.png"><img src="../images/es/diagrams/rulers-guides-guides.png" width="560" alt="La ventana de modelado con una guía cian vertical y otra horizontal. Se está arrastrando una guía hacia abajo desde la banda superior de reglas con el cursor; un punto azul relleno marca un punto que se ajusta a una guía, y un círculo con cruz marca un cruce donde se encuentran las dos guías."></a></p>

Una guía es una línea de referencia recta que colocas en el lienzo para alinear cosas contra ella. Una guía horizontal va de izquierda a derecha a una altura fija; una guía vertical va de arriba abajo en una posición fija. Las guías son ayudas que no se imprimen — no se convierten en geometría, nada de lo que construyas depende de ellas, y quedan fuera de la exportación SVG. Aun así, se quedan con tu archivo: se guardan, se pueden deshacer, se pueden seleccionar y aparecen en el panel de Capas como cualquier otro objeto.

### Crear una guía

Activa primero las reglas (Ver ▸ Mostrar reglas) y luego arrastra hacia adentro desde una regla:

- Pulsa dentro de la banda de regla **superior** y arrastra hacia abajo para sacar una guía **horizontal**.
- Pulsa dentro de la banda de regla **izquierda** y arrastra hacia dentro para sacar una guía **vertical**.

La guía sigue tu cursor y se suelta donde la liberes. Si la sueltas de vuelta sobre la banda de regla, se descarta. Las guías se dibujan como líneas cian finas sobre tu geometría, y puedes ocultarlas o mostrarlas todas con Ver ▸ Mostrar guías (se recuerda entre sesiones) — o con **⌘;** sin salir del teclado.

No tienes que colocar una guía a ojo. Al crear una, puedes **escribir una coordenada exacta** para dónde debe caer — la X para una guía vertical, la Y para una horizontal, en tu unidad actual — en lugar de arrastrarla desde la regla y ajustarla a mano. Útil cuando ya sabes la posición que quieres.

### Ajustar y quitar

- **Reposicionar:** selecciona una guía y arrástrala a un lugar nuevo.
- **Escribir una posición exacta:** abre una guía en el panel de Capas y edita su coordenada directamente — X para una guía vertical, Y para una horizontal, en tu unidad actual. Como las guías se colocan a mano, este valor siempre es editable.
- **Bloquearlas todas:** pulsa **⌘⇧;** para bloquear todas las guías a la vez (o desbloquearlas todas si alguna ya está bloqueada) — una forma rápida de congelar tus líneas de alineación para no mover una por accidente mientras trabajas, y luego liberarlas de nuevo. Una guía bloqueada sigue ajustando; simplemente no se puede arrastrar.
- **Eliminar:** quítala como cualquier otro objeto.

### Las guías se autobloquean al colocarse

"Bloqueado" es un ajuste persistente, no solo un interruptor puntual sobre las guías que tienes ahora: **⌘⇧;** también cambia si las guías *nuevas* salen bloqueadas. Así que una vez que has bloqueado tus guías para congelarlas en su sitio, la siguiente guía que saques de una regla se bloquea sola en el momento en que terminas de colocarla — ya sea que la sueltes a ojo o escribas su coordenada exacta — en vez de caer desbloqueada y esperar a que la recoja el siguiente ⌘⇧;. Desbloquea, y las guías nuevas vuelven a caer libres. De cualquier forma sigue siendo el mismo atajo.

### Ajustar a guías

Activa Editar ▸ Ajustar a guías (está junto a Ajustar a puntos y Ajustar a intersecciones) y los puntos nuevos se engancharán a las guías cercanas al colocarlos o arrastrarlos — la x se ajusta a la guía vertical más cercana, la y a la horizontal más cercana, cada una de forma independiente. Funciona tanto al colocar un objeto como al arrastrar un punto libre. Los ajustes a puntos e intersecciones tienen prioridad sobre los ajustes a guías cuando varios están dentro del rango. Mostrar guías tiene que estar activado para que el ajuste a guías se aplique, y el interruptor se reinicia en cada sesión.

Obtienes confirmación visual cuando un ajuste se activa:

- Un ajuste simple sobre una guía muestra un punto azul relleno.
- Un ajuste que cae en un **cruce** genuino muestra un marcador de círculo con cruz — la misma marca que se usa para las intersecciones normales. Un cruce es dos guías que se encuentran, o una guía que cruza una parte de tu construcción.

> [!TIP]
> Como la línea de una guía se trata como infinita, puedes ajustar al punto donde cruza una de tus curvas y soltar ahí un punto real — una forma rápida de marcar una alineación sin construir geometría extra.

Las guías también cuentan en las pruebas generales de intersección, no solo en esta vista previa: haz clic cerca de donde una guía cruza tu geometría con la herramienta Punto (o mientras eliges un punto para cualquier otra herramienta de dibujo) y caes exactamente en ese cruce, igual que al hacer clic en un cruce de dos objetos ordinarios. Una guía no puede ser un *padre* de la forma en que lo es un objeto real — el punto que te da es un punto libre normal, no uno que siga a la guía — pero es un cruce de primera clase para efectos de hacer aterrizar un clic con precisión.

> [!NOTE]
> Arrastrar guías requiere que las reglas estén visibles. Si no puedes sacar una, comprueba que Ver ▸ Mostrar reglas esté activado. Consulta [Reglas](rulers).
