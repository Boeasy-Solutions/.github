# Guía de contribución y CI

Convenciones comunes para cambios revisables y validación reproducible. Cada
repositorio conserva su política, pruebas y configuración de protección.

Este repositorio debe ser **público** para que GitHub aplique su plantilla de PR
como predeterminada en los repositorios sin plantilla propia. Una plantilla local
tiene prioridad. Mantener aquí solo contenido genérico apto para publicación.
[Documentación de GitHub](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file).

## Ramas, PR y checks

- Partir de la rama principal actualizada y usar una rama por tarea.
- Explicar en la PR el problema, el resultado, la validación y el riesgo.
- Actualizar la documentación afectada en el mismo cambio.
- Integrar solo con los checks obligatorios correctos y la revisión aplicable.
- Cada repositorio define sus checks estables y los exige mediante protección de
  ramas. Esta guía y la plantilla no configuran protecciones ni permisos.
- Al cambiar el SHA o la base de una PR, repetir la validación y revisar el cambio
  final. Evitar filtros de rutas que dejen un check obligatorio pendiente.

## Secretos y dependencias

- Nunca guardar valores de secretos en código, documentación, pruebas o registros.
  Usar GitHub Secrets para trabajos que los necesiten y el Keychain local cuando
  proceda; conceder solo el alcance necesario y no imprimir los valores.
- Las pruebas usan datos sintéticos y no dependen de credenciales reales.
- Configurar Dependabot semanal para las dependencias utilizadas, incluidas las
  acciones. Revisar sus PR; no aprobar actualizaciones automáticamente.
- Fijar acciones y workflows externos a SHA completos revisados. Mantener
  `permissions: contents: read` por defecto y justificar cualquier ampliación.

## Workflow Python reutilizable

[python-unittest.yml](.github/workflows/python-unittest.yml) se invoca en un job
mediante `uses`, con una referencia al SHA completo publicado y revisado.
No llama a otros repositorios ni despliega. No solicita secretos.

| Input | Tipo | Valor predeterminado | Función |
|---|---|---|---|
| `python-version` | string | `3.11` | Versión del intérprete. |
| `requirements-file` | string | vacío | Fichero de dependencias de prueba versionado en el consumidor; si se omite, no se instala ninguna. |

Ejecuta en `ubuntu-24.04`: checkout del consumidor, preparación de Python,
instalación opcional de requisitos, comprobación del diff y
`python -I -B scripts/run_tests.py`. El consumidor debe aportar ese ejecutor y sus
pruebas; las validaciones específicas permanecen en su repositorio. Si no existe
el ejecutor o falla una dependencia declarada, el workflow falla.

No consumir una referencia hasta que el repositorio y ese commit estén publicados
y accesibles. El consumidor conserva sus eventos de PR/push y un check final de
nombre estable si necesita recoger el resultado de varios jobs. Ese check solo
puede dar éxito si todos sus trabajos requeridos terminan correctamente; fallo,
cancelación u omisión no equivalen a éxito. Confirmar el nombre efectivo en GitHub
antes de exigirlo como gate.
[Reutilización de workflows](https://docs.github.com/en/actions/how-tos/reuse-automations/reuse-workflows).

## Integrar y desplegar

Integrar incorpora un cambio revisado a la rama principal. Desplegar es una
operación separada, con la autorización, revisión del SHA y comprobaciones que
defina cada repositorio. Una CI verde no autoriza despliegues.

## Checklist de un repositorio nuevo

- [ ] Rama principal, propietario y política de revisión definidos.
- [ ] PR obligatoria y checks estables configurados y probados con casos válidos y rotos.
- [ ] Pruebas reproducibles, requisitos fijados y datos sintéticos.
- [ ] Acciones a SHA, token de lectura y Dependabot semanal.
- [ ] Plantilla de PR heredada o una propia justificada.
- [ ] Documentación de contribución, recuperación y despliegue separado.
- [ ] Consumo de CI y presupuesto revisados antes de ampliar su uso.
