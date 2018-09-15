``` json
/*
*URL: http://www.redabits.com:3000/factura*
*/
{
	"Clave":"50613091811560029470300100001010000001336173667076",
	"NumeroConsecutivo":"00100001010000001336",
	"FechaEmision":"2018-09-13T18:33:49-06:00",
	"CondicionVenta":"01",//Contado: 01, Crédito: 02, Consignación: 03, Apartado: 04, Arrendamiento con opción de compra: 05, Arrendamiento en función financiera: 06
	"MedioPago":"01",//Efectivo: 01, Tarjeta: 02, Cheque: 03, Transferencia – depósito bancario: 04, Recaudado por terceros: 05 
	"Emisor":{
		"Nombre":"JIALIANG FENG",
		"Identificacion":{
			"Tipo":"03",
			"Numero":"115600294703"
		},
		"NombreComercial":"SUPER EL FUTURO",
		"Ubicacion":{
			"Provincia":"4",
			"Canton":"09",
			"Distrito":"01",
			"OtrasSenas":"SAN PABLO DE HEREDIA, 400 M ESTE DE LA MUNISIPALIDAD"
		},
		"Telefono":{
			"CodigoPais":506,
			"NumTelefono":"25603685"
		},
		"CorreoElectronico":"aimeysa40@gmail.com"
	},
	"Receptor":{//opcional
		"Nombre":"JIALIANG FENG",
		"Identificacion":{
			"Tipo":"01",
			"Numero":"114760094"
		}
	},
	"DetalleServicio":[
		{//1 o más ocurrencias
			"LineaDetalle":
			{
				"NumeroLinea":1,
				"Codigo":
				{
					"Tipo":"04",//Código del producto del vendedor: 01, Código del producto del comprador: 02, Código del producto asignado por la industria: 03, Código uso interno: 04, Otros 99
					"Codigo":"730345000020"
				},
				"Cantidad":2,
				"UnidadMedida":"Unid",
				"Detalle":"TE MANZANILLA MONDAISA 275G",
				"PrecioUnitario":663.72,
				"MontoTotal":1327.44,//PrecioUnitario*Cantidad
				"MontoDescuento": 0,//opcional
				"NaturalezaDescuento": "Descuentos",//opcional
				"SubTotal":1327.44,//MontoTotal-MontoDescuento
				"Impuesto":[//opcional
					{
						"Codigo":"01",
						"Tarifa":"13",
						"Monto":172.5672
					}
				],
				"MontoTotalLinea":1500//SubTotal+["Impuesto"]["Monto"]
			}
		},
		{//linea 2 y 3 a modo de ejemplo
			"LineaDetalle":
			{
				"NumeroLinea":2,
				"Codigo":
				{
				"Tipo":"04",
				"Codigo":"086581001070"
				},
				"Cantidad":1,
				"UnidadMedida":"Unid",
				"Detalle":"GALLETA SODA POZUELO 8U",
				"PrecioUnitario":486.73,
				"MontoTotal":486.73,
				"SubTotal":486.73,
				"Impuesto":
				[
					{
					"Codigo":"01",
					"Tarifa":"13",
					"Monto":63.2749
					}
				],
				"MontoTotalLinea":550
			}
		},
		{
			"LineaDetalle":
			{
				"NumeroLinea":3,
				"Codigo":
				{
				"Tipo":"04",
				"Codigo":"722776000175"
				},
				"Cantidad":1,
				"UnidadMedida":"Unid",
				"Detalle":"SPLENDA 25",
				"PrecioUnitario":840.71,
				"MontoTotal":840.71,
				"SubTotal":840.71,
				"Impuesto":
				[
					{
					"Codigo":"01","Tarifa":"13","Monto":109.2923
					}
				],
				"MontoTotalLinea":950
			}
		}
	],
	"ResumenFactura":
	{
	"CodigoMoneda":"",//USD para dolares, CRC para colones. Si es null por defecto es CRC
	"TipoCambio":"",//Obligatorio si "CodigoMoneda" != CRC
	"TotalMercanciasGravadas":2654.88,
	"TotalMercanciasExentas":0,
	"TotalGravado":2654.88,
	"TotalExento":0,
	"TotalVenta":2654.88,
	"TotalDescuentos":0,
	"TotalVentaNeta":2654.88,
	"TotalImpuesto":345.1344,
	"TotalComprobante":3000.0144
	},
	"Normativa"://codigo quemado
	{
	"NumeroResolucion":"DGT-R-48-2016",//codigo quemado
	"FechaResolucion":"20-02-2017 13:22:22"//codigo quemado
	},
	"Otros":null,//Anotaciones al documento, es opcional
	/*
	*para obtener los valores de "usuario", "password", "cert", "pin"
	*es necesario realizar una request a http://api.redabits.com/credentials.php con metodo POST como unico parametro "id" el cual debe contener el numero de cedula del emisor y "entorno" que tiene de valores "prod" para produccion y "prueb" para pruebas
	*response ejemplo: { "usuario":"dimex-115600294703@prod.comprobanteselectronicos.go.cr", "password":"-^K4-}q-]]ojXA(P@bw%",	"cert":"\/opt\/bitnami\/apache2\/htdocs\/llaves_prod\/115600294703.p12", "pin":"1234"}
	*/
	"auth":
	{
	"usuario":"dimex-115600294703@prod.comprobanteselectronicos.go.cr",//se obtiene en http://www.redabits.com/credentials.php
	"password":"-^K4-}q-]]ojXA(P@bw%",//se obtiene en http://www.redabits.com/credentials.php
	"cert":"\/opt\/bitnami\/apache2\/htdocs\/llaves_prod\/115600294703.p12",//se obtiene en http://www.redabits.com/credentials.php
	"pin":"1234",//se obtiene en http://www.redabits.com/credentials.php
	"documents_endpoint":"https:\/\/api.comprobanteselectronicos.go.cr\/recepcion-sandbox\/v1",// en produccion: "https:\/\/api.comprobanteselectronicos.go.cr\/recepcion\/v1",
	"authentication_endpoint": "https:\/\/idp.comprobanteselectronicos.go.cr\/auth\/realms\/rut-stag\/protocol\/openid-connect\/token",//en produccion: "https:\/\/idp.comprobanteselectronicos.go.cr\/auth\/realms\/rut\/protocol\/openid-connect\/token"
	"api_client_id":"api-stag"//en produccion: "api-prod"
	},
	"notify":
	{
	"to":"jdpc91@gmail.com",//correo al que se envia el comprobante
	"from":"reportes@scabcr.com"//header "from" del correo de notificación 
	},
	"papel":"tiquete"//tamaño de la versión grafica del comprobante, "carta" o "tiquete"
}

```