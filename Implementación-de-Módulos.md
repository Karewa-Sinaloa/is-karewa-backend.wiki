## Descripción

En los módulos manejaremos los datos de cada uno de los elementos del sistema, por ejemplo, los usuarios, los roles o las organizaciones son módulos, en cada uno de estos podremos hacer procedimientos de crear, actualizar, solicitar o borrar elementos, CRUD. En esta página veremos como impelentar los CRUD en cada uno de los módulos asi como  los parámetros y otros elementos necesarios para realizarlos.

## Traits

Para implementar de una forma facil el CRUD en nuestros módulos utilizaremos los `traits` de PHP, actualmente se cuentan con 5 diferentes uno para cada proceso del CRUD

- **index** (Listar elementos)
- **show** (Devolver un solo elemento)
- **store** (Crear un nuevo elemento)
- **update** (Actualizar un elemento)
- **destroy** (Borrar un elemento)

## Autenticación y métodos

Al iniciar nuestro módulo necesitemos o no autenticación utilizaremos la clase el el metodo siguiente `ModuleHandler::Validate()` y a esta le pasaremos dos variables, `$accepted_methods` y `$class`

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
* *Si no necesitamos realizar alguna de las peticiones la omitimos del array*

Al igual que en la seccion `traits` vemos que se utilizan las definiciones *index*, *show*, *update* y *destroy*, esto tiene el fin de poder asociar el tipo de petición con la solicitud que vamos a realizar.
En el array de arriba el identificador es la peticion que realizaremos, y el valor esta dividido en los siguientes 4 elementos:
- **auth***: (bolean)(requerido) True: Require autenticación, False: No requiere autenticación
- **$roles**: (array|null)(opcional) Si no require autenticación o todos los usuarios requiren autenticación dejamos el valor `null` sino pasamos un listado de los roles que tienen acceso a la peticion, los que no son listados no podran acceder a esta.
- **$hash**:(opcional) (string) Esta se utiliza cuando queremos hacer una peticion tipo webhook del metodo, pasaremos un hash generado anteriormente el que sera validado para permitir o rechazar la peticion
- **$alias**: (string)(opcional) Este es un alias que le daremos a la funcion dentro de la clase de peticiones de nuestro modulo, se utiliza cuando necesitamos pasar datos adicionales a la peticion que no van dentro de los datos que se pasaron dentro del array o necesitamos realizar un proceso previo antes de realizar la peticion, este alias debe ser el mismo nombre que le pusimos a nuestro metodo en la clase

### Ejemplo

```php
use App\Helpers\ModuleHandler;

require 'usersClass.php';

$class = Users();

$accepted_methods = [
   'index' => [true, null],
    'show' => [true, [1,2,3]],
    'store' => [true, [1,2,3], 'hash-1234-auth-webhook' ],
    'update' => [true, [1,2,3], null, 'updateUser'],
    'destroy' => [false]
];

ModuleHandler::Validate($accepted_methods, $class);
```
En este punto Ya se ha ejecutado el método de la clase por lo que ya no tendremos que llamarlo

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
