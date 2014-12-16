###  calendario va en _form

<?php
            
           $this->widget('zii.widgets.jui.CJuiDatePicker', array(
                'model'=>$model,
                'attribute'=>'fecha_modificacion',
                'value'=>$model->fecha_modificacion,
            'language' => 'es',
           'htmlOptions' => array('readonly'=>"readonly"),
                'options'=>array(
                    'autoSize'=>true,
                    'defaultDate'=>$model->fecha_modificacion,
                     'dateFormat'=>'yy-mm-dd',
                    //'buttonImage'=>Yii::app()->baseUrl.'/images/calendario.jpg',
            'buttonImageOnly'=>true,
            'buttonText'=> '',
            'selectOtherMonths'=>true,
            'showAnim'=>'slide',
            'showButtonPanel'=>true,
            'showOn'=>'focus', // se puede colocar focus  o button
            'showOtherMonths'=>true, 
            'changeMonth' => 'true', 
            'changeYear' => 'true', 
            'minDate'=>'date("Y-m-d")', 
            'maxDate'=> "+20Y",
            ),
          )); 
         ?>



### lista va en _form

<div class="row">
		<?php echo $form->labelEx($model,'id_unidad'); ?>
		<?php echo $form->dropDownList($model,'id_unidad', 
		CHtml::listData(Unidad::model()->findAll(), 'id_unidad', 'descripcion'),
		array('empty'=>'Seleccione','style'=>'width:240px;font-style: italic;font-size:10px;')); ?>
		<?php echo $form->error($model,'id_unidad'); ?>
	</div>


### Descripción en lugar de ID de la _view.php


<b><?php echo CHtml::encode($data->getAttributeLabel('id_tipo_auditoria')); ?>:</b>
	<?php echo CHtml::encode($data->idTipoAuditoria->descripcion); ?>
	<br />


### Descripción en lugar del ID en el widgets de la view


//'id_tipo_auditoria',
		array(
   'name'=>'id_tipo_auditoria',
   'value'=>$model->idTipoAuditoria->descripcion,
        ),

**idTipoAuditoria** : es tomado del modelo del archivo el la función de las relaciones




### Descripción en lugar del ID en el widgets del admin


//'id_tipo_auditoria',
		array(
   'name'=>'id_tipo_auditoria',
   'value'=>'$data->idTipoAuditoria->descripcion',
        ), 


### Autorizaciones o Control de Accesos en Yii

En muchas aplicaciones, es necesario controlar el acceso de los usuarios o limitar las acciones que pueden realizar. Algunos usuarios sólo podrán consultar datos, otros sólo crearlos y otros modificarlos y/o eliminarlos. Para ello, Yii provee de los métodos necesarios para llevar a cabo dichas verificaciones.

Filtro de Control de Acceso

El filtro de control de acceso es una autorización preliminar que valida si el usuario actual puede llevar a cabo determinadas acciones requeridas a través del controlador. La autorización está basada en el nombre de usuario, dirección IP del cliente y el tipo de requerimiento. Éste control lo ejerce "accessControl"

En cualquiera de nuestro controladores (y si no hemos modificado) podemos encontrar el método o función filters().

Recordemos que la ruta de nuestros controladores es:
/mi-proyecto/protected/controllers

y la función filters() será algo como esto:

public function filters()
{
 return array(
  'accessControl', // perform access control for CRUD operations
  'postOnly + delete', // we only allow deletion via POST request
 );
}

Comentario 1
La línea 'postOnly + delete' es posible que no exista en algunas versiones más antiguas de Yii. Lo que hace es validar que la eliminación de registros se haga vía POST y no GET. Este tipo de validación también existe en versiones anteriores de Yii, solo que se la realiza en la misma acción del controlador.

Comentario 2
El filtro de control de acceso es suficiente para escenarios simples. Para un control de acceso más complejo, se debe utilizar acceso basado en roles (RBAC por sus siglas en inglés).


En el código de la función filters(), especificamos que el filtro debe aplicarse a cada acción del controlador. El detalle de las reglas de autorización utilizadas se especifican en el método accessRules() de nuestro controlador.

