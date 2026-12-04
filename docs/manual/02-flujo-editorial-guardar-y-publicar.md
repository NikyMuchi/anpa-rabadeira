# Módulo 2: Flujo Editorial, Guardar y Publicar

Uno de los mayores temores de cualquier persona que empieza a gestionar una página web es: *"¿Y si toco algo sin querer y rompo la web delante de todo el mundo?"*.

En la web de la ANPA Rabadeira eso no puede ocurrir gracias al **Flujo Editorial** (*Editorial Workflow*). En este módulo aprenderás con total tranquilidad cómo se guarda un trabajo a medias, cómo se revisa y cómo se hace visible para las familias.

---

## 1. Los tres estados de un contenido

Cuando estás editando una noticia o una página, tu trabajo pasa por tres fases bien diferenciadas:

```
[ 1. BORRADOR ]  ------->  [ 2. EN REVISIÓN ]  ------->  [ 3. LISTO ]  =======>  [ PUBLICAR ]
(Solo tú lo ves)           (Para repasar)               (Visto bueno)             (¡En internet!)
```

1. **Borrador (Draft):** Es tu zona de trabajo privada. Puedes escribir, borrar párrafos, cambiar fotos y pulsar **Guardar**. Guardar un borrador **no publica nada**: tus cambios quedan guardados de forma privada en GitHub y las familias **no pueden verlos** ni en la web pública ni en el buscador.
2. **En revisión (In review):** Es un estado organizativo para avisar a tus compañeras o compañeros de la directiva de que has terminado de redactar el contenido y está preparado para una segunda lectura.
   > ℹ️ **Aclaración importante:** Cualquier persona editora autorizada puede gestionar por sí misma todo el flujo editorial (`Borrador` → `En revisión` → `Listo` → `Publicar`) **sin necesidad de esperar la aprobación obligatoria de otra persona**. El sistema técnico no bloquea la publicación; usar las columnas de revisión es simplemente una ayuda visual opcional para organizar el trabajo en equipo.
3. **Listo (Ready):** Significa que el texto ya está revisado y no tiene erratas. Desde este estado (o directamente desde el botón **Publicar ▾** del editor), puedes hacer que el contenido se publique en internet.

---

## 2. Los botones que verás en la parte superior del editor

Cuando abres cualquier noticia o página para editar, justo debajo de la cabecera institucional verás siempre esta barra superior de acciones:

![Barra superior de acciones del editor de Decap CMS en producción con Guardar, Estado: Borrador, Publicar y Eliminar entrada no publicada](img/CAP-03-BOTONES-SUPERIORES.png)
*Figura 3: Barra superior del editor de Decap CMS en producción mostrando la colección activa, el indicador "CAMBIOS GUARDADOS" y los botones "Guardar", "Estado: Borrador ▾", "Publicar ▾" y "Eliminar entrada no publicada".*

* **Guardar y `CAMBIOS GUARDADOS`:** El botón **Guardar** almacena tu trabajo en GitHub como un **borrador privado** sin alterar la web pública. Cuando no hay modificaciones pendientes de guardar, el indicador de la izquierda aparece en verde con el texto **CAMBIOS GUARDADOS**.
* **Selector de estado (`Estado: Borrador ▾`):** Te permite cambiar directamente el estado editorial de la entrada entre **Borrador**, **En revisión** y **Listo** sin salir del editor.
* **Botón de publicación (`Publicar ▾`):** Es el control que realmente publica tu contenido en la web oficial. Al pulsarlo puedes elegir **Publicar ahora** para que los cambios pasen a ser visibles para las familias. *(Recuerda: **Guardar** solo guarda un borrador privado; **Publicar ahora** lo hace público).*
* **Eliminar entrada no publicada:** Elimina por completo un borrador que todavía no se ha publicado, dejándolo borrado del tablero editorial y sin rastro en la web pública. *(Cuando editas un contenido que ya está publicado, este botón se muestra como **Eliminar entrada**).*

---

## 3. La Vista Previa en tiempo real (Live Preview)

A la derecha de tu formulario de edición verás una réplica exacta de cómo se verá la página en el sitio web de la ANPA.

* **Es interactiva e inmediata:** Cada letra que escribes en el título o en el cuerpo del texto aparece instantáneamente en el panel derecho.
* **Mismo diseño y colores:** La vista previa utiliza los colores corporativos oficiales (tonos crema y azul petróleo) y la misma tipografía que verán las familias.
* **No guarda nada:** Mirar la vista previa no altera la web; es solo un espejo para comprobar que no te has dejado nada a medias.

