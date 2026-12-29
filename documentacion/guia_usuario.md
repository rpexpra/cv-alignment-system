# Guía de Usuario: Sistema de Alineación de CVs

## Versión 1.0

### 📋 Para Quién es Este Sistema

Este sistema está diseñado para ayudar a usuarios como **Roberto** a:
- Subir y gestionar múltiples versiones de su currículum vitae
- Crear y publicar puestos de trabajo
- Calificar qué tan bien combina su CV con cada puesto
- Generar CVs personalizados alineados a los puestos
- Mantener un historial de todas las acciones realizadas

### 🎯 Accesos Rápidos

| Acción | URL |
|--------|-----|
| Página principal | `http://localhost:5000/` |
| Subir CV | `http://localhost:5000/upload-cv` |
| Nuevo Puesto | `http://localhost:5000/post-job` |
| Calificar Puesto | `http://localhost:5000/calificar/1` |
| Ver Todos los Resultados | `http://localhost:5000/ver-todos` |

### 📤 Paso 1: Subir Tu CV

1. **Haz clic** en "Subir CV" en el menú principal
2. **Selecciona** un archivo de tu computadora:
   - Formatos aceptados: PDF (.pdf), Word (.doc, .docx), Texto (.txt)
   - El archivo debe contener texto legible de tu currículum
3. **Haz clic** en el botón "Subir CV"
4. **Verás** un mensaje de confirmación si fue exitoso
5. **Verás** tu CV en la lista de "Versiones existentes"

**Consejos:**
- Sube tu CV más reciente primero (marcará como "actual")
- Puedes subir múltiples versiones para compararlas
- El sistema evita guardar versiones idénticas

### 📝 Paso 2: Crear Un Puesto de Trabajo

1. **Haz clic** en "Nuevo Puesto" en el menú principal
2. **Completa** el formulario:
   - **Título del Puesto**: Ejemplo: "Desarrollador Full Stack"
   - **Empresa**: Ejemplo: "Tech Solutions"
   - **Descripción**: Ejemplo: "Buscamos desarrollador con experiencia en Python, JavaScript, React..."
   - **Ubicación** (opcional): Ejemplo: "Madrid" o "Remote"
3. **Haz clic** en el botón "Crear Puesto"
4. **Verás** un mensaje de confirmación
5. **El puesto** aparecerá en la lista "Ver Todos"

**Consejos:**
- Sé específico en la descripción para mejores resultados de match
- La ubicación ayuda a filtrar resultados
- Puedes crear tantos puestos como necesites

### 🎯 Paso 3: Calificar Un Puesto Contra Tu CV

1. **Haz clic** en "Calificar Puesto" en el menú principal
2. **Selecciona** un CV de la lista desplegable (verás tus CVs subidos)
3. **Haz clic** en el botón "Calificar y Alinear"
4. **Verás** el resultado:
   - **Porcentaje de match**: Ejemplo: "85%" (cuánto tu CV coincide con el puesto)
   - **Status**: Ejemplo: "high_match" (verde), "medium_match" (naranja), "low_match" (rojo)
   - **Habilidades coincidentes**: Lista de habilidades que tienes y el puesto necesita
   - **Habilidades que desarrollar**: Lista de habilidades que tienes que el puesto requiere
   - **CV alineado**: Tu CV con el bloque de alineación agregado al inicio

**Ejemplo de resultado:**
- **Match**: 82%
- **Status**: high_match (✅ Excelente)
- **Habilidades coincidentes**: Python, SQL, Base de datos, Trabajo en equipo
- **Habilidades que desarrollar**: Figma, Docker, Liderazgo
- **CV alineado**: Tu CV original con un bloque inicial que dice:
  ```
  === ALINEACIÓN CON PUESTO ===
  Habilidades coincidentes detectadas: Python, SQL, Base de datos, Trabajo en equipo
  Habilidades que desarrollar: Figma, Docker, Liderazgo
  ```

**Consejos:**
- Cuanto más alto el percentage, mejor es el fit
- Revisa las "habilidades que desarrollar" para capacitarte
- El CV alineado puedes enviarlo directamente a la empresa

### 📊 Paso 4: Ver Todos los Resultados

1. **Haz clic** en "Ver Todos" en el menú principal
2. **Verás** una tabla con:
   - **Puesto**: Nombre del cargo
   - **Empresa**: Nombre de la empresa
   - **Score**: Porcentaje de match (0-100)
   - **Status**: Estado (high_match/medium_match/low_match)
   - **Fecha**: Cuándo fue creado

**Ejemplo de tabla:**

| Puesto | Empresa | Score | Status | Fecha |
|--------|---------|-------|--------|-------|
| Desarrollador Full Stack | Tech Solutions | 78% | high_match | 24/12/2026 |
| Diseñador Gráfico | Creative Studio | 65% | medium_match | 23/12/2026 |
| Analista de Datos | Data Corp | 42% | low_match | 22/12/2026 |

