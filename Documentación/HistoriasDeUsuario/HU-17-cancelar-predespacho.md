# HU-17 Cancelar un predespacho

**Épica:** E07 Predespachos  
**Actor:** Usuario con cliente en sesión  
**Job story:** JS-17  
**Criterios:** CA-17  
**Requerimientos:** RF-53, RNF-09, RNF-14

## Historia

Como operador, quiero cancelar un predespacho que sigue pendiente, para que no se despache y quede constancia de quién lo canceló.

## Notas

- El estado pasa a Cancelado.
- La observación dice “Cancelado por” y el nombre del usuario.
- Un predespacho ya confirmado no se puede cancelar.
