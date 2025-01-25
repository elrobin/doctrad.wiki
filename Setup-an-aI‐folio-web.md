# Tutorial: Configuración de un sitio web con Jekyll usando la plantilla Al-Folio

Este tutorial explica paso a paso cómo configurar y ejecutar un sitio web basado en Jekyll utilizando la plantilla Al-Folio. Además, incluye una sección con los problemas más comunes y sus soluciones.

---

## **1. Requisitos previos: Instalaciones necesarias**
Antes de clonar el repositorio y configurar el sitio web, debes instalar las siguientes herramientas en tu ordenador:

### **1.1. Ruby y DevKit**
1. Abre tu navegador y visita [[rubyinstaller.org](https://rubyinstaller.org/)](https://rubyinstaller.org/).
2. Descarga la versión adecuada de Ruby para tu sistema operativo (asegúrate de elegir la versión con DevKit incluido).
3. Ejecuta el instalador y sigue estos pasos:
   - Marca la opción **Add Ruby executables to your PATH**.
   - Finaliza la instalación y sigue las instrucciones para configurar DevKit (se abrirá una terminal donde deberás aceptar y continuar).

4. Verifica que Ruby está correctamente instalado:
   - Abre la línea de comandos (puedes buscar "cmd" en el Menú Inicio).
   - Escribe:
     ```bash
     ruby --version
     ```
     Deberías ver algo como `ruby 3.x.x`.

### **1.2. Node.js**
Node.js es necesario para manejar dependencias de JavaScript.
1. Abre tu navegador y visita [[nodejs.org](https://nodejs.org/)](https://nodejs.org/).
2. Descarga la versión LTS recomendada.
3. Ejecuta el instalador y sigue los pasos:
   - Marca la opción para agregar Node.js al PATH.
4. Verifica que Node.js está correctamente instalado:
   - Abre la línea de comandos y escribe:
     ```bash
     node --version
     ```
     Deberías ver algo como `v16.x.x` o superior.

### **1.3. Python y Jupyter Notebook (opcional)**
Si planeas utilizar Jupyter Notebooks en tu sitio web:
1. Abre tu navegador y visita [[python.org](https://python.org/)](https://python.org/).
2. Descarga el instalador de Python.
3. Ejecuta el instalador y sigue estos pasos:
   - Marca la opción **Add Python to PATH**.
   - Marca la opción **Use admin privileges when installing py.exe**.
   - Completa la instalación.
4. Abre la línea de comandos y escribe:
   ```bash
   python --version
   ```
   Deberías ver algo como `Python 3.x.x`.
5. Instala Jupyter Notebook:
   ```bash
   pip install notebook
   ```
6. Verifica la instalación de Jupyter escribiendo:
   ```bash
   jupyter --version
   ```

---

## **2. Clonar el repositorio y configurar el sitio**

### **2.1. Clonar el repositorio**
1. Abre la línea de comandos (cmd o PowerShell).
2. Navega al directorio donde quieras guardar el proyecto. Por ejemplo:
   ```bash
   cd C:\Users\tu_usuario\Documents\Projects
   ```
3. Clona el repositorio desde GitHub escribiendo:
   ```bash
   git clone https://github.com/alshedivat/al-folio.git nombre-del-proyecto
   ```
4. Cambia al directorio del proyecto:
   ```bash
   cd nombre-del-proyecto
   ```

### **2.2. Instalar dependencias**
1. Instala las dependencias necesarias escribiendo:
   ```bash
   bundle install
   ```
   Esto instalará todas las gemas necesarias para el proyecto.

### **2.3. Ejecutar el servidor local**
1. Inicia el servidor local con el siguiente comando:
   ```bash
   bundle exec jekyll serve
   ```
2. Espera a que el proceso termine y anote la URL proporcionada (generalmente `http://127.0.0.1:4000/`).
3. Abre la URL en tu navegador para ver el sitio web funcionando.

---

## **3. Posibles problemas y soluciones**

### **3.1. Problema: Warnings de `fiddle/import` o `to_time`
- **Descripción:** Aparecen mensajes indicando que algunas gemas o métodos están en desuso.
- **Solución:** Puedes ignorar estos warnings, ya que no afectan el funcionamiento del sitio.

### **3.2. Problema: Deprecation Warnings de Sass**
- **Descripción:** Mensajes sobre `@import` o funciones globales en Sass que están en desuso.
- **Solución:** 
  - Actualizar los archivos `.scss` para usar `@use` en lugar de `@import`.
  - Por ahora, puedes ignorarlos.

### **3.3. Problema: "No such file or directory - jupyter"**
- **Descripción:** Jekyll intenta procesar un archivo de Jupyter Notebook pero no encuentra el binario de Jupyter.
- **Solución:**
  - Instala Jupyter Notebook siguiendo los pasos en la sección 1.3.
  - Si no necesitas Jupyter, elimina o comenta las referencias al plugin en `_config.yml` y `Gemfile`:
    ```yaml
    # plugins:
    #   - jekyll-jupyter-notebook
    ```

### **3.4. Problema: Archivos faltantes**
- **Descripción:** Mensajes de error indicando que ciertos archivos (`.js`, `.img`) no se encuentran.
- **Solución:**
  1. Verifica que los archivos mencionados existen en las carpetas correspondientes.
  2. Si no están, elimina las referencias a ellos en los archivos de configuración o código fuente.

### **3.5. Problema: "Terser Exception: SyntaxError"**
- **Descripción:** Errores de sintaxis al minificar archivos `.js`.
- **Solución:**
  - Verifica y corrige los archivos `.js` mencionados.
  - Si necesitas deshabilitar el minificado temporalmente, edita `_config.yml`:
    ```yaml
    minify_js: false
    ```

### **3.6. Problema: Advertencia sobre `wdm` en Windows**
- **Descripción:** Mensaje sugeriendo instalar `wdm` para mejorar el rendimiento.
- **Solución:**
  1. Abre el archivo `Gemfile` y agrega:
     ```ruby
     gem 'wdm', '>= 0.1.0', :platforms => [:mingw, :mswin]
     ```
  2. Ejecuta:
     ```bash
     bundle install
     ```

---

## **4. Conclusión**
Este tutorial te permite configurar y ejecutar un sitio web basado en Jekyll con la plantilla Al-Folio, resolviendo los problemas comunes encontrados durante el proceso. Si tienes dudas o encuentras errores adicionales, consulta la [[documentación oficial de Jekyll](https://jekyllrb.com/docs/)](https://jekyllrb.com/docs/).