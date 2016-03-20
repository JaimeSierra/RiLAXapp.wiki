# Como instalar SDK de TAPPX en Cocos 2D Objective-C

En mi App que lo desarrollé con Cocos 2D Objective-C versión 3.4.9 en Xcode versión 7.2.1, deberás realizar lo que indico en los siguientes pasos sin utilizar SpriteBuilder:

## Preparando el Proyecto de tu App:
1.	Descarga el SDK de TAPPX en la siguiente página: http://www.tappx.com/es/manual/?os=ios#0_gettingStarted
2.	Lo descomprimes en una carpeta que te recuerdes, en la Versión 3.4.9 de Cocos 2D se debe usar la versión 64 bits del SDK de TAPPX
3.	Debes configurar tu “Info.plist” con lo siguiente:

 ![Cambio en Info.plist](http://www.rilaxapp.com/doc/3_TAPPX_RiLAXapp.png)

4.	Debes deshabilitar Bitcode (dejar en “NO”), esto porque se debe integrar el Google Mobile Ads SDK, para ello debes ir a:

 ![Deshabilitar Bitcode](http://www.rilaxapp.com/doc/4_TAPPX_RiLAXapp.png)

5.	Deberás usar los siguientes Framewoks en el proyecto Xcode de tu App:

 ![Frameworks a usar con TAPPX](http://www.rilaxapp.com/doc/5_TAPPX_RiLAXapp.png)

6.	Para integrar el SDK de TAPPX no debes seguir lo que se indica en la página de TAPPX, lo que debes hacer es lo siguiente:
a.	Selecciona la carpeta de Frameworks en Xcode
b.	Con el botón derecho de tu mouse debes elegir la opción de Add Files to “Nombreapp”
c.	En la ventana debes buscar la carpeta de la versión 64 bits y seleccionar TAPPX.framework, deja seleccionado Copy items if needed 
d.	Pincha en botón Add
e.	De esta manera lo incorporamos al Proyecto iOS y lo podrá reconocer
7.	A continuación debes hacer lo que se indica en el Manual de TAPPX, esto es:
a.	Una vez añadido el SDK, abrir el tac Build Setting y añadir en Linking >Other Linker Flags: -ObjC
b.	Verificar que el tac Build Setting, Architectures/Architectures y Architectures/Valid Architectures tenemos puesto: $(ARCHS_STANDARD).
c.	Poner en Build Setting, Architectures/Build Active Architecture Only a YES.

![Cambios en Build Settings](http://www.rilaxapp.com/doc/7c_TAPPX_RiLAXapp.png)

8.	Ahora se debe integrar el SDK de Google Admob versión 7.5.0 o superior, si tiene tu App una versión anterior deben borrarlo del proyecto, siempre y cuando su integración haya sido de forma manual y no con CocoaPods.
9.	La integración del SDK de Google Admob es igual que en el Punto 6, esto es usar Add Files to “Nombreapp”, sino lo hacen así el depurador generará error de que no se encuentra



