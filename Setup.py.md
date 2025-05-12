# `setup.py`  
Archivo esencial para configurar y distribuir paquetes Python, especialmente útil en proyectos que incluyen recursos adicionales como archivos de configuración, modelos 3D, o scripts de lanzamiento (común en entornos como ROS) .  

---

## Librerías necesarias  
Importa herramientas para gestionar paquetes, rutas y archivos globales:  
```python
from setuptools import find_packages, setup  # Herramientas de setuptools para distribución 
import os  # Manipulación de rutas del sistema
from glob import glob  # Búsqueda de archivos con patrones
```  

---

## Inclusión de recursos adicionales  
### Archivos `.launch.py`  
Incluye todos los archivos de la carpeta `launch` para su distribución:  
```python
(os.path.join('share', package_name, 'launch'), glob('launch/*')),
```  
> **Nota**: Asegúrate de reemplazar `package_name` con el nombre real de tu paquete.  

### Archivos `.urdf.xacro` y `meshes`  
Incluye modelos URDF y mallas 3D desde las carpetas `urdf` y `meshes`:  
```python
(os.path.join('share', package_name, 'urdf'), glob('urdf/*')),  # Modelos URDF
(os.path.join('share', package_name, 'meshes'), glob('meshes/*')),  # Mallas 3D
```  

---

## Ejemplo completo de `setup()`  
Configuración básica para un paquete Python con dependencias y recursos adicionales:  
```python
setup(
    name=package_name,  # Nombre del paquete
    version='0.0.0',  # Versión inicial
    packages=find_packages(exclude=['test']),  # Incluye paquetes Python (excluye tests)
    data_files=[
        ('share/ament_index/resource_index/packages',
            ['resource/' + package_name]),  # Índice de recursos de Ament (ROS 2)
        ('share/' + package_name, ['package.xml']),  # Metadatos del paquete
        (os.path.join('share', package_name, 'launch'), glob('launch/*')),  # Archivos launch
        (os.path.join('share', package_name, 'urdf'), glob('urdf/*')),  # Modelos URDF
        (os.path.join('share', package_name, 'meshes'), glob('meshes/*')),  # Mallas 3D
    ],
    install_requires=['setuptools'],  # Dependencias mínimas
    zip_safe=True,  # Permite instalación segura en entornos virtuales
    maintainer='ale',  # Responsable del paquete
    maintainer_email='ale@todo.todo',  # Contacto del mantenedor
    description='TODO: Package description',  # Breve descripción
    license='TODO: License declaration',  # Licencia del paquete
    tests_require=['pytest'],  # Herramientas para pruebas
    entry_points={  # Puntos de entrada para scripts ejecutables
        'console_scripts': [
        ],
    },
)
```  

---

> **Recomendación**: Personaliza los campos como `name`, `version`, y `license` según las necesidades de tu proyecto.