# Validaciones de CFDI version 3.3

Esta librería provee recursos para realizar validaciones en el espacio de nombres `CfdiUtils\Validate`.

Se busca que al validar no solo se reporten las validaciones con error, también se reportan aquellas
exitosas, las que tienen una advertencia y las correctas, incluso algunas podrían contener hasta una explicación.

A diferencia de los mensajes de error de toda la librería,
todos los mensajes de las validaciones están en español,
por lo que pueden usar directamente en tu aplicación.

El espacio de nombres contiene un validador `MultiValidator`
que comúnmente se genera con una fábrica `MultiValidatorFactory`.
Gracias a este proceso validar documentos creados o recibidos es muy sencillo.

```php
<?php
use CfdiUtils\Validate\MultiValidatorFactory;
use CfdiUtils\Validate\Hydrater;
use CfdiUtils\Nodes\XmlNodeUtils;
use \CfdiUtils\Validate\Asserts;

$content = file_get_contents('cfdi33.xml');
$node = XmlNodeUtils::nodeFromXmlString($content);

$hydrater = new Hydrater();

$factory = new MultiValidatorFactory();
$multiValidator = $factory->newReceived33();

$multiValidator->hydrate($hydrater);

$asserts = new Asserts();
$multiValidator->validate($node, $asserts);

$asserts->hasErrors(); // devuelve verdadero en caso de error
``` 

Tal vez no es tan sencillo validar un CFDI recibido... buscaré la forma de simplificarlo, lo prometo.

Validar un CFDI que se está creando con `CfdiCreator33` sí es sencillo.
Basta con:
```php
<?php
/** @var \CfdiUtils\CfdiCreator33 $creator */
$asserts = $creator->validate();
$asserts->hasErrors(); // devuelve verdadero en caso de error
``` 


Si quieres contribuir este es el lugar indicado!


### ValidatorInterface

Para que un validador funcione necesita ser de tipo `ValidatorInterface` e implementar:
- `validate(NodeInterface $comprobante, Asserts $asserts): void`: Método que se llama para validar.
- `canValidateCfdiVersion(string $version): bool`: Devuelve si el validador es compatible con una versión dada.


### Assert

Cada validador debe inyectar uno o más objetos de tipo `Assert` en la colección `Asserts`.
Se puede considerar que un `Assert` es una prueba o un aseguramiento, y cada Assert tiene un estado dado por `Status`.

Gracias al registro de todos los `Assert` en una validación se puede saber no solo lo que falló o generó
una advertencia; también se puede saber lo que estuvo bien o no se pudo comprobar.


### Status

Esta es una clase de tipo "value object" por lo que solamente se puede instanciar con un valor y no modificar.

Un objeto `Status` puede contener uno de cuatro valores:
- error: Existe un fallo y se debe considerar que el CFDI es inválido y debería ser rechazado.
- warning: Existe un fallo pero se desconoce si esto es correcto o incorrecto.
- ok: Se realizó la prueba y no se encontró fallo
- none: Ninguno de los estados anteriores, úsese para describir que la prueba no se realizó.


### Asserts

`Asserts` es una colección de objetos de tipo `Assert`.
Esta colección no permite que existan dos `Assert` con el mismo código, cuando se encuentra que se quiere
escribir un `Assert` con el mismo código entonces el Assert previo es sobre escrito.

```php
<?php
/** @var \CfdiUtils\CfdiCreator33 $creator */
$asserts = $creator->validate();
foreach ($asserts as $assert) {
    echo $assert, "\n";
}
``` 


