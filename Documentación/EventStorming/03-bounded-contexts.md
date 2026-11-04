# Paso 6. Bounded contexts

Un bounded context es un límite donde una palabra tiene un solo significado. En SICALP la misma palabra “cliente” casi se parte en dos, y “stock” no puede partirse de “despacho” sin perder la transacción.

## Contextos

### Identidad y acceso

**Lenguaje.** Cuenta, correo, contraseña, rol Usuario, rol Admin, sesión, token CSRF.

**Decisiones.** Quién entra, quién puede registrar cuentas, quién no puede borrarse.

**No decide.** Qué mercancía hay ni de qué empresa es el inventario del turno.

### Catálogo de clientes

**Lenguaje.** Cliente, nombre, NIT.

**Decisiones.** Alta con nombre y NIT únicos. Borrar el cliente implica borrar sus BL y los productos de esos BL: ese efecto cruza hacia bodega y por eso el borrado no es un detalle local inocente.

**No decide.** El stock ni el estado de un predespacho.

La selección del cliente en la sesión es un hecho de colaboración: la escribe Identidad (es estado de sesión) con el identificador que publica Catálogo.

### Bodega

**Lenguaje.** BL, referencia, unidad, categoría, ubicación, inventario, entrada, salida, stock.

**Decisiones.** Crear o reutilizar BL, ingresar referencia, aceptar o rechazar una suma, ubicar, y mantener stock igual a inventario.

**No decide.** Si la cuenta puede administrar usuarios.

### Despacho

**Lenguaje.** Lote, consecutivo `PRE-`, predespacho, pendiente, confirmado, cancelado, cantidad solicitada, reparto por BL, FIFO.

**Decisiones.** Qué filas del Excel nacen pendientes, si el stock alcanza, en qué orden se gastan los BL, y si el estado puede cambiar.

**No decide.** El alta de usuarios ni el NIT.

Despacho no tiene una copia propia del stock. Pide el descuento a Bodega dentro de la misma operación de confirmar. Por eso, en el corte recomendado, Bodega y Despacho se despliegan juntos aunque aquí sean dos lenguajes.

### Lectura operativa

**Lenguaje.** Página de cinco, filtro, fecha más reciente primero, movimientos.

**Decisiones.** Ninguna de negocio. Proyecta entradas y salidas, referencias y pendientes.

**No decide.** No confirma ni cancela.

## Mapa de contextos

```mermaid
flowchart LR
  identidad[Identidad y acceso]
  catalogo[Catálogo de clientes]
  bodega[Bodega]
  despacho[Despacho]
  lectura[Lectura operativa]

  identidad -->|id de sesión| catalogo
  catalogo -->|cliente en sesión| bodega
  catalogo -->|cliente en sesión| despacho
  bodega -->|stock y BL| despacho
  despacho -->|salida confirmada| bodega
  bodega -->|entradas| lectura
  despacho -->|salidas y pendientes| lectura
```

La flecha doble entre Bodega y Despacho es el punto rojo del tablero: confirmar, descontar y registrar la salida ocurren o no ocurren juntos.

## Relaciones

| De | A | Tipo | Qué cruza |
| --- | --- | --- | --- |
| Identidad | Catálogo | Cliente-proveedor | La sesión solo selecciona un id que el catálogo reconoce |
| Catálogo | Bodega | Cliente-proveedor | El BL nace amarrado a un cliente |
| Bodega | Despacho | Asociación | El mismo stock y los mismos BL; una transacción al confirmar |
| Bodega | Lectura | Conformista | La lectura muestra lo que bodega ya guardó |
| Despacho | Lectura | Conformista | La lectura muestra pendientes y salidas ya decididas |
