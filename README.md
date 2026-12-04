Nómina Quincenal

Estudiante: Ruben Dario Familia Febles
Matrícula: 2026-1510

Descripción

Aplicación en C# con Windows Forms que calcula el pago quincenal de empleados, los registra en una lista y muestra un resumen con los totales de la nómina.

Entrada, proceso y salida

Entrada: nombre, tipo de contrato (Fijo o Temporal), cargo (Auxiliar, Técnico, Supervisor o Gerente), horas trabajadas (entero de 1 a 120) e incentivo de transporte (sí o no).

Proceso:

Salario regular = horas (hasta 88) × tarifa por hora.
Horas extra (más de 88) = horas extra × tarifa × 1.35.
Incentivo de transporte: RD$ 1,500 si está marcado.
Bruto = regular + extra + incentivo.
Deducciones (solo contrato Fijo): AFP 2.87 % + SFS 3.04 % sobre (regular + extra). Contrato Temporal: sin deducciones.
Neto = bruto − deducciones.

Salida: línea del empleado con su neto en la lista y, al mostrar el resumen, cantidad de empleados, total bruto, total deducciones y total neto (RD$ con dos decimales).

