## 1. Ejercicio 1 · Dependencias

Tras instalar únicamente la aplicación de **Facturación** (`account`) en Odoo 19.0, el sistema instala automáticamente las siguientes dependencias dentro de la categoría **Facturación**:

* **Facturación** (`account`) - Módulo principal de facturación y contabilidad base.
* **Add Partner GLN** (`account_add_gln`) - Gestión del número de localización global (GLN) en contactos.
* **Características proxy para factura electrónica** (`account_edi_proxy_client`) - Cliente proxy para intercambio electrónico de documentos.
* **Importar o exportar facturas electrónicas** (`account_edi_ubl_cii`) - Soporte para formatos de factura electrónica estándar (UBL/CII).
* **Pago - Cuenta** (`account_payment`) - Integración de pagos en línea con facturas y asientos contables.
* **Peppol** (`account_peppol`) - Conexión con la red europea de facturación electrónica Peppol.
* **Peppol Business Response** (`account_peppol_advanced_fields`) - Gestión de respuestas comerciales en red Peppol.
* **Contabilidad analítica** (`analytic`) - Control de costes e ingresos por centros o proyectos.
* **Cuentas bancarias IBAN** (`base_iban`) - Validación y formato de cuentas bancarias internacionales.
* **Validación de NIF** (`base_vat`) - Comprobación automática de números de identificación fiscal (NIF/VAT).

![img.png](Imagenes/img.png)

![img_1.png](Imagenes/img_1.png)

## 4.5 Mostrar las funciones contables

La guia usa una version un pelin diferente por tanto hay que buscar en el apartado de
permisos extra la casilla que sale en la imagen

![img_2.png](Imagenes/img_2.png)


## Importaciones 


Esta es el apartado de Etiquetas de Contacto, bastante simple
debido a que solo hay 2 columnas

![img_3.png](Imagenes/img_3.png)

Aqui tuve un pequeño problema y es que cuando hacia la importacion ponia "Autonomo, Mayotista",
lo que pasaba es que ese espacio me estaba generando un error


![img_4.png](Imagenes/img_4.png)

Con el apartado de personas de contacto no tuve ningun problema, ya que es bastante parecido al apartado anterior!

[img.png](Imagenes/img_6.png)

![img_5.png](Imagenes/img_5.png)

La importacion el producto bastabte simple lo unico a tener en cuenta 
es que el id de la categoria para los servicios es 705000 cuando en productos es solo 700000


![img6.png](Imagenes/img_6.png)

Exportacion del iva

![img_7.png](Imagenes/img_7.png)


### Confirmacion de Productos


![img_8.png](Imagenes/img_8.png)![img_9.png](Imagenes/img_9.png)![img_10.png](Imagenes/img_10.png)


### Ajustes a mano

Para pasar el sv-001 por horas hay que ir a la configuracion de inventario
y activar las unidades de medida, una vez hecho seria algo asi

![img_11.png](Imagenes/img_11.png)

Crear la composicion de packs 

![img_12.png](Imagenes/img_12.png)

Posiciones fiscales

ferretería O Castro
![img_13.png](Imagenes/img_13.png)

Tecnologias do Minho
![img_14.png](Imagenes/img_14.png)

## Facturas emitidas

![img_15.png](Imagenes/img_15.png)

### En PDF y con recargo de equivalencia

![img_18.png](Imagenes/img_18.png)

![img_24.png](Imagenes/img_24.png)

## Facturas recibida

![img_17.png](Imagenes/img_17.png)

### Con retencion

![img_16.png](Imagenes/img_16.png)



## Verificación y cuadre de datos

| Modelo | Filas en la hoja | Registros en Odoo | Diferencia y causa |
| :--- | :---: | :---: | :--- |
| **Clientes** | 8 | 8 | `0` — Para ver todos los clientes tenia que filtrar por la etiqueta cliente |
| **Proveedores** | 5 | 5 | `0` — Todos importados correctamente. |
| **Personas de contacto** | 12 | 12 | `0` — Todas importadas . |
| **Productos** | 14 | 14 | `0` — Todos creados . |
| **Facturas emitidas** | 6 | 6 | `0` — Numeradas de `F2026-0101` a `F2026-0106`. |
| **Facturas recibidas** | 5 | 5 | `0` — Todas registradas con su referencia e IRPF. |

### Comprobación de tres contactos al azar

* **Ferretería O Castro (`C005`):** Correo (`ocastro@correo.example`), teléfono (`+34 986 555 205`) y posición fiscal (*Recargo de Equivalencia*) correctos.
* **Tecnologias do Minho Lda. (`C006`):** Correo (`geral@minho.example`), teléfono (`+351 258 555 206`) y posición fiscal (*Intracomunitaria*) correctos.
* **Infodistribución Galicia S.A. (`P001`):** Correo (`pedidos@infodist.example`) y teléfono (`+34 981 555 301`) correctos.


## Instalacion de un modulo
### Proyectos

Las limitaciones de Enterprise son la vista Gantt con dependencias,
Planificación visual de turnos, Servicio de campo con firma en movilidad,
app móvil nativa ni informes avanzados de rentabilidad.

![img_19.png](Imagenes/img_19.png)

Una vez activado el conteo de horas creamos el proyecto 
![img_20.png](Imagenes/img_20.png)

Y en ajustes, marcamos facturable y que se cuenten las horas

![img_21.png](Imagenes/img_21.png)

Despues creamos las tareas por hacer, asignamos quien las va ha hacer y ya se podria trabajar perfectamente

![img_22.png](Imagenes/img_22.png)


## Back up

Para hacer el back up es algo tan simple como ir a real y darle a back up formato zip y incluir el filestore

![img.png](Imagenes/img_23.png)

## Declaracion de ia

Se ha usado Gemini para la correcion de errores y tambien se ha usado para que me explicase mas en detalle algun punto que no entendi bien o no sabia como hacerlo

## ERRORES 



| Fecha | Problema / Incidencia | Causa y solución aplicada |
| :--- | :--- | :--- |
| 07/12/2026 | **Error al importar etiquetas en clientes** (`"Autonomo, Mayotista"`). | El espacio en blanco después de la coma hacía que Odoo no reconociera la etiqueta existente e intentara buscarla con un espacio inicial. Se eliminó el espacio (`"Autonomo,Mayorista"`) y se corrigió la errata antes de reimportar. |
| 07/12/2026 | **Cuenta contable incorrecta en productos de servicio** (`SV-001`, `SV-002`). | Al importar el catálogo, todos los artículos apuntaban por defecto a la cuenta de ventas de mercaderías (`700000`). Se asignó manualmente/por importación la cuenta `705000` (*Prestaciones de servicios*) a los servicios. |
| 09/12/2026 | **Menos clientes en el recuento de clientes tras la importación.** | En la vista general de *Contactos* aparecían mezcladas empresas, autónomos, personas de contacto y contactos del sistema. Se aplicó el filtro por etiqueta **Cliente** para verificar los 8 registros exactos. |