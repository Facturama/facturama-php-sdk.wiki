# Operaciones generales del CFDI

## Clientes
### Crear Nuevo Cliente

```php

require __DIR__.'/../../vendor/autoload.php';

$facturama = new Facturama\Client('USER', 'PASSWORD');

$params = [
  'Address' => [
    'Street' => 'St One ',
    'ExteriorNumber' => '15',
    'InteriorNumber' => '12',
    'Neighborhood' => 'Lower Manhattan, ',
    'ZipCode' => 'sample string 5',
    'Locality' => 'sample string 6',
    'Municipality' => 'sample string 7',
    'State' => 'sample string 8',
    'Country' => 'MX',
  ],
  'Rfc' => 'XEXX010101000',
  'Name' => 'Test Test',
  'Email' => 'test@facturma.com',
];
$result = $facturama->post('Client', $params);

printf('<pre>%s<pre>', var_export($result, true));
```

### Listar Clientes

```php
$params = [];
$result = $facturama->get('Client', $params);
printf('<pre>%s<pre>', var_export($result, true));
```

### Eliminar Clliente

```php
$clientId = 'TGpJ_Ko32_ZSEPBcZXRnRw2';

$result = $facturama->delete('Client/'.$clientId);
printf('<pre>%s<pre>', var_export($result, true));
```

### Editar Cliente

```php
$clientId='g_9TsFvMW4Dsbm6FEhHy7g2';

$body = [
  'Id' => $clientId,
  'CfdiUse' => '',
  'Rfc' => 'XEXX010101000',
  'Name' => 'Test Tes',
  'Email' => 'test@facturma.com',
  'Address' => [
    'Street' => 'St One',
    'ExteriorNumber' => '123',
    'InteriorNumber' => '123',
    'Neighborhood' => 'Lowe Manhattan',
    'ZipCode' => '00000',
    'Locality' => 'Sample string',
    'Municipality' => 'Sample string',
    'State' => 'Sample string',
    'Country' => 'MX',
  ]

];

$result = $facturama->put('Client/'.$clientId, $body);
```
### Obtener cliente filtrado por RFC

```php
$params = ['keyword'=>'XAXX010101000'];

$result = $facturama->get('Client', $params);
printf('<pre>%s<pre>', var_export($result, true));
```

### Obtener cliente filtrado por ID

```php
$params = ['id'=>'qtdfm90zYoDxJ5pc4MDptA2'];

$result = $facturama->get('Client', $params);
printf('<pre>%s<pre>', var_export($result, true));
```

## Productos
### Agregar Producto

```php
$params = [
            "Unit" => "Servicio",
            "UnitCode" => "E48",
            "IdentificationNumber" => "ST001",
            "Name" => "Soporte Técnico",
            "Description" => "Mantenimiento de pc, estaciones de trabajo o portátiles",
            "Price" => 200.0,
            "CodeProdServ" => "81112307",
            "CuentaPredial" => "123",
            "Taxes" => [
                [
                    "Name" => "IVA",
                    "Rate" => 0.16,
                    "IsRetention" => false,
                    "IsFederalTax" => false
                ]
            ]
    ];

    $result = $facturama->post('product', $params);
    printf('<pre>%s<pre>', var_export($result, true));
```

### Listar Productos

```php
$params = [];

$result = $facturama->get('Product', $params);
printf('<pre>%s<pre>', var_export($result, true));
```

### Obtener producto por ID

```php
$id='UP3Vc7l8qicNmzEivvTy2A2';

$result = $facturama->get('Product/'.$id);
printf('<pre>%s<pre>', var_export($result, true));
```

### Eliminar Producto

```php
$clientId = 'TGpJ_Ko32_ZSEPBcZXRnRw2';

$result = $facturama->delete('Product/'.$clientId);
printf('<pre>%s<pre>', var_export($result, true));
```

## Lugares de Expedición

### Crear nueva sucursal (branch office)

```php
$params = 
[
    
    "Name"=> "El sauce",
    "Description"=> "Sucursal del sauce, enfocada en la distribución de agua en garrafón",
    "Address"=> 
    [
        "Street"=> "Av. del Sauce",
        "ExteriorNumber"=> "120",
        "InteriorNumber"=> "",
        "Neighborhood"=> "Las Flores",
        "ZipCode"=> "78116",
        "Locality"=> "",
        "Municipality"=> "San Luis Potosi",
        "State"=> "San Luis Potosi",
        "Country"=> "México"
    ]
    
];
$result = $facturama->get('api/BranchOffice', $params);
printf('<pre>%s<pre>', var_export($result, true));
```


### Listar sucursales

```php

$params = [];
$result = $facturama->get('api/BranchOffice', $params);
printf('<pre>%s<pre>', var_export($result, true));

```

