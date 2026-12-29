# Especificación de la Aplicación Flask

## Versión 1.0

### 1. Información General

- **Nombre**: Sistema de Alineación de CVs y Calificación de Puestos
- **Versión**: 1.0
- **Autor**: Roberto
- **Fecha**: 29 de diciembre de 2026
- **Entorno**: Desarrollo Local

### 2. Descripción General

Aplicación web construida con Flask que permite:
- Subir múltiples versiones de CVs (PDF, DOC, TXT)
- Crear y gestionar puestos de trabajo
- Calcular el porcentaje de match entre CVs y puestos
- Generar CVs alineados resaltando habilidades coincidentes y faltantes
- Clasificar puestos en: high_match, medium_match, low_match
- Mantener historial completo de acciones del usuario

### 2. Arquitectura

#### Diagrama de Capas
```
Nivel 1: Presentación (HTML/Templates)
Nivel 2: Lógica de Negocio (Python/Flask)
Nivel 3: Persistencia (Oracle 19c)
```

#### Flujo de Datos
1. Usuario accede a la aplicación vía HTTP/HTTPS
2. Flask recibe la petición HTTP
3. Validación de entrada de datos
4. Conexión a Oracle 19c mediante oracledb
5. Ejecución de queries SQL
5. Procesamiento de lógica de match (calculate_match)
6. Generación de CV alineado (align_cv_to_job)
7. Almacenamiento de resultados en BD
8. Respuesta HTTP con datos renderizados

### 3. Estructura de Archivos

```
C:\Users\Roberto\Documents\Proyecto predeterminado\CV\app\
├── app.py              # Aplicación principal Flask
├── templates/          # Plantillas HTML
│   ├── base.html       # Layout base con navegación
│   ├── index.html      # Página principal
│   ├── upload_cv.html  # Subir CV
│   ├── post_job.html   # Crear puesto
│   ├── calificar.html  # Calificar match
│   └── ver_todos.html  # Ver resultados
├── __pycache__/        # Archivos compilados Python
└── documentacion/      # Documentos de especificación
```

### 4. Rutas HTTP (Endpoints)

| Método | Ruta | Descripción | Retorna |
|--------|------|-------------|---------|
| GET | `/` | Página principal con menú | HTML |
| GET/POST | `/upload-cv` | Subir CVs | HTML + Redirect |
| GET/POST | `/post-job` | Crear puestos de trabajo | HTML + Redirect |
| GET/POST | `/calificar/<int:job_id>` | Calificar match CV-puesto | HTML + Redirect |
| GET | `/ver-todos` | Ver todos los resultados | HTML |

#### `/` (Página Principal)
- Muestra el menú de navegación
- Enlaces a las 4 funcionalidades principales
- Mensajes flash de estado

#### `/upload-cv` (Subir CV)
- Formulario con campo file input (acept: .pdf, .doc, .docx, .txt)
- Botón "Subir CV"
- Lista de versiones existentes
- Flash messages de éxito/Error

#### `/post-job` (Crear Puesto)
- Formulario con campos: title (required), company (required), description (required), location (opcional)
- Botón "Crear Puesto"
- Flash messages de éxito/Error

#### `/calificar/<int:job_id>` (Calificar)
- Formulario con selector de CV (dropdown)
- Botón "Calificar y Alinear"
- Muestra job details y CV versions disponibles
- Flash messages de resultado

#### `/ver-todos` (Ver Todos)
- Tabla con columnas: Puesto, Empresa, Score, Status, Fecha
- Lista de todos los postes con matches
- Flash messages si no hay datos
- Enlaces a las otras funcionalidades

### 5. Lógica de Negocio

#### Función: calculate_match(cv_content, job_description)
```python
def calculate_match(cv_content, job_description):
    """
    Calcula el porcentaje de match entre CV y descripción de puesto.
    
    Parámetros:
    - cv_content: Texto contenido del CV
    - job_description: Texto descripción del puesto
    
    Retorna:
    - match_percentage: float (0-100, redondeado a 2 decimales)
    - matched_skills: lista de habilidades coincidentes
    - missing_skills: lista de habilidades que faltan
    """
```
- Normaliza texto eliminando caracteres especiales
- Convierte a minúsculas para comparación
- Separa en palabras individuales
- Elimina stop words en español
- Calcula intersección entre palabras CV y palabras job
- Devuelve porcentaje sobre total de palabras job
- Lista de habilidades coincidentes y faltantes

#### Función: align_cv_to_job(cv_content, job_description, matched_skills, missing_skills)
```python
def align_cv_to_job(cv_content, job_description, matched_skills, missing_skills):
    """
    Genera un CV alineado al puesto resaltando habilidades coincidentes.
    
    Parámetros:
    - cv_content: Texto CV original
    - job_description: Texto descripción del puesto
    - matched_skills: Lista habilidades coincidentes
    - missing_skills: Lista habilidades faltantes
    
    Retorna:
    - aligned_cv: Texto CV con bloque de alineación agregado
    """
```
- Agrega bloque inicial: "=== ALINEACIÓN CON PUESTO ==="
- Incluye lista de habilidades coincidentes
- Incluye lista de habilidades que desarrollar
- Inserta al principio del CV (después de RESUMEN o EXPERIENCIA, o al inicio)
- Retorna CV modificado como string

#### Lógica de Clasificación
```python
def clasificar_status(score):
    if score >= 70:
        return 'high_match', 'green'
    elif score >= 40:
        return 'medium_match', 'orange'
    else:
        return 'low_match', 'red'
```

