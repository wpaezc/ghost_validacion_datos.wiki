## Descripción de estrategias usadas

### Estrategia con escenario aleatorio (32 escanarios)

* Para los escenarios con _playwright_ se hizo uso de la libreria **[faker.js](https://github.com/marak/Faker.js/)**
* Para kraken-mobile se hizo uso del fake data que provee: $name, $number, $email

### Estrategia con pool de datos a-priori (155 escenarios)

* El pool de datos se generó con la herramienta [Mockaroo](https://www.mockaroo.com/) y algunos datos de forma manual en base a la experiencia que tenemos con el uso del aplicativo. 

 ![https://github.com/wpaezc/ghost_regresion/blob/master/Playwright/poolSources/ManualToTakeRandomSamplePagePost.jpg?raw=true](https://github.com/wpaezc/ghost_regresion/blob/master/Playwright/poolSources/ManualToTakeRandomSamplePagePost.jpg?raw=true)

* Dependiendo el escenario se procedio a hacer pruebas con diferentes tipos de datos, iterando por cada prueba sobre distintos tipos de datos.
 
* Los archivos del pool de datos lo pueden encontrar en las carpetas **_./Playwright/poolSources_** y **./fixtures**

### Estrategia con pool de datos (pseudo) aleatorio dinámico(10 escenarios)
* El pool de datos se generó con la herramienta [Mockaroo](https://www.mockaroo.com/), teniendo un URL que cambia de datos en cada request.
* El url que se usa es el siguiente: https://api.mockaroo.com/api/d352c390?count=10&key=3cfe4b60

