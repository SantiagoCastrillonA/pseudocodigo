# Algoritmo: Cobro de envío en tienda de ropa

INICIO
  obtener precio_producto
  obtener cantidad
  costo_envio = 12000

  subtotal = precio_producto * cantidad

  mostrar "Tu total a pagar es: $" + subtotal

  si (subtotal < 80000) entonces:
      subtotal = subtotal + costo_envio
      mostrar "Se sumaron $12000 de envío por compra menor a $80.000."
  si no:
      mostrar "¡Aplica envío gratis!"
FIN