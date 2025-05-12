# Wiki: Uso y Creación de un Proyecto con `URDF`, `XACRO`, `tf2` y `roslaunch` en ROS 2

---

## **1. Introducción**  
Este tutorial explica cómo crear un proyecto en ROS 2 utilizando **URDF** (Universal Robot Description Format), **XACRO** (macro-lenguaje para simplificar URDF), **`tf2`** (sistema de transformaciones) y **`roslaunch`** (para iniciar paquetes y nodos).  

---

## **2. Requisitos previos**  
- Instalación de ROS 2 (recomendado: Humble o Iron) .  
- Paquetes necesarios:  
  ```xml
  <!-- package.xml -->
  <exec_depend>rclpy</exec_depend>
  <exec_depend>std_msgs</exec_depend>
  <exec_depend>ros2launch</exec_depend>
  <depend>tf2_ros_py</depend>
  <depend>geometry_msgs</depend>
  <exec_depend>python3-numpy</exec_depend>
  <depend>python3-transforms3d</depend>
  ```  

---

## **3. Estructura del Proyecto**  
Crea un paquete ROS 2:  
```bash
ros2 pkg create mi_robot --build-type ament_python --dependencies rclpy std_msgs tf2_ros_py geometry_msgs
```  
Añade las siguientes carpetas:  
```
mi_robot/
├── launch/
├── urdf/
├── meshes/
└── src/
```  

---

## **4. URDF y XACRO**  
### **4.1. ¿Qué es URDF?**  
URDF describe la estructura física y cinemática de un robot. Ejemplo básico:  
```xml
<!-- urdf/mi_robot.urdf -->
<robot name="mi_robot">
  <link name="base_link">
    <visual>
      <geometry>
        <box size="0.5 0.5 0.1"/>
      </geometry>
    </visual>
  </link>
</robot>
```  

### **4.2. Uso de XACRO**  
XACRO simplifica URDF con macros y variables. Ejemplo:  
```xml
<!-- urdf/mi_robot.xacro -->
<robot xmlns:xacro="http://www.ros.org/wiki/xacro" name="mi_robot">
  <xacro:property name="L" value="0.5"/>
  <link name="base_link">
    <visual>
      <geometry>
        <box size="${L} ${L} 0.1"/>
      </geometry>
    </visual>
  </link>
</robot>
```  
Convierte XACRO a URDF:  
```bash
xacro mi_robot.xacro > urdf/mi_robot.urdf
```  
> XACRO permite modularizar y reutilizar código .  

---

## **5. Configuración de `tf2`**  
`tf2` gestiona transformaciones entre sistemas de coordenadas. Para integrarlo:  
1. Asegúrate de que tu URDF tenga definiciones de `joint` y `link` para generar las transformaciones.  
2. Usa `robot_state_publisher` para publicar el modelo URDF:  
   ```python
   # src/mi_robot_node.py
   import rclpy
   from rclpy.node import Node
   from tf2_ros import TransformBroadcaster

   class MiRobot(Node):
       def __init__(self):
           super().__init__('mi_robot_node')
           self.tf_broadcaster = TransformBroadcaster(self)

   def main():
       rclpy.init()
       node = MiRobot()
       rclpy.spin(node)
       rclpy.shutdown()

   if __name__ == '__main__':
       main()
   ```  
3. Declara `tf2_ros_py` en `package.xml` .  

---

## **6. Uso de `roslaunch` (ROS 2: `ros2launch`)**  
### **6.1. Crear un archivo `.launch.py`**  
Inicia nodos y carga el modelo URDF:  
```python
# launch/mi_robot.launch.py
from launch import LaunchDescription
from launch_ros.actions import Node
from ament_index_python.packages import get_package_share_directory
import os

def generate_launch_description():
    urdf_path = os.path.join(get_package_share_directory('mi_robot'), 'urdf', 'mi_robot.urdf')
    
    return LaunchDescription([
        Node(
            package='robot_state_publisher',
            executable='robot_state_publisher',
            name='robot_state_publisher',
            output='screen',
            arguments=[urdf_path]
        ),
        Node(
            package='mi_robot',
            executable='mi_robot_node',
            name='mi_robot_node',
            output='screen'
        )
    ])
```  
> Los archivos `.launch.py` permiten iniciar múltiples nodos y configuraciones con un solo comando .  

### **6.2. Ejecutar el lanzamiento**  
```bash
ros2 launch mi_robot mi_robot.launch.py
```  

---

## **7. Visualización en RViz**  
1. Inicia RViz:  
   ```bash
   ros2 run rviz2 rviz2
   ```  
2. Agrega el modelo URDF:  
   - En RViz, haz clic en "Add" → selecciona "RobotModel".  
   - Asegúrate de que `robot_state_publisher` esté activo para ver las transformaciones .  

---

## **8. Pruebas y Depuración**  
- Verifica las transformaciones con:  
  ```bash
  ros2 run tf2_ros tf2_echo base_link link1
  ```  
- Valida el URDF:  
  ```bash
  check_urdf urdf/mi_robot.urdf
  ```  

---

## **9. Resumen**  
- **URDF/XACRO**: Modela el robot de forma modular y parametrizable.  
- **`tf2`**: Gestiona transformaciones entre componentes del robot.  
- **`ros2launch`**: Automatiza la inicialización de nodos y recursos.  

---

## **Referencias Clave**  
- Uso de XACRO para optimizar URDF .  
- Integración con herramientas ROS (RViz, Gazebo) .  
- Soporte preliminar de `tf2` en ROS 2 .  
- Archivos `.launch.py` para gestión de paquetes .