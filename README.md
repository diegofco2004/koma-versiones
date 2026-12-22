<h1 align="center">Koma</h1>

<p align="center">
  <b>Punto de venta para restaurantes, cafeterías y pizzerías independientes.</b><br>
  Inventario por recetas, cocina, mesas y caja en una app de escritorio que funciona sin internet.
</p>

<p align="center">
  <a href="https://diegofco2004.github.io/koma-versiones/demo/"><b>▶ Probar la demo en el navegador</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/diegofco2004/koma-versiones/releases/latest/download/Koma-win-Setup.exe"><b>⬇ Descargar para Windows</b></a>
  &nbsp;·&nbsp;
  <a href="docs/MANUAL.md">Manual de uso</a>
  &nbsp;·&nbsp;
  <a href="docs/ARQUITECTURA.md">Arquitectura</a>
</p>

<p align="center">
  <img alt="versión" src="https://img.shields.io/github/v/release/diegofco2004/koma-versiones?label=versi%C3%B3n">
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10-512BD4">
  <img alt="Avalonia 12" src="https://img.shields.io/badge/Avalonia-12-8B44AC">
  <img alt="EF Core + SQLite" src="https://img.shields.io/badge/EF%20Core-SQLite-003B57">
  <img alt="pruebas" src="https://img.shields.io/badge/pruebas-1200%2B%20pasando-2E7D32">
  <img alt="estado" src="https://img.shields.io/badge/estado-beta-orange">
</p>

<!-- GIF: docs/img/flujo-venta.gif — una venta de principio a fin, 10 a 15 segundos -->

> **English summary.** Koma is a desktop point-of-sale system for independent restaurants, cafés and pizzerias. It tracks inventory through recipes, so every menu item shows how many servings are left; it sends orders to the kitchen, manages tables, cash shifts with blind counts, thermal-printer tickets and PDF reports, and works fully offline on a single computer. Built with .NET 10, Avalonia 12, EF Core + SQLite and Clean Architecture, covered by more than 1,200 automated tests, and updated automatically through Velopack. This repository hosts the installer, the documentation and the release notes; the source code is private and available on request.

---

## Qué resuelve

Un negocio de comida pequeño necesita saber cuánto vendió, qué le queda y qué está esperando la cocina, sin pagar un sistema de franquicia ni depender de internet.

Koma calcula cuántas piezas de cada platillo puedes vender con el stock de sus ingredientes. Descuenta el inventario cuando la orden llega a cocina y lo restaura si la venta se cancela. Si el platillo ya se había preparado, lo registra como merma. Todo queda en una bitácora que no se puede editar: quién vendió, quién canceló, por qué y quién lo autorizó.

## Funciones

- **Venta rápida con teclado**: categorías con F1–F9, búsqueda con Ctrl+F y cobro con Enter. En efectivo calcula el cambio, y también acepta tarjeta y transferencia, con los datos bancarios del negocio.
- **Inventario por recetas**: cada producto muestra cuántas piezas quedan y cuál ingrediente lo limita, y avisa cuando quedan pocas. Maneja preparaciones intermedias (salsas, masas, jarabes) que se producen por lote.
- **Costo y margen reales**: costo promedio ponderado por compra, y el margen de cada platillo en el editor de recetas y en los reportes.
- **Cocina**: comandas con estado *en preparación → preparada → entregada*, un botón con el siguiente paso por pieza, notas por platillo y aviso cuando una comanda se atrasa.
- **Mesas y mostrador**: mapa de mesas por zonas, o venta para llevar, o ambos. Las cuentas se pueden dividir, pasar a otra mesa y juntar.
- **Caja y turnos**: apertura y cierre con **conteo ciego**, entradas y salidas de efectivo, relevo guiado entre cajeros, fondo para el siguiente turno e historial de cortes.
- **Usuarios y permisos**: dueño, encargado, cajero y mesero. Si alguien no tiene permiso, otro autoriza ahí mismo con su PIN.
- **Tickets**: impresoras térmicas ESC/POS (USB o red), comanda impresa opcional, cajón de dinero, vista previa y PDF.
- **Reportes** por periodo en pantalla, PDF y CSV: ventas, productos, costo y margen, cancelaciones, mermas y consumo. Con respaldo externo, el corte de cada turno se guarda solo en PDF.
- **Respaldos automáticos** verificados, con copia a USB, OneDrive, Google Drive o Dropbox, y otro respaldo antes de cada actualización.
- **Carga del menú desde Excel** con una plantilla que muestra los errores antes de importar.
- **Ayuda en cada pantalla** con F10, pensada para cajeros nuevos.
- **Apariencia**: cinco paletas de color, modo claro u oscuro, tres tipos y tres tamaños de letra. El contraste y que ningún texto se corte se revisan con pruebas automáticas.
- **Una sola computadora, sin internet**: solo lo necesita para actualizarse y para el respaldo en la nube.

