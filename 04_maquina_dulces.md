# Algoritmo: Dispensador de chocolates

INICIO
  stock_chocolates = 5

  mientras (stock_chocolates > 0) hacer:
      mostrar "Presiona el botón para recibir un chocolate..."
      obtener confirmacion_usuario
      
      si (confirmacion_usuario == "SI") entonces:
          mostrar "Dispensando 1 chocolate. ¡Disfrútalo!"
      si no:
          mostrar "Operación cancelada."

  mostrar "Máquina vacía. Llamar a reposición."
FIN