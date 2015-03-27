
#PHP Y HTML, COMANDO ECHO  

Un archivo php puede contener código html.  
Para introducir php hay que hacerlo entre las etiquetas  

### <?php   ?>    
El servidor interpretará que todo lo que escribamos dentro es php.  
El comando **echo** simplemente nos devuelve un valor: si es una cadena alfanumérica hay que ponerla entre comillas **" "** y finalizar con **;**  
El servidor lo que entrega al navegador es siempre código html.  
El código php siempre se queda en el servidor.  

Si en el navegador pinchamos con el botón derecho en código fuente veremos que sólo hay html.  
Cuando trabajamos con números  
** echo 3+3;**  
no es necesario usar **" "**, pero si **;**  


#COMENTARIOS  
El comentario sirve para ofrecer aclaraciones sobre el código, nunca es tenido en cuenta por el servidor.  
El comentario simple se escribe iniciando con //  
Puede haber comentarios multipágina que inician con /* y finalizan con */  
El servidor entiende que todo lo que haya dentro es un comentario y no ha de tenerlo en cuenta.  

#FINALIZACIÓN DE INSTRUCCIONES
En php cada comando ha de finalizar con ;  
El último ; antes del cierre de php no genera error, pero es recomendable ponerlo siempre.  

#INFORMACIÓN DE NUESTRO SERVIDOR  

Comando muy útil: **phpinfo**  
Nos devuelve una tabla bastante completa indicándonos las funcionalidades del servidor, lo que está instalado, los módulos que tiene  

<?php  
phpinfo();  
?>  




