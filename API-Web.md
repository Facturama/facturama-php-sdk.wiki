# Operaciones generales del CFDI
## Perfil 
### Plan de Suscripción
```php
<?php
    require _DIR_.'/vendor/autoload.php';
    $facturama = new Facturama\Client('user', 'password');

    $params = [];

    $result = $facturama->get('api/suscriptionPlan/', $params);
    printf('<pre>%s<pre>', var_export($result, true));
?>
```
### Lugares de Expedición
```php
<?php
    require _DIR_.'/vendor/autoload.php';
    $facturama = new Facturama\Client('user', 'password');

    $params = [];

    $result = $facturama->get('api/BranchOffice', $params);
    printf('<pre>%s<pre>', var_export($result, true));
?>
```

## Clientes
### Crear Nuevo Cliente

```php

require __DIR__.'/../../vendor/autoload.php';

$facturama = new Facturama\Client('USER', 'PASSWORD');

$params = [
  'Id'=>'',
    'Rfc' => 'CACX7605101P8',
    'Name' => 'XOCHILT CASAS CHAVEZ',
    'Email' => 'test@facturma.com',
    'FiscalRegime'=>'601',
    'CfdiUse'=>'G03',
    'TaxZipCode'=>'10740',
    'TaxResidence'=> '10740',
    'NumRegIdTrib'=> '131494-1055',
    'Address' => [
        'Street' => 'Calle de Pruebas',
        'ExteriorNumber' => '123',
        'InteriorNumber' => '456',
        'Neighborhood' => 'Colombia',
        'ZipCode' => '10740',
        'Locality' => 'Mexico',
        'Municipality' => 'Mexico Mun',
        'State' => 'Cd de Mexico',
        'Country' => 'MX',
  ],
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

### Listar Clientes de forma paginada

Parametros utlizados:

    start - Indice del registro - Valores permitidos (0 .. n < = 100)
    lenght - tamaño de registro mostrado - Valores permitidos (1 .. 100)
    search - Buscar por palabra clave

```php
$params = 
[
'search'=>'',
'start'=>'1',
'length'=>'100'
];
$result = $facturama->get('Clients', $params);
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
  'Rfc' => 'CACX7605101P8',
    'Name' => 'XOCHILT CASAS CHAVEZ',
    'Email' => 'test@facturma.com',
    'FiscalRegime'=>'601',
    'CfdiUse'=>'G03',
    'TaxZipCode'=>'10740',
    'TaxResidence'=> '10740',
    'NumRegIdTrib'=> '131494-1055',
    'Address' => [
        'Street' => 'Calle de Pruebas',
        'ExteriorNumber' => '123',
        'InteriorNumber' => '456',
        'Neighborhood' => 'Colombia',
        'ZipCode' => '10740',
        'Locality' => 'Mexico',
        'Municipality' => 'Mexico Mun',
        'State' => 'Cd de Mexico',
        'Country' => 'MX',
  ],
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

### Listar Productos de forma paginada

Parámetros utlizados:

    start - Indice del registro - Valores permitidos (0 .. n < = 100)
    lenght - tamaño de registro mostrado - Valores permitidos (1 .. 100)
    search - Buscar por palabra clave

```php
$params = [];

$result = $facturama->get('Products', $params);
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
                'UnitPrice' => 50.001000,
                'Quantity' => 2.0,
                'Subtotal' => 100.002000,
                'TaxObject' => '02',
                'Taxes' => [
                   [
                       'Total' => 16.000320,
                       'Name' => 'IVA',
                       'Base' => 100.002000,
                       'Rate' => 0.160000,
                       'IsRetention' => false,
                   ],
                ],
                'Total' => 116.00232,
            ],
    ],
];

$result = $facturama->post('3/cfdis', $params);

printf('<pre>%s<pre>', var_export($result, true));

```

### Tipo Egreso

