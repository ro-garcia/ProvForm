# ProvForm: entrega a producción

Este documento acompaña el paquete fuente de los formularios de alta de proveedores, clientes y Caja Chica. El ZIP contiene el código, las plantillas Word y el manual de usuario. No contiene la conexión local de Power Automate.

## Incluido

- `index.html`: aplicación web de los tres formularios.
- `assets/csc-logo.png`: logotipo utilizado por la interfaz.
- `config.example.js`: ejemplo de configuración, con marcador de posición.
- `plantillas_power_automate/`: plantillas Word de proveedor, cliente y Caja Chica.
- `power-automate-flow.md`: referencia de integración para Power Automate.
- `power-automate-sample-payload.json` y `power-automate-caja-chica-sample-payload.json`: ejemplos del cuerpo recibido.
- `guia_tecnica_para_guia_usuario.md`: referencia para mantener la guía de usuario.
- `tools/build_word_templates.py`: generador de las plantillas Word.
- `Entregables/Manual de usuario - Formularios CSC Finanzas.pptx`: guía para las personas usuarias.

## Pendientes antes del despliegue

1. Definir el alojamiento institucional con HTTPS y su URL final.
2. Proveer el endpoint del flujo de producción y decidir con TI cómo se protegerá. El formulario es una aplicación estática que realiza la llamada desde el navegador; cualquier URL configurada en el cliente queda visible para las personas que cargan la página. No usar la URL firmada de pruebas como mecanismo de protección en un sitio público.
3. Actualizar el esquema del trigger HTTP para los datos bancarios extranjeros nuevos y los archivos enviados como arreglo con `campo`, `name`, `size`, `type` y `contentBase64`.
4. Actualizar los controles y el mapeo de las plantillas Word para incluir Banco Intermediario, Banco Beneficiario y Beneficiario Final.
5. Configurar una rama de Caja Chica antes de aprobación para generar la plantilla y enviarla por correo directamente; definir su destinatario.
6. Revisar conexiones de SharePoint/OneDrive, aprobadores por empresa, destinatarios finales y permisos del flujo en el entorno de producción.
7. Probar en el entorno de producción las tres rutas: proveedor y cliente con aprobaciones, y Caja Chica con envío directo.

## Publicación de los archivos

- Hospedar `index.html`, `assets/` y el archivo de configuración aprobado en la raíz del sitio.
- Mantener la estructura de carpetas para que el logotipo y las plantillas sigan disponibles.
- Crear la configuración de producción a partir de `config.example.js` usando el mecanismo aprobado por TI. El valor de pruebas no se incluye en el ZIP.
- Confirmar que el trigger HTTP acepte solicitudes desde el dominio final y que su autenticación sea adecuada para el público del sitio.

Este ZIP es un paquete de traspaso fuente; no activa el flujo, no publica el sitio ni configura el endpoint de producción.
