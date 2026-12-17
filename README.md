# Sistema solar interactivo en OpenGL

![C++14 · OpenGL · FreeGLUT · CMake](docs/images/tecnologias.svg)

Una escena tridimensional permite seguir cuerpos con distintas velocidades de rotación y traslación. El satélite articulado añade un segundo problema gráfico. Cada pieza se mueve en su sistema local y hereda las transformaciones de sus antecesores.

## Recorrido por el sistema solar

<p align="center">
  <img src="docs/images/recorrido.gif" width="640" alt="Recorrido animado por la Tierra, los planetas exteriores, Plutón, el satélite, las órbitas, el Sol y los planetas interiores">
</p>

El recorrido empieza en la Tierra y continúa hasta Plutón. Al volver a la Tierra se ve el satélite en movimiento y la pantalla dividida. Después, la cámara pasa de las órbitas al Sol y se detiene en Mercurio y Venus antes de volver al inicio.

_220 fotogramas de la escena OpenGL · 17,6 segundos en bucle. La captura automatiza la cámara y ajusta el zoom y el ritmo de la simulación para apreciar cada cuerpo. Los tamaños aparentes entre planos no están a escala._

### Vistas de la Tierra

<p align="center">
<img src="docs/images/planta.png" alt="Vista en planta de la Tierra" width="48%"> <img src="docs/images/dividida.png" alt="Vista dividida del sistema solar" width="48%">
</p>

_Capturas del búfer de OpenGL en una ejecución local. El programa de prueba invocó los controles de cámara del proyecto sin alterar el código de la escena._

## Componentes y decisiones técnicas

| Componente | Responsabilidad y comportamiento |
|:---|:---|
| [Inicio](Main.cpp) | FreeGLUT crea una ventana de 900 × 900 con doble búfer y profundidad. `representarSistemaSolar` prepara la escena y el control pasa al bucle de eventos. |
| [Coordinación](SistemaSolar.cpp) | Define los cuerpos, sus parámetros y los recursos de textura. Centraliza las teclas de cámara, la vista dividida y los controles del satélite. |
| [Órbitas](Planeta.cpp) | La posición en X y Z se calcula con seno y coseno y factores por eje. La rotación propia se aplica de forma independiente. Es un modelo geométrico con escalas de visualización. |
| [Composición jerárquica](NodoGrafoEscena.h) | Cada nodo almacena traslación, rotación, escala, color e hijos. `GrafoSatelite.cpp` construye el conjunto articulado. Una transformación del cuerpo desplaza también los paneles. |
| [Recursos](igvTextura.cpp) | La carga de PNG utiliza LodePNG. Las rutas parten de `../imagenes/`, por lo que importa el directorio desde el que se inicia el proceso. |

**Material complementario** · [Documentación .pdf](Documentaci%C3%B3n%20.pdf) · [CMakeLists.txt](CMakeLists.txt)

## Funcionamiento

```mermaid
flowchart LR
    A["Eventos de FreeGLUT"] --> B["Cámara y escena"]
    B --> C["Transformaciones locales"]
    C --> D["Dibujo con texturas"]
    B --> E["Grafo del satélite"]
    E --> D
```

## Preparación y ejecución

Requiere CMake 3.25 o posterior, C++14, OpenGL y FreeGLUT. En Linux con los paquetes de desarrollo disponibles, prueba `cmake -S . -B build` y `cmake --build build`. Inicia `./pr1` desde `build/`. En Windows, usa Conan con las dependencias de `conandata.yml` y configura CMake con la cadena de herramientas generada.

### Ejemplo de uso

Usa `v` para recorrer las tres vistas, `f` para alternar la pantalla dividida y `+` o `-` para el zoom. Con `i/I` y `d/D` se mueven los paneles. `t` alterna la animación del satélite y `z` reinicia posiciones. Estos controles se identificaron en el código.

## Qué ocurre al cambiar la relación de aspecto

<p align="center"><img src="docs/images/panoramica.png" width="53%" alt="Vista dividida a 1024 por 640"> <img src="docs/images/compacta.png" width="44%" alt="Vista dividida a 720 por 540"></p>

_Izquierda, 1024 × 640. Derecha, 720 × 540. Capturas del búfer con los mismos objetos de escena que la prueba cuadrada._

La escena reparte tres llamadas a `glViewport` entre cuatro cuadrantes. El inferior derecho permanece negro. Con áreas rectangulares la Tierra aparece achatada y en la ventana pequeña el planeta tapa parte de los rótulos. Una prueba de regresión útil sería medir el diámetro horizontal y vertical del disco en cada vista y comprobar que las etiquetas conservan espacio suficiente.

## Verificación y límites

Se enlazó el programa completo con MinGW, GNU++14 y FreeGLUT 3.8. Un ejecutable de prueba enlazado con los mismos objetos de escena registró las vistas en planta y dividida a 900 × 900. C++14 estricto no expuso `M_PI` en este entorno. Se capturaron 220 fotogramas de los diez cuerpos seleccionables, el satélite y las vistas de cámara para un GIF de 17,6 segundos.

**Próximo paso.** Ajustar la proyección a la relación de aspecto de cada vista, revisar la constante matemática y resolver los recursos respecto al ejecutable.

### Compilación comprobada en Windows

Con MinGW UCRT64 y los directorios de cabeceras, bibliotecas y DLL de FreeGLUT en las rutas de búsqueda, ejecuta desde la raíz en PowerShell lo siguiente.

```powershell
New-Item -ItemType Directory -Force run
g++ -std=gnu++14 Main.cpp SistemaSolar.cpp Planeta.cpp Camara.cpp GrafoSatelite.cpp igvTextura.cpp lodepng.cpp -o run/pr1.exe -lfreeglut -lopengl32 -lglu32 -lgdi32 -lwinmm
Set-Location run
.\pr1.exe
```

El ensayo usó rutas explícitas de inclusión y enlace para mantener FreeGLUT fuera del sistema. El comando agrupa la compilación y el enlace en un solo paso.

---

Rafael Osuna Ventura.
