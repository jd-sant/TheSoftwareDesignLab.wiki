# Pool de datos a-priori
Para la integración de esta estrategia en nuestros escenarios de prueba, decidimos usar la herramienta de [Mockaroo](https://mockaroo.com/), esta aplicación nos permite crear un esquema de datos al cual definir el nombre del campo a usar, tipo de dato, e incluso, poder definir una fórmula para una mayor edición de los campos. En este caso generamos los archivos en formato json los cuales fueron agregados en la carpeta fixture de Cypres con el objetivo de aprovechar la funcionalidad de carga de datos de Cypress con el comando [fixture](https://docs.cypress.io/api/commands/fixture). Este comando se implemento en el beforeEach de los specs de Cypress para que cada prueba lo cargue previa a su ejecución. Un ejemplo es el siguiente:
```
    let baseData;
    beforeEach(() => {
        cy.fixture('siteDescription.json').then((data) => {
            const randomIndex = Math.floor(Math.random() * data.length);
            baseData = data[randomIndex]; // Asignar los datos a la variable baseData
        });
        Cypress.Screenshot.defaults({
            disableTimersAndAnimations: false,
        });
        // Given the user has navigated to the Ghost site
        given steps.givenNavigateToTheSite();
    });  
```
# Pool de datos pseudo-aleatorios
En este caso tambien nos apoyamos en Mockaroo, la ventaja es que una vez definido el esquema de datos a-priori, dicho esquema se puede guardar e implementar en una API para ser expuesta en Mockaroo y consumida al momento de generar la prueba, esto se implemento en Cypress mediante un médoto GET. Un ejemplo a continuación:
```
    let baseData;
    let mockData;
    beforeEach(() => {
        // Realizar la petición a la API de Mockaroo para obtener 1000 registros
        cy.request({
            method: 'GET',
            url: 'https://my.api.mockaroo.com/siteDescription?key=9f987470',
        }).then((response) => {
            // Asegurarse de que la respuesta sea exitosa
            expect(response.status).to.eq(200);
            mockData = response.body; // Asignamos la respuesta a la variable mockData
            const randomIndex = Math.floor(Math.random() * mockData.length);
            baseData = mockData[randomIndex];
        });
        Cypress.Screenshot.defaults({
            disableTimersAndAnimations: false,
        });
        // Given the user has navigated to the Ghost site
        givenSteps.givenNavigateToTheSite();
    });
```
# Pool de datos aleatorios
Para este caso, decidimos apoyarnos en la herramienta [Faker](https://fakerjs.dev/guide/), esta herramienta nos permite generar dátos aleatorios sin necesidad de definir un esquema previamente. Esta herramienta se uso al igual que las anteriores en el before each donde se definia el pool de datos a utilizar en la prueba. Un ejemplo a continuación:
```
    let baseData;
    beforeEach(() => {
        baseData = {
            siteNameField: faker.string.sample(),
            siteDescriptionField: faker.string.sample(),
        }
        Cypress.Screenshot.defaults({
            disableTimersAndAnimations: false,
        });
        // Given the user has navigated to the Ghost site
        givenSteps.givenNavigateToTheSite();
    });
```