# Sistema de Generación de Reportes de Admisiones - Universidad de los Llanos

## Descripción

Sistema empresarial desarrollado en Java para la generación automatizada de reportes en formato PDF a partir de datos de admisiones universitarias. La solución implementa Apache Maven como herramienta de gestión de dependencias y construcción del proyecto, Apache PDFBox para la generación de documentos PDF, y MySQL como sistema de gestión de base de datos relacional.

El sistema proporciona una arquitectura modular que incluye scripts SQL para la inicialización y carga masiva de datos, así como utilidades complementarias desarrolladas en Python para la generación programática de instrucciones SQL de inserción.

## Requisitos del Sistema

### Componentes Obligatorios
- Java Development Kit (JDK) 11 o superior
- Apache Maven 3.8 o superior
- MySQL Server 8.x

### Componentes Opcionales
- Python 3.8 o superior (requerido únicamente para la generación de instrucciones INSERT mediante script)

## Configuración de Datos

### Archivos de Entrada
- **Archivo de datos**: `admitidos_unillanos.csv` (ubicado en el directorio raíz del proyecto)
- **Base de datos destino**: `unillanos_admisiones` (MySQL)

## Arquitectura del Proyecto

### Código Fuente (`src/main/java/com/taller/`)
- **`PDFAplicacion.java`**: Clase principal que contiene el método `main`. Orquesta la generación de reportes invocando el módulo `ReportesPDF`.
- **`ReportesPDF.java`**: Componente encargado de establecer la conexión con MySQL y construir las estructuras tabulares del informe en formato PDF.
- **`PDF.java`**: Clase utilitaria para operaciones básicas de PDF (no utilizada en el flujo de ejecución principal).

### Scripts de Base de Datos (`scripts/`)
- **`create_and_load_unillanos.sql`**: Script de inicialización que crea la estructura de base de datos y carga los datos mediante la instrucción `LOAD DATA LOCAL INFILE`.
- **`views_unillanos.sql`**: Definición de vistas SQL para agregaciones por año académico, programa, sede y otras dimensiones de análisis.
- **`generar_insert_admitidos.py`**: Herramienta Python que procesa el archivo CSV y genera el archivo `insert_admitidos_unillanos.sql` con instrucciones INSERT.
- **`insert_admitidos_unillanos.sql`**: Archivo SQL generado automáticamente conteniendo instrucciones de inserción masiva de datos.

### Configuración del Proyecto
- **`pom.xml`**: Descriptor de configuración de Maven que especifica Java 11, dependencias de Apache PDFBox y MySQL Connector/J.

## Configuración de Base de Datos

### Parámetros de Conexión Predeterminados
La aplicación está configurada con los siguientes parámetros de conexión por defecto:
- **Host**: `localhost`
- **Puerto**: `3306`
- **Base de datos**: `unillanos_admisiones`
- **Usuario**: `root`
- **Contraseña**: `1234`

Para modificar estos parámetros, edite los archivos `PDFAplicacion.java` y/o el método `main` de `ReportesPDF.java`.

### Método de Inicialización A: Carga Directa mediante LOAD DATA
Este método permite la carga masiva optimizada de datos desde el archivo CSV.

#### Procedimiento
1. Inicie la consola de MySQL con soporte para carga de archivos locales. Si su cliente lo requiere, active la opción `--local-infile=1`.
2. Ejecute el script de creación e inicialización de la base de datos. Asegúrese de verificar y ajustar la ruta del archivo CSV en el script si es necesario:

```pwsh
# Ejecutar desde el directorio raíz del proyecto
mysql -u root -p --local-infile=1 < scripts/create_and_load_unillanos.sql
```

**Nota Importante**: El script SQL contiene la variable `@csv_path` con la ruta predefinida `C:/Escritorio/Taller PDF/admitidos_unillanos.csv`. Si el archivo se encuentra en una ubicación diferente (por ejemplo, en OneDrive), deberá modificar esta línea con la ruta absoluta correcta, como por ejemplo: `C:/Users/Julia/OneDrive/Escritorio/Taller PDF/admitidos_unillanos.csv`.

