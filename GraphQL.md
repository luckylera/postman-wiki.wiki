[GraphQL](https://graphql.org/) — это язык запросов и серверная среда для API с открытым исходным кодом. Он появился в Facebook в 2012 году и был разработан для упрощения управления конечными точками для API на основе REST.

В GraphQL 3 типа запросов:
* Query - запрос информации, работает на протоколе HTTP
* Mutation - изменение данных, работает на протоколе HTTP
* Subscription - подписка на определенные запросы, работает на протоколе WebSocket

Создание запроса GQL:
![alt](https://github.com/user-attachments/assets/872f98b2-57d7-4431-9de2-8f48a7454401)

Схема GQL может быть загружена автоматически по url, либо приложена файлом на вкладке:
![alt](https://github.com/user-attachments/assets/028ddb0c-f86a-4fad-8946-4527c51badf6)

Для доступа к данным в скриптах используется конструкция:
`var data = pm.response.data;`

Запуск коллекций GQL доступен для платных аккаунтов Postman 

Скрипты, использованные для демо:
https://countries.trevorblades.com/

**Before query**

`pm.collectionVariables.set("countryCode", "DE");`

**After query**

```// Проверяем статус
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
var data = pm.response.data;

pm.test("Data contains 'country'", function () {
    pm.expect(data).to.have.property('country');
});

var country = data.country;

// Проверяем обязательные поля
pm.test("Country has 'native'", function () {
    pm.expect(country).to.have.property('native').that.is.a('string');
});

pm.test("Country has 'capital'", function () {
    pm.expect(country).to.have.property('capital').that.is.a('string');
});

pm.test("Country has 'emoji'", function () {
    pm.expect(country).to.have.property('emoji').that.is.a('string');
});

pm.test("Country has 'currency'", function () {
    pm.expect(country).to.have.property('currency').that.is.a('string');
});

pm.test("Country has 'name'", function () {
    pm.expect(country).to.have.property('name').that.is.a('string');
});

pm.test("Country has 'continent' with 'name'", function () {
        pm.expect(country).to.have.property('continent');
        pm.expect(country.continent).to.have.property('name').that.is.a('string');
        });

        pm.test("Country has 'languages' array", function () {
            pm.expect(country).to.have.property('languages').that.is.an('array');
            pm.expect(country.languages).to.have.length.of.at.least(1);
        });

        pm.test("First language has 'code' and 'name'", function () {
            var firstLang = country.languages[0];
            pm.expect(firstLang).to.have.property('code').that.is.a('string');
            pm.expect(firstLang).to.have.property('name').that.is.a('string');
});
```

https://api.qasandbox.ru/graphql

Получение и сохранение токена в vault:

```
const grToken = pm.response.data.loginScribe.token;
console.log(grToken);

if (grToken) {
    pm.vault.set("grToken", grToken).then(() => {
        console.log("Токен успешно сохранён в Vault");
    }).catch((err) => {
        console.error("Ошибка при сохранении токена в Vault:", err);
    });
} else {
    console.warn("Токен не найден в ответе");
}
```

