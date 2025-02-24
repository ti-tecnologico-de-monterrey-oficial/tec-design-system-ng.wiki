## Inputs
* Ahora `data` no necesita esta pre-refinado `{ all, new, seen }`, la nueva versión solo admite el listado de alertas y automáticamente se clasifican `IBmbDataAlert[]` y se cambio el tipo de dato de `IBmbNotificationCard` a `IBmbDataAlert[]`, esto para brindar mayor control a la hora de mostrar la alerta.
* Se elimino la entrada de `hideExpandBtn`.
* Se agrego un listado alternativo como anuncios `IBmbDataAlert`

## Outputs
* Se agrego un evento llamado `alertEvent` para notificar que alerta se esta seleccionando.

