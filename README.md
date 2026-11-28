# Stickmaster

**Stickmaster es un juego de combate multijugador en red local (LAN), en el que hasta seis jugadores pueden crear o unirse a una misma sala y luchar hasta que quede un único superviviente.**

## Cómo se juega
- Un jugador crea una sala de combate y actúa como anfitrión.
- Los demás jugadores se conectan a esa sala mediante la red local (LAN).
- Cada partida admite hasta **seis jugadores**.
- Cada jugador comienza con **tres vidas**.
- Al perder sus tres vidas, queda eliminado.
- El combate continúa hasta que queda un solo jugador vivo, que gana la partida.

## Modos de juego previstos
- **Todos contra todos:** hasta seis participantes, cada uno lucha por su cuenta.
- **Batalla por rondas:** los eliminados esperan el resultado de la ronda.
- **Supervivencia:** resistir oleadas y peligros de la arena.

## Personajes, arenas y progresión
Las victorias permitirán desbloquear contenido y fortalecer al personaje. La propuesta inicial incluye:
- Personajes/estilos: Clásico, Sombra y Guardián.
- Arenas: Patio de entrenamiento, Fortaleza helada, Templo eléctrico y Forja volcánica.
- Armas: espada, cadena y arco.
- Poderes: hielo y electricidad.
- Mejoras: habilidades, poderes, armamento, resistencia y armadura.

Los umbrales de victorias que aparecen en el prototipo son valores iniciales de diseño y podrán ajustarse durante el balance del juego.

## Interfaz de usuario
Se agregó una primera maqueta navegable en **[prototypes/ui/index.html](prototypes/ui/index.html)**. Incluye secciones de inicio, personajes, arenas, poderes/armas y modos de batalla, con tarjetas de contenido disponible y bloqueado.

La maqueta es una demostración de navegación y presentación visual. **No es todavía el juego ejecutable**: la conexión LAN real, el combate, las animaciones, el guardado persistente y el sistema efectivo de desbloqueos requieren implementar e integrar el motor del juego.

## Identidad visual oficial
El logotipo oficial de **Stick Master** y los recursos base del ícono de Android quedan definidos en este repositorio:
- Logotipo vectorial editable: [branding/stickmaster-logo.svg](branding/stickmaster-logo.svg).
- Dibujo vectorial del ícono: [android/app/src/main/res/drawable/ic_stickmaster_foreground.xml](android/app/src/main/res/drawable/ic_stickmaster_foreground.xml).
- Ícono adaptable de Android: [android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml](android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml).
- Fondo del ícono: [android/app/src/main/res/values/stickmaster_colors.xml](android/app/src/main/res/values/stickmaster_colors.xml).

**Regla de marca:** estos archivos son la identidad visual oficial del proyecto y no deben rediseñarse ni reemplazarse sin autorización expresa.

## Estado del proyecto
Este repositorio contiene la definición inicial del juego, la identidad visual y una maqueta navegable de interfaz. Todavía no contiene una aplicación Android completa ni un APK compilable. La implementación funcional se incorporará por etapas.