  <b> $this->format</b> - задается формат картинок, по умолчание это png. Если у   
  вас картинки в другом формате то модете это изменить 					  
 
>   Пример 															      
  
  		$noimage = new no_image();
	  + ------------------------- +
	  | $noimage->format = "jpg"; |
	  + ------------------------- +
		$noimage->status = true;			
		$noimage = $noimage->run_noimage();