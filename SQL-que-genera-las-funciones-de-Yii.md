Algunas veces cuando una consulta no nos arroja el resultado esperado, necesitamos verificar que SQL nos está generando Yii… para esto solo necesitamos ir al ‘config/main.php’ en los parámetros de configuración del ‘log’ y agregar otro array dentro de ‘routes’ que especifique que vamos a mostrar el trace en el navegador (‘CWebLogRoute‘) de la siguiente manera:

‘log’=>array(
    ‘class’=>’CLogRouter’,
    ‘routes’=>array(
        array(
            ‘class’=>’CFileLogRoute’,
            ‘levels’=>’error, warning’,
        ), 
        array(
            ‘class’=>’CWebLogRoute’,
        ),
    ),
),

Ahora podemos recargar la pantalla del navegador y allí veremos en la parte inferior de la pantalla todo el trace impreso.