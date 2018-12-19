<?php
session_start();
 
if (isset($_SESSION['id'])) {
	// Put stored session variables into local PHP variable
	$uid = $_SESSION['id'];
	$usname = $_SESSION['username'];
	$result = "Servicio al Estudiante <br /> <br />Bienvenid@: ".$usname. "<br />Tu cuenta de correo electrónico institucional es:".$usname. "@unah.hn <br />Id: ".$uid;
} else {
	$result = "You are not logged in yet";
}

$nombre=""; 
if (!empty($_REQUEST['nombre'])){ 
$nombre=$_REQUEST['nombre']; 
} 
  
$apellido=""; 
if (!empty($_REQUEST['apellido'])){ 
$apellido=$_REQUEST['apellido']; 
} 
  
$carrera=""; 
if (!empty($_REQUEST['carrera'])){ 
$carrera=$_REQUEST['carrera']; 
} 
  
$materia=""; 
if (!empty($_REQUEST['materia'])){ 
$materia=$_REQUEST['materia']; 
} 
  
//Luego sobrescribo el txt 
  
$archivo="datos.txt"; 
$file=fopen($archivo,"a"); 
fwrite($file,$nombre.$apellido.$carrera.$materia); 
fclose($file);  
?>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title><?php echo $usname ;?> - Servicio al Estudiante</title>
</head>
 
<body background="nuevaima.jpg">

<?php
echo $result;
?>





<!DOCTYPE html PUBLIC "">
<html xmlns="http://www.w3.org/1999/xhtml">
<head>

        <head>
                <title>Menu Desplegable</title>
                <style type="text/css">
                    
                    * {
                        margin:0px;
                        padding:0px;
                    }
                    
                    #header {
                        margin:auto;
                        width:500px;
                        font-family:Arial, Helvetica, sans-serif;
                    }
                    
                    ul, ol {
                        list-style:none;
                    }
                    
                    .nav > li {
                        float:left;
                    }
                    
                    .nav li a {
                        background-color:rgb(16, 115, 180);
                        color:#fff;
                        text-decoration:none;
                        padding:10px 12px;
                        display:block;
                    }
                    
                    .nav li a:hover {
                        background-color:#0064e7;
                    }
                    
                    .nav li ul {
                        display:none;
                        position:absolute;
                        min-width:140px;
                    }
                    
                    .nav li:hover > ul {
                        display:block;
                    }
                    
                    .nav li ul li {
                        position:relative;
                    }
                    
                    .nav li ul li ul {
                        right:-140px;
                        top:0px;
                    }
                    
                </style>



<meta http-equiv="Content-Type" content="text/html; charset=utf-8" />
<title>Universidad Nacional Autónoma de Honduras</title>
<meta name="keywords" content="" />
<meta name="description" content="" />
<link href="templatemo_style.css" rel="stylesheet" type="text/css" />

<script language="javascript" type="text/javascript">
function clearText(field)
{
    if (field.defaultValue == field.value) field.value = '';
    else if (field.value == '') field.value = field.defaultValue;
}
</script>

</head>
<body>
 


<div id="templatemo_banner_bar_wrapper">

	<div id="templatemo_banner_bar">
    
   <CENTER>	<h1>
        	<a href="#">Universidad Nacional Autónoma de Honduras
            	<span></span></a>
        </h1>
    </CENTER>
    </div> 
    
</div> 



        
<div id="templatemo_menu_wrapper" >
        
        <ul class="nav">
            <li>...................................................................................................................................................</li>
          <li><a href="paginamati.html" >Pagina principal</a></li>
            <li><a href="index.php">Primer ingreso</a></li>
            <li><a href="">Sistema de pregrado</a>
                <ul>
                    <li><a href="">Submenu1</a></li>
                    <li><a href="">Submenu2</a></li>
                    <li><a href="">Submenu3</a></li>
                    <li><a href="">Submenu4</a>
                        <ul>
                            <li><a href="">Submenu1</a></li>
                            <li><a href="">Submenu2</a></li>
                            <li><a href="">Submenu3</a></li>
                            <li><a href="">Submenu4</a></li>
                        </ul>
                    </li>
                </ul>
            </li>
            <li><a href="">Sistema de postgrado</a>
                <ul>
                    <li><a href="">Submenu1</a></li>
                    <li><a href="">Submenu2</a></li>
                    <li><a href="">Submenu3</a></li>
                    <li><a href="">Submenu4</a></li>
                </ul>
            </li>
            <li><a href="">Administracion</a></li>
            <li>......................................................................................................................................................</li>
        </ul>
    </div>  
</div>     
<center>
<div class="side_column_w200">
            	
                <div class="box">

                    <h3> Carreras</h3>
                    <ul class="side_menu">
                        <li><a href="#">Cupos de Medicina</a></li>
                        <li><a href="#">Cupos de Microbiologia</a></li>
                        <li><a href="#">Cupos de Nutricion</a></li>
                        <li><a href="#">Cupos de Arquitectura</a></li>
                                          
                    </ul>
				</div> 
                
                
    <div class="box">

                    <h3>Informacion</h3>
                    <ul class="side_menu">
                        <li><a href="#">Planificacion Academica</a></li>
                        <li><a href="#">Calendario de Recepcion de Documentos</a></li>
                                     
                    </ul>
			  </div>
    </div> 
</center>

</body>
</html>
