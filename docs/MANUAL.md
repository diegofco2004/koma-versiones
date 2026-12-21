# Manual de uso de Koma

Guía rápida para dueños y cajeros. En cualquier pantalla puedes pulsar **F10** para ver la ayuda y los atajos de esa pantalla; arriba de todo viene lo básico.

[← Volver al README](../README.md)

## 1. Primer arranque

Al abrir Koma por primera vez, un asistente de 3 pasos te guía. No se guarda nada hasta terminar.

1. **¿Con qué quieres empezar?**
   - *Empezar vacío*: capturas tu menú e inventario desde cero.
   - *Con datos de ejemplo*: un menú inventado con recetas y stock, para practicar.
   - *Importar el menú desde Excel*: descargas la plantilla, la llenas y ves una vista previa con los errores antes de cargar nada.
   - *Restaurar desde un respaldo*: el negocio, los usuarios y todo lo demás vienen en el respaldo.
2. **Datos del negocio**: solo el nombre es obligatorio. También eliges el **modo de servicio**: mostrador, mesas o ambos. La dirección, el teléfono, el RFC y los datos bancarios se pueden agregar después.
3. **Cuenta del dueño**: tu nombre, una contraseña de 8 caracteres o más, que abre el panel del dueño, y un PIN de 4 a 6 dígitos para entrar rápido.

Al terminar, Koma muestra un **código de recuperación**. Anótalo en papel y guárdalo: sirve para entrar si olvidas la contraseña o el PIN, y no se vuelve a mostrar.

## 2. La pantalla de Koma

La barra de arriba tiene, de izquierda a derecha:

- el nombre del negocio;
- las pantallas del día: **Venta**, **Mesas**, **Cocina** y **Caja**;
- **Administrar ▾**, con Inventario, Catálogo y el Panel del dueño (cuando estás en una de ellas, el botón lo dice: *Administrar · Inventario*);
- el buscador de productos (en venta);
- **Ventas del turno** y **Recetario**;
- la impresora, la hora y desde cuándo está abierto el turno;
- tu usuario (para cambiar de usuario o tu PIN) y la **Ayuda F10**.

La pantalla en la que estás se marca con un fondo tostado y una barra debajo. Los errores salen en rojo debajo del campo que hay que corregir, y se quitan en cuanto escribes.

En el panel → **Apariencia** puedes elegir la paleta de colores, modo claro u oscuro, el tipo de letra y el tamaño (normal, grande o muy grande).

## 3. Usuarios y permisos

Hay cuatro roles:

- **Dueño**: todo, incluidos catálogo, usuarios, negocio, impresora, datos y respaldos.
- **Encargado**: además de vender, cancela, maneja inventario y caja, ve el corte y los reportes, y cierra turnos ajenos.
- **Cajero**: vende en su turno, atiende mesas y cuenta el cierre de su propio turno.
- **Mesero**: atiende mesas y envía a cocina. No cobra ni ve caja.

Si alguien intenta algo para lo que no tiene permiso, Koma pide ahí mismo el PIN de quien sí pueda autorizarlo, y guarda quién pidió y quién autorizó.

Tras 5 PIN incorrectos el usuario se bloquea unos minutos. Después de 5 minutos sin uso, Koma regresa a la pantalla de acceso, y la orden que estabas capturando se conserva.

## 4. Entrar y abrir turno

1. Elige tu nombre en la pantalla *¿Quién eres?* y escribe tu PIN.
2. Sin turno abierto, Koma te pide abrirlo **contando a ciegas** el efectivo de la caja: no ves cuánto dejó el turno anterior. Si cuadra, se abre. Si no, ves la diferencia y escribes el motivo.

El primer turno se abre con el fondo que indiques.

## 5. Vender

La pantalla de **Venta** muestra las categorías a la izquierda y los productos al centro. Cada tarjeta indica el precio de cada tamaño y cuántas piezas **quedan** según el inventario. Cuando quedan pocas aparece un aviso ⚠, y sin existencias dice **Agotado**. Aun así se puede vender, con una advertencia, porque el conteo físico puede ir atrasado.

Arriba de la orden siempre dice qué es: **Para llevar** o la mesa (por ejemplo, *Mesa 3 · Pedro · desde 14:05*). Con el modo mesas o ambos, el mostrador es para llevar y las mesas se atienden en **Mesas** (Ctrl + 7). En modo mostrador eliges el tipo de orden ahí mismo.

Cada línea de la orden muestra el producto, abajo su tamaño y precio, y su estado en cocina (*En cocina*, *Preparada*, *Entregada*).

