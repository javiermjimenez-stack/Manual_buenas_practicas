# Copias de Seguridad (Backups)

La implantación de un sistema de copias de seguridad garantiza la recuperación de los datos y la continuidad del negocio en caso de que se materialice alguna amenaza (fallo de hardware, ransomware o borrado accidental).

## Gestión y verificación periódica
Para asegurar que el sistema cumple su función ante una emergencia, se deben definir dos procesos clave:

1. **Planificación automática:** Programar copias periódicas (completas, incrementales o diferenciales) según la criticidad de cada servidor o aplicación.
2. **Pruebas de restauración:** Realizar simulacros de recuperación periódicos para verificar que los archivos respaldados no están corruptos y se restauran correctamente.

## Selección de soportes de almacenamiento
Al almacenar las copias en medios físicos (cintas magnéticas, discos duros externos, cabinas NAS o soportes ópticos), se deben evaluar tres criterios técnicos del fabricante:

| Criterio | Qué evaluar |
| :--- | :--- |
| **Tasa de transferencia** | Velocidad de lectura/escritura para cumplir con las ventanas de copia y tiempos de recuperación. |
| **Capacidad** | Espacio suficiente para albergar el volumen actual de datos y su crecimiento previsto. |
| **Durabilidad del soporte** | Vida útil y resistencia del medio físico frente al paso del tiempo y el uso continuo. |

## Medidas de seguridad física y lógica

!!! warning "Protección frente a desastres y accesos no autorizados"
    * **Ubicación externa:** Almacenar las copias en sitios cerrados seguros y en una **ubicación física distinta** a la de los datos originales (regla 3-2-1).
    * **Control de acceso:** Restringir el acceso físico y lógico a las ubicaciones de respaldo exclusivamente al personal técnico autorizado.
    * **Cifrado:** Cifrar las copias de seguridad antes de trasladarlas o subirlas a almacenamiento externo.

??? question "¿Qué es la regla 3-2-1 en copias de seguridad?"
    Consiste en mantener **3 copias** de tus datos importantes, almacenadas en **2 soportes distintos** (por ejemplo, servidor local y disco externo/NAS), con al menos **1 copia fuera de la oficina** o en una ubicación aislada.