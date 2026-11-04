# CA-16 Confirmar un predespacho

Historia: HU-16. Requerimientos: RF-48 a RF-52, RNF-10, RNF-11, RNF-12, RNF-14, RNF-18.

```gherkin
# language: es
Característica: Confirmar un predespacho

  Escenario: Ver el reparto por BL antes de aceptar
    Dado que un predespacho está "Pendiente"
    Y la referencia tiene stock en más de un BL
    Cuando elijo confirmar
    Entonces veo cada BL con cantidad actual, cantidad a usar y cantidad resultante
    Y el orden recorre del BL más antiguo al más reciente según su fecha de creación
    Y puedo cancelar el cuadro de diálogo

  Escenario: Aceptar descuenta en FIFO y confirma
    Dado que acepto el reparto
    Cuando termina la confirmación
    Entonces el stock se descuenta del BL más antiguo hacia el más reciente
    Y no se usa stock de otra referencia ni de otro cliente
    Y queda una salida por cada producto afectado
    Y se actualizan el inventario y el stock del producto
    Y la observación de la salida identifica a quien confirmó
    Y el predespacho queda "Confirmado"
    Y el stock visible coincide con el inventario

  Escenario: Stock insuficiente
    Dado que el stock total ya no alcanza la cantidad solicitada
    Cuando intento confirmar
    Entonces no se descuenta nada
    Y el predespacho sigue "Pendiente"

  Escenario: No se reprocesa
    Dado que el predespacho ya no está "Pendiente"
    Cuando intento confirmarlo otra vez
    Entonces no se genera otra salida

  Escenario: Un fallo revierte todo
    Dado que acepté el reparto
    Y la confirmación falla a mitad de camino
    Entonces el stock queda como antes
    Y no quedan salidas de ese intento
```
