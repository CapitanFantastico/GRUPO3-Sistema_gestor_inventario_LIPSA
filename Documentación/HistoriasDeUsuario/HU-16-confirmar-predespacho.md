# HU-16 Confirmar un predespacho

**Épica:** E07 Predespachos  
**Actor:** Usuario con cliente en sesión  
**Job story:** JS-16  
**Criterios:** CA-16  
**Requerimientos:** RF-48, RF-49, RF-50, RF-51, RF-52, RNF-10, RNF-11, RNF-12, RNF-14, RNF-18

## Historia

Como operador, quiero ver qué BL se usarían y, si acepto, descontar el stock del más antiguo al más reciente, para que la salida quede a mi nombre y el predespacho pase a confirmado.

## Notas

- El reparto muestra número de BL, cantidad actual, cantidad a usar y cantidad resultante.
- El orden es FIFO por fecha de creación del BL. No se usa stock de otra referencia ni de otro cliente.
- Si el stock no alcanza, no se descuenta nada.
- Si se acepta, hay una salida por cada producto afectado y se actualizan inventario y stock del producto.
- La observación identifica a quien confirmó.
- Un predespacho que ya no está pendiente no se vuelve a procesar.
- Si la confirmación falla, stock y salidas quedan como estaban.
- Esta historia no pide sucursal, ciudad ni dirección.
