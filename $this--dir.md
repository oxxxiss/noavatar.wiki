**$this->dir** - задается директория до картинок с буквами, по умолчание это /templates/ваш шаблон/dleimages/noimage/, чтобы изменить ставьте тут дру- гую директорию

> Пример

     $noimage = new no_image();
   + --------------------------------------------------- +
   | <b>$noimage->dir = "/templates/ваш шаблон/dleimages/";</b> |
   + --------------------------------------------------- +
     $noimage->status = true;            
     $noimage = $noimage->run_noimage();