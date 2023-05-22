
como instalar flake8 para prueba estatica.
1. Abrir directorio del proyecto.
2. Abrir una terminal (cmd o powershell)
3. en el directorio instalar flake8 con el siguiente comando:
python -m pip install flake8 
4. Una vez finalizada la instalacion correr el siguiente comando:
flake8 carpeta1/modelo_entrenamiento.py

es decir que se ingresa el comando flake8 (para indicar a la consola que se va a ejecutar)
luego indicamos el archivo sobre el cual se va a correr la validacion, recordar que se debe especificar la ruta del archivo segundonde este parado, por ejemplo si en la consola estoy en la carpeta proyecto1/ y necesito correr un flake8 sobre un archivo de esa carpeta solo ponemos el nombre de archivo.

Para ejecutar Flake8 en un archivo específico y guardar el registro en un archivo llamado "resultados.txt" en un entorno Windows, puedes utilizar el siguiente comando en la línea de comandos:


flake8 archivo.py > resultados.txt


Esto ejecutará Flake8 en el archivo "archivo.py" y redirigirá la salida al archivo "resultados.txt". Si el archivo "resultados.txt" no existe, se creará. Si ya existe, se sobrescribirá su contenido.

Asegúrate de reemplazar "archivo.py" con la ruta y el nombre del archivo que deseas evaluar con Flake8.

2. Agregar la salida al final de un archivo existente:
flake8 >> resultados.txt