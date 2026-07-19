# PATCH — Encuadre Myers para el Informe de Pruebas de Sistema
## Instrucción: insertar este bloque DESPUÉS del resumen ejecutivo (métricas globales)
## y ANTES de la sección de resultados por flujo
 
---
 
## Atributos de calidad evaluados
 
Conforme a la metodología de *Higher-Order Testing* definida por Glenford J. Myers en *The Art of Software Testing* (1979), las pruebas de sistema evalúan la calidad del software mediante atributos específicos del comportamiento del sistema en condiciones reales de uso.
 
El equipo Langosta seleccionó **dos atributos de calidad** para la evaluación de BookStack:
 
| Atributo | Flujos ST que lo validan | Justificación |
|----------|--------------------------|---------------|
| **Seguridad** | ST-02 (gestión de permisos), ST-04 (gestión de usuarios), ST-06 (API con autenticación) | Verifica que el sistema aplica correctamente el control de acceso basado en roles, protege los endpoints de la API mediante tokens y gestiona el ciclo de vida de usuarios sin fugas de privilegios. Complementado por PR [#60](../pull/60) que alcanzó ~98% de cobertura sobre `ApiTokenGuard`, incluyendo token expirado, formato inválido y usuario sin confirmar email. |
| **Usabilidad** | ST-01 (creación de contenido), ST-03 (búsqueda y exportación), ST-05 (revisiones de página) | Verifica que los flujos críticos de usuario son ejecutables de forma completa, predecible y sin errores desde la perspectiva del usuario final. Incluye navegación jerárquica, recuperación de información y trazabilidad de cambios. |
 
> **Nota metodológica:** Los atributos de **Desempeño** y **Confiabilidad** se consideran parcialmente cubiertos por las métricas de tiempo de ejecución documentadas en la sección 4 (tiempo total de suite de sistema: ~46s para 60 casos). Su evaluación exhaustiva queda como trabajo futuro.
 
---