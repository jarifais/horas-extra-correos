# Horas extra · Correos

Aplicación web independiente para registrar, planificar y estimar la remuneración de las horas extraordinarias del personal de Correos a jornada completa.

## Ejecutar

No necesita dependencias ni servidor de aplicaciones. Descarga el repositorio y abre `index.html` en un navegador moderno. Para usarlo desde el teléfono, activa GitHub Pages en Settings → Pages → Deploy from a branch → main → / (root) → Save. La dirección esperada es https://jarifais.github.io/horas-extra-correos/ (no estará operativa hasta que se publique).

## Funciones

- Calendario mensual con días laborables, sábados, festivos y vísperas especiales.
- Registro de horas y minutos; separación de medianoche y nocturnidad laborable; categoría manual para excepciones.
- Estados de planificación, realización y cobro; histórico mensual y mes de pago editable.
- Cómputo anual de horas realizadas y planificadas, con alerta del límite configurable (80 h por defecto).
- Planificador que minimiza las jornadas, respetando mínimos y máximos diarios y fechas obligatorias.
- Gratificaciones y módulos especiales registrados de manera independiente, sin acumulación automática.
- Previsión de nómina a partir de salario y paga extraordinaria netos, retención y otras deducciones introducidas por el usuario.
- Datos locales, copia JSON restaurable e impresión desde el navegador.

## Prueba del planificador

Seleccionar 02/12/2026 a 31/12/2026, 71 horas, mínimo 4, máximo 5.
Sin fechas obligatorias hay 17 fechas elegibles y el resultado ocupa 15: 11 jornadas de 5 h y 4 de 4 h.
Si se añaden 2026-12-05, 2026-12-24 y 2026-12-31, hay 20 fechas elegibles y el resultado conserva las tres obligatorias. Para probar ambos planes, no guardarlos simultáneamente.

## Datos iniciales y fuentes

Tarifas de 2026 en euros brutos: laboral 13,85; nocturna 16,03; sábado 16,99; domingo/festivo 22,64. Módulos especiales 98,20 por día y gratificación de Navidad 117,48. Deben verificarse y actualizarse según el ejercicio. Los importes registrados conservan el precio histórico aplicado.

- [CSIF: horas extra, 17/11/2026](https://www.csif.es/es/noticia/portada/nacionalentidadespublicasestatales/articulo/100212)
- [CSIF: campaña de Navidad, 24/11/2026](https://www.csif.es/gl/noticia/portada/nacionalentidadespublicasestatales/articulo/100705)
- [Estatuto de los Trabajadores, artículo 35](https://www.boe.es/buscar/act.php?id=BOE-A-2015-11430)
- [III Convenio colectivo de Correos](https://www.boe.es/eli/es/res/2011/06/10/%286%29)
- [Festivos de Murcia capital](https://sede.murcia.es/calendario-dias-inhabiles)

## Limitaciones de la versión inicial

- Calendario precargado únicamente para Murcia capital, 2026; los demás municipios y ejercicios necesitan configurar sus festivos.
- Las horas extraordinarias se imputan inicialmente al mes de nómina siguiente; el usuario puede corregirlo.
- No se garantiza la compatibilidad de pluses ni módulos. El criterio automático de nocturnidad de fin de semana y las excepciones electorales requieren contrastar instrucciones aplicables.
- El límite anual es un aviso y no una certificación legal. No verifica descansos, jornada ordinaria, autorización de la empresa ni casos individuales de jornada parcial.
- Los cálculos de nómina son estimativos y no sustituyen bases de cotización, tablas fiscales o nóminas oficiales.
- No hay cuentas, sincronización en la nube ni datos personales de ejemplo. Las entradas se conservan en el almacenamiento local de cada navegador, que puede borrarse. Exportar copias periódicamente.
- Versión inicial: pendiente de pruebas integrales en navegadores y dispositivos móviles.

Proyecto independiente; no afiliado oficialmente a Correos.
