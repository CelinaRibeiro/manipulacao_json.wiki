Este projeto visa a manipulação de Json

<?php
//Foi identificado no link abaixo o código para a cidade Palmas-TO
$json = file_get_contents("https://api.hgbrasil.com/weather?woeid=457721/");

//decodificou-se
$json = json_decode($json);

//insetido os dados do json
echo "Hoje : ".$json->results->date.", em ".$json->results->city."<br/>";
echo $json->results->description."<br/>";
echo "Temperatura: ".$json->results->temp." graus"."<br/>";
echo "Umidade: ".$json->results->humidity." %";

?>
