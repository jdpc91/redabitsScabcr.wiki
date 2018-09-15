Lista de Tablas dentro de la base de datos:

```
TABLE_NAME                                                                                                                      
------------------------
COMPRAS
Configuracion
CTASXCOBRAR
CTASXPAGAR
DEPARTAMENTO
DETALLE_COMPRAS
FACTURAS
GENERALES
HISTORICO_MOV
IMPRESORAS
INGRESOSEGRESOS
MONEDAS
PARAMETROS
PARCIAL_MONEDA
POS
PROCESOS
PROCESOS_USUARIO
PROD_BODEGA
PRODUCTOS
PROVEEDORES
TARJETA
TRANSAC_CC
TRANSAC_CP
TRANSAC_INV
TRANSAC_POS
USUARIO
VENDEDORES
DESCUENTOS_PRODUCTOS
ATRIBUTOS
CARACTERISTICAS
DETALLE_PROFORMA
TIPOS_CLIENTES
ARQUEOS
BODEGAS
CLIENTES

(35 rows affected)
```

# Esquemas de tablas (de interes?)

Este dato se puede averiguar con el siguiente query:

```
USE <nombre de la base de datos>
GO
SELECT COLUMN_NAME,IS_NULLABLE,DATA_TYPE,CHARACTER_MAXIMUM_LENGTH FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME='<nombre de la tabla>'
```

## Tabla: FACTURAS

```
Changed database context to 'TESTING'.
COLUMN_NAME            IS_NULLABLE  DATA_TYPE  CHARACTER_MAXIMUM_LENGTH
---------------------- ------------ ---------- ------------------------
NUM_FACTURA            NO           float      NULL
COD_POS                NO           char       8
TIPO                   NO           char       11
FECHA                  YES          datetime   NULL
MONTO_TOTAL            YES          float      NULL
SUBTOTAL               YES          float      NULL
IV                     YES          float      NULL
VENDEDOR               YES          varchar    50
CAJERO                 YES          varchar    50
CLIENTE                YES          varchar    50
DESCUENTO              YES          float      NULL
MONTO_CONTADO          YES          float      NULL
MONTO_CHEQUE           YES          float      NULL
MONTO_TARJETA          YES          float      NULL
MONTO_CREDITO          YES          float      NULL
MONTO_NC               YES          float      NULL
MONTO_CERTIFICADO      YES          float      NULL
COD_TARJ               YES          char       6
CEDULA                 YES          varchar    20
CORREO                 YES          varchar    100
FOLIOMH                YES          varchar    250
LINK                   YES          varchar    500
LINK_RESPUESTA         YES          varchar    500
LINK_PDF               YES          varchar    500
RESPUESTA_HACIENDA     YES          varchar    1000
RESPUESTA_TRIBUTACION  YES          varchar    1000
OBSERVACIONES          YES          varchar    100
HILERA                 YES          varchar    2000
TIPO_CEDULA            YES          char       2
EMAIL                  YES          varchar    30
EXONERADO              YES          char       2
MENSAJE_ERROR          YES          varchar    -1

(32 rows affected)
```