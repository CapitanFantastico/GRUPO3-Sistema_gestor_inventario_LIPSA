# Épicas

Actores del documento base:

- **Usuario (**`user`**).** Opera un cliente: referencias, movimientos y predespachos.
- **Administrador (**`admin`**).** Lo mismo, y además registra usuarios con rol Usuario o Admin y elimina usuarios que no sean él mismo.
- **Desarrollador (**`developer`**).** Según la tabla de actores, hace lo del administrador y además puede registrar administradores y eliminar desarrolladores. El RF-06 limita el enlace “Administrar usuarios” al administrador.

El autorregistro público está deshabilitado.

## E01. Acceso y sesión

**Objetivo.** Solo entra quien ya tiene cuenta, y al salir no queda una sesión reutilizable.

**Valor.** La bodega no se opera en anónimo y el cierre de sesión deja de valer el token anterior.

**Historias.** HU-01 Iniciar sesión. HU-02 Cerrar sesión.

**Incluye.** RF-01 a RF-05. RNF-01, RNF-03, RNF-05.

**No incluye.** Recuperar la contraseña ni crear la propia cuenta.

## E02. Administración de usuarios

**Objetivo.** El administrador da de alta a quien opera la bodega y puede retirar una cuenta.

**Valor.** El alta queda con datos únicos, contraseña cifrada y un rol permitido.

**Historias.** HU-03 Registrar usuario. HU-04 Listar y eliminar usuarios.

**Incluye.** RF-06 a RF-13. RNF-01, RNF-04, RNF-08.

**Regla de rol.** Quien no es administrador no registra usuarios. El rol que asigna un administrador es Usuario o Admin (RF-09).

## E03. Clientes

**Objetivo.** Toda operación de bodega ocurre contra un cliente elegido y guardado en la sesión.

**Valor.** El inventario de un cliente no se mezcla con el de otro, y un cliente nuevo se registra con nombre y NIT únicos.

**Historias.** HU-05 Seleccionar cliente. HU-06 Registrar cliente.

**Incluye.** RF-14 a RF-17. RNF-06, RNF-08.

## E04. Referencias e inventario

**Objetivo.** Ver las referencias del cliente activo, encontrarlas y decir en qué lugar de la bodega están.

**Valor.** El operador localiza mercancía sin recorrer toda la lista y deja la ubicación escrita en la referencia.

**Historias.** HU-07 Consultar referencias. HU-08 Filtrar referencias. HU-09 Ubicar en bodega.

**Incluye.** RF-18 a RF-23. RNF-17, RNF-18, RNF-20.

## E05. Importación de referencias

**Objetivo.** Cargar un Excel de ingreso, crear lo que no existe y sumar stock solo si quien importa acepta las referencias repetidas.

**Valor.** El ingreso queda como entrada, a nombre de quien importó, y el stock del producto coincide con el inventario.

**Historias.** HU-10 Importar referencias nuevas. HU-11 Actualizar inventario de referencias ya existentes.

**Incluye.** RF-24 a RF-32. RNF-10, RNF-11, RNF-13, RNF-15, RNF-19, RNF-22.

## E06. Movimientos

**Objetivo.** Ver entradas y salidas del cliente, de la más reciente a la más antigua, y desde ahí preparar despachos.

**Valor.** El operador revisa qué entró y qué salió sin salir del cliente en sesión.

**Historias.** HU-12 Consultar movimientos. HU-13 Filtrar movimientos.

**Incluye.** RF-33 a RF-38. RNF-13, RNF-17, RNF-20.

## E07. Predespachos

**Objetivo.** Convertir un Excel de pedido en predespachos pendientes, confirmarlos descontando el BL más antiguo, o cancelarlos antes de despachar.

**Valor.** No sale mercancía de más, el consecutivo del lote no se pierde y un despacho a medias no deja el stock a la mitad.

**Historias.** HU-14 Importar predespachos. HU-15 Consultar predespachos. HU-16 Confirmar predespacho. HU-17 Cancelar predespacho.

**Incluye.** RF-39 a RF-53. RNF-09 a RNF-12, RNF-14, RNF-18, RNF-19, RNF-22.

**No incluye.** Pedir sucursal, ciudad ni dirección del detalle de cliente.

## E08. Navegación y operación

**Objetivo.** Moverse entre referencias, movimientos y predespachos, ver el resultado de cada acción y poder respaldar la base.

**Valor.** El operador no depende de adivinar si algo se guardó, y la operación tiene un volcado SQL local.

**Historias.** HU-18 Mensajes, menú y respaldo.

**Incluye.** RF-54, RF-55. RNF-02, RNF-15, RNF-16, RNF-21, RNF-23.
