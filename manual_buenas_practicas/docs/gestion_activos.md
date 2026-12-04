# Gestión de los Activos

El objetivo de estas medidas es identificar todos los activos de la organización y definir las responsabilidades de protección sobre ellos, abarcando desde el inventario hasta los usos aceptables.

## 1. Identificación y clasificación de la información
Son muchos los activos que se gestionan en un departamento de informática: ordenadores personales, teléfonos móviles corporativos, tabletas, portátiles, servidores, aplicaciones software y periféricos.

Para proteger la información según su criticidad y cumplimiento legal, se deben aplicar políticas que definan:

1. **Ubicaciones y dispositivos permitidos** para el almacenamiento y uso de datos según su criticidad.
2. **Cifrado** de información crítica tanto en tránsito como en almacenamiento.
3. **Control de acceso** mediante permisos por roles y contraseñas robustas.
4. **Control de soportes externos**, dispositivos móviles, tabletas y servicios en la nube.
5. **Destrucción segura** de la información una vez terminada su vida útil.
6. **Copias de seguridad** y planes de recuperación ante desastres.
7. **Archivado seguro** de registros de actividad como garantía de cumplimiento normativo.

## 2. Gestión de la configuración (CMDB)
Una vez identificados los activos críticos, se debe diseñar y mantener una **Base de Datos de Gestión de Configuración (CMDB)** que registre los elementos necesarios para prestar cada servicio y la relación entre ellos.

### Ejemplo de registro de activo en formato JSON (CMDB)
```json
{
  "id_activo": "SRV-PROD-01",
  "tipo": "Servidor de Base de Datos",
  "sistema_operativo": "Ubuntu Server 22.04 LTS",
  "criticidad": "Alta",
  "responsable": "Departamento de Sistemas",
  "cifrado_disco": true,
  "ultima_auditoria": "2026-11-15"
}