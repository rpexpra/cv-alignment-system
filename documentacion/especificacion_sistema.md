# Especificación del Sistema: Alineación de CVs y Calificación de Puestos

## Versión 1.0

### 1. Descripción General
Sistema web para la alineación de currículums vitae (CVs) con puestos de trabajo, calculando el porcentaje de match basándose en habilidades y generando CVs alineados para envío a empresas. El sistema utiliza una base de datos Oracle para persistencia de datos.

### 2. Objetivos
- Permitir subir múltiples versiones de CV
- Crear y gestionar puestos de trabajo
- Calcular el porcentaje de compatibilidad entre CV y puesto
- Generar CVs alineados resaltando habilidades coincidentes y faltantes
- Clasificar puestos en: high_match (>=70%), medium_match (40-70%), low_match (<40%)
- Mantener historial de acciones del usuario "roberto"

### 3. Público Objetivo
- **Analista de Sistemas**: Configuración de base de datos e integraciones
- **Desarrollador**: Mantener y mejorar la lógica de alineamiento
- **Diseñador Web**: UI/UX de las interfaces
- **Líder de Proyecto**: Coordinación y despliegues

### 5. Tecnologías Utilizadas
- **Frontend**: Flask (Python), HTML5, CSS3
- **Backend**: Python 3.15, Flask, oracledb
- **Base de Datos**: Oracle 19c
- **Control de Versiones**: Git
- **Despliegue**: Servidor local (desarrollo)

### 6. Arquitectura del Sistema
```
Cliente (Navegador Web)
       ↓ HTTP Requests
Capa de Presentación (Flask Templates)
       ↓ Validación y Procesamiento
Lógica de Negocio (Python)
       ↓ consultas SQL
Capa de Datos (Oracle 19c)
       ↓ Results
Respuestas HTTP
```

### 7. Flujo de Trabajo del Usuario

1. **Acceso**: Usuario visita `http://localhost:5000`
2. **Subir CV**: Selecciona un archivo (PDF, DOC, TXT) → Se guarda en BD
3. **Crear Puesto**: Ingresa título, empresa y descripción → Se guarda en BD
4. **Calificar**: Selecciona un CV y un puesto → Se calcula match percentage
5. **Ver Resultados**: Ve lista de puestos con scores y status

### 8. URLs de la Aplicación
- `http://localhost:5000/` - Página principal
- `http://localhost:5000/upload-cv` - Subir CV
- `http://localhost:5000/post-job` - Crear puesto
- `http://localhost:5000/calificar/1` - Calificar puesto
- `http://localhost:5000/ver-todos` - Ver todos los resultados

### 9. Estructura de Datos en Oracle

#### Tabla: cv_versions
- id: Número autoincremental (PK)
- user_name: VARCHAR2(100), default 'ROBERTO'
- original_filename: VARCHAR2(255)
- cv_content: CLOB (contenido del CV)
- cv_hash: VARCHAR2(64) UNIQUE (hash del contenido)
- version_date: TIMESTAMP DEFAULT CURRENT_TIMESTAMP
- is_current: NUMBER DEFAULT 0

#### Tabla: job_postings
- id: Número autoincremental (PK)
- title: VARCHAR2(200) (título del puesto)
- company: VARCHAR2(200) (empresa)
- description: CLOB (descripción del puesto)
- location: VARCHAR2(200) (ubicación)
- score: NUMBER DEFAULT 0 (porcentaje match)
- match_percentage: NUMBER DEFAULT 0 (porcentaje exacto)
- status: VARCHAR2(50) ('pending', 'high_match', 'medium_match', 'low_match')
- created_at: TIMESTAMP DEFAULT CURRENT_TIMESTAMP

#### Tabla: cv_job_matches
- id: Número autoincremental (PK)
- cv_version_id: NUMBER FK → cv_versions(id)
- job_posting_id: NUMBER FK → job_postings(id)
- match_score: NUMBER (0-100)
- matched_skills: CLOB (habilidades coincidentes)
- missing_skills: CLOB (habilidades que desarrollar)
- aligned_cv_content: CLOB (CV alineado)
- match_date: TIMESTAMP DEFAULT CURRENT_TIMESTAMP

