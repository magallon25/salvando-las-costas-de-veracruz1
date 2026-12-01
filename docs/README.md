# Documentación UML - Salvando las Costas de Veracruz

Este documento contiene el modelado arquitectónico y funcional del videojuego educativo **Salvando las Costas de Veracruz**, diseñado para concientizar sobre el cuidado ambiental y la preservación de los ecosistemas costeros.

---

## 1. Diagrama de Casos de Uso General

El siguiente diagrama representa las interacciones principales entre el **Jugador** (usuario final) y el **Sistema** del videojuego, abarcando desde la selección de niveles y recolección de residuos hasta la consulta de puntajes y educación ambiental.

```mermaid
flowchart LR
    Jugador(["👤 Jugador"])
    Sistema(["⚙️ Sistema de Juego"])

    subgraph "Salvando las Costas de Veracruz"
        UC1(["Iniciar partida"])
        UC2(["Seleccionar nivel / playa"])
        UC3(["Recolectar y clasificar residuos"])
        UC4(["Evitar amenazas ambientales"])
        UC5(["Consultar guía ecológica"])
        UC6(["Visualizar puntaje y progreso"])
        UC7(["Guardar récord en ranking"])
        UC8(["Calcular puntuación y nivel de limpieza"])
    end

    Jugador --> UC1
    Jugador --> UC2
    Jugador --> UC3
    Jugador --> UC4
    Jugador --> UC5
    Jugador --> UC6
    Jugador --> UC7

    UC3 -.->|"<<include>>"| UC8
    Sistema --> UC8
    Sistema --> UC7

classDiagram
    class Juego {
        -int estadoActual
        -float tiempoRestante
        +iniciarJuego() void
        +pausarJuego() void
        +finalizarPartida() void
        +verificarVictoria() bool
    }

    class Jugador {
        -int idJugador
        -char nombre[50]
        -int puntajeActual
        -int vidas
        +mover(int direccion) void
        +recolectarResiduo(Residuo r) void
        +recibirDano(int cantidad) void
    }

    class NivelCosta {
        -int idNivel
        -char nombreZona[50]
        -float porcentajeLimpieza
        -int totalResiduos
        +cargarEscenario() void
        +actualizarLimpieza() float
    }

    class Residuo {
        -int idResiduo
        -char tipo[20]
        -int valorPuntos
        -bool recolectado
        +clasificar(char contenedor) bool
        +generarPosicion() void
    }

    class RegistroPuntaje {
        -char nombreJugador[50]
        -int puntajeMaximo
        -char zonaCompletada[50]
        +guardarRegistro() void
        +mostrarTablaRanking() void
    }

    Juego "1" *-- "1" Jugador : controla
    Juego "1" *-- "1..*" NivelCosta : gestiona
    NivelCosta "1" o-- "1..*" Residuo : contiene
    Jugador "1" --> "0..*" Residuo : recolecta
    Jugador "1" ..> "1" RegistroPuntaje : genera

