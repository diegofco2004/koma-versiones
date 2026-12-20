# Manual de uso de Koma

Guía rápida para dueños y cajeros. En cualquier pantalla puedes pulsar **F10** para ver la ayuda y los atajos de esa pantalla.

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

## 2. Usuarios y permisos

Hay cuatro roles:

- **Dueño**: todo, incluidos catálogo, usuarios, negocio, impresora, datos y respaldos.
- **Encargado**: además de vender, cancela, maneja inventario y caja, ve el corte y los reportes, y cierra turnos ajenos.
- **Cajero**: vende en su turno, atiende mesas y cuenta el cierre de su propio turno.
- **Mesero**: atiende mesas y envía a cocina. No cobra ni ve caja.

Si alguien intenta algo para lo que no tiene permiso, Koma pide ahí mismo el PIN de quien sí pueda autorizarlo, y guarda quién pidió y quién autorizó.

Tras 5 PIN incorrectos el usuario se bloquea unos minutos. Después de 5 minutos sin uso, Koma regresa a la pantalla de acceso, y la orden que estabas capturando se conserva.

## 3. Entrar y abrir turno

1. Elige tu nombre en la pantalla *¿quién eres?* y escribe tu PIN.
2. Sin turno abierto, Koma te pide abrirlo **contando a ciegas** el efectivo de la caja: no ves cuánto dejó el turno anterior. Si cuadra, se abre. Si no, ves la diferencia y escribes el motivo.

El primer turno se abre con el fondo que indiques.

## 4. Vender

La pantalla de **venta** muestra las categorías a la izquierda y los productos al centro. Cada botón indica el precio y cuántas piezas **quedan** según el inventario. Cuando quedan pocas aparece un aviso ⚠, y sin existencias dice **agotado**. Aun así se puede vender, con una advertencia, porque el conteo físico puede ir atrasado.

| Acción | Atajo |
|---|---|
| Elegir categoría | F1 – F9 |
| Buscar un producto | Ctrl + F |
| Moverse entre productos | Flechas |
| Agregar el producto enfocado | Espacio |
| Enviar a cocina | Ctrl + E |
| Cobrar | Enter |
| Cobrar mientras escribes en un campo | Ctrl + Enter |

Con una línea de la orden seleccionada:

| Acción | Atajo |
|---|---|
| Sumar una pieza | + |
| Quitar una pieza | − |
| Quitar la línea (si ya se envió a cocina, se cancela con motivo) | Supr |
| Nota para la cocina | N |

### Cobrar

En efectivo, teclea el monto recibido o usa los atajos, y Koma calcula el cambio:

| Acción | Atajo |
|---|---|
| Sumar $200 | D |
| Sumar $500 | Q |
| Monto exacto | E |
| Limpiar | Supr |
| Cobrar | Enter |
| Cancelar | Esc |

También puedes cobrar con **tarjeta** o **transferencia**. En transferencia, Koma muestra los datos bancarios del negocio.

Si la impresora está en modo "preguntar", eliges antes de cobrar si quieres ticket (tecla **T**).

## 5. Mesas

Con el modo **mesas** o **ambos**, la pantalla de **mesas** muestra el mapa por zonas. El color de cada mesa dice su estado: libre, con algo por enviar, en cocina, o entregado y por cobrar. Las ocupadas muestran su total y desde qué hora están.

- Una mesa se ocupa al agregarle el primer producto.
- Envía a cocina con **Ctrl + E** las veces que haga falta. Cada envío solo manda lo nuevo.
- Al terminar, cobra la cuenta completa o **divídela** por platillos o piezas, una venta por parte.
- También puedes **transferir** la cuenta a otra mesa libre o **juntar** dos mesas.

Las mesas se configuran (nombre, zona, ocultar temporalmente, alta en lote) desde la misma pantalla, con permiso de encargado.

## 6. Cocina

La pantalla de **cocina** (Ctrl + 8) muestra cada comanda con su folio o mesa, quién la atiende y cuánto lleva esperando, la más antigua primero. A los 15 minutos se marca como **atrasada** (ámbar) y a los 30 como **muy atrasada** (rojo).

| Acción | Atajo |
|---|---|
| Marcar como preparado (lista) | P |
| Marcar como entregado | E |