#### Tabla: user_history
- id: Número autoincremental (PK)
- user_name: VARCHAR2(100) ('roberto')
- action: VARCHAR2(100) ('upload_cv', 'post_job', 'calibrate')
- entity_type: VARCHAR2(100) ('cv', 'job', 'company')
- entity_id: NUMBER
- details: CLOB (descripción de la acción)
- timestamp: TIMESTAMP DEFAULT CURRENT_TIMESTAMP

### 10. Lógica de Match (Algoritmo)

```python
def calculate_match(cv_content, job_description):
    # Normalizar textos
    cv_text = re.sub(r'[^\w\s]', '', str(cv_content).lower())
    job_text = re.sub(r'[^\w\s]', '', str(job_description).lower())
    
    # Extraer palabras
    cv_words = set(cv_text.split())
    job_words = set(job_text.split())
    
    # Palabras vacías (stop words) en español
    stop_words = {'el', 'la', 'de', 'en', 'y', 'a', 'por', 'para', 'con', 'su', 'sus',
                  'un', 'una', 'unos', 'unas', 'se', 'nos', 'les', 'me', 'te', 'le',
                  'nosotros', 'vosotros', 'ellos', 'ellas', 'mí', 'ti', 'sí',
                  'quién', 'cuál', 'cuánto', 'cuando', 'dónde', 'por qué'}
    
    # Eliminar stop words
    cv_words = cv_words - stop_words
    job_words = job_words - stop_words
    
    # Calcular intersección
    if not cv_words or not job_words:
        return 0.0, [], []
    
    matched = cv_words.intersection(job_words)
    match_count = len(matched)
    total_job_words = len(job_words)
    
    match_percentage = (match_count / total_job_words) * 100 if total_job_words > 0 else 0
    
    matched_skills = list(matched)
    missing_skills = list(job_words - cv_words)
    
    return round(match_percentage, 2), matched_skills, missing_skills
```

### 11. Criterios de Clasificación
- **high_match**: score >= 70% (buen fit, CV listo para enviar)
- **medium_match**: 40% <= score < 70% (fit parcial, requiere capacitación)
- **low_match**: score < 40% (mal fit, no recomendado)

### 12. Generación de CV Alineado
La función `align_cv_to_job()` agrega un bloque inicial al CV que incluye:
- Título: "=== ALINEACIÓN CON PUESTO ==="
- Habilidades coincidentes detectadas: [lista]
- Habilidades que desarrollar: [lista]

### 13. Requisitos del Sistema

#### Requisitos Mínimos
- Python 3.15+
- Oracle 19c Client o oracledb Python package
- Puerto 5000 disponible
- Navegador web moderno

#### Recomendados
- Oracle 19c Server
- Espacio en disco: 100MB mínimo
- Memoria RAM: 512MB mínimo

### 15. Variables de Entorno
```
DB_URL=//localhost:1521/orclpdb1
DB_USER=roberto
DB_PASSWORD=Cadena99#
SECRET_KEY=cv-alignment-secret
PORT=5000
```

### 16. Limitaciones Conocidas
- La aplicación requiere conexión a Oracle 19c
- El algoritmo de match basa en palabras clave, no en semantics profundas
- La UI es funcional pero básica (versión 1.0)
- Soporta archivos de texto, no procesa formato complejo sin extraer texto

### 17. Próximas Versiones (Roadmap)
- **V2**: Mejorar algoritmo de match con semantica
- **V2**: Agregar sistema de roles de usuario multiples
- **V2**: Interfaz responsive para dispositivos móviles
- **V2**: API REST para integración externa
- **V2**: Panel de administración visual

### 18. Contacto y Soporte
- Desarrollado para: Roberto
- Propósito: Evaluación técnica y sistemal de alineación CV-puesto
- Base de datos: Oracle 19c con usuario roberto
- Versión: 1.0.0

---
*Documento generado el 29 de diciembre de 2026*
*Versión: 1.0*
*Estado: Documento base para la Versión 1 del sistema*