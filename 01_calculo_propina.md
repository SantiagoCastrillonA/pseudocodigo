# Algoritmo: Cálculo de propina en restaurante

INICIO
  obtener total_cuenta
  obtener porcentaje_propina
  
  si (total_cuenta > 0) entonces:
      monto_propina = total_cuenta * (porcentaje_propina / 100)
      total_a_pagar = total_cuenta + monto_propina
      
      mostrar "Subtotal: $" + total_cuenta
      mostrar "Propina: $" + monto_propina
      mostrar "Total final a pagar: $" + total_a_pagar
  si no:
      mostrar "Error: El monto de la cuenta no puede ser $0 o negativo."
FIN