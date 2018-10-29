El plugin funciona desde Java 8 en adelante. No funcionará en Java 7, Java 6 o anteriores.

Aún ejecutando Java 8, es posible que si el servidor está ejecutando una update inferior a Java 8_101, las conexiones a la página web (y por lo tanto, al sistema de votaciones) falle. 

Esto es debido a que hasta 8_101, Java no reconocía a Let's Encrypt Authority como entidad fiable para los certificados SSL con los que funciona https://www.40servidoresmc.es/

Estos certificados pueden instalarse manualmente a la máquina virtual de Java (JRE) si se tiene acceso, o bien permitir que el plugin los cargue en tiempo de ejecución

Para que el plugin cargue en tiempo de ejecución dichos certificados, deben moverse a la carpeta _/plugins/40ServidoresMC/_ los certificados '**Let'sEncryptAuthorityX3.der**' y '**DSTRootCAX3.der**'

Estos dos archivos pueden ser descargados de https://cadiducho.com/repo/ssl/