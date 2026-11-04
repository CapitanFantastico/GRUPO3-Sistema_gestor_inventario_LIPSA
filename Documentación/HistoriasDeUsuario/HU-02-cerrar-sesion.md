# HU-02 Cerrar sesión

**Épica:** E01 Acceso y sesión  
**Actor:** Usuario autenticado  
**Job story:** JS-02  
**Criterios:** CA-02  
**Requerimientos:** RF-04, RNF-03

## Historia

Como usuario autenticado, quiero cerrar la sesión, para que otra persona en el mismo navegador no continúe con mi cliente ni con mi token.

## Notas

- Al salir se invalida la sesión del servidor y se regenera el token CSRF.
- El sistema vuelve al inicio de sesión y confirma el cierre.