```php

    $params = [
        'CfdiType' => 'E',
        'NameId' => '1',
        'ExpeditionPlace' => '26015',
        'PaymentForm' => '01',
        'PaymentMethod' => 'PUE',
        'PaymentConditions' => 'Condición',
        'Decimals' => '2',
        'Currency' => 'MXN',
        'Receiver' => [
            'Name' => 'KARLA FUENTE NOLASCO',
            'CfdiUse' => 'G03',
            'Rfc' => 'FUNK671228PH6',
            'FiscalRegime' => '626',
            'TaxZipCode' => '83200'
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
                 "TaxObject" => "02",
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

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));

```
## Complementos del comprobante
### Complemento de Pago

```php

    $params = [
        'Receiver' => [
            'Name' => 'UNIVERSIDAD ROBOTICA ESPAÑOLA',
            'CfdiUse' => 'CP01',
            'Rfc' => 'URE180429TM6',
            'FiscalRegime' => '601',
            'TaxZipCode' => '65000'
        ], 
        'CfdiType' => 'P',
        'NameId' => '14',
        'ExpeditionPlace' => '26015',                        
        'Complemento' => [
            'Payments' => [[
                'Date' => '2018-04-05T05:00:00',
                'PaymentForm' => '01',
                'Currency' => 'MXN',
                'Amount' => '1200',
                'ObjetoImp' => '01',
                'RelatedDocuments' => [[
                    'Uuid' => 'F884C787-EEA6-4720-874D-B5048DB8F960',                    
                    'Folio' => '100032007',
                    'Currency' => 'MXN',
                    'PaymentMethod' => 'PUE',
                    'PartialityNumber' => '1',
                    'PreviousBalanceAmount' => '1200',
                    'AmountPaid' => '1200',
                    'TaxObject' => '01'
                    ]]
                ]]
            ]
    ];

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));


```
### Comercio Exterior

```php
   
   $params = [
        "Receiver" => [
            "Name" => "JOSE ALBERTO LOPEZ CAMARILLO",
            "CfdiUse" => "S01",
            "Rfc" => "XEXX010101000",
            "FiscalRegime" => "616",
            "TaxRegistrationNumber" => "123456789",
            "TaxResidence" => "USA",
            "TaxZipCode" => "78116",
        ],
        "CfdiType" => "I",
        "NameId" => "26",
        "ExpeditionPlace" => "78116",
        "PaymentForm" => "01",
        "PaymentMethod" => "PUE",
        "Exportation" => "02",
        "Items" => [
            [
                "IdentificationNumber" => "CX-000988",
                "Quantity" => "1",
                "ProductCode" => "44121706",
                "UnitCode" => "DPC",
                "Unit" => "PIEZA",
                "TaxObject" => "02",
                "Description" => "Es un lapiz",
                "UnitPrice" => "100",
                "Subtotal" => "100.00",
                "Taxes" => [
                    [
                        "Name" => "IVA",
                        "Rate" => 0.16,
                        "Total" => 16,
                        "Base" => 100,
                        "IsRetention" => "false",
                    ],
                ],
                "Total" => 116.0,
            ],
        ],
        "Complemento" => [
            "ForeignTrade" => [
                "Issuer" => [
                    "Address" => [
                        "Street" => "Cañada de Gomez",
                        "ExteriorNumber" => "110",
                        "InteriorNumber" => "A",
                        "Reference" => "-",
                        "Municipality" => "028",
                        "State" => "SLP",
                        "Country" => "MEX",
                        "ZipCode" => "78216",
                    ],
                ],
                "Receiver" => [
                    "Address" => [
                        "Street" => "Thompson Drive",
                        "ExteriorNumber" => "3994",
                        "InteriorNumber" => "A",
                        "Locality" => "Oakland",
                        "Municipality" => "028",
                        "State" => "CA",
                        "Country" => "USA",
                        "ZipCode" => "94612",
                    ],
                ],
                "Commodity" => [
                    [
                        "SpecificDescriptions" => [
                            [
                                "Brand" => "Volkswagen",
                                "Model" => "Polo",
                                "SubModel" => "GTI",
                                "SerialNumber" => "4556789542156",
                            ],
                        ],
                        "IdentificationNumber" => "CX-000988",
                        "TariffFraction" => "9609100100",
                        "CustomsQuantity" => "1",
                        "CustomsUnit" => "06",
                        "CustomsUnitValue" => 10.6,
                    ],
                ],
                "OperationType" => "2",
                "RequestCode" => "A1",
                "OriginCertificate" => "true",
                "Incoterm" => "CFR",
                "Subdivision" => 1,
                "ExchangeRateUSD" => 17.906,
                "TotalUSD" => 1,
                "OriginCertificateNumber" => "20001000000300022817",
                "Observations" => "sample string 8",
            ],
        ],
    ];

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));

```
### Donativa

