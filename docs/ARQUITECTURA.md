# Arquitectura de Koma

Koma es una app de escritorio para Windows hecha en C# con .NET 10 y Avalonia 12. Sigue **Clean Architecture**: las reglas del negocio no dependen de la interfaz, la base de datos ni la impresora, y por eso se pueden probar solas.

[← Volver al README](../README.md)

## 1. Capas y dependencias

```mermaid
flowchart TB
  subgraph DESK["Koma.Desktop — Avalonia 12 + MVVM"]
    direction LR
    VIEWS["Vistas"] --> VMS["ViewModels"]
  end

  subgraph APP["Koma.Application — casos de uso"]
    direction LR
    CU["Venta · Cocina · Mesas · Caja · Inventario<br/>Catálogo · Reportes · Importación · Datos"]
    ABS["Interfaces<br/>IUnitOfWork · IReloj · repositorios<br/>IRespaldos · IImpresoraTickets · IPlantillaExcel"]
  end

  subgraph DOM["Koma.Domain — entidades y reglas"]
    ENT["Producto · Variante · Receta · Insumo<br/>MovimientoInventario · Produccion<br/>Orden · Venta · Turno · CorteCaja · Mesa<br/>Usuario · PermisosPorRol · EventoBitacora"]
  end

  subgraph INF["Koma.Infrastructure — detalles técnicos"]
    direction LR
    DB[("EF Core + SQLite")]
    PRN["Tickets ESC/POS"]
    BAK["Respaldos · carpeta en la nube"]
    XLS["Excel (ClosedXML)"]
  end

  VMS --> CU
  APP --> DOM
  INF -->|"implementa las interfaces"| APP
  DESK -->|"conecta todo al arrancar"| INF
  DESK --> APP
  DEMO["Koma.Demo — genera un mes de operación ficticia"] --> INF
  TESTS["Koma.Tests — más de 1,200 pruebas"] -.-> DESK
```

Las flechas apuntan siempre **hacia adentro**: Domain no conoce a nadie, Application solo conoce a Domain, e Infrastructure y Desktop conocen a las de adentro, pero no al revés.

- **Koma.Domain**: entidades y reglas puras, como el cálculo de cuántas piezas alcanzan según la receta, los estados de una orden, las reglas de cancelación y qué puede hacer cada rol. No sabe nada de bases de datos ni de pantallas.
- **Koma.Application**: un caso de uso por cada acción del usuario (cobrar, enviar a cocina, cancelar, cerrar turno, importar el menú…). Define *qué* necesita (guardar, imprimir, respaldar, saber la hora) mediante interfaces, sin decir *cómo*.
- **Koma.Infrastructure**: el *cómo*. EF Core con SQLite, el generador de tickets ESC/POS, los respaldos, la plantilla de Excel y los datos de ejemplo.
- **Koma.Desktop**: la interfaz en Avalonia con el patrón MVVM. Al arrancar registra cada interfaz con su implementación (inyección de dependencias). La vista previa de tickets y el PDF de los reportes también viven aquí.
- **Koma.Demo**: una consola que usa los casos de uso reales con un reloj simulado para generar un mes de operación ficticia. No se publica.
- **Koma.Tests**: pruebas de todas las capas, incluidas las pantallas, que se ejecutan sin ventana con Avalonia Headless.

### Cómo se ejecuta una acción

```mermaid
sequenceDiagram
  participant V as Pantalla (ViewModel)
  participant O as Operaciones
  participant C as Caso de uso
  participant A as ControlAcceso
  participant U as IUnitOfWork

  V->>O: el cajero presiona "cobrar"
  O->>C: ejecuta en su propio alcance
  C->>A: ¿este usuario tiene permiso?
  alt sin permiso
    A-->>O: se necesita autorización
    O->>V: pide el PIN de alguien que sí pueda
    V->>O: PIN de un encargado
    O->>C: reintenta con quién autorizó
  end
  C->>U: venta + inventario + bitácora
  U-->>C: todo en una transacción
  C-->>V: resultado (folio, cambio, comanda)
```

Cada acción corre en su propio alcance, con su propia conexión a la base. Los permisos se revisan **antes** de modificar nada. Todos los cambios se guardan en **una sola transacción**: si algo falla a la mitad, no queda nada a medias.

## 2. Flujo de una venta

```mermaid
flowchart TD
  A(["El cajero toma la orden"]) --> B{"¿Para llevar o en mesa?"}

  B -->|"para llevar"| C["Cobrar<br/>efectivo · tarjeta · transferencia"]
  B -->|"en mesa"| D["Cuenta abierta en la mesa"]
  D --> E["Enviar a cocina (Ctrl+E)"]

  C -->|"lo que no se había enviado"| F
  E --> F["Descuenta los insumos según la receta<br/>(un movimiento de inventario por insumo)"]
  F --> G["Comanda en cocina<br/>en preparación → preparada → entregada"]

  D --> H["Cobrar la cuenta al terminar<br/>(completa o dividida)"]
  C --> T["Ticket: impresora térmica, vista previa o PDF"]
  H --> T

  T --> I["Venta con folio en el turno y en la bitácora"]
  I --> J["Cierre de turno: conteo ciego,<br/>corte y reportes"]

  I -.->|"cancelación con motivo<br/>y, si hace falta, autorización"| K{"¿Ya se había preparado?"}
  K -->|"no"| K1["Los insumos regresan al inventario"]
  K -->|"sí"| K2["Se registra como merma"]
```

