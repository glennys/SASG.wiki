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

****************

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
