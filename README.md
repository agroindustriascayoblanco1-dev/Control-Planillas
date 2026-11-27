# Control-Planillas

Aplicación estática para auditar la planilla quincenal generada por el sistema de nómina existente de Agroindustrias Cayo Blanco. No sustituye ni modifica ese sistema.

## Publicación
GitHub Pages publica el archivo index.html desde la rama main. En Settings → Pages selecciona GitHub Actions.

## Alcance inicial
- Calendario quincenal configurable: rangos de semana 1 y 2 y sus domingos.
- Registro de feriados.
- Importación del reporte biométrico Excel. Solo se lee HORA BIO; HORA APP se ignora.
- Cálculo preliminar de días perdidos, domingos y días base pagables.
- Comparación de días por código de colaborador con la planilla final.
- Exportación de resultados a Excel.

## Privacidad
Los archivos Excel se procesan localmente en el navegador y no se suben al repositorio. Calendario, feriados e historial se guardan en localStorage del navegador y dispositivo actual.

## Reglas preliminares
- X y hora de entrada igual a hora de salida: día perdido.
- Permiso sin sueldo: día no pagado.
- Permiso con sueldo, vacaciones gozadas e incapacidad: se reconocen como conceptos pagados.
- Semana 1: se descuenta el domingo si hay al menos una ausencia.
- Semana 2: se descuenta el domingo si hay dos o más ausencias.
- Feriado trabajado: se muestra un día adicional equivalente.
- Celdas vacías o estados no reconocidos: quedan para revisión y no se descuentan automáticamente.

Esta es una primera versión de pruebas. Antes de usarla para aprobar pagos, validar con varias quincenas históricas y confirmar especialmente los permisos, séptimos, feriados y fórmulas monetarias.