**Acciones que puedes realizar:**
- Haz clic en "Calificar Puesto" para re-calificar un puesto específico
- Usa la información para mejorar tus CVs futuros
- Observa patrones de qué skills están en demanda

### 💡 Consejos y Mejores Prácticas

#### Para Subir CVs:
- **Usa archivos limpios**: CVs sin formato complejo suelen parsearse mejor
- **Sube versiones**: Si tienes diferentes CVs para diferentes roles, sube todos
- **Nombre significativo**: Aunque el sistema guarda el nombre original, puedes identificarlos por el contenido
- **Actualiza regularmente**: Sube nuevas versiones a medida que adquieres nuevas habilidades

#### Para Crear Puestos:
- **Sé descriptivo**: Cuanto más detalles en la descripción, mejor el match
- **Incluye palabras clave**: Las habilidades técnicas importantes deben aparecer en la descripción
- **Sé realista**: Los scores muy altos (90-100%) pueden indicar descripción demasiado general

#### Para Calificar Matches:
- **Sé honesto**: Usa CVs reales con tus habilidades reales
- **Revisa las habilidades faltantes**: Son oportunidades de capacitación
- **Usa el CV alineado**: El sistema te dice exactamente qué habilidades destacar
- **Toma nota de los patrones**: ¿Qué skills aparecen frecuentemente como "faltantes"?

### 🛠️ Solución de Problemas

#### Problema: No puedo subir mi CV
- **Solución**: Asegúrate de que el archivo no esté dañado y sea un formato compatible (PDF, DOC, TXT)
- **Si persiste**: Intenta convertir el CV a PDF y subir nuevamente

#### Problema: No aparece mi CV en la lista
- **Solución**: Verifica que subiste el archivo correctamente y esperaste el mensaje de confirmación
- **Si persiste**: Revisa la consola del servidor para errores de conexión a la base de datos

#### Problema: El match percentage es muy bajo
- **Solución**: Revisa las "habilidades que desarrollar" y considera cursos de capacitación
- **Acción**: Agrega esas habilidades a tu CV real y sube una nueva versión

#### Problema: No puedo acceder a la aplicación
- **Solución**: Verifica que `python app.py` esté ejecutándose en el fondo
- **Puerto**: Asegúrate de que el puerto 5000 no esté ocupado por otro servicio
- **Conexión**: Verifica que Oracle 19c esté corriendo y accesible

### ❓ Preguntas Frecuentes (FAQ)

**P: ¿Necesito instalar algo en mi computadora?**
R: No, la aplicación corre en el servidor local (tu computadora) y solo necesitas un navegador web.

**P: ¿Mis datos son seguros?**
R: Sí, los datos se guardan en tu Oracle 19c local. La aplicación no sube datos a servidores externos.

**P: ¿Puedo usar esto para múltiples usuarios?**
R: La versión actual está diseñada para el usuario "roberto". Versiones futuras soportarán múltiples usuarios.

**P: ¿Qué pasa si se corta la conexión a la base de datos?**
R: La aplicación cambiará automáticamente al "modo demo" y los datos se guardarán temporalmente. Al reconectar, los datos se migrarán a la base de datos.

**P: ¿Puedo exportar mis datos?**
R: Actualmente los datos se visualizan en la web. Versiones futuras incluirán funciones de exportación.

### 📞 Soporte y Ayuda

**Para problemas técnicos:**
- Revisa la consola donde se ejecuta `python app.py` para ver mensajes de error
- Verifica que Oracle 19c esté corriendo
- Verifica que el puerto 5000 no esté ocupado por otro servicio

**Para sugerencias de mejora:**
- Los comentarios y retroalimentación son bienvenidos para mejorar el sistema
- Las nuevas funcionalidades se planean en la Versión 2.0

**Fecha de última actualización**: 29 de diciembre de 2026  
**Versión**: 1.0  
**Desarrollado para**: Roberto  
**Soporte**: Sistema interno

---
*Esta guía forma parte del documento completo del sistema de alineación de CVs y calificación de puestos.*  
*Para documentación técnica detallada, consulta los archivos `especificacion_sistema.md`, `especificacion_base_datos.md` y `especificacion_aplicacion.md`.*

---
*Documento generado el 29 de diciembre de 2026*  
*Versión: 1.0*  
*Desarrollado para: Roberto*  
*Soporte: Sistema interno*

---
*Documento generado el 29 de diciembre de 2026*
*Versión: 1.0*
*Desarrollado para: Roberto*
*Soporte: Sistema interno*

---
*Documento generado el 29 de diciembre de 2026*
*Versión: 1.0*
*Desarrollado para: Roberto*
*Soporte: Sistema interno*

---
*Documento generado el 29 de diciembre de 2026*
*Versión: 1.0*
*Desarrollado para: Roberto*
*Soporte: Sistema interno*