# Stickmaster

**Stickmaster es un juego de combate multijugador en red local (LAN), en el que hasta seis jugadores pueden crear o unirse a una misma sala y luchar hasta que quede un único superviviente.**

## Cómo se juega

- Un jugador crea una sala de combate y actúa como anfitrión.
- Los demás jugadores se conectan a esa sala mediante la red local (LAN).
- Cada partida admite hasta **seis jugadores**.
- Cada jugador comienza con **tres vidas**.
- Cuando un jugador pierde sus tres vidas, queda eliminado de esa partida.
- El combate continúa entre los jugadores que siguen vivos hasta que queda uno solo.
- El último jugador con vida es el ganador.

## Progresión y mejoras

A medida que consigue victorias, el jugador podrá progresar y fortalecer a su personaje mediante mejoras como:

- **Habilidades y poderes:** desbloquear o mejorar capacidades especiales.
- **Armamento:** mejorar las armas disponibles.
- **Resistencia:** aumentar la capacidad de soportar daño.
- **Armadura:** reforzar la protección del personaje.

La progresión busca que las victorias permitan desarrollar un personaje cada vez más preparado para los siguientes combates.

## Características principales

- Combates multijugador de hasta seis participantes.
- Salas LAN: un jugador crea la sala y los demás se unen.
- Sistema de tres vidas por jugador.
- Eliminación al perder las tres vidas.
- Victoria por supervivencia: gana el último jugador que permanezca en pie.
- Sistema de progresión con habilidades, poderes, armas, resistencia y armadura.

## Estado del proyecto

Este repositorio es la base de desarrollo de Stickmaster. Las características descritas representan el diseño previsto; su implementación se irá incorporando y verificando por etapas.


## Identidad visual oficial

El logotipo oficial de **Stick Master** y los recursos base del ícono de Android quedan definidos en este repositorio:

- Logotipo vectorial editable: [`branding/stickmaster-logo.svg`](branding/stickmaster-logo.svg).
- Dibujo vectorial del ícono: [`android/app/src/main/res/drawable/ic_stickmaster_foreground.xml`](android/app/src/main/res/drawable/ic_stickmaster_foreground.xml).
- Ícono adaptable de Android: [`android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`](android/app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml).
- Fondo del ícono: [`android/app/src/main/res/values/stickmaster_colors.xml`](android/app/src/main/res/values/stickmaster_colors.xml).

**Regla de marca:** estos archivos son la identidad visual oficial del proyecto y no deben rediseñarse ni reemplazarse sin autorización expresa.

**Nota de integración:** el repositorio todavía no contiene una aplicación Android compilable. Cuando se incorpore el proyecto Android, habrá que vincular estos recursos con el nombre visible **Stick Master** y comprobar el ícono en el APK instalado.