3. Opcionalmente, cree las vistas de análisis ejecutando:
```pwsh
mysql -u root -p unillanos_admisiones < scripts/views_unillanos.sql
```

### Método de Inicialización B: Generación de Instrucciones INSERT
Este método alternativo utiliza un script Python para generar instrucciones SQL INSERT individuales.

#### Procedimiento
1. Genere el archivo de instrucciones INSERT desde el archivo CSV:
```pwsh
python scripts/generar_insert_admitidos.py
```

2. Cree la estructura de base de datos (puede omitir o comentar la sección `LOAD DATA` del script):
```pwsh
mysql -u root -p < scripts/create_and_load_unillanos.sql
```

3. Ejecute las instrucciones INSERT generadas:
```pwsh
mysql -u root -p unillanos_admisiones < scripts/insert_admitidos_unillanos.sql
```

4. Cree las vistas de análisis:
```pwsh
mysql -u root -p unillanos_admisiones < scripts/views_unillanos.sql
```

#### Personalización de Rutas
El script Python acepta parámetros para especificar rutas personalizadas:
```pwsh
python scripts/generar_insert_admitidos.py "C:/ruta/personalizada/admitidos_unillanos.csv" "C:/ruta/salida/insert.sql"
```

## Compilación y Ejecución

### Compilación del Proyecto
Ejecute el siguiente comando Maven para compilar el proyecto y generar los artefactos:
```pwsh
mvn clean package
```

### Ejecución de la Aplicación

#### Opción 1: Generación con Ruta Predeterminada
Genera el archivo `reporte_admisiones.pdf` en el directorio de ejecución actual:
```pwsh
mvn org.codehaus.mojo:exec-maven-plugin:3.5.0:java -Dexec.mainClass=com.taller.PDFAplicacion
```

#### Opción 2: Generación con Ruta Personalizada
Especifica una ruta de salida personalizada para el archivo PDF:
```pwsh
mvn org.codehaus.mojo:exec-maven-plugin:3.5.0:java -Dexec.mainClass=com.taller.PDFAplicacion -Dexec.args="C:/Users/Julia/OneDrive/Escritorio/Taller PDF/reporte_admisiones.pdf"
```

#### Opción 3: Ejecución Alternativa
Ejecuta directamente la clase `ReportesPDF`:
```pwsh
mvn org.codehaus.mojo:exec-maven-plugin:3.5.0:java -Dexec.mainClass=com.taller.ReportesPDF -Dexec.args="reporte_admisiones.pdf"
```

## ¿Qué contiene el PDF?
Se generan, como mínimo, estas secciones:
- Título y fecha de generación.
- Reporte #1: Cantidad de admitidos por programa.
- Reporte #2: Hombres y mujeres por facultad (incluye total).

Las tablas se paginan automáticamente si exceden el tamaño de la página.

## Solución de problemas
- `LOCAL INFILE is disabled` o error al cargar CSV: habilite `--local-infile=1` en el cliente y, si es necesario, `local_infile=1` en el servidor MySQL. Si no puede, use la Opción B (INSERTs con Python).
- Problemas de ruta del CSV: edite `@csv_path` en `create_and_load_unillanos.sql` con la ruta real del archivo.
- Error de conexión desde Java: verifique que MySQL esté en ejecución, credenciales correctas y que `unillanos_admisiones` exista. El `pom.xml` ya incluye `useSSL=false` y `allowPublicKeyRetrieval=true` vía la URL configurada en el código.
- Falta de dependencias al ejecutar con `java -jar`: el proyecto no empaca dependencias en el JAR por defecto. Use el comando con `exec-maven-plugin` mostrado arriba o agregue un plugin de `shade` si desea un JAR “fat”.

## Licencia
Proyecto de taller académico. Úsese con el CSV autorizado correspondiente.
