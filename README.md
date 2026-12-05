<p align="center"><img src="img/logo.png" alt="Doku Doc Generator" width="420"></p>

<p align="center"><strong>Genera PDF y Word en Salesforce a partir de una plantilla de Word, para cualquier registro.</strong><br>
Gratis y sin servicios externos: tus datos no salen de tu org.</p>

<p align="center">
<a href="https://login.salesforce.com/packaging/installPackage.apexp?p0=04tg7000000pKRJAA2"><strong>Instalar en producción o Developer Edition</strong></a> ·
<a href="https://test.salesforce.com/packaging/installPackage.apexp?p0=04tg7000000pKRJAA2"><strong>Instalar en un sandbox</strong></a>
</p>

![Vista previa de una cotización generada con los datos de una oportunidad](img/vista-previa.png)

## Qué puedes hacer

- **Usar tu propio Word**, con tu logo y tu diseño, o dejar que Doku arme uno con los campos que elijas.
- **Trabajar con cualquier objeto**, estándar o personalizado, con sus campos relacionados y sus listas (por ejemplo, los productos de una
  oportunidad).
- **Ver cómo queda** con un registro real antes de publicar.
- **Generar con un botón** en las páginas que marques, o **automáticamente** cuando se crea un registro o un campo cambia a cierto valor.
- **Guardar cada documento** en los archivos del registro y consultar el historial.

![Paso final del asistente: botón en las páginas y generación automática](img/como-se-genera.png)

## Instalar

Necesitas ser administrador y una edición de Salesforce que permita Apex: Enterprise, Performance, Unlimited o Developer. Doku se usa en
Lightning Experience. Recomendamos probarlo primero en un sandbox.

1. Abre el enlace de instalación de arriba e inicia sesión.
2. Elige **Instalar solo para administradores**. Salesforce avisa que el paquete no se distribuye por su tienda y pide que lo aceptes: es
   normal, porque Doku se instala con un enlace directo y no pasó por la revisión de AgentExchange.
3. En **Setup > Conjuntos de permisos**, asigna:
   - **Doku: administrador de plantillas**, a quien crea y publica plantillas. También necesita ser administrador de Salesforce para
     poner botones y automatizaciones.
   - **Doku: generar documentos**, a quien solo genera. Incluye a quienes modifican registros que generan documentos automáticamente.
4. En el menú de aplicaciones, abre **Doku Doc Generator**.

## Tu primera plantilla

Pulsa **Crear plantilla**. El asistente tiene cuatro pasos:

1. **Objeto:** sobre qué tipo de registro es el documento.
2. **Word:** lo arma Doku con los campos que elijas, o subes el tuyo.
3. **Prueba:** ves el resultado con un registro real. No se guarda nada.
4. **Cómo se genera:** con un botón, automáticamente, o de las dos formas.

El usuario abre un registro, pulsa el botón y obtiene su documento:

![Ventana para generar un documento desde un registro](img/boton.png)

## Qué escribir en el Word

Escribe los datos entre llaves dobles, donde quieras que aparezcan. El buscador de campos de Doku te da cada uno listo para copiar.

| Para mostrar | Escribe |
|---|---|
| Un campo | `{{Name}}` |
| Un campo relacionado | `{{Account.Name}}` |
| Un monto | `{{Amount\|moneda}}` |
| Un monto en letras | `{{Amount\|letras}}` |
| Un número con dos decimales | `{{Quantity\|numero:2}}` |
| Una fecha | `{{CloseDate\|fecha:dd/MM/yyyy}}` o `{{CloseDate\|fecha:larga}}` |
| La fecha de hoy | `{{@hoy\|fecha:larga}}` |
| Todo en mayúsculas o minúsculas | `{{Name\|mayus}}`, `{{Name\|minus}}` |
| Algo solo si un campo tiene valor | `{{#if Phone}}Teléfono: {{Phone}}{{/if}}` |
| Algo solo si un campo está vacío | `{{#unless Phone}}Sin teléfono{{/unless}}` |
| Una lista | `{{#Contacts}}{{@index}}. {{LastName}}{{/Contacts}}` |

Para repetir la fila de una tabla, abre la lista en la primera celda (`{{#OpportunityLineItems}}`) y ciérrala en la última
(`{{/OpportunityLineItems}}`).

## Qué tener en cuenta

- Cada lista admite hasta 2.000 registros. No se pueden poner listas dentro de otras listas.
- Las condiciones comprueban si un campo tiene valor; no comparan valores.
- El Word generado conserva todo tu diseño. El PDF usa tres familias de fuentes y no admite columnas, notas al pie ni formas dibujadas.
  Revísalo en la vista previa.
- Las fechas con hora se muestran sin la hora, y el texto enriquecido, sin formato.
- Cuando pones el botón en una página que usa los botones predeterminados de Salesforce, Doku conserva los que ya se ven y agrega el suyo.
  Desde ese momento la lista queda fija: si Salesforce suma botones nuevos, los agregas tú desde Setup.

## Privacidad y permisos

- Doku funciona por completo dentro de tu org. No envía registros, plantillas ni documentos a ningún otro lugar.
- Cada usuario solo puede usar los registros y campos que ya puede ver en Salesforce.
- Para poner el botón y crear las automatizaciones, Doku modifica diseños de página y crea Flows en tu org con los permisos del
  administrador que está usando el asistente, y solo cuando lo pide. Los Flows se llaman "Documento: …" y puedes verlos en Setup.

## Desinstalar

Salesforce no permite desinstalar mientras algo use Doku. Sigue este orden:

1. En Doku, elimina las plantillas. Eso quita los botones de las páginas y apaga las automatizaciones.
2. En **Setup > Flows**, borra los que empiezan con "Documento:".
3. En **Setup > Gestor de objetos**, entra a cada objeto donde pusiste el botón y borra la acción en **Botones, vínculos y acciones**. Se
   llama **Generar documento**, salvo que le hayas cambiado el texto.
4. Si arrastraste el componente "Doku: generar documento" a alguna página Lightning, quítalo.
5. Quita a los usuarios los dos conjuntos de permisos de Doku.
6. En **Setup > Paquetes instalados**, desinstala Doku Doc Generator.

Los documentos ya generados quedan en los archivos de cada registro.

## Soporte

Escribe a **[soporte@softwarepaye.com.ar](mailto:soporte@softwarepaye.com.ar)** y cuéntanos:

- qué querías hacer y qué pasó, con el mensaje de error completo;
- la versión de Doku (está en **Setup > Paquetes instalados**) y la edición de Salesforce;
- una captura de pantalla, si ayuda. Tapa los datos de tus clientes antes de enviarla.

## Autor y términos

Doku Doc Generator es una obra de Claudio Moulin, [www.softwarepaye.com.ar](https://www.softwarepaye.com.ar). Todos los derechos
reservados. Usarlo es gratis; no está permitido copiarlo ni revenderlo. Lee los [términos de uso](TERMINOS.md).

Doku es un producto independiente, no afiliado a Salesforce, Inc.
