
# CFDI 3.3

## Crear CFDI

```php
$params = [
    'ExpeditionPlace' => '12345',
    //'serie' => '',
    'Folio' => '100',
    'Currency' => 'MXN',
    'PaymentConditions' => 'CREDITO A SIETE DIAS',
    'CfdiType' => 'I',
    'PaymentForm' => '03',
    'PaymentMethod' => 'PUE',
    'Receiver' => [
           'Rfc' => 'XAXX010101000',
           'Name' => 'RADIAL SOFTWARE SOLUTIONS',
           'CfdiUse' => 'P01',
         ],
    'Items' => [
       [
            'ProductCode' => '10101504',
            'IdentificationNumber' => 'EDL',
            'Description' => 'Estudios de viabilidad',
            'Unit' => 'NO APLICA',
            'UnitCode' => 'MTS',
            'UnitPrice' => 50.0,
            'Quantity' => 2.0,
            'Subtotal' => 100.0,

            'Taxes' => [
               [
                   'Total' => 16.0,
                   'Name' => 'IVA',
                   'Base' => 100.0,
                   'Rate' => 0.16,
                   'IsRetention' => false,
               ],
            ],
            'Total' => 116.0,
        ],
    ],
];

$result = $facturama->post('2/cfdis', $params);

printf('<pre>%s<pre>', var_export($result, true));
https://apisandbox.facturama.mx/guias/api-web/cfdi/cancelacion
## Cancelar CFDI


```php

$CfdiId = 'sniJoQdMCaa1c3M_7TLjIQ2';
$params = [
    'type' => 'issued',
    'motive'=>'01',
    'uuidReplacement'=>null
];

$result = $facturama->delete('Cfdi/'.$CfdiId, $params);
printf('CFDI Cancelado Correctamente Id: %s',$CfdiId);
printf('<pre>%s<pre>', var_export($result, true));

##