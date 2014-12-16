Para definir el idioma del sitio, de los mensajes y datos regionales, debe abrir el archivo ‘config/main.php’ y agregar el parámetro ‘language’ y el parámetro ‘sourceLanguage’ de la siguiente manera:

‘language’=>’es’,
‘sourceLanguage’=>’es’,

Y si desea modificar el idioma en tiempo de ejecución entonces debe usar la siguiente instrucción:

Yii::app()->language = ‘es';