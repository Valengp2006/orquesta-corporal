# Orquesta Corporal

Dirige el *Himno a la alegría* con tu cuerpo. La cámara detecta tu postura y tus gestos controlan una orquesta en el navegador.

## Cómo se dirige

| Gesto | Efecto |
| --- | --- |
| Golpe suave con la mano derecha | Marca el pulso y el tempo |
| Señalar con la mano izquierda | Hace entrar una sección |
| Agacharte o estirarte | Baja o sube el volumen |
| Cruzar los brazos en X | Corte final |

Necesitas cámara y sonido. Haz clic o presiona espacio para empezar. `F` activa la pantalla completa.

### Teclado (para pruebas)

`espacio` pulso · `1` `2` `3` secciones · `↓` `↑` volumen · `C` corte · `S` saltar calibración o tutorial · `R` recalibrar · `D` depuración

## Ejecutar en local

La cámara solo funciona en `https://` o en `localhost`, así que abre el proyecto con un servidor:

```bash
python3 -m http.server 8000
```

Luego entra a <http://localhost:8000>.

## Tecnologías

- [p5.js](https://p5js.org/) para el dibujo
- [ml5.js](https://ml5js.org/) (MoveNet) para la detección de poses
- [Tone.js](https://tonejs.github.io/) para el audio
- [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) para las muestras de los instrumentos

Versión original en el [editor de p5.js](https://editor.p5js.org/Valengp2006/sketches/GMBJ7kILg).
