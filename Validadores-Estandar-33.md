# Validadores estándar para CFDI 3.3

Las validaciones estándar se deben realizar tanto para CFDI crceados como para CFDI recibidos.


### XmlFollowSchema

Valida que el archivo XML sigue con los esquemas que tiene declarados contra los
archivos XSD que tenga declarados en los campos `xsi:schemaLocation`.
Este es uno de los validadores más útiles porque revisa la estructura contra el SAT, incluyendo los catálogos.
Cuando este validador falla regresa un estado `mustStop` que previene la ejecución de futuros
validadores dentro de un objeto `MultiValidator`.
- XDS01: El contenido XML sigue los esquemas XSD


### ComprobanteDecimalesMoneda

Valida que los atributos no tengan más del máximo número de decimales que permite la moneda,
esto incluye los ceros a la izquierda. Si la moneda no es USD, EUR, MXN o XXX entonces todos los estados son NONE.
- MONDEC01: El subtotal del comprobante no contiene más de los decimales de la moneda (req)
- MONDEC02: El descuento del comprobante no contiene más de los decimales de la moneda
- MONDEC03: El total del comprobante no contiene más de los decimales de la moneda  (req)
- MONDEC04: El total de impuestos trasladados no contiene más de los decimales de la moneda
- MONDEC05: El total de impuestos retenidos no contiene más de los decimales de la moneda
- MONDEC06: Todos los importes de los traslados no contienen más de los decimales de la moneda (req)
- MONDEC07: Todos los importes de las retenciones no contienen más de los decimales de la moneda (req)


### ComprobanteFormaPago

Valida que exista si no existe el complemento de pagos y que no exista si existe el complemento de pagos
- FORMAPAGO01: Si existe el complemento para recepción de pagos el campo FormaPago no debe existir


### FechaComprobante

Valida que la fecha del comprobante:
- FECHA01: La fecha del comprobante cumple con el formato
- FECHA02: La fecha existe en el comprobante y es mayor que 2017-07-01 y menor que el futuro
    - La fecha en el futuro se puede configurar a un valor determinado
    - La fecha en el futuro es por defecto el momento de validación más una tolerancia
    - La tolerancia puede ser configurada y es por defecto 300 segundos


### SelloDigitalCertificado

Valida el Sello del comprobante y el Certificado
- SELLO01: Se puede obtener el certificado del comprobante
- SELLO02: El número de certificado del comprobante igual al encontrado en el certificado
- SELLO03: El RFC del comprobante igual al encontrado en el certificado
- SELLO04: El nombre del emisor del comprobante igual al encontrado en el certificado
- SELLO05: La fecha del documento es mayor o igual a la fecha de inicio de vigencia del certificado
- SELLO06: La fecha del documento menor o igual a la fecha de fin de vigencia del certificado
- SELLO07: El sello del comprobante está en base 64
- SELLO08: El sello del comprobante coincide con el certificado y la cadena de origen generada


### SumasConceptosComprobanteImpuestos

Obtiene las sumas de los importes de los conceptos y las sumas agrupadas de los impuestos
y las valida contra la información del comprobante y el nodo principal de impuestos.
- SUMAS01: La suma de los importes de conceptos es igual a el subtotal del comprobante
- SUMAS02: La suma de los descuentos es igual a el descuento del comprobante
- SUMAS03: El cálculo del total es igual a el total del comprobante
- SUMAS04: El cálculo de impuestos trasladados es igual a el total de impuestos trasladados
- SUMAS05: Todos los impuestos trasladados existen en el comprobante
- SUMAS06: Todos los valores de los impuestos trasladados conciden con el comprobante
- SUMAS07: No existen más nodos de impuestos trasladados en el comprobante de los que se han calculado
- SUMAS08: El cálculo de impuestos retenidos es igual a el total de impuestos retenidos
- SUMAS09: Todos los impuestos retenidos existen en el comprobante
- SUMAS10: Todos los valores de los impuestos retenidos conciden con el comprobante
- SUMAS11: No existen más nodos de impuestos trasladados en el comprobante de los que se han calculado
- SUMAS12: El cálculo del descuento debe ser menor o igual al cálculo del subtotal
