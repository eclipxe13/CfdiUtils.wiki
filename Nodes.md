# Estructura de datos Nodes

Esta estructura de datos permite administrar en memoria una colección de nodos con hijos de tipo nodo
donde cada nodo tiene una colección de atributos. Los nodos no tienen referencia de padre.

## Node

Esta es la estructura básica. Un nodo debe tener un nombre y esta propiedad no se puede cambiar.

## Atributos de nodos

Se accesa a sus atributos utilizando la forma de arreglos de php siguiendo estas reglas básicas:
- La lectura de un nodo siempre devuelve una cadena de caracteres aunque el atributo no exista.
- La escritura de un nodo es siempre con una cadena de caracteres, también puede ser ub objeto
  que implemente el método `__toString()`
```php
<?php
use \CfdiUtils\Nodes\Node;

// creación de un nodo con atributos
$node = new Node('root', [
    'id' => 'root'
]);

echo $node['no-existe']; // cadena de caracteres vacía
echo isset($node['no-existe']) ? 'sí' : 'no'; // no
$node['atributo'] = 'valor'; // establece el valor
unset($node['foo']); // elimina el atributo 'foo'

// recorrer la colección de nodos
foreach ($node->attributes() as $attributeName => $attributeValue) {
    echo $attributeName, ': ', $attributeValue;
}

```
