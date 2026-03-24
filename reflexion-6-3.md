Un clonflicto de merge es cuando dos se suben a la vez y git no puede combinar cambios automaticos ya que las dos versiones modifican la misma parde de un documento o archivo de forma incompatible.
Esto suele pasar cuando varias personas editan las mismas lineas en ramas distintas.

<<<<<<< HEAD → Indica el inicio del bloque con los cambios de tu rama actual (la que tienes activa).
======= → Separa los cambios de tu rama de los de la otra rama.
>>>>>>>
nombre-de-la-rama → Marca el final del conflicto y muestra los cambios provenientes de la otra rama que estás intentando fusionar.

-Hacer commits pequeños y frecuentes para evitar grandes diferencias acumuladas.
-Actualizar (merge o rebase) tu rama con frecuencia para mantenerla al día.
-Coordinarse con el equipo cuando varias personas trabajan en los mismos archivos.
-Dividir el trabajo en partes claras para que no se solapen cambios.
-Revisar los cambios antes de hacer merge para detectar posibles conflictos a tiempo.