## CFDI 3.3
### Tipo Ingreso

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
```

### Tipo Egreso

```php
$params = [
    'ExpeditionPlace' => '78140',
    'Folio' => '100',
    'Currency' => 'MXN',
    'CfdiType' => 'E',
    'NameId'=>'2',
    'PaymentForm' => '03',
    'PaymentMethod' => 'PUE',
    'Receiver' => [
           'Rfc' => 'XAXX010101000',
           'Name' => 'PUBLICO GENERAL',
           'CfdiUse' => 'G02',
         ],
    'Items' => [
       [
            'Quantity' => 1.0,
            'ProductCode' => '46191500',
            'Description' => 'Detector de humo',
            'Unit' => 'Pieza',
            'UnitCode' => 'H87',
            'UnitPrice' => 1500.0,
            'Subtotal' => 1500.0,
            'Taxes' => [
               [
                   'Total' => 240.0,
                   'Name' => 'IVA',
                   'Base' => 1500.00,
                   'Rate' => 0.16,
                   'IsRetention' => false,
                   'IsFederalTax'=> true
               ],
            ],
            'Total' => 1740.00,
        ],
    ],
    'Relations'=> [
        'Type'=> "01",
        'Cfdis'=> [[ 'Uuid'=> '27568D31-7E57-442F-BA77-798CBF30BD7D' ]]
    ],
];

$result = $facturama->post('2/cfdis', $params);

printf('<pre>%s<pre>', var_export($result, true));
```

### Tipo Traslado



### CFDI 3.3 - Tipo Recepción de Pagos
### CFDI 3.3 - Tipo Nomina
### CFDI 3.3 - Tipo Retenciones e Información de pagos

## CFDI 4.0
### Tipo Ingreso

```php
$params = [
    'Serie' => 'A',
    'Folio' => '100',
    'Date' => '2022-03-30',
    'PaymentForm' => '01',
    'PaymentConditions' => 'CREDITO A SIETE DIAS',
    'Currency' => 'MXN',
    'CfdiType' => 'I',
    'PaymentMethod' => 'PUE',
    'ExpeditionPlace' => '78140',
    'Receiver' =>
    [
        'Rfc'=> 'URE180429TM6',
        'CfdiUse'=> 'G03',
        'Name'=> 'UNIVERSIDAD ROBOTICA ESPAÑOLA',
        'FiscalRegime'=> '603',
        'TaxZipCode' => '65000',
        'Address'=>
        [
            'Street' => 'Guadalcazar del receptor',
            'ExteriorNumber' => '300',
            'InteriorNumber' => 'A',
            'Neighborhood'=> 'Las lomas',
            'ZipCode' => '65000',
            'Municipality' => 'San Luis Potosi',
            'State' => 'San Luis Potosi',
            'Country' => 'México'
        ]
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
            "ObjetoImp" => "02",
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
//CFDI 4.0 - Tipo Ingreso
$result = $facturama->post('3/cfdis', $params);

printf('<pre>%s<pre>', var_export($result, true));

```

## Cancelar CFDI
Consulta la guía en el siguiente link: https://apisandbox.facturama.mx/guias/api-web/cfdi/cancelacion

Datos en parametros:
type=(issued | payroll)
motive=(01 | 02 | 03 | 04)
uuidReplacement=(UUID | null)


```php

$CfdiId = 'sniJoQdMCaa1c3M_7TLjIQ2';
$params = [
    'type' => 'issued',
    'motive'=>'01',
    'uuidReplacement'=>'null'
];

$result = $facturama->delete('Cfdi/'.$CfdiId, $params);
printf('<pre>%s<pre>', var_export($result, true));
```
## Descargar factura

```php

$format = 'pdf';  //Formato del archivo a obtener(pdf,Xml,html)
$type = 'issued'; // Tipo de comprobante a obtener (payroll | received | issued)
$id = 'OwMgofF7ZDEM60gerUXudw2'; // Identificador unico de la factura
$params = [];
$result = $facturama->get('cfdi/'.$format.'/'.$type.'/'.$id, $params);
$myfile = fopen('factura'.$id.'.'.$format, 'a+');
fwrite($myfile, base64_decode(end($result)));
fclose($myfile);
printf('<pre>%s<pre>', var_export(true));

```

## Cancelar Retenciones

```php

$CfdiId = 'sniJoQdMCaa1c3M_7TLjIQ2';

$params = [];

$result = $facturama->delete('api/retenciones/'.$CfdiId, $params);

printf('<pre>%s<pre>', var_export($result, true));
```


## Obtener CFDI con keyword
```php
$params = [
    'type' => 'issued',
    'keyword' => 'Expresion en Software',
    'status' => 'active',
];
$result = $facturama->get('/Cfdi', $params);
printf('<pre>%s<pre>', var_export($result, true));
```
## Enviar CFDI por email
```php
$body = [];
$params = [
'cfdiType' => 'issued',
'cfdiId' => '7eo51BvzV-E16gBx3nnxfQ2',
'email' => 'correo_de_ejemplo@ekemplo.com',
];

$result = $facturama->post('Cfdi', $body, $params);
printf('<pre>%s<pre>', var_export($result, true));
```