```php

    $params = [
        $params = [
        "CfdiType" => "I",	
        "Date" => "2023-05-05T13:46:00",
        "ExpeditionPlace" => "26015",
        "NameId" => "9",
        "PaymentForm" => "12",
        "PaymentMethod" => "PUE",
        "Complemento"  => [
            "Donation"  => [
                "AuthorizationDate"  => "30/01/2019",
                "AuthorizationNumber"  => "B400-05-08-2014-005",
                "Legend" => "El comprobante es un donativo"
            ]
        ],
        "Items" => [
            [
                "Description" => "Cobija de lana y algodon",
                "IdProduct" => "LNzPKg5ydGCdkPAr8W1v7Q2",
                "ProductCode" => "20102000",
                "IdentificationNumber" => "FP114",
                "Quantity" => "3",
                "Subtotal" => "3000",
                "Total" => "3000",
                "Unit" => "NO APLICA",
                "UnitCode" => "EA",
                "UnitPrice" => "1000",
                "TaxObject" => "01"
            ],
        ],
        "Receiver" => [
            "CfdiUse" => "S01",		
            "Name" => "Abarrotes del centro",
            "Rfc" => "XAXX010101000",
            "TaxZipCode" => "26015",
            "FiscalRegime" => "616"
        ],
    ];

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));
```

### Carta Porte (Tipo Ingreso)

