```markdown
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
```