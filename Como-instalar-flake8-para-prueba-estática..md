
Como **INSTALAR** flake8 para prueba estática.
1. Abrir directorio (carpeta) del proyecto.
2. Abrir una terminal cmd o powershell (desde el mismo Vsc se puede hacer) 
3. En el directorio (carpeta abierta del punto 1) instalar flake8 con el siguiente comando: 

**python -m pip install flake8 **


Para **EJECUTAR** flake8 en un archivo específico y **GUARDAR** el registro en un archivo llamado "resultados.txt" en un entorno Windows
1. Puedes utilizar el siguiente comando en la línea de comandos:

**flake8 archivo.py > resultados.txt**

Esto ejecutará Flake8 en el archivo "archivo.py" y redirigirá la salida al archivo "resultados.txt". Si el archivo "resultados.txt" no existe, se creará. Si ya existe, se sobrescribirá su contenido.
Asegúrate de reemplazar "archivo.py" con la ruta y el nombre del archivo que deseas evaluar con Flake8. Por ejemplo

C:\Users\Vir\Desktop\SDIA\2-CIENTIFICO DE DATOS\PP2\PP2_MODELO_DT\PP2_MODELO\flaskapp> **flake8 src/modelo_prediccion.py > test/resultasdo_flake8_prediccion.txt**

o podría haber sido 

C:\Users\Vir\Desktop\SDIA\2-CIENTIFICO DE DATOS\PP2\PP2_MODELO_DT\PP2_MODELO\flaskapp\src> **flake8 modelo_prediccion.py > test/resultasdo_flake8_prediccion.txt**


2. Para Agregar la salida al final de un archivo existente:
flake8 >> resultados.txt






