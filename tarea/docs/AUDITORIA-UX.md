# Auditoría UX – Mi Control Financiero

## 1. Objetivo

Evaluar la interfaz de Mi Control Financiero mediante las cinco heurísticas de usabilidad de Nielsen, identificar problemas en la versión original y documentar las mejoras aplicadas para facilitar la experiencia del usuario.

## 2. Auditoría de las cinco heurísticas

| Heurística | Problema encontrado en la versión original | Solución aplicada o propuesta |
|---|---|---|
| Visibilidad del estado del sistema | Al registrar movimientos, la confirmación se muestra mediante ventanas emergentes del navegador. Al agregar fuentes, estas aparecen directamente en la lista sin un mensaje de confirmación. | Se comprobó el mensaje «Movimiento guardado correctamente». Queda pendiente incorporar mensajes visibles para agregar, editar y eliminar fuentes. |
| Coincidencia entre el sistema y el mundo real | La edición de fuentes y movimientos utiliza ventanas `prompt()` con preguntas separadas. | Se identificó la necesidad de utilizar formularios visibles, etiquetas claras y mensajes comprensibles. |
| Control y libertad del usuario | Las eliminaciones requieren confirmación, pero no existe una opción para recuperar los datos después de confirmar. | Se comprobó que el usuario puede cancelar una eliminación antes de ejecutarla. |
| Consistencia y estándares | Los mensajes y controles no mantienen completamente una presentación uniforme. | Se incorporaron variables CSS, colores consistentes, espacios uniformes y estilos comunes para botones y formularios. |
| Prevención de errores | Se podían presentar errores por campos vacíos o importes incorrectos. | Se comprobó que el formulario impide guardar descripciones vacías y montos iguales a cero o negativos. |

## 3. Aplicación de las leyes de diseño

| Ley | Problema identificado | Cambio y justificación |
|---|---|---|
| Ley de Fitts | Los botones de edición y eliminación podían tener un área interactiva reducida. | Se estableció una altura mínima de 44 px para facilitar la selección de los controles. |
| Ley de Hick | Las acciones disponibles en las listas podían dificultar la identificación de la opción deseada. | Se diferencian visualmente las acciones de edición y eliminación mediante colores y botones identificables. |
| Ley de Miller | El formulario de movimientos reúne varios datos que el usuario debe recordar y completar. | Se mantienen etiquetas descriptivas para identificar el tipo, la fuente, la descripción, el monto y la fecha del movimiento. |

## 4. Accesibilidad

Se aplicaron y comprobaron las siguientes mejoras:

- Uso de variables CSS para mantener colores y espaciados consistentes.
- Foco visible al recorrer los controles mediante la tecla Tab.
- Botones con altura mínima de 44 px.
- Etiquetas visibles en los campos del formulario.
- Navegación mediante teclado comprobada.
- Adaptación de la interfaz a pantallas pequeñas.

## 5. Pruebas de prevención de errores y retroalimentación

Se realizaron las siguientes pruebas:

| Prueba | Resultado |
|---|---|
| Registrar un movimiento sin descripción | El navegador impide guardar el formulario. |
| Registrar un movimiento con monto cero | El navegador muestra un mensaje de validación. |
| Registrar un movimiento con monto negativo | El navegador impide guardar el formulario. |
| Cancelar una eliminación | La eliminación se cancela y el registro se conserva. |
| Guardar un movimiento | Aparece el mensaje «Movimiento guardado correctamente». |
| Agregar una fuente de ingreso | La fuente aparece en la lista; queda pendiente incorporar un mensaje de confirmación. |
| Consultar movimientos por mes y año | Se actualizan los ingresos, gastos, saldo y detalle del periodo seleccionado. |
| Navegar mediante teclado | Se comprobó el foco visible utilizando la tecla Tab. |

## 6. Medición con Lighthouse

Se realizaron mediciones de accesibilidad antes y después del rediseño.

| Medición | Puntaje de accesibilidad |
|---|---:|
| Antes del rediseño | 91/100 |
| Después del rediseño | **100/100** |

El resultado final supera el mínimo de 90 puntos solicitado en la actividad.

Lighthouse también recomienda realizar comprobaciones manuales para complementar la evaluación automática.

## 7. Evidencias

### Interfaz original

Insertar captura de la aplicación antes del rediseño.

### Interfaz rediseñada

Insertar captura de Mi Control Financiero con las mejoras visuales y la consulta mensual.

### Pruebas de funcionamiento

Insertar capturas de:
- Validación de descripción vacía.
- Validación de monto cero y negativo.
- Confirmación de eliminación y opción de cancelar.
- Mensaje «Movimiento guardado correctamente».
- Navegación mediante teclado.

### Lighthouse

Insertar las capturas de las mediciones:
- Antes del rediseño: 91/100.
- Después del rediseño: 100/100.

### GitHub y GitHub Pages

Insertar evidencia de:
- Los dos commits con mensajes descriptivos.
- Los cambios publicados mediante `push`.
- La aplicación funcionando desde GitHub Pages.

## 8. Conclusión

La auditoría permitió identificar oportunidades de mejora en la visibilidad del estado del sistema, la consistencia de la interfaz, el control del usuario y la prevención de errores.

Se aplicaron mejoras visuales mediante variables CSS, se reforzó el tamaño de los botones y se comprobó la navegación mediante teclado y la validación de los formularios.

También se incorporó una consulta de movimientos por mes y año que permite revisar los ingresos, gastos, saldo y detalle de cada periodo.

La evaluación de accesibilidad con Lighthouse pasó de 91 a 100 puntos, superando el mínimo solicitado en la actividad.

Estas mejoras contribuyen a que Mi Control Financiero sea más claro, accesible y sencillo de utilizar.