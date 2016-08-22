
  <b>$this->url_no_image</b> и <b>$this->url_no_image_to_group_1</b> - ссылка на noavatar
  если у пользователя поля имя пусто и не разрещен использовании логина 	  
  то модуля автоматический берет эту ссылку и ставить. 					  
  если **$this->url_no_image_to_group_1** не задана то автоматический берется  
  данные с **$this->url_no_image**.											  
  что такое **$this->url_no_image_to_group_1** ? это отдельная  ссылка  на от- 
  ельного аватара для зользрвавтели первой группы 						  
 
>   Пример 															      
  
  		$noimage = new no_image();
	  + ---------------------------------------------------------------------- +
	  | $noimage->url_no_image_to_group_1 = "/templates/Green/dleimages.png";  |
	  | $noimage->url_no_image = "/templates/Green/dleimages/noimage.png";     |		   
	  + ---------------------------------------------------------------------- +	
		$noimage->status = true;			
		$noimage = $noimage->run_noimage();