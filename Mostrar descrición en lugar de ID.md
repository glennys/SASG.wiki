### Descripción en lugar de ID de la _view.php


   <b>
   <?php echo CHtml::encode($data->getAttributeLabel('id_tipo_auditoria')); ?>:
  </b>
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

