Aquí se describe brevemente el proceso de creación de mediciones.

Para empezar es útil saber cómo funcionan Chroma. Chroma, básicamente es un programa que ejecuta una lista de mediciones, algo así como una orden de trabajo. El usuario, le provee una lista de mediciones, con los parámetros respectivos, en un archivo de entrada y Chroma se encarga de ejecutar la lista de mediciones una a una. Este proceso no necesariamente necesita que las mediciones estén relacionadas, y por ejemplo podemos asignarla la creación de un propagador light y un propagador strange. 
Como cada medición puede tener parámetros distintos, Chroma utiliza fábricas que son capaces de crear una medición separada para cada set de parámetros. De esta manera, los procedimientos para cada medición se definen una sola vez y cuando la fábrica crea una medición, ésta última es creada con párametros específicos.

De esta manera el primer paso es crear la fábrica y registrar dicha fábrica en un registro de fábricas de Chroma. Dicho registro se encuentra en el archivo `lib/meas/inline/inline_aggregate.cc`. Este archivo básicamente agrega grupos de fábricas, por ejemplo, cálculos de hadrones, los cálculos se encuentran en el directorio `lib/meas/inline/hadron`, donde se encuentra todas las mediciones de hadrones. Entonces, una medición específica de hadrones se agrega en `lib/meas/inline/hadron/inline_hadron_aggregate.cc`, así por ejemplo:

`success &= InlineDiscoEOPrecEnv::registerAll();`

Si no registramos el cálculo en este archivo, aunque la medición compile, Chroma no sabrá que existe y cuando se le pida en una "orden de trabajo" un archivo de entrada se va a dar un error en tiempo de ejecución.

En los header de la medición, todos los métodos se definen en un namespace de la medición. En el ejemplo anterior sería ```namespace InlineDiscoEOPrecEnv```. Además en este namespace se deben definir los parámetros de la medición y otros objetos necesarios para el cálculo. Aquí se definen los párametros mediante `Struct`s. Cuando veamos el formato del archivo de entrada veremos que cada `Struct` corresponderá a una rama del árbol de un archivo de xml.

Posteriormente, en el header debemos definir la clase `InlineMeas` que es la medición y que hereda de `AbsInlineMeasurement` y tenemos que definir los métodos `func` y `operator()` que se encarga de ejecutar la medición. Además se crean lectores de xml los cuales son utilizados por funciones read para leer los valores del archivo de entrada en los párametros. Por ejemplo:

`XMLReader paramtop(xml, path);`
`read(paramtop,"max_path_length",param.max_path_length);`

Y para escribir al archivo de salida:

`write(xml,"max_path_length",param.max_path_length);`





