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
SELECT COLUMN_NAME,IS_NULLABLE,DATA_TYPE FROM INFORMATION_SCHEMA.COLUMNS WHERE TABLE_NAME='<nombre de la tabla>'
```

## Tabla: FACTURAS

```
COLUMN_NAME            IS_NULLABLE  DATA_TYPE
---------------------- ----------- -----------
NUM_FACTURA            NO           float
COD_POS                NO           char
TIPO                   NO           char
FECHA                  YES          datetime
MONTO_TOTAL            YES          float
SUBTOTAL               YES          float
IV                     YES          float
VENDEDOR               YES          varchar
CAJERO                 YES          varchar
CLIENTE                YES          varchar
DESCUENTO              YES          float
MONTO_CONTADO          YES          float
MONTO_CHEQUE           YES          float
MONTO_TARJETA          YES          float
MONTO_CREDITO          YES          float
MONTO_NC               YES          float
MONTO_CERTIFICADO      YES          float
COD_TARJ               YES          char
CEDULA                 YES          varchar
CORREO                 YES          varchar
FOLIOMH                YES          varchar
LINK                   YES          varchar
LINK_RESPUESTA         YES          varchar
LINK_PDF               YES          varchar
RESPUESTA_HACIENDA     YES          varchar
RESPUESTA_TRIBUTACION  YES          varchar
OBSERVACIONES          YES          varchar
HILERA                 YES          varchar
TIPO_CEDULA            YES          char
EMAIL                  YES          varchar
EXONERADO              YES          char
MENSAJE_ERROR          YES          varchar

(32 rows affected)
```