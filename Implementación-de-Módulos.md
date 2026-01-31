## Descripción

En los módulos manejaremos los datos de cada uno de los elementos del sistema, por ejemplo, los usuarios, los roles o las organizaciones son módulos, en cada uno de estos podremos hacer procedimientos de crear, actualizar, solicitar o borrar elementos, CRUD. En esta página veremos como impelentar los CRUD en cada uno de los módulos asi como  los parámetros y otros elementos necesarios para realizarlos.

## Traits

Para implementar de una forma facil el CRUD en nuestros módulos utilizaremos los `traits` de PHP, actualmente se cuentan con 5 diferentes uno para cada proceso del CRUD

- **index** (Listar elementos)
- **show** (Devolver un solo elemento)
- **store** (Crear un nuevo elemento)
- **update** (Actualizar un elemento)
- **destroy** (Borrar un elemento)

## Parámetros

Los parámetros son los que utilizaremos para realizar las peticiones, existen de varios tipos.

### table
Es el nombre de la tabla
```php
$params = [
    'table' => '<NOMBRE_DE_LA_TABLA>';
    ....
];
```
