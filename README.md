# Construye tu propia casa — Simulador de Ladrón (3D)

Juego de **sigilo 3D en primera persona** (Thief Simulator) desarrollado en **Unity (C#)** para PC. Te cuelas en la casa de tu vecino para robar los objetos de una lista escrita en forma de adivinanzas, mientras él patrulla su hogar buscando cualquier anomalía.

## Características

- **Minijuego de robo:** pulsa `E` cuando la barra en movimiento coincida con la zona verde. Si fallas, haces ruido y aumenta la sospecha del vecino.
- **IA del vecino (FSM + lógica difusa):** máquina de estados de 4 estados (*Patrulla, Investigar, Buscar, Persecución*) controlada por un sistema difuso que combina **visión** (cono con zona central y periférica) y **oído** (dos radios según la intensidad del ruido). Navegación con **NavMesh**.
- **Lista de objetos aleatoria** en cada partida, con pistas en forma de adivinanza (`Tab`).
- **Puertas interactivas** que también usa el vecino.
- **Ranking** de mejores tiempos (top 5) persistido con `PlayerPrefs`.
- **Opciones:** resolución, modo de pantalla, volumen y efectos, con ajustes guardados.
- **Assets propios:** los objetos de la casa están modelados en Blender.

## Controles

| Acción | Tecla |
|---|---|
| Moverse | `W` `A` `S` `D` |
| Cámara | Ratón |
| Correr | `Ctrl` |
| Agacharse | `Shift` |
| Saltar | `Espacio` |
| Interactuar / robar | `E` |
| Ver lista de objetos | `Tab` |

## Documentación técnica

Escenas, mecánicas, IA y sistema difuso: [`docs/Construye_tu_casa_Documentacion.pdf`](docs/Construye_tu_casa_Documentacion.pdf)

## Tecnologías

Unity · C# · NavMesh · Blender · Git/GitHub

## Autores

- José Ángel Romero Delgado
- Joaquín Martín Arillo

Proyecto de la asignatura *Programación de juegos* (Universidad de Huelva, 2026).

## Créditos

Modelo del vecino ([Sketchfab](https://sketchfab.com/3d-models/secret-neighbor-scary-neighbor-c4d856311f46429ca6c3d1d9fc6b0716)), modelo de la casa ([Sketchfab](https://sketchfab.com/3d-models/hello-neighbor-house-act-1-d79bfbd8c14d41c8aa49750c5c220a26)), animaciones ([Animmade](https://animmade.com/animation/702)) y sonidos ([Pixabay](https://pixabay.com/es/sound-effects/search/freesound/)).