```php

    $facturama = new Facturama\Client('user', 'password');

    $params = [
        'ExpeditionPlace' => '26015',
        'NameId' => 33,
        'CfdiType' => 'I',
        'Currency' => 'MXN',
        'PaymentForm' => '99',
        'PaymentMethod' => 'PPD',
        'Receiver' => [
            'Rfc' => 'XAXX010101000',
            'Name' => 'PUBLICO GENERAL',
            'CfdiUse' => 'S01',
            'FiscalRegime' => '616',
            'TaxZipCode' => '26015'
        ],
        'Items' => [
            [

                'ProductCode' => '78101800',
                'Description' => 'Transporte de carga por carretera',
                'UnitCode' => 'E48',
                'UnitPrice' => 1500,
                'Quantity' => 1,
                'Subtotal' => 1500,
                'TaxObject' =>'02',
                'Taxes' => [
                    [
                        'Name' => 'IVA',
                        'Base' => 1500,
                        'Rate' => 0.16,
                        'Total' => 240,
                        'IsRetention' => false
                    ],
                    [
                        'Name' => 'IVA RET',
                        'Base' => 240,
                        'Rate' => 0.04,
                        'Total' => 9.6,
                        'IsRetention' => true
                    ]
                ],
                'Total' => 1730.4
            ]
                    
        ],
        'Complemento' => [
            'CartaPorte20' => [
                'TranspInternac' => 'No',
                'Ubicaciones' => [
                    [
                        'TipoUbicacion' => 'Origen',
                        'RFCRemitenteDestinatario' => 'EKU9003173C9',
                        'FechaHoraSalidaLlegada' => '25/11/2021',
                        'DistanciaRecorrida' => 1,
                        'Domicilio' => [
                            'Calle' => 'Puebla No.1 ',
                            'CodigoPostal' => '28239',
                            'Colonia' => '0342',
                            'Estado' => 'COL',
                            'Municipio' => '007',
                            'Localidad' => '02',
                            'Pais' => 'MEX'
                        ]
                    ],
                    [
                        'TipoUbicacion' => 'Destino',
                        'RFCRemitenteDestinatario' => 'IVD920810GU2',
                        'FechaHoraSalidaLlegada' => '25/11/2021',
                        'DistanciaRecorrida' => 1,
                        'Domicilio' => [
                            'Calle' => 'Morelos No.1 ',
                            'CodigoPostal' => '28219',
                            'Colonia' => '0575',
                            'Estado' => 'COL',
                            'Municipio' => '007',
                            'Localidad' => '02',
                            'Pais' => 'MEX'
                        ]
                    ]
                ],
                'Mercancias' => [
                    'UnidadPeso' => 'KGM',
                    'Mercancia' => [
                        [
                            'Cantidad' => '1',
                            'BienesTransp' => '10101500',
                            'Descripcion' => 'Animales vivos de granja',
                            'ClaveUnidad' => 'KGM',
                            'PesoEnKg' => '1'
                        ]
                    ],
                    'Autotransporte' => [
                        'PermSCT' => 'TPAF01',
                        'NumPermisoSCT' => '123abc',
                        'Seguros' => [
                            'AseguraRespCivil' => 'Seguros SA',
                            'PolizaRespCivil' => '123123'
                        ],
                        'IdentificacionVehicular' => [
                            'AnioModeloVM' => '1990',
                            'ConfigVehicular' => 'C2R3',
                            'PlacaVM' => 'XXX000'
                        ],
                        'Remolques' => [
                            [
                                'SubTipoRem' => 'CTR001',
                                'Placa' => '21132h'
                            ]
                        ]
                    ]
                ],
                'FiguraTransporte' => [
                    [
                        'TipoFigura' => '01',
                        'RFCFigura' => 'GARH990725QI7',
                        'NombreFigura' => 'Hegar',
                        'NumLicencia' => '000001'
                    ],
                    [
                        'TipoFigura' => '02',
                        'RFCFigura' => 'GARH990725QI7',
                        'NombreFigura' => 'Hegar Jose',
                        'PartesTransporte' => [
                            [
                                'ParteTransporte' => 'PT01'
                            ]                    
                        ],
                        'Domicilio' => [
                            'Calle' => 'Morelos No.1 ',
                            'CodigoPostal' => '28219',
                            'Colonia' => '0575',
                            'Estado' => 'COL',
                            'Municipio' => '007',
                            'Localidad' => '02',
                            'Pais' => 'MEX'
                        ]
                    ]
                ]
            ]
        ]
    ];

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));
```
## Nómina

