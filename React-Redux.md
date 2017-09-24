React Redux es una libreria que nos ayuada a conectar es store con las propiedades del componente.

react-redux crea por nosotros un ### componenete contenedor que envuelve nuestro componente y le pasa todo por propiedades (el estado y los metodos que necesitemos)

nos ayuda a crear compoenntes funcionales (en vez de clases)

react-redux hace configuraciones que son dificiles de hacer a mano.


Los middleware

interceptan una accion.

investigar sobre el thunk react para llamados asincronos.

$ yarn add redux-thunk@2.2.0
$ yarn add axios

combineReducers Funciona en el storage para manejarlo mejor

Testing!
$ yarn add enzyme react-addons-test-utils
Usamos 2 librerias principales.
Jest Framework de prueba hechos por los ingenieros de facebook

se utiliza la funcion it('nombre de lo que provare') => expec(lafuncionqueprovare()).toBe(0) espero q me retorne un 0

Enzyme
Una libreria de testing que hace facil verificar, amnupular y recorrer lso componentes de React



3OPCIONES
1) probar el componente representacional de forma aislada
2)importar el store y pasarselo al componente conectado
3) crear un mock del store y pasarselo al componente conectado.

Importamos la libreria de Mocks
yarn add redux-mock-store 

