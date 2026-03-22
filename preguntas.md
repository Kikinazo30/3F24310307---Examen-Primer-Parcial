 1. ¿Qué tipo de relación existe entre "Vehículo" y "Camioneta"?

La relación es de herencia. 

 2. ¿Cómo se representa la restricción de que un cliente solo puede alquilar un máximo de tres vehículos?

Se representa mediante la multiplicidad en la relación entre Cliente y Alquiler indicando 0..3 del lado de Alquiler. Adicionalmente esta regla debe validarse en la lógica del método registrarAlquiler() dentro de GestionRegistros verificando que el cliente no tenga ya tres alquileres activos antes de crear uno nuevo.

 3. ¿Qué modificadores de acceso serían adecuados para los atributos de cada clase?

Los atributos deben ser privados para aplicar el principio de encapsulamiento evitando el acceso o modificación directa desde fuera de la clase.
