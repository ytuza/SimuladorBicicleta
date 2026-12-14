# SimuladorBicicleta

Prototipo en Unity para explorar un entorno virtual desde una bicicleta fija. El proyecto estudia cómo convertir señales de la bicicleta en desplazamiento dentro de una escena de realidad virtual.

## Qué incluye

- [Menu.unity](Assets/BicycleSimulator/Scenes/Menu.unity) contiene el menú de partidas.
- [Ambiente.unity](Assets/BicycleSimulator/Scenes/Ambiente.unity) contiene el entorno que recorre el ciclista.
- [PlayerController.cs](Assets/BicycleSimulator/Scripts/PlayerController.cs) lee por puerto serie los valores de freno y velocidad. Usa estas señales para controlar el avance y la posición horizontal del ratón para determinar el giro.
- El [informe del proyecto](Simulador_bicicleta%20%281%29.pdf) explica el objetivo y las alternativas de hardware y realidad virtual que se estudiaron.

## Cómo abrirlo

1. Abre la raíz del repositorio con Unity 2018.3.11f1, la versión registrada en [ProjectVersion.txt](ProjectSettings/ProjectVersion.txt).
2. Abre `Assets/BicycleSimulator/Scenes/Ambiente.unity` para inspeccionar el entorno en el editor. Abre `Menu.unity` para ver el flujo de entrada.
3. Para probar el movimiento, conecta el dispositivo que envía los datos y ajusta el puerto en `PlayerController.cs`. El código original abre `COM4` a 9600 baudios y espera líneas con enteros separados por comas. El primer valor corresponde al freno y el último a la velocidad.

El editor permite inspeccionar las escenas. La prueba del recorrido requiere la entrada serie.