![Pantalla dividida con formulario de edición a la izquierda y vista previa en tiempo real a la derecha](img/CAP-04-VISTA-PREVIA.png)
*Figura 4: Editor de pantalla dividida al redactar una noticia, mostrando los campos de edición a la izquierda y el diseño final maquetado a la derecha.*

---

## 4. El Tablero de Flujo Editorial (Workflow)

En la pestaña superior **Flujo Editorial** puedes consultar el tablero visual con todas las publicaciones en curso organizadas en tres columnas:

![Tablero de flujo editorial con columnas de Borradores, En revisión y Listo en Decap CMS](img/CAP-05-TABLERO-WORKFLOW.png)
*Figura 5: Tablero visual del Flujo Editorial mostrando las tres columnas organizativas ("Borradores", "En revisión" y "Listo") con tarjetas reales de artículos en cada fase.*

> ℹ️ **Nota sobre las entradas de la imagen:** Las tarjetas mostradas en la captura anterior (*"Obradoiro de Robótica e Ciencia 2026"*, *"Reunión Informativa"*, etc.) son entradas de prueba creadas con fines ilustrativos en una interfaz auténtica de Decap CMS, para mostrar cómo se ordenan las columnas. No corresponden a noticias reales publicadas en la web oficial de la ANPA.

Desde este tablero puedes:
* **Hacer clic en cualquier tarjeta** para abrirla y seguir editando donde lo dejaste.
* **Arrastrar tarjetas** de una columna a otra con el ratón para ordenar el trabajo del equipo.
* **Publicar directamente:** Las tarjetas que están en la columna *Listo* tienen un botón rápido para publicar de golpe.

---

## 5. ¿Qué ocurre exactamente tras pulsar "Publicar ahora"?

Cuando pulsas el botón **Publicar ▾** y confirmas haciendo clic en **Publicar ahora**, el sistema pone en marcha un engranaje automático en tres fases:

1. **Segundo 0 a 5:** Decap CMS toma tu borrador y lo fusiona en la rama principal (`main`) de GitHub.
2. **Segundo 5 a 60:** El servidor de Netlify detecta automáticamente la novedad y ejecuta a nuestro constructor (Eleventy), que recompone todas las páginas afectadas y actualiza el índice del buscador general.
3. **Segundo 60 a 90:** Netlify distribuye la nueva versión por internet.

> ⏱️ **REGLA DE LA PACIENCIA (1 a 2 minutos):**
> Tu cambio tardará aproximadamente entre **1 y 2 minutos** en verse en la web real (`https://anpa-rabadeira.netlify.app/`).
> **No te preocupes** si abres la web inmediatamente a los 10 segundos y todavía ves lo antiguo. Es completamente normal. Espera un minuto y medio, actualiza la página pulsando `F5` o `Ctrl + F5` (para limpiar la memoria caché de tu navegador) y verás tu cambio reflejado con total nitidez.

---

## 6. Aclaración sobre fechas futuras en noticias

Al crear una noticia verás una casilla de fecha (`Data de publicación`).
* **Ten en cuenta:** Poner una fecha de mañana o de la semana que viene **NO significa que la noticia se publique sola de forma automática ese día**.
* En nuestro sistema actual, una noticia se publica en el momento exacto en que una persona de la directiva pulsa **Publicar ahora**.
* La fecha que elijas en el calendario es simplemente la fecha informativa que las familias verán escrita en el encabezado del artículo (por ejemplo: `📅 25 de outubro de 2026`).

---

## 7. Cómo corregir un error después de haber publicado

Si acabas de publicar una noticia o cambiar un horario y descubres una errata (por ejemplo, una letra cambiada o un número equivocado), que no cunda el pánico. Es facilísimo de solucionar:

1. Vuelve a entrar en el panel de administración (`/admin/`).
2. Haz clic en la sección correspondiente en el menú izquierdo.
3. Abre el elemento que tiene la errata.
4. Corrige el texto en la casilla correspondiente.
5. Pulsa en **Guardar**.
6. Pulsa en **Publicar** -> **Publicar ahora**.
7. En aproximadamente dos minutos, la web estará corregida y nadie se habrá dado cuenta.
