# Evidencias Proyecto parte 1

## Evidencia del ejercicio 1



![Evidencia ejercicio1](https://github.com/user-attachments/assets/145e8e02-874d-4e81-95ed-3683afa05237)


## Evidencia del ejercicio 2


***

### evidencias:
<img width="833" height="714" alt="image" src="https://github.com/user-attachments/assets/ce38fe98-8b58-451f-a782-8f5f95de4264" />
<img width="864" height="720" alt="image" src="https://github.com/user-attachments/assets/85bd436a-aa5c-46cc-a82f-f242bc735a49" />
<img width="861" height="729" alt="image" src="https://github.com/user-attachments/assets/0ba81ce7-55ec-4417-bf70-9ceef12fcfaa" />

***

## ejercicio 3

### codigo:
`
import kareltherobot.*;
import java.awt.Color;


public class MiPrimerRobot implements Directions{
    public static void main(String [] args){
        // Usamos el archivo que creamos del mundo
        World.readWorld("Mundo.kwld");World.setVisible(true);
        // Coloca el robot en la posición inicial del mundo (1,1),
        // mirando al Este, sin ninguna sirena.
        Robot Karel = new Robot(1, 1, East, 0);
        Robot Azul = new Robot(1, 1, East, 0, Color.BLUE);
        // Mover el robot 4 pasos uno despues del otro
        Karel.move();
        Azul.move();
        Karel.move();
        Azul.move();
        Karel.move();
        Azul.move();
        Karel.move();
        Azul.move();
        // Recoger los 5 beepers
        Karel.pickBeeper();
        Azul.pickBeeper();
        Karel.pickBeeper();
        Azul.pickBeeper();
        Karel.pickBeeper();
        
        // Girar a la izquierda y salir de los muros
        Karel.turnLeft();
        Azul.turnLeft();
        Karel.move();
        Azul.move();
        Karel.move();
        Azul.move();
        // Poner los beepers fuera de los muros
        Karel.putBeeper();
        Azul.putBeeper();
        Karel.putBeeper();
        Azul.putBeeper();
        Karel.putBeeper();
        // Ponerse en otra posición y apagar el robot
        Karel.move();
        Azul.move();
        Karel.turnOff();
        Azul.turnOff();
    }
}

`

***

### Evidencias

<img width="966" height="718" alt="image" src="https://github.com/user-attachments/assets/ced3ac8a-4129-42a7-b63a-56ff980aa666" />
<img width="846" height="719" alt="image" src="https://github.com/user-attachments/assets/7b450a54-c1b0-4e5f-bfd4-5afb453f00eb" />

***

## Ejercicio 4

### codigo:
`import kareltherobot.*;
import java.awt.Color;

class Racer extends Robot {

    public Racer(int Street, int Avenue, Direction direction, int beeps) {
        super(Street, Avenue, direction, beeps);
        World.setupThread(this);
    }

    public void race() {
        while (!nextToABeeper()) {
            move();
        }
        pickBeeper();
        turnOff();
    }

    public void run() {
        race();
    }
}
public static void main(String[] args) {
    Racer first = new Racer(1, 1, East, 0);
    Racer second = new Racer(2, 1, East, 0);
}
`