Si tienes impresora, Koma puede imprimir una **comanda** sin precios cada vez que envías a cocina (panel → impresora → "imprimir comanda").

Al cerrar el turno, si quedaron comandas sin marcar como entregadas, Koma te avisa y te deja marcarlas todas de una vez.

## 7. Ventas del turno y cancelaciones

Con **Ctrl + 6** ves las ventas del turno. En cada venta puedes:

- **ver el ticket** (V) o reimprimirlo (I), lo cual queda en la bitácora;
- **cancelar** un platillo, una parte de sus piezas o la **venta completa**, siempre con motivo.

Al cancelar algo que ya se envió a cocina, Koma pregunta si **ya se había preparado**. Si no, los insumos regresan al inventario. Si sí, se registra como **merma**. Si la cocina ya lo había marcado como listo o entregado, es merma sin preguntar. Lo cancelado se devuelve con el mismo método de pago.

## 8. Inventario y catálogo

- **Inventario** (Ctrl + 2): existencias de cada insumo, compras (capturas el total pagado y Koma calcula el costo promedio), producción de preparaciones intermedias por lote, conteos físicos y mermas. Los ajustes y mermas piden una nota.
- **Catálogo** (Ctrl + 3, solo el dueño): categorías, productos, variantes con su precio y las **recetas**. El editor de recetas muestra el costo por pieza, el margen y cuántas alcanzan.
- **Recetario** (Ctrl + R): cómo se prepara cada platillo, de solo lectura, para el personal.
- **Excel**: desde catálogo puedes descargar la plantilla, exportar todo tu catálogo e importarlo de vuelta. Koma muestra una vista previa con lo que se crea, se actualiza y los errores antes de guardar nada, y hace un respaldo antes de importar.

## 9. Caja y cierre de turno

En **caja** (Ctrl + 4) puedes registrar entradas y salidas de efectivo (con motivo), abrir el cajón y ver el corte parcial (encargado o dueño).

El cierre es un **corte ciego** en dos pasos:

1. Cuentas el efectivo, en total o por denominación, **sin ver** cuánto debería haber. Al confirmar, el conteo ya no se puede cambiar.
2. Koma muestra lo esperado y la diferencia. Si no cuadra, la nota es obligatoria. Indicas cuánto se queda de **fondo** para el siguiente turno, y el resto lo retira un encargado o el dueño con su PIN.

**Relevo**: si otro cajero quiere vender con un turno abierto, primero se hace el corte ciego del que sale y luego el que entra abre el suyo contando a ciegas.

Si un turno lleva más de 18 horas abierto, Koma lo avisa en venta, caja y panel.

## 10. Panel del dueño

El **panel** (Ctrl + 5) pide la contraseña del dueño una vez por sesión y tiene estas secciones:

- **trabajadores**: altas, roles, PIN y desactivar;
- **turnos**: cada turno con quién lo abrió, el fondo y si cuadró;
- **bitácora**: todo lo que pasa en el sistema, filtrable por usuario, fecha y tipo;
- **alertas**: cancelaciones fuera de lo normal, faltantes de corte, mermas y diferencias de apertura;
- **negocio**: nombre, dirección, RFC, pie del ticket, datos bancarios y modo de servicio;
- **datos**: respaldos, respaldo externo, restaurar y empezar de cero;
- **reportes**: ventas por periodo en pantalla, PDF o CSV;
- **apariencia**: paleta de colores y tamaño de letra;
- **impresora**: conexión, ancho del papel, comanda, cajón y prueba de impresión.

## 11. Respaldos y actualizaciones

- Koma respalda tus datos automáticamente y verifica cada copia.
- En panel → datos puedes elegir una USB o una carpeta de OneDrive, Google Drive o Dropbox como **respaldo externo**. Con eso, también se guarda en PDF el corte de cada turno.
- Cuando hay una versión nueva, se descarga sola y se instala la próxima vez que cierres Koma, siempre después de un respaldo.

## Atajos generales

| Pantalla | Atajo |
|---|---|
| Venta | Ctrl + 1 |
| Inventario | Ctrl + 2 |
| Catálogo | Ctrl + 3 |
| Caja | Ctrl + 4 |
| Panel del dueño | Ctrl + 5 |
| Ventas del turno | Ctrl + 6 |
| Cocina | Ctrl + 8 |
| Recetario | Ctrl + R |
| Ayuda | F10 |