Lo más distintivo es el **inventario por recetas**. Cada variante de un producto (por ejemplo, una margherita chica) tiene una receta con cantidades de insumos. Con el stock de los insumos, Koma calcula cuántas piezas quedan, la toma del insumo que más limita, y lo muestra en cada botón de la venta.

El inventario se descuenta **una sola vez**, al enviar a cocina. Cobrar no vuelve a descontar lo que ya se envió, y lo que falte se envía al cobrar. Al cancelar, si la cocina ya había preparado el platillo, los insumos no regresan: se registra una cancelación y una merma con la misma referencia, para que el stock quede igual y la pérdida quede registrada. Vender sin stock suficiente se permite con advertencia, porque el conteo físico puede ir atrasado.

## 3. Koma en la computadora del negocio

```mermaid
flowchart LR
  APPK["Koma"] <--> DBK[("koma.db<br/>SQLite local")]
  APPK --> TICK["Impresora térmica<br/>USB o red · cajón"]
  APPK --> RESP["Respaldos locales<br/>(últimos 30)"]
  APPK --> EXT["Respaldo externo y cortes en PDF"]
  EXT --> NUBE["USB, o carpeta sincronizada del cliente<br/>OneDrive · Google Drive · Dropbox"]
  GH["GitHub Releases<br/>koma-versiones"] -.->|"actualizaciones delta"| APPK
```

No hay servidor propio. Los datos viven en la computadora del negocio, y la copia en la nube usa la cuenta que el cliente ya tiene.

## 4. Persistencia

- **SQLite** con EF Core en modo **WAL**. Todas las conexiones esperan hasta 30 s si la base está ocupada, en vez de fallar.
- **Todo como enteros**: dinero en centavos, costos en millonésimas, cantidades de inventario en milésimas y fechas en ticks UTC (se muestran en hora de México). El stock se calcula con una suma en SQL.
- **El dominio no conoce a EF**: el mapeo vive en Infrastructure con Fluent API y las llaves se generan en el dominio.
- **Migraciones** al abrir una versión nueva, siempre después de un respaldo verificado. Si una falla, se restaura ese respaldo. Una base de una versión más nueva no se toca.
- **Bitácora inmutable**: triggers en SQLite rechazan cualquier modificación o borrado de sus registros.

## 5. Impresión

Cada documento (ticket, comanda, comprobante de cancelación, corte) se arma primero como texto con el ancho del papel: 32 columnas en 58 mm o 48 en 80 mm. De ese mismo texto salen tres formatos:

- comandos **ESC/POS** para la impresora térmica, por el spooler de Windows en modo RAW o por red (puerto 9100);
- **vista previa** en pantalla, del ancho real del papel;
- **PDF**.

La impresión corre fuera del hilo de la interfaz, una a la vez y con tiempo límite. Nunca deshace ni detiene un cobro. El cajón de dinero se abre con un pulso por la misma conexión.

## 6. Respaldos y actualizaciones

- Respaldo local verificado al abrir (si hubo cambios) y antes de cada actualización. Se conservan los últimos 30.
- Respaldo externo opcional a USB o a una carpeta sincronizada en la nube, al abrir y al cerrar cada turno. Antes de copiar compara una huella del contenido para no repetir copias iguales, y verifica la integridad en el destino.
- Restauración completa con la contraseña del dueño. Antes se archiva la base actual.
- **Velopack** busca versiones nuevas en GitHub Releases al abrir y cada 2 h, descarga solo los cambios y los instala al cerrar la app, después del respaldo. Nunca durante un cobro o un cierre de caja.

## 7. Configuración por equipo

La configuración de cada computadora vive en archivos JSON junto a los datos (`impresora.json`, `apariencia.json`, `respaldo-externo.json` y `reportes-automaticos.json`) y se crea con valores por defecto. La configuración del negocio (nombre, dirección, RFC, modo de servicio, usuarios) vive en la base de datos.

## 8. Pruebas

Más de 1,200 pruebas con xUnit, que se ejecutan en Release antes de cada publicación:

- reglas del dominio y casos de uso;
- persistencia contra SQLite real, incluidas migraciones, respaldos y restauración;
- ViewModels y pantallas sin ventana (Avalonia Headless);
- generación de tickets ESC/POS, importación de Excel (exportar e importar da cero cambios) y reportes;
- contraste de los temas de color (5 paletas, claro y oscuro) y que no queden textos fijos en las vistas;
- pantallas a 1366, 1536 y 1920 px en los tres tamaños de letra, sin textos cortados ni palabras partidas;
- el historial completo de la demo, generado con los casos de uso reales.