```php
<?php
    require __DIR__.'/vendor/autoload.php';
    
    $facturama = new Facturama\Client('user', 'password');

    $params = [
        'NameId' => 1,
        'ExpeditionPlace' => '26015',
        'CfdiType' => 'N',
        'PaymentMethod' => 'PUE',
        'Folio' => 100,
        'Receiver' => [
            'Rfc' => 'CACX7605101P8',
            'Name' => 'XOCHILT CASAS CHAVEZ',
            'CfdiUse' => 'CN01',
            'FiscalRegime' => '605',
            'TaxZipCode' => '10740'
        ],
        'Complemento' => [
            'Payroll' => [
                'Type' => 'O',
                'PaymentDate' => '2023-05-10T13:43:59.4011985-06:00',
                'InitialPaymentDate' => '2023-05-10T13:43:59.4011985-06:00',
                'FinalPaymentDate' => '2023-05-10T13:43:59.4011985-06:00',
                'DaysPaid' => 5,
                'Issuer' => [
                    'EmployerRegistration' => 'B5510768108'
                ],
                'Employee' => [
                    'Curp' => 'AAAA110313HCMLNS09',
                    'SocialSecurityNumber' => '1234567890',
                    'StartDateLaborRelations' => '2019-01-15T13:43:59.3952019-06:00',
                    'ContractType' => '01',
                    'RegimeType' => '02',
                    'Unionized' => true,
                    'TypeOfJourney' => '01',
                    'EmployeeNumber' => '012345672ST',
                    'Department' => 'Software and Deployments',
                    'Position' => 'Developer',
                    'PositionRisk' => '1',
                    'FrequencyPayment' => '01',
                    'Bank' => 'SANTANDER',
                    'BankAccount' => '1234567890',
                    'BaseSalary' => 1,
                    'DailySalary' => 1,
                    'FederalEntityKey' => 'SLP'
                ],
                'Perceptions' => [
                    'Details' => [
                        [
                            'PerceptionType' => '001',
                            'Code' => '00500',
                            'Description' => 'Salario Diario',
                            'TaxedAmount' => 4,
                            'ExemptAmount' => 5
                        ]
                    ]
                ],
                'Deductions' => [
                    'Details' => [
                        [
                            'DeduccionType' => '001',
                            'Code' => 'IMSS',
                            'Description' => 'Seguridad Social',
                            'Amount' => 4
                        ],
                        [
                            'DeduccionType' => '002',
                            'Code' => 'ISR',
                            'Description' => 'Impuesto Sobre la Renta',
                            'Amount' => 2
                        ],
                        [
                            'DeduccionType' => '003',
                            'Code' => 'RETIRO',
                            'Description' => 'Aportacion a retiro',
                            'Amount' => 1
                        ]
                    ]
                ],
                'OtherPayments' => [
                    [
                        'OtherPaymentType' => '002',
                        'Code' => '00101',
                        'Description' => 'otro pago',
                        'Amount' => 110,
                        'EmploymentSubsidy' => [
                            'Amount' => 110
                        ]
                    ]
                ]
            ]
        ]
    
    ];

    $result = $facturama->post('3/cfdis', $params);
    printf('<pre>%s<pre>', var_export($result, true));
?>
```
## Cancelar CFDI
Consulta la guía en el siguiente link: https://apisandbox.facturama.mx/guias/api-web/cfdi/cancelacion

Datos en parámetros:
type=(issued | payroll)
motive=(01 | 02 | 03 | 04)

```php

$CfdiId = 'sniJoQdMCaa1c3M_7TLjIQ2';
$params = [
    'type' => 'issued',
    'motive'=>'02',
];

$result = $facturama->delete('Cfdi/'.$CfdiId, $params);
printf('<pre>%s<pre>', var_export($result, true));
```

## Cancelar CFDI  usando UUID de remplazo
Consulta la guía en el siguiente link: https://apisandbox.facturama.mx/guias/api-web/cfdi/cancelacion

Datos en parámetros:

 type=(issued | payroll)
 motive=(01 | 02 | 03 | 04)
 uuidReplacement=(UUID | null)


```php

$CfdiId = 'sniJoQdMCaa1c3M_7TLjIQ2';
$params = [
    'type' => 'issued',
    'motive'=>'01',
    'uuidReplacement'=>'d8e34bab-5bd4-4788-bde2-1428dc469e10'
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


## Filtrar CFDis
```php
$params = [
        'type'=>'issued',
        'folioStart'=>'',
        'folioEnd'=>'',
        'rfc'=>'',
        'dateStart'=>'',
        'dateEnd'=>'',
        'status'=>'all',
        'OrderNumber'=>'',
        'taxEntityName'=>'',
        'idBranch'=>'',
        'serie'=>'',
        'id'=>'',
        'invoiceType'=>'',
        'paymentMethod'=>'',
        'rfcIssuer'=>'',
        'page'=>'0',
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
