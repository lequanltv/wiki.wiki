**Function dataTime in PHP**

***

Lay thoi gian hien tai:

`v(date('Y-m-d H:i:s'));`

Convert thoi gian hien tai sang timestamp:

`$timeCurrent = strtotime(date('Y-m-d H:i:s'));` 


`v(date('Y-m-d H:i:s',$timeCurrent));`


nhap:


//string to timestamps
    	$timestamp = strtotime('4/2/2015 9:30');
    	echo date('d/m/Y H:m',$timestamp);
    	echo $date."<br/>";
    	
    	//timestamps to y:m:d h:i:s
    	$dateTimeEnd = new DateTime('@1329272833');
		//$dateTimeEnd = new DateTime('@'.time());
		echo $dateTimeEnd ->format('Y-m-d H:i:sP') . "<br/>";
		echo $dateTimeEnd ->format('Y-m-d') . "<br/>";
		echo $dateTimeEnd ->format('H:i') . "<br/>";
		
    	die();