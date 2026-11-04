# Eventos, comandos y agregados

Detalle de los pasos 3, 4 y 5. La línea de tiempo está en [01-proceso-paso-a-paso.md](01-proceso-paso-a-paso.md).

## Flujos con el comando a la izquierda del evento

```text
[Administrador] --RegistrarUsuario--> (Cuenta) --> UsuarioRegistrado
[Administrador] --EliminarUsuario--> (Cuenta) --> UsuarioEliminado

[Operador] --ImportarExcelDeProductos--> (BillOfLading, Referencia)
    --> BlAbierto | BlReutilizado
    --> ReferenciaIngresada
    --> EntradaRegistrada
    --> InventarioActualizado

[Operador] --ConfirmarSumaDeExistentes--> (Referencia)
    --> EntradaRegistrada
    --> InventarioActualizado

[Operador] --ImportarExcelDePredespacho--> (LoteDePredespacho, Predespacho)
    --> LoteDePredespachoAbierto
    --> PredespachoDejadoPendiente
    --> FilaDePredespachoRechazada

[Operador] --PrevisualizarReparto--> (Predespacho) --> RepartoPorBlCalculado
[Operador] --ConfirmarPredespacho--> (Predespacho, Referencia)
    --> StockDescontado
    --> SalidaRegistrada
    --> PredespachoConfirmado
```

`RepartoPorBlCalculado` es un hecho de consulta: muestra BL, cantidad actual, cantidad a usar y cantidad resultante. Todavía no modifica stock. El stock cambia solo con `ConfirmarPredespacho`.

## Invariantes que el agregado no presta

- `Cuenta`: quien no es administrador no ejecuta `RegistrarUsuario`. Nadie ejecuta `EliminarUsuario` sobre sí mismo. La contraseña persistida no es el texto escrito.
- `Cliente`: nombre y NIT obligatorios, únicos, nombre de hasta 255 caracteres.
- `Referencia`: el stock que se muestra es el de inventario después de cada ingreso o despacho. La ubicación, si se edita, es obligatoria y de hasta 255 caracteres.
- `Predespacho`: nace `Pendiente`. Solo desde ahí pasa a `Confirmado` o a `Cancelado`. Confirmar es FIFO por fecha de creación del BL. No toma stock de otra referencia ni de otro cliente.
- `LoteDePredespacho`: el consecutivo sigue al último `PRE-` de cuatro dígitos. Sin filas válidas no existe el lote.

## Lo que no entra al tablero

Estos nombres se descartaron a propósito porque el documento base los deja fuera:

- `ContrasenaRestablecida`
- `DetalleDeClienteCapturado`
- `HistorialConsultado`
- `GraficoDeHistorialDibujado`
- `DashboardAbierto`
