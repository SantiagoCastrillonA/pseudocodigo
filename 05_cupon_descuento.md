# Algoritmo: Aplicar cupón del 50% de descuento

INICIO
  obtener total_compra
  obtener codigo_ingresado

  si (codigo_ingresado = "MITAD_50") entonces:
      descuento = total_compra / 2
      total_con_descuento = total_compra - descuento
      mostrar "¡Cupón válido! Pagas únicamente: $" + total_con_descuento
  si no:
      mostrar "Cupón inválido. Pagas el precio completo: $" + total_compra
FIN