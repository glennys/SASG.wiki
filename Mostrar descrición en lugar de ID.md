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

