Cuando almacenamos en la BD utilizando directamente con los métodos de ActiveRecord como ‘save()’, ‘insert()’, ‘update()’ y otros, Yii automáticamente evita que sucedan estos ataques. El problema aparece cuando colocamos condiciones directamente en funciones como ‘find()’, ‘findAll()’, etc. o cuando colocamos condiciones en el Criteria, entonces para evitar este problema lo que debemos hacer para evitar ataques de inyección SQL y para mejorar el rendimiento de la ejecución de sentencias SQL es “preparar” una instrucción SQL con marcadores de posición de parámetros que van a ser sustituidos con los parámetros actuales durante el proceso de enlace de parámetros.

Utilizando Criteria se haría así…

$criteria->condition = “title LIKE :text OR body LIKE :text“;
$criteria->params = array(‘:text‘=>’%’.$_GET[‘text’].’%’);

Utilizando directamente funciones como ‘find()’ o ‘findAll()’ se haría así…

$post = Post::model()->find(‘title=:title‘, array(‘:title‘=>‘%’.$_GET[‘text’].’%’));

Utilizando las funciones de CDbCommand se haría así…

// Se obtienen los datos de conexión
$connectionString = Yii::app()->db->connectionString;
$username = Yii::app()->db->username;
$password = Yii::app()->db->password;
// Se establece la conexión
$connection = new CDbConnection($connectionString,$username,$password);
$connection->active = true;

// Un SQL con dos marcadores de posición “:username” and “:email”
$sql = “INSERT INTO user (user_nickname, user_email) VALUES(:username,:email)”;
$command = $connection->createCommand($sql);
// reemplaza el marcador “:username” con el actual valor de $username
$command->bindParam(“:username“,$username,PDO::PARAM_STR);
// reemplaza el marcador “:email” con el actual valor de $email
$command->bindParam(“:email“,$email,PDO::PARAM_STR);
$command->execute();
// insertar una nueva fila con valores estaticos
$command->bindValue(“:username“,”usuario”,PDO::PARAM_STR);
$command->bindValue(“:email“,”email@usuario.com”,PDO::PARAM_STR);
$command->execute();

Nota: ‘bindParam()‘ se usa cuando el valor lo tenemos en una variable y ‘bindValue()‘ se usa cuando el valor lo tenemos de forma estática