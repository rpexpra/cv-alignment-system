# Sistema de Alineación de CVs y Calificación de Puestos

## Estado Actual
La aplicación Flask ha sido creada y configurada en: `C:\Users\Roberto\Documents\Proyecto predeterminado\CV\app`

### Lo que está funcionando:
- Aplicación Flask que se inicia en modo demo si no hay conexión a BD Oracle
- Rutas completas para: subir CVs, crear puestos de trabajo, calificar matches
- Lógica de alineamiento de habilidades entre CV y descripción de puesto
- Generación de CVs alineados resaltando habilidades coincidentes
- Plantillas HTML para todas las vistas

### Lo que requiere configuración del usuario:

## 1. Configurar la conexión a Oracle

La aplicación intenta conectarse a la BD Oracle con estas credenciales por defecto:
- URL: `//localhost:1521/orclpdb1`
- Usuario: `roberto`
- Contraseña: `roberto`

### Para conectar correctamente:

#### Opción A: Crear usuario roberto en Oracle

Ejecuta estos comandos en SQL*Plus o tu herramienta de BD preferida:

```sql
-- Conectar como sysdba
CONNECT / AS SYSDBA

-- Crear/desbloquear usuario
ALTER USER roberto ACCOUNT UNLOCK;
ALTER USER roberto IDENTIFIED BY TUA_CONTRASEÑA_SEGURA;
GRANT CONNECT, RESOURCE TO roberto;

-- Otorgar permisos adicionales si es necesario
GRANT CREATE VIEW TO roberto;
```

#### Opción B: Usar usuario SYSTEM (si está desbloqueado)

Si la cuenta SYSTEM tiene acceso:
1. Modificar `app.py` para usar `user='system', password='system'` (o las credenciales correctas)
2. O desbloquear SYSTEM: `ALTER USER SYSTEM ACCOUNT UNLOCK;`

#### Opción C: Usar modo demo (funcionalidad completa sin BD)

La aplicación funciona completamente en modo demo sin necesidad de configuración Oracle:
- Los CVs y puestos se guardan en memoria temporal
- La lógica de alineamiento de habilidades funciona
- Las plantillas HTML están disponibles

## 2. Instalar dependencias Oracle (si usas BD)

Si deseas usar la conexión real a Oracle, instala el conector:

```bash
pip install oracledb
```

Asegúrate de que tu entorno tenga las bibliotecas necesarias o usa el instalador:
- `pip install oracledb` (versión thin, no requiere cliente Oracle)

## 3. Configurar variables de entorno (opcional)

Puedes establecer estas variables antes de ejecutar la aplicación:

```bash
set DB_URL=//localhost:1521/orclpdb1
set DB_USER=roberto
set DB_PASSWORD=TU_CONTRASEÑA
```

O editando directamente el archivo `app.py` para modificar las líneas de configuración.

## 4. Estructurar las tablas en Oracle (si usas BD)

La función `init_db()` en `app.py` intenta crear las tablas automáticamente, pero requiere:
- Permisos de DDL para el usuario
- O ejecutar manualmente los scripts SQL que aparecen en el código

## 5. Ejecutar la aplicación

```bash
cd C:\Users\Roberto\Documents\Proyecto predeterminado\CV\app
python app.py
```

La aplicación estará disponible en: `http://localhost:5000`

Puedes cambiar el puerto con la variable de entorno PORT.

## Funcionalidades de la Aplicación

### 1. Subir CV
- Selecciona un archivo PDF, DOC o TXT
- El sistema guarda el contenido y calcula un hash
- Evita duplicados de versiones
- Historial de subidas registrado

### 2. Nuevo Puesto de Trabajo
- Ingresar título, empresa y descripción
- El sistema guarda en BD o modo demo
- Permite calificar después

### 3. Calificar y Alinear
- Seleccionar un CV y un puesto
- El sistema calcula el porcentaje de match basándose en habilidades
- Genera un CV alineado resaltando:
  * Habilidades coincidentes detectadas
  * Habilidades que desarrollar
- Asigna status: high_match (>=70%), medium_match (40-70%), low_match (<40%)

### 4. Ver Todos los Resultados
- Lista todos los puestos con sus scores y status
- Muestra matches anteriores

## 5. Equipo de Desarrollo (mencionado en requerimientos)

El sistema está diseñado para ser utilizado por un equipo con estos roles:
- **Analista de Sistemas**: Configurar bases de datos e integraciones
- **Desarrollador**: Mantener y mejorar la lógica de alineamiento
- **Diseñador Web**: UI/UX de las plantillas HTML
- **Líder de Proyecto**: Coordinar tareas y despliegues

## Próximos Pasos Recomendados

1. Configurar Oracle: Ejecutar los scripts SQL para crear el usuario roberto y las tablas
2. Probar la conexión: Ejecutar la aplicación y verificar que se conecte a la BD
3. Subir CVs reales: Usar archivos de currículum reales para probar el alineamiento
4. Crear puestos de trabajo: Ingresar descripciones reales de puestos
5. Calibrar matches: Probar la lógica de alineamiento y ajustar los stop words si es necesario

## Estructura de Archivos

```
CV/
├── app/
│   ├── app.py          # Aplicación principal Flask
│   ├── templates/      # Plantillas HTML
│   │   ├── base.html
│   │   ├── upload_cv.html
│   │   ├── post_job.html
│   │   ├── calificar.html
│   │   └── ver_todos.html
│   └── INSTRUCCIONES.md (este archivo)
└── Proyecto predeterminado/
```

---
*Desarrollado como solicitud para crear una aplicación de alineamiento de CVs con calificación ATS.*