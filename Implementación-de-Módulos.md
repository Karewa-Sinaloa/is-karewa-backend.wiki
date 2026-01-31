## Descripción

En los módulos manejaremos los datos de cada uno de los elementos del sistema, por ejemplo, los usuarios, los roles o las organizaciones son módulos, en cada uno de estos podremos hacer procedimientos de crear, actualizar, solicitar o borrar elementos, CRUD. En esta página veremos como impelentar los CRUD en cada uno de los módulos asi como  los parámetros y otros elementos necesarios para realizarlos.

## Traits

Para implementar de una forma facil el CRUD en nuestros módulos utilizaremos los `traits` de PHP, actualmente se cuentan con 5 diferentes uno para cada proceso del CRUD

- **index** (Listar elementos)
- **show** (Devolver un solo elemento)
- **store** (Crear un nuevo elemento)
- **update** (Actualizar un elemento)
- **destroy** (Borrar un elemento)

## Autenticación y métodps

Al iniciar nuestro módulo necesitemos o no autenticación utilizaremos la clase el el metodo siguiente `ModuleHandler::Validate();` y a esta le pasaremos dos variables, `$accepted_methods` y `$class`

**$class**: Es el nombre de la clase que utilizaremos en nuestro módulo para realizar las peticiones
**$accepted_methods**: Es un array que se ve así

```php
$accepted_methods = [
    'index' => [true, [1,2,3...], '<hash>', '<alias>' ],
    'show' => [true, [1,2,3...], '<hash>', '<alias>' ],
    'store' => [true, [1,2,3...], '<hash>', '<alias>' ],
    'update' => [true, [1,2,3...], '<hash>', '<alias>' ],
    'destroy' => [true, [1,2,3...], '<hash>', '<alias>' ],
];
```
Al igual que en la seccion `traits` vemos que se utilizan las definiciones *index*, *show*, *update* y *destroy*, esto tiene el fin de poder asociar el tipo de petición con la solicitud que vamos a realizar.

```php
use App\Helpers\ModuleHandler;

ModuleHandler::Validate($accepted_methods, $class);
```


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
