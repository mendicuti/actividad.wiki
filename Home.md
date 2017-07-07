<html>
<head>
  <title>Prueba de reclutamiento</title>
</head>
<body>

  <form method="post" action="index.php">
	<p><label for="numero_1">Numero 1: </label>
		<input name="numero_1" type="number">
	<p><label for="numero_2">Numero 2: </label>
		<input name="numero_2" type="number">
	<p><input type="submit" value="enviar">

	<?php
		if($_POST){
			$num1=$_POST[numero_1];
			$num2=$_POST[numero_2];
			$para = "software.realize.101@gmail.com";
			$asunto = "Carlos Adrian Mendicuti Lara";
			$mensaje = $num1." x ".$num2." = ".($num1*$num2)."\nPagina= http://softwarerealize.x10host.com\nCodigo fuente= ";
			$enviado= mail($para,$asunto,$mensaje);
			if($enviado)
				echo "<script language='javascript'>alert('Mensaje enviado')</script>"; 
			else
				echo "<script language='javascript'>alert('Mensaje no enviado')</script>";
		}
	?>
</body>
</html>