public function accessRules()
{
 return array(
  array('allow',  // permite a todos los usuarios ejecutar las acciones 'index' y 'view'
   'actions'=>array('index','view'),
   'users'=>array('*'),
  ),
  array('allow', // permite a los usuarios logueados ejecutar las acciones 'create' and 'update'
   'actions'=>array('create','update'),
   'users'=>array('@'),
  ),
  array('allow', // permite que únicamente el usuario admin ejecute las acciones 'admin' y 'delete'
   'actions'=>array('admin','delete'),
   'users'=>array('admin'),
  ),
  array('deny',  // niega cualquier otra acción para cualquier usuario
   'users'=>array('*'),
  ),
 );
}


Para este ejemplo, se señalan cuatro reglas, cada una representada como un arreglo. El primer elemento del arreglo es 'allow' (permitir) o 'deny' (denegar) y los otros pares nombre-valor especifican los parámetros de la regla. Comentado en verde podemos leer la interpretación de cada una de las reglas.

Las reglas de acceso son evaluadas una por una en el orden que fueron especificadas. Para la primera regla que exista una coincidencia, se determina el resultado de la autorización. Si la regla es del tipo allow, la acción puede ser ejecutada; si la regla es del tipo deny, la acción no puede ser ejecutada; si ninguna de las reglas tiene una coincidencia, la acción aún puede ser ejecutada.

Sugerencia
Es una buena práctica incluir
 array('deny',  // niega cualquier otra acción para cualquier usuario
  'users'=>array('*'),
 ),
ya que de esta manera, nos aseguramos que ninguna otra acción pueda ser ejecutada sin la debida autorización.

Una regla puede tener los siguientes parámetros:
actions: especifica qué acciones aplican para la regla. Debe ser un arreglo con los IDs de las acciones. La comparación no diferencia entre mayúsculas y minúsculas.
controllers: especifica qué controladores aplican para la regla. Debe ser un arreglo con los IDs de los controladores. La comparación no diferencia entre mayúsculas y minúsculas.
users: especifica para cuáles usuarios aplica la regla. El nombre del usuario es usado para la comparación. La comparación sí diferencia mayúsculas de minúsculas. Tres caracteres especiales pueden ser utilizados aquí:

*: cualquier usuario, incluyendo usuarios anónimos y usuarios autenticados.
?: usuarios anónimos.
@: usuarios autenticados.

roles: especifica cuáles roles aplican para la regla. El uso de esta opción se hace necesaria cuando el control se basa en roles (RBAC).

ips: especifica las direcciones IP del cliente que deben aplicarse a la regla.
verbs: especifica el tipo de pedido (ejemplo: GET, POST) que aplica para la regla. La comparación no diferencia entre mayúsculas y minúsculas.
expression: especifica una expresión PHP que debe ser evaluada para aplicar la regla. En la expresión, se puede usar la variable $user para hacer referencia a Yii::app()->user.

Un ejemplo utilizando el parámetro expression:

array('allow', 
 'actions'=>array('index','view','create','update','admin','delete'),
 'users'=>array('@'),
 'expression'=> "Usuario::access(Yii::app()->getSession()->get('idusuario'), Yii::app()->controller->id, Yii::app()->controller->action->id)",
),

Para este caso, se evalúa la expresión Usuario::access() y dependiendo de su resultado, se aplica la regla. Además, se aplica a aquellos usuarios autenticados.

En el modelo Usuario, existe un método access, el cual recibe cómo parámetros el id del usuario, el id del controlador y el id de la acción. Con estos parámetros, se puede, por ejemplo, validar contra una tabla en la base de datos, qué usuarios pueden ejecutar o no cada una de las acciones para cada uno de los controladores.

### VALIDANDO LOS FORMULARIOS

Si queremos validar nuestros campos lo hacemos en el método rules() del modelo en cuestión:

public function rules()
{
return array( );
}
La validación mas obvia es la de hacer tu campo obligatorio:

array('nombre, correo, edad', 'required'),
También puedes especificar que el valor sea numero, incluso entero:

array('monto', 'numerical', 'integerOnly'=>true),
Para cadenas podemos restringir la longitud:

array('name','length','min'=>6, 'max'=>40),
Otra validación valiosa es para los correos electrónicos:

array('userEmail', 'email'),
o para enlaces:

array('link', 'url'),
Si queremos validar que un campo sea único en la base de datos colocamos lo siguiente:

array('campo', 'unique', 'attributeName'=>'NombreModelo.dato'),
<pre>
Para comparar dos campos del mismo formulario es así:

array('monto_auditado','compare','compareAttribute'=>'monto_contratado','operator'=>'<=','message'=>'El
Monto Auditado debe ser un numero menor o igual al monto contratado'),