## Capturas

| Venta | Cocina |
|---|---|
| ![Venta con una orden en curso](docs/img/venta.png) | ![Comandas en cocina con su estado y atraso](docs/img/cocina.png) |
| **Mesas** | **Caja** |
| ![Mapa de mesas por zonas](docs/img/mesas.png) | ![Corte parcial e historial de cortes](docs/img/caja.png) |
| **Receta: costo, margen y cuántas alcanzan** | **Inventario** |
| ![Editor de recetas con costo y margen](docs/img/receta.png) | ![Inventario con el historial de un insumo](docs/img/inventario.png) |
| **Ticket** | **Modo oscuro** |
| ![Vista previa de un ticket de 58 mm](docs/img/ticket.png) | ![Venta en modo oscuro](docs/img/venta-oscuro.png) |

## Instalación

1. Descarga **[Koma-win-Setup.exe](https://github.com/diegofco2004/koma-versiones/releases/latest/download/Koma-win-Setup.exe)** de la última versión.
2. Ábrelo. Como el instalador todavía no está firmado, Windows puede mostrar *"Windows protegió su PC"*. Da clic en **Más información** y luego en **Ejecutar de todas formas**.
3. Elige cómo empezar: vacío, con un menú de ejemplo para practicar, importando tu menú desde Excel o restaurando un respaldo.

**Requisitos:** Windows 10 u 11 de 64 bits. No necesitas instalar .NET ni nada más, ni permisos de administrador.

**Actualizaciones:** Koma busca versiones nuevas al abrir y cada dos horas, las descarga en segundo plano y las instala al cerrar, siempre después de respaldar tus datos.

**Tus datos** se guardan en tu computadora, en `%LOCALAPPDATA%\Koma-datos`. Desinstalar Koma no los borra.

## Cómo está hecho

| | |
|---|---|
| Lenguaje y plataforma | C# · .NET 10 (self-contained, win-x64) |
| Interfaz | Avalonia 12 · CommunityToolkit.Mvvm |
| Datos | EF Core · SQLite (WAL) |
| Arquitectura | Clean Architecture: Domain, Application, Infrastructure, Desktop |
| Pruebas | xUnit · Avalonia Headless · más de 1,200 pruebas |
| Distribución | Velopack · GitHub Releases |

**Decisiones técnicas**

- **El dinero se guarda en centavos** y las cantidades de inventario en milésimas, como enteros: nunca hay errores de redondeo y SQLite puede sumar directamente.
- **El inventario es una lista de movimientos** (compra, venta, cancelación, merma, producción, ajuste), no un número que se sobrescribe. El stock se calcula, se puede auditar y cada movimiento guarda su costo.
- **La bitácora no se puede editar ni borrar**: la protegen triggers en la propia base de datos.
- **Cada acción es una sola transacción**: cobrar guarda venta, inventario y bitácora juntos, o nada.
- **Imprimir nunca bloquea un cobro**: la impresión corre aparte y, si falla, la venta ya quedó guardada.
- **Las actualizaciones no se arriesgan**: sin un respaldo verificado no se instalan, y si una migración falla, la base regresa a como estaba.
- **Primero sin internet**: la "nube" es la carpeta sincronizada del propio cliente, así que no hay servidor que mantener ni cuotas mensuales.

Los detalles, con diagramas, están en **[Arquitectura](docs/ARQUITECTURA.md)**.

## Estado y lo que sigue

Beta pública. Próximos pasos: impresora de cocina separada, pantalla de cocina en otro dispositivo de la red local, propinas, logo del negocio en los tickets y firma del instalador.

## Código fuente

El código es privado. Lo muestro con gusto en entrevistas o si me lo pides.

## Licencia

Copyright © 2026 Diego Francisco Facundo Domínguez. Todos los derechos reservados.

Puedes descargar e instalar Koma para evaluarlo. No está permitido redistribuirlo, venderlo, descompilarlo ni modificarlo sin permiso por escrito. Las fuentes tipográficas incluidas se distribuyen bajo la SIL Open Font License.

## Autor

**Diego Francisco Facundo Domínguez** · [@diegofco2004](https://github.com/diegofco2004)
