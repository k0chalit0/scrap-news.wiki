>>>> lostiempos.py
si lo ejecutas desde php:

y bueno desde php me imagino algo así como $latest_news = shell_exec("python3 '../folder/lostiempos.py' $num");
//dónde $num es el numero de la pagina si no lo mandas como parámetro por defecto te sacará las de la pagina 0 es decir las 20 ultimas noticias
un caso similar si quisieras probarlo desde la terminal 
python3 '../folder/lostiempos.py' 5
#el 5 es numero de pagina que puede o no estar 
