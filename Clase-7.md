```markdown
# Transformaciones Estáticas en ROS2

## ¿Qué es una transformación estática?
Una transformación estática define una relación **fija** 
entre dos marcos de referencia (frames) en el sistema TF de ROS2. Es útil para:
- Posicionar sensores o componentes que no se mueven respecto a la base del robot (ej: cámaras fijas, LiDAR).
- Establecer relaciones entre marcos que no cambian durante la operación del robot.

---

## Nodo `static_transform_publisher`
Este nodo publica una transformación estática en el sistema TF y se incluye en el paquete `tf2_ros`.

### Sintaxis del comando:
```bash
ros2 run tf2_ros static_transform_publisher \
  [x] [y] [z] \
  [yaw] [pitch] [roll] \
  [parent_frame] [child_frame]
```

### Parámetros:
| Parámetro      | Descripción                          | Unidades  |
|----------------|--------------------------------------|-----------|
| `x`, `y`, `z`  | Traslación en eje X, Y, Z           | metros    |
| `roll`         | Rotación alrededor del eje X        | radianes  |
| `pitch`        | Rotación alrededor del eje Y        | radianes  |
| `yaw`          | Rotación alrededor del eje Z        | radianes  |
| `parent_frame` | Marco de referencia padre (origen)  | string    |
| `child_frame`  | Marco de referencia hijo (destino)  | string    |

---

### Ejemplo Práctico
**Escenario**: Definir la posición de una cámara fija a 0.5 metros frente a la base del robot, con una inclinación de 30° hacia abajo.

```bash
ros2 run tf2_ros static_transform_publisher \
  0.5 0 0.2 \
  0 -0.5236 0 \
  base_link camera_link
```

- `0.5 0 0.2`: La cámara está 0.5m adelante y 0.2m arriba de `base_link`.
- `0 -0.5236 0`: Inclinación de -30° (en radianes: `-π/6 ≈ -0.5236`) alrededor del eje Y (pitch).
- `base_link`: Marco padre.
- `camera_link`: Marco hijo.

---

## Integración en Launch Files
Para automatizar la publicación de transformaciones estáticas al iniciar el sistema:

```python
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='tf2_ros',
            executable='static_transform_publisher',
            arguments=['0.5', '0', '0.2', '0', '-0.5236', '0', 'base_link', 'camera_link']
        )
    ])
```

---

## Consideraciones Clave
1. **Orden de rotaciones**: ROS2 usa convención **RPY (Roll-Pitch-Yaw)** en radianes.
2. **Persistencia**: La transformación se publica continuamente hasta que el nodo se detenga.
3. **Alternativa al URDF**: Útil para configuraciones temporales sin modificar modelos robóticos.
4. **Debugging**: Verifica con `tf2_echo` o RViz:
   ```bash
   ros2 run tf2_ros tf2_echo base_link camera_link
   ```

---

⚠️ **Advertencia**: No uses transformaciones estáticas para componentes móviles. Para esos casos, utiliza nodos dinámicos con `tf2_ros.TransformBroadcaster`. 

📌 **Documentación oficial**: [TF2 Static Transform Publisher](http://wiki.ros.org/tf2_ros#static_transform_publisher)
``` 

Este contenido proporciona una guía completa con ejemplos prácticos, integración en sistemas reales y advertencias clave. Se estructura para facilitar la consulta rápida en una wiki técnica.

___

# Herramientas de Visualización y Análisis en ROS2

A continuación se listan comandos útiles para trabajar con sistemas de coordenadas (TF) y visualización en ROS2:

## 1. Visualizar el Árbol de TF
**Comando:**  
```bash
ros2 run rqt_tf_tree rqt_tf_tree
```
- Muestra una representación gráfica del árbol de transformaciones (TF) en tiempo real.

## 2. Obtener Transformación entre Marcos (Echo)
**Comando:**  
```bash
ros2 run tf2_ros tf2_echo <marco_de_referencia> <marco_objetivo>
```
- Reemplaza `<marco_de_referencia>` y `<marco_objetivo>` con los nombres de los marcos a comparar.
- Muestra la transformación posicional y rotacional entre dos marcos de referencia.

## 3. Monitorear el Estado de TF
**Comando:**  
```bash
ros2 run tf2_ros tf2_monitor
```
- Proporciona estadísticas y diagnósticos sobre el sistema de TF, incluyendo tasas de actualización y retardos.

## 4. Visualización con RViz
**Comando:**  
```bash
ros2 run rviz2 rviz2
```
- Inicia RViz, una herramienta gráfica para visualizar datos de sensores, modelos 3D y transformaciones TF.

---

**Nota:** Asegúrate de tener instalados los paquetes necesarios (`tf2_ros`, `rqt_tf_tree`, `rviz2`) antes de ejecutar los comandos.
