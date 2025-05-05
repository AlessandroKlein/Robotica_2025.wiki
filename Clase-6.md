
# Wiki Completa de ROS2: Parámetros, Launch Files y Logging

## 1. Gestión de Parámetros en rclpy

### 1.1 Declaración de Parámetros
```python
# Dentro de la clase del nodo
self.declare_parameter('<nombre>', <valor_default>)
self.declare_parameter('<nombre>', <valor_default>, descriptor=<desc>)
```

### 1.2 Acceso a Parámetros
```python
# Obtener valor
param = self.get_parameter('<nombre>')
valor = param.value

# Modificar valor desde el nodo
nuevo_valor = rclpy.parameter.Parameter(
    '<nombre>', 
    Parameter.Type.<TIPO>,  # Ej: Parameter.Type.DOUBLE
    <valor>
)
self.set_parameters([nuevo_valor])
```

### 1.3 Callbacks para Cambios de Parámetros
```python
from rclpy.parameter import Parameter

def __init__(self):
    self.handle = ParameterEventHandler(self)
    self.callback_handle = self.handle.add_parameter_callback(
        parameter_name="<nombre_parametro>",
        node_name="<nombre_nodo>",
        callback=self._param_callback
    )

def _param_callback(self, p: Parameter):
    self.get_logger().info(f"Parámetro {p.name} actualizado: {p.value}")
```

---

## 2. Argumentos en ROS2

### 2.1 Uso Básico
| Comando | Descripción |
|---------|-------------|
| `ros2 run <paquete> <ejecutable> --ros-args ...` | Ejecutar con argumentos ROS |
| `-r __node:=nuevo_nombre` | Renombrar nodo |
| `-r __ns:=/namespace` | Asignar namespace |
| `--log-level <debug|info|warn|error>` | Configurar nivel de log |

### 2.2 Parámetros desde CLI
```bash
# Al iniciar el nodo
ros2 run <paquete> <ejecutable> --ros-args -p <parametro>::=<valor>

# Durante ejecución
ros2 param set <nombre_nodo> <parametro> <valor>
```

---

## 3. Archivos Launch en Python

### 3.1 Configuración Inicial
**setup.py**:
```python
from setuptools import setup
import os
from glob import glob

package_name = 'mi_paquete'

setup(
    data_files=[
        (os.path.join('share', package_name, 'launch'), glob('launch/*.launch.py')),
    ],
    install_requires=['ros2launch']
)
```

### 3.2 Estructura Básica
```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='mi_paquete',
            executable='mi_nodo',
            name='nodo_personalizado',
            namespace='/robot',
            parameters=[{'param1': 42}],
            remappings=[('topic_original', 'topic_nuevo')],
            output='screen'
        )
    ])
```

### 3.3 Funcionalidades Avanzadas
**Sustituciones**:
```python
from launch.substitutions import LaunchConfiguration
from launch.actions import DeclareLaunchArgument

DeclareLaunchArgument('velocidad_max', default_value='2.0'),
Node(
    parameters=[{'velocidad': LaunchConfiguration('velocidad_max')}]
)
```

**Condiciones**:
```python
from launch.conditions import IfCondition
from launch.substitutions import EqualsSubstitution

condition=IfCondition(
    EqualsSubstitution(LaunchConfiguration('modo_emergencia'), 'false')
)
```

**Incluir otros Launch Files**:
```python
from launch.actions import IncludeLaunchDescription
from launch.launch_description_sources import PythonLaunchDescriptionSource
from launch_ros.substitutions import FindPackageShare

IncludeLaunchDescription(
    PythonLaunchDescriptionSource([
        FindPackageShare('otro_paquete'), 
        '/launch/archivo.launch.py'
    ])
)
```

---

## 4. Sistema de Logging

### 4.1 Configuración
- **Destinos predeterminados**:
  - Consola
  - Archivo `.log` en `~/.ros/log/`
  - Topic `/rosout`

### 4.2 Niveles de Severidad
| Nivel | Descripción |
|-------|-------------|
| `FATAL` | Errores irrecuperables |
| `ERROR` | Fallos críticos |
| `WARN` | Situaciones anómalas recuperables |
| `INFO` | Mensajes informativos (default) |
| `DEBUG` | Detalles para depuración |

**Ejemplo de uso**:
```python
self.get_logger().debug("Mensaje detallado")
self.get_logger().fatal("Error crítico!")
```

---

## 5. Buenas Prácticas
1. **Organización de Launch Files**:
   - Usar subcarpetas `launch/` y `config/`
   - Separar lógica compleja en includes
2. **Parámetros**:
   - Definir valores por defecto significativos
   - Usar callbacks para cambios dinámicos
3. **Logging**:
   - Evitar `DEBUG` en producción
   - Usar `WARN` para problemas recuperables

---

