Welcome to the sc202210u1e1-IsabelaHernandez wiki!

## PARCIAL
### SUSTENTACIÓN - CODIGO ALTO NIVEL 

```
int pixelInicial = 16384
int pixelFinal = 24575
int posicionfinal =24576

while (true)
{
  pixelActual = pixelInicial

  if (RAM[posicionfinal] == input(F)) //70
  {
		while (pixelActual <= pixelFinal)
		{
			RAM[pixelActual] = -1; //Pintar
			pixelActual++;
		}
  }

  else (RAM[posicionFinal]== input(c)) //64
  {
		while (pixelActual <= pixelFinal)
		{
			RAM[pixelActual] = 0; //DEspintar
			pixelActual++;
		}		
  }
```

### SUSTENTACIÓN - EXPLICACIÓN ALTO NIVEL/ENSAMBLADOR 
![](https://i.imgur.com/H9EB29ch.jpg)
