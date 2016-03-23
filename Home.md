# Como instalar SDK de TAPPX en Cocos 2D Objective-C

En mi App llamado **[Descarga Melodies FREE RiLAXapp ](https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=1080121677&mt=8)** que lo desarrollé con Cocos 2D Objective-C versión 3.4.9 en Xcode versión 7.2.1, deberás realizar lo que indico en los siguientes pasos sin utilizar SpriteBuilder:


## Antes que nada, debes iniciar en TAPPX:

Es importante para ingresar a TAPPX tener tu App activo en App Stone, ello porque se necesita un enlace y obtener tu Key de TAPPX. Para ingresar a TAPPX debes hacer lo siguiente:

1.	Ir a http://www.tappx.com/ 

2.	En el Menú superior debes pinchar **UNIRME AHORA**

3.	Aparecerá una página que explica que significa unirse a **TAPPX**, en el costado derecho debes completar todos los datos del formulario

![Formulario TAPPX](http://www.rilaxapp.com/doc/01_form.png)

4.	Luego deberás ingresar en el formulario los datos de tu App para Android, iOS o Firefox. En el caso de **Cocos2D Objective-C** debes elegir **iOS**

5.	Con lo anterior obtendrás tu Key de tu App, guárdalo en un lugar relacionado a tu App porque lo usarás más adelante



## Preparando el Proyecto de tu App:
1.	Descarga el SDK de TAPPX en la siguiente página: 

http://www.tappx.com/es/manual/?os=ios#0_gettingStarted

2.	Lo descomprimes en una carpeta que te recuerdes, en la Versión 3.4.9 de Cocos 2D se debe usar la versión 64 bits del SDK de TAPPX

3.	Debes configurar tu “Info.plist” con lo siguiente:

 ![Cambio en Info.plist](http://www.rilaxapp.com/doc/3_TAPPX_RiLAXapp.png)

4.	Debes deshabilitar Bitcode (dejar en “NO”), esto porque se debe integrar el Google Mobile Ads SDK, para ello debes ir a:

 ![Deshabilitar Bitcode](http://www.rilaxapp.com/doc/4_TAPPX_RiLAXapp.png)

5.	Deberás usar los siguientes Framewoks en el proyecto Xcode de tu App:

 ![Frameworks a usar con TAPPX](http://www.rilaxapp.com/doc/5_TAPPX_RiLAXapp.png)

6.	Para integrar el SDK de TAPPX no debes seguir lo que se indica en la página de TAPPX, lo que debes hacer es lo siguiente:
a.	Selecciona la carpeta de Frameworks en Xcode
b.	Con el botón derecho de tu mouse debes elegir la opción de **Add Files to “Nombreapp”**
c.	En la ventana debes buscar la carpeta de la versión 64 bits y seleccionar **TAPPX.framework**, deja seleccionado **Copy items if needed** 
d.	Pincha en botón **Add**
e.	De esta manera lo incorporamos al Proyecto iOS y lo podrá reconocer
7.	A continuación debes hacer lo que se indica en el Manual de TAPPX, esto es:
a.	Una vez añadido el SDK, abrir el tac Build Setting y añadir en Linking >Other Linker Flags: -ObjC
b.	Verificar que el tac Build Setting, Architectures/Architectures y Architectures/Valid Architectures tenemos puesto: $(ARCHS_STANDARD).
c.	Poner en Build Setting, Architectures/Build Active Architecture Only a YES.

![Cambios en Build Settings](http://www.rilaxapp.com/doc/7c_TAPPX_RiLAXapp.png)

Ahora se debe integrar el SDK de Google Admob versión 7.5.0 o superior, si tiene tu App una versión anterior deben borrarlo del proyecto, siempre y cuando su integración haya sido de forma manual y no con CocoaPods.

La integración del SDK de Google Admob es igual que en el Punto 6, esto es usar **Add Files to “Nombreapp”**, sino lo hacen así el depurador generará error de que no se encuentra


## Utilizando la publicidad de TAPPX

Bueno, es bastante labor pero así es como se hace, lo siguiente es utilizar las opciones de Publicidad de TAPPX, para ello no deben seguir lo que se indica en el Manual de TAPPX, ello porque Cocos2D Objective-C no deja reconocer los códigos.
En mi caso particular, y gracias a la ayuda de Soporte de TAPPX, pude configurar 2 tipos de Publicidad:
•	Interstitial (Full screen)
•	Banner

Acá me quiero detener un poco en lo que respecta al tema técnico de programación, se supone que los Ads o Publicidad en App se usa para atraer la atención del usuario y no provocar rechazo en él para que lleve a desinstalar nuestra App. Por lo anterior, debemos elegir en que parte de la App vamos a instalar estos elementos de Publicidad cumpliendo estas reglas:

* Que no entorpezca lo visual de la App y su interacción, por ejemplo un Banner debajo de la pantalla

* No debe ser una barrera con lo que se quiere, por ejemplo si entramos a un nivel del juego no debe aparecer un Interstitial antes de iniciar el nivel, ante este caso se debe ubicar al termino del nivel y de forma aleatoria (a veces sí y otras no), de esta forma no provocamos frustración con utilizar la App

* Ubicar un Interstitial para obtener Vidas o algo a cambio para seguir usando la App, en este caso se usa mucho el ver un Video, en este caso TAPPX no tiene videos para mostrar Apps

Ahora sigamos los pasos a seguir para instalar Interstitial:

1- En el archivo AppDelegate.m debemos agregar la siguiente línea arriba del archivo:

`#import <TAPPX/TAPPXUtils.h>`

2- Asegurémonos que Xcode reconozca este código para continuar, sino deben revisar lo que hicieron en los puntos anteriores de integración

3- Dentro del mismo AppDelegate.m deben agregar dentro de la función didFinishLaunchingWithOptions lo siguiente:

`[TAPPXUtils trackInstall:@”type your tappx key here”];`

4- Dentro de las doble comillas del código anterior deben ingresar la key de tu App de TAPPX 

5- Si elegiste una Scene (CCScene) o Dialog (CCNode) para insertar el Interstitial, deberás agregar códigos en NombreFile**.h** y NombreFile**.m**, deberás hacer:

a- Agregar en la cabecera o inicio del archivo NombreFile.h :

`#import <TAPPX/TAPPXInterstitial.h>`

b- Agregar en @interface lo siguiente: TAPPXInterstitialDelegate. Por ejemplo:

`@interface NombreFile : CCNode<UIAlertViewDelegate, TAPPXInterstitialDelegate>`

c- Agrega un @property, el cual es:

`@property (nonatomic, unsafe_unretained) TAPPXInterstitialView* interstitial;`

d- Con lo anterior y asegurándote que Xcode reconoce los códigos continuaremos con los códigos para NombreFile.m. Si tienes algún problema contacta a Soporte de TAPPX o si quieres conmigo.

e- Agrega las siguientes funciones en el archivo NombreFile.m:

`#pragma mark - TAPPX`

`-(void)initInterstitialTappx`
`{`
    `self.interstitial = [[TAPPXInterstitial alloc] createInterstitial:self];`
`}`

`- (UIViewController*)presentViewController{return [[UIApplication sharedApplication].keyWindow rootViewController];}`

`- (void)tappxInterstitialDidReceiveAd:(TAPPXInterstitialView *)ad`
`{`
    `NSLog(@"TAPPX INTERSTITIAL: onLoad");`
    `[self.interstitial interstitialShow:self.interstitial delegate:self];`
`}`

`- (void)tappxInterstitial:(TAPPXInterstitialView *)view didFailToReceiveAdWithError:(TAPPXRequestError *)error`
`{`
    `NSLog(@"TAPPX INTERSTITIAL: Error");`
`}`


6- Para terminar, para llamar el Interstitial en la Clase, se usa:

`[self initInterstitialTappx];`

7- El código anterior lo puedes usar dentro de **- (instancetype)init** o dentro de una función que de forma aleatoria elija entre TAPPX y otro Ad que quieras para insertar en función de salida de la Scene o Dialogo, en mi caso uso la siguiente función para realizar esto:

`
-(void)elegirAdDeDosInterstitial
{
    int adAleatorio = arc4random_uniform(2);
    
    switch (adAleatorio) {
        case 0:
            [self initInterstitialTappx];
            break;
            
        case 1:
            [self otroAdd];
            
        default:
            break;
    }
}
`

Si quieren ver lo que hice, descarguen mi App que es para relajarse y dormir bien llamado Melodies FREE RiLAXapp en:

https://itunes.apple.com/WebObjects/MZStore.woa/wa/viewSoftware?id=1080121677&mt=8



