# 🐍 Bienvenido a la Wiki de Snake Infinite - 

**Una reinvención moderna del clásico Snake con mapa infinito, power-ups y modo multijugador.**

---

## 📋 Tabla de Contenidos

- [**Concepto y Trama**](#concepto-y-trama)
- [**Vista y Aspecto Gráfico**](#vista-y-aspecto-gráfico)
- [**Modos de Juego**](#modos-de-juego)
- [**Controles del Juego**](#controles-del-juego)
- [**Mecánicas del Juego**](#mecánicas-del-juego)
- [**Reglas y Objetivos**](#reglas-y-objetivos)
- [**Power-Ups y Obstáculos**](#power-ups-y-obstáculos)
- [**Multijugador**](#multijugador)
- [**Especificaciones Técnicas**](#especificaciones-técnicas)

---

## 🧩 Concepto y Trama

**Snake Infinite** es una versión moderna del clásico juego *Snake*, combinando la simplicidad original con mecánicas contemporáneas inspiradas en *Slither.io*.  
El jugador controla una serpiente que se desplaza libremente por un **mapa infinito**, recolectando comida para crecer y ganar puntos.  
A medida que la serpiente se hace más grande, el desafío aumenta: debe evitar colisionar con su propio cuerpo u otras serpientes (en modo multijugador).  

### 🎯 Objetivo del Proyecto

Desarrollar un videojuego completo utilizando **Java 8** y el framework **LibGDX v1.13.1**, con el propósito de:
- Aplicar conocimientos técnicos de programación y diseño de videojuegos.  
- Investigar el uso de **LibGDX** para gráficos 2D, sonido y animación.  
- Crear un juego que combine **jugabilidad clásica** con **elementos modernos**.  

### 🧠 Características Principales

- **Mapa infinito y procedural**  
- **Power-ups** que alteran el ritmo del juego  
- **Estilo retro-modernizado**  
- **Modo un jugador y multijugador en red**  
- **Efectos visuales y sonoros inmersivos**  

---

## 🎨 Vista y Aspecto Gráfico

### Estilo Visual

El juego adopta un **diseño minimalista y retro**, recordando los orígenes del Snake clásico, pero con toques visuales modernos.

#### Elementos visuales
- **Entorno:** Fondo claro con cuadrícula dinámica que sugiere movimiento infinito.  
- **Serpiente:** Compuesta por segmentos simples que cambian de color según el jugador o los power-ups activos.  
- **Comida:** Píxeles o esferas de colores brillantes que se distribuyen aleatoriamente en el mapa.  
- **Power-Ups:** Íconos con animaciones suaves que destacan visualmente.  

#### Estilo general
- **Perspectiva:** Top-down (vista cenital)  
- **Animaciones:** Transiciones fluidas entre movimientos y efectos de crecimiento  
- **Sonido:** Música ambiental ligera + efectos de recolección y colisión  

---

## 🎮 Modos de Juego

| Modo | Descripción | Objetivo |
|------|--------------|-----------|
| **Clásico** | Controlás una serpiente en un mapa infinito recolectando comida para crecer. | Alcanzar la mayor puntuación posible antes de colisionar. |
| **Competitivo (Multijugador)** | Dos o más jugadores compiten en línea en el mismo mapa. | Sobrevivir más tiempo y recolectar más comida. |
| **Supervivencia** | Modo contrarreloj donde el espacio se vuelve más difícil con el tiempo. | Resistir la mayor cantidad de tiempo posible. |

---

## ⌨️ Controles del Juego

Los controles están diseñados para ser simples e intuitivos, optimizados tanto para teclado como para pantallas táctiles.

| Acción | Tecla | Descripción |
|--------|-------|-------------|
| **Mover arriba** | `↑` | Cambia la dirección de la serpiente hacia arriba |
| **Mover abajo** | `↓` | Cambia la dirección hacia abajo |
| **Mover izquierda** | `←` | Cambia la dirección hacia la izquierda |
| **Mover derecha** | `→` | Cambia la dirección hacia la derecha |
| **Pausar juego** | `P` | Detiene el juego temporalmente |
| **Confirmar / Reanudar** | `Enter` | Reinicia o continúa el juego |

---

## ⚙️ Mecánicas del Juego

### Crecimiento de la Serpiente
Cada vez que la serpiente come una pieza de comida:
- Su cuerpo se alarga.  
- La velocidad puede aumentar levemente.  
- Se incrementa la puntuación.  

### Mapa Infinito
El entorno no tiene límites.  
Cuando la serpiente llega al borde, el mapa se genera proceduralmente de forma continua, simulando un espacio sin fin.

### Colisiones
- Si la serpiente **colisiona con su propio cuerpo**, el juego termina.  
- En modo multijugador, si colisiona con otra serpiente, se **desintegra en comida**.

### Sistema de Puntuación
```
Comida básica:     +10 puntos
Power-up común:    +25 puntos
Power-up raro:     +50 puntos
Sobrevivir 1 min:  +100 puntos
```

---

## 📜 Reglas y Objetivos

### Objetivo Principal
Recolectar la mayor cantidad de comida posible sin chocar con otras serpientes ni con tu propio cuerpo.

### Reglas Básicas
1. La serpiente crece al comer.  
2. Cuanto más larga sea, más difícil será maniobrar.  
3. El juego termina al colisionar.  
4. Los power-ups otorgan habilidades temporales.  
5. En multijugador, las serpientes eliminadas se transforman en comida.  

### Progresión
- La dificultad aumenta con el tiempo: más comida, power-ups y serpientes enemigas.  
- El juego premia la supervivencia y la estrategia.  

---

## ⚡ Power-Ups y Obstáculos

| Power-Up | Efecto | Duración |
|-----------|---------|----------|
| **Velocidad Turbo** | Aumenta temporalmente la velocidad de movimiento. | 5 segundos |
| **Escudo Protector** | Permite atravesar obstáculos sin morir. | 3 segundos |
| **Corte de Longitud** | Reduce el tamaño de la serpiente, facilitando el control. | Instantáneo |
| **Atracción Magnética** | Atrae la comida cercana automáticamente. | 4 segundos |

> Los power-ups aparecen aleatoriamente en el mapa y desaparecen si no son recogidos a tiempo.

---

## 🌐 Multijugador

### Descripción General
El modo multijugador permite que varios jugadores se conecten al mismo entorno infinito, compitiendo o colaborando en tiempo real.

### Modos de Competencia

| Modo | Descripción | Objetivo |
|------|--------------|-----------|
| **Versus** | Jugadores compiten por la mayor puntuación. | Comer más y sobrevivir más tiempo. |
| **Supervivencia** | El último jugador en pie gana. | Evitar colisiones el mayor tiempo posible. |
| **Cooperativo (opcional)** | Los jugadores comparten puntos y crecen juntos. | Mantenerse vivos el máximo tiempo posible. |

### Dinámica
- Cada jugador controla una serpiente de color único.  
- Cuando una serpiente muere, deja tras de sí restos que pueden ser recogidos.  
- El sistema actualiza la tabla de posiciones en tiempo real.  

---

## 💻 Especificaciones Técnicas

| Elemento | Descripción |
|-----------|--------------|
| **Plataforma** | PC (Windows) |
| **Motor** | LibGDX v1.12.1 |
| **Lenguaje** | Java 8 update 241 |
| **Resolución** | Escalable a diferentes pantallas |
| **Modo de juego** | Un jugador y multijugador (en red) |
| **Controles** | Teclado / Pantalla táctil |
| **Recursos externos** | Sprites, sonidos y música libres de derechos |

---

## 🔬 Temas de Investigación

1. **LibGDX:** Arquitectura, manejo de escenas, gráficos y eventos.  
2. **Sprites y Gráficos 2D:** Diseño y animación de la serpiente y el entorno.  
3. **Sonido:** Integración de efectos y música con LibGDX.  
4. **Multijugador:** Comunicación en red y sincronización entre jugadores.  
5. **Optimización:** Manejo eficiente del mapa infinito y rendimiento general.  

---

**¡Gracias por tu interés en Snake Infinite!**  
*¿Listo para convertirte en la serpiente más grande del mapa?* 🐍💫