#### Flujo de Calificación
1. Usuario selecciona versión CV en formulario
2. Se lee contenido CV de BD
3. Se calcula match_percentage usando calculate_match()
4. Se genera CV alineado usando align_cv_to_job()
5. Se guarda match en tabla cv_job_matches
6. Se actualiza puesto job_postings con score, match_percentage, status
7. Se registra en user_history
8. Flash message con resultado: "Calificación completada! Match: XX% - Status: YYY"

### 5. Templates (Plantillas HTML)

#### base.html
- Layout base con estructura HTML5
- Menú de navegación con 4 enlaces
- Sistema flash messages (success/error)
- Bloque content dynamic
- Footer opcional

#### upload_cv.html
- Título: "Subir CV"
- Formulario: `<form method="POST" enctype="multipart/form-data">`
- Input file: `<input type="file" name="cv_file" accept=".pdf,.doc,.docx,.txt" required>`
- Botón submit: "Subir CV"
- Lista desplegable de versiones existentes
- Flash messages area

#### post_job.html
- Formulario con campos obligatorios: title, company, description
- Campo opcional: location
- Botón "Crear Puesto"
- Enlace "Cancelar" a página principal

#### calificar.html
- Mostrar detalles del puesto (title, company, description)
- Dropdown selector de versiones CV
- Botón "Calificar y Alinear"
- Muestra matches existentes si los hay
- Flash messages de resultado

#### ver_todos.html
- Tabla con cabeceras: Puesto, Empresa, Score, Status, Fecha
- Filas con datos de cada puesto
- Flash messages si no hay datos
- Enlaces a upload-cv y post-job

### 6. Manejo de Errores

#### Tipos de Errores Comunes
1. **Error de Conexión Oracle**: Si no hay BD disponible, aplicación funciona en modo demo
2. **Error de Formulario**: Campos obligatorios no llenos
3. **Error de Base de Datos**: Duplicados, constraints violadas
4. **Error de Archivo**: Formato no soportado, archivo corrupto
5. **Error de Sesión**: Datos caducados, reiniciar sesión

#### Manejo en el Código
```python
try:
    # Operación crítica
    resultado = operacion_critica()
    flash('Éxito', 'success')
except Exception as e:
    print(f"Error: {e}")
    flash('Error inesperado. Intente de nuevo.', 'error')
```

### 7. Configuración

#### Variables de Entorno
```
DB_URL=//localhost:1521/orclpdb1    # Cadena de conexión Oracle
DB_USER=roberto                     # Usuario base de datos
DB_PASSWORD=Cadena99#               # Contraseña Oracle
SECRET_KEY=cv-alignment-secret      # Clave para sesiones Flask
PORT=5000                           # Puerto del servidor
```

#### Configuración del Servidor
```bash
# Ejecutar aplicación
cd /ruta/proyecto
python app.py

# O usando variables de entorno
export DB_URL=//localhost:1521/orclpdb1
export DB_USER=roberto
export DB_PASSWORD=Cadena99#
python app.py
```

#### Puertos
- Puerto por defecto: 5000
- Puede configurarse mediante variable PORT o variable de entorno

### 8. Dependencias

#### Python Packages Requeridos
```bash
pip install flask
pip install flask
pip install oracledb
```

#### Sistema Operativo
- Windows 10/11 (probado)
- Linux (probado en algunas distribuciones)
- macOS (probado)

#### Navegadores Compatibles
- Chrome 80+
- Firefox 70+
- Edge 85+
- Safari 13+

### 9. Consideraciones de Rendimiento

#### Limitaciones
- Flask development server no es para producción
- Oracle 19c connections tienen límite de sesiones
- Match algorithm es O(n*m) complejidad simple
- Archivos grandes (>1MB) pueden tardar más en procesarse

#### Optimizaciones
- Usar connection pooling si es necesario
- Cache de resultados de match frecuentes
- Paginación en listas grandes
- Compresión de respuestas HTML

### 10. Pruebas Realizadas

#### Casos de Prueba Aprobados
1. Subir CV válido → Se guarda en BD ✅
2. Subir CV duplicado → Mensaje de error amigable ✅
3. Crear puesto → Se guarda en BD ✅
4. Calificar match → Percentage calculado ✅
5. CV alineado → Generado correctamente ✅
6. Ver todos → Muestra datos de BD ✅
7. Conexión caída → Modo demo activado ✅

#### Casos de Prueba Pendientes
1. Carga masiva de CVs (100+)
2. Concurrencia multiple users
3. Archive types exóticos
4. Integración API externa
5. Performance bajo carga

### 11. Roadmap (Próximas Versiones)

#### Versión 2.0 Planificada
- Mejorar algoritmo de match con semantica semántica
- Agregar sistema de roles de usuario multiples
- Interfaz responsive para dispositivos móviles
- API REST para integración externa
- Panel de administración visual
- Reportes estadísticos generados

#### Versión 3.0 Planificada
- Integración con servicios externos (LinkedIn, Indeed)
- Sistema de recomendaciones automáticas
- Importación/exportación de datos masivos
- Autenticación OAuth2
- Dockerización para despliegue fácil

---
*Especificación generada el 29 de diciembre de 2026*
*Versión: 1.0*
*Desarrollado para: Roberto - Sistema de Alineación de CVs*
*Base de Datos: Oracle 19c con usuario roberto*