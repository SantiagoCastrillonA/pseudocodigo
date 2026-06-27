# Algoritmo: Autenticación de PIN - Cajero Automático

INICIO
  pin_secreto = 4321
  intentos = 0
  acceso_concedido = FALSO

  mientras (intentos < 3 Y acceso_concedido == FALSO) hacer:
      obtener pin_ingresado
      intentos = intentos + 1

      si (pin_ingresado == pin_secreto) entonces:
          acceso_concedido = VERDADERO
          mostrar "PIN correcto. Bienvenido a tu cuenta."
      si no:
          intentos_restantes = 3 - intentos
          mostrar "PIN incorrecto. Te quedan " + intentos_restantes + " intentos."

  si (acceso_concedido == FALSO) entonces:
      mostrar "Tarjeta retenida por seguridad. Superaste el límite."
FIN