| Acción | Atajo |
|---|---|
| Agregar el producto enfocado | Espacio |
| Cobrar | Enter |
| Enviar a cocina | Ctrl + E |
| Buscar un producto | Ctrl + F |
| Elegir categoría | F1 – F9 |
| Moverse entre productos | Flechas |
| Cobrar mientras escribes en un campo | Ctrl + Enter |

Con una línea de la orden seleccionada:

| Acción | Atajo |
|---|---|
| Sumar una pieza | + |
| Quitar una pieza | − |
| Quitar la línea (si ya se envió a cocina, se cancela con motivo: botón **Cancelar…**) | Supr |
| Nota para la cocina | N |

**Limpiar** vacía la orden; si fue por error, el aviso trae **Deshacer**.

### Cobrar

Elige **Efectivo**, **Tarjeta** o **Transferencia** abajo de la orden y cobra con **Enter**. En efectivo, teclea el monto recibido o usa los atajos, y Koma calcula el cambio:

| Acción | Atajo |
|---|---|
| Sumar $200 | D |
| Sumar $500 | Q |
| Monto exacto | E |
| Limpiar | Supr |
| Cobrar | Enter |
| Regresar sin cobrar | Esc |

En transferencia, Koma muestra los datos bancarios del negocio.

Si la impresora está en modo "preguntar", eliges antes de cobrar si quieres ticket (tecla **T**).

## 6. Mesas

Con el modo **mesas** o **ambos**, la pantalla de **Mesas** (Ctrl + 7) muestra el mapa por zonas. El color y la etiqueta de cada mesa dicen su estado: *Libre*, *Por enviar*, *En cocina* o *Entregada, por cobrar*. Las ocupadas muestran su total, desde qué hora están y quién las atiende.

- Una mesa se ocupa al agregarle el primer producto.
- Envía a cocina con **Ctrl + E** las veces que haga falta. Cada envío solo manda lo nuevo.
- Al terminar, cobra la cuenta completa o **Divídela** por platillos o piezas, una venta por parte.
- También puedes **Pasar a otra mesa** o **Juntar otra mesa**.
- **Mesas** o **Esc** te regresa al mapa.

Las mesas se configuran (nombre, zona, ocultar temporalmente, alta en lote) con **Configurar mesas**, con permiso de encargado.

## 7. Cocina

La pantalla de **Cocina** (Ctrl + 8) muestra cada comanda con su mesa o *Para llevar*, quién la atiende y cuánto lleva esperando, la más antigua primero. A los 15 minutos se marca como **Atrasada** (ámbar) y a los 30 como **Muy atrasada** (rojo).

Cada pieza muestra su estado (*En preparación* o *Preparada*, en verde) y un botón con el siguiente paso:

| Acción | Atajo |
|---|---|
| Marcar como **Preparada** | P |
| Marcar como **Entregada** | E |

Si una pieza se sirve sin pasar por *Preparada*, el botón **Entregar** la marca de una vez.

Si tienes impresora, Koma puede imprimir una **comanda** sin precios cada vez que envías a cocina (panel → Impresora → "Imprimir comanda").

Al cerrar el turno o hacer el relevo, si quedaron comandas sin marcar como entregadas, Koma te avisa y te deja marcarlas todas de una vez.

## 8. Ventas del turno y cancelaciones

Con **Ventas del turno** (Ctrl + 6) ves las ventas del turno. En cada venta puedes:

- **ver el ticket** (V) o reimprimirlo (I), lo cual queda en la bitácora;
- **cancelar** un platillo, una parte de sus piezas o la **venta completa**, siempre con motivo.

Al cancelar algo que ya se envió a cocina, Koma pregunta **¿Ya se preparó?** Si no, los insumos regresan al inventario. Si sí, se registra como **merma**. Si la cocina ya lo había marcado como preparada o entregada, es merma sin preguntar. El botón dice exactamente qué vas a cancelar (por ejemplo, *Cancelar 2 piezas*) y **Regresar** (Esc) sale sin cancelar nada. Lo cancelado se devuelve con el mismo método de pago.

## 9. Inventario y catálogo

Los dos están en **Administrar ▾**.

- **Inventario** (Ctrl + 2): existencias de cada insumo, compras (capturas el total pagado y Koma calcula el costo promedio), producción de preparaciones intermedias por lote, conteos físicos y mermas. Los ajustes y mermas piden una nota.
- **Catálogo** (Ctrl + 3, solo el dueño): categorías, productos, variantes con su precio y las **recetas**. El editor de recetas muestra el costo por pieza, el margen y cuántas alcanzan. Usa nombres de variante que entienda cualquiera (*Chico*, *Grande*, *12 oz*); si escribes uno de una o dos letras, Koma te lo recuerda.
- **Recetario** (Ctrl + R, en la barra): cómo se prepara cada platillo, de solo lectura, para el personal.
- **Excel**: desde catálogo puedes descargar la plantilla, exportar todo tu catálogo e importarlo de vuelta. Koma muestra una vista previa con lo que se crea, se actualiza y los errores antes de guardar nada, y hace un respaldo antes de importar.

## 10. Caja y cierre de turno

En **Caja** (Ctrl + 4) están las acciones del turno: **Entrada de efectivo**, **Salida de efectivo** (con motivo), **Abrir cajón** y **Cerrar turno…**.

El encargado y el dueño ven además el **corte parcial**: arriba las ventas netas, el número de ventas y el ticket promedio; a la izquierda el dinero (efectivo en caja, efectivo esperado, por método de pago y por tipo de orden); a la derecha el detalle (entradas y salidas, cancelaciones, más vendidos, por usuario y por mesero). En pantallas angostas va todo en una sola columna. A un lado está el **historial de cortes**: cuándo cerró, las ventas netas, quién cerró y si *Cuadró* o hubo *Faltante* o *Sobrante*. Tócalo para ver el corte completo.

Un cajero ve sus acciones y puede pedir el corte parcial con la autorización de un encargado.

El cierre es un **corte ciego** en dos pasos:

1. Cuentas el efectivo, en total o por denominación, **sin ver** cuánto debería haber. Al confirmar, el conteo ya no se puede cambiar.
2. Koma muestra lo esperado y la diferencia. Si no cuadra, la nota es obligatoria. Indicas **¿Cuánto se queda de fondo?** para el siguiente turno, y el resto lo retira un encargado o el dueño con su PIN.

Si el turno quedó a medio cerrar (el efectivo ya se contó), Koma te lo recuerda para que termines el cierre en caja.

**Relevo**: si otro cajero quiere vender con un turno abierto, Koma lo guía en tres pasos: *Paso 1 · Contar* (el que sale cuenta a ciegas, o un encargado si ya se fue), *Paso 2 · Cerrar* (diferencia, nota y fondo) y *Paso 3 · Recibir* (el que entra cuenta lo que recibe). Si tú mismo hiciste el conteo, el paso 3 no hace falta.

Si un turno lleva más de 18 horas abierto, Koma lo avisa en venta, caja y panel, con un botón **Ir a caja**.

## 11. Panel del dueño

El **Panel del dueño** (Administrar ▾, o Ctrl + 5) pide la contraseña del dueño una vez por sesión y tiene estas secciones:

- **Trabajadores**: la lista a la izquierda y, a la derecha, el detalle de quien elijas: nombre y rol, **Restablecer PIN** y **Desactivar** o **Reactivar**. **Nuevo trabajador** está arriba de la lista. Si te eliges a ti, abajo aparece **Mi cuenta** (contraseña y código de recuperación);
- **Turnos**: cada turno con quién lo abrió, el fondo y si cuadró;
- **Bitácora**: todo lo que pasa en el sistema, filtrable por usuario, fecha y tipo;
- **Alertas**: cancelaciones fuera de lo normal, faltantes de corte, mermas y diferencias de apertura;
- **Negocio**: nombre, dirección, RFC, pie del ticket, datos bancarios y modo de servicio;
- **Datos**: respaldos, respaldo externo, restaurar y empezar de cero;
- **Reportes**: ventas por periodo en pantalla, PDF o CSV;
- **Apariencia**: paleta de colores, claro u oscuro, tipo y tamaño de letra;
- **Impresora**: conexión, ancho del papel, comanda, cajón y prueba de impresión.

Mientras no tengas respaldo externo, el panel lo recuerda arriba en un renglón, con el botón **Ir a datos**.

El encargado ve **Reportes** y **Apariencia** directamente en el menú **Administrar ▾**.

## 12. Respaldos y actualizaciones

- Koma respalda tus datos automáticamente y verifica cada copia.
- En panel → Datos puedes elegir una USB o una carpeta de OneDrive, Google Drive o Dropbox como **respaldo externo**. Con eso, también se guarda en PDF el corte de cada turno.
- Cuando hay una versión nueva, aparece **Actualizar** en la barra. Se descarga sola y se instala la próxima vez que cierres Koma, siempre después de un respaldo.

## Atajos generales

| Pantalla | Atajo |
|---|---|
| Venta | Ctrl + 1 |
| Inventario | Ctrl + 2 |
| Catálogo | Ctrl + 3 |
| Caja | Ctrl + 4 |
| Panel del dueño | Ctrl + 5 |
| Ventas del turno | Ctrl + 6 |
| Mesas | Ctrl + 7 |
| Cocina | Ctrl + 8 |
| Recetario | Ctrl + R |
| Ayuda | F10 |
