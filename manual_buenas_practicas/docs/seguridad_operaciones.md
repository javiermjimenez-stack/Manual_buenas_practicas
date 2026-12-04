#### Página 4: `docs/seguridad_operaciones.md` (Operaciones, copias y contraseñas)
```markdown
# Seguridad de las Operaciones y Control de Accesos

La seguridad operacional garantiza el correcto funcionamiento del equipamiento desde su puesta en marcha hasta su mantenimiento diario, actualización y monitorización.

## 1. Procedimientos, actualizaciones y antivirus
* **Documentación de tareas:** Todas las tareas técnicas deben estar documentadas para ejecutarse siempre bajo los mismos criterios.
* **Actualizaciones y parches:** Se deben revisar periódicamente los avisos de seguridad de los fabricantes, evaluar el impacto de cada vulnerabilidad (*bug*), aplicar los parches y verificar el correcto funcionamiento posterior.
* **Control antivirus:** Todos los equipos deben estar integrados en la consola centralizada del antivirus corporativo con análisis periódicos programados.

### Ejemplo de actualización preventiva en servidores Linux
```bash
# Actualizar lista de paquetes y aplicar parches de seguridad
sudo apt update && sudo apt upgrade -y