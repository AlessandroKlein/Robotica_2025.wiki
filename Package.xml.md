# Configuración de dependencias para un paquete ROS 2 en `package.py`  

## **Dependencias de ROS 2 (`package.xml`)**  
Las etiquetas `<exec_depend>` y `<depend>` deben incluirse en el archivo `package.xml` del paquete ROS 2, no en `setup.py`. Por ejemplo:  
```xml
<exec_depend>rclpy</exec_depend>
<exec_depend>std_msgs</exec_depend>
<exec_depend>ros2launch</exec_depend>
<depend>tf2_ros_py</depend>
<depend>python3-transforms3d</depend>
<depend>geometry_msgs</depend>
<exec_depend>python3-numpy</exec_depend>
<exec_depend>launch</exec_depend>
<exec_depend>launch_ros</exec_depend>
<exec_depend>xacro</exec_depend>
```  
Estas dependencias garantizan que ROS 2 instale los paquetes necesarios durante la construcción e instalación del paquete .
