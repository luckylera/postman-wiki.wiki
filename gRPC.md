**gRPC **- это система удалённого вызова процедур RPC c открытым исходным кодом, первоначально разработанная в Google в 2015 году. В качестве транспорта используется [HTTP/2](https://ru.wikipedia.org/wiki/HTTP/2), в качестве языка описания интерфейса — [Protocol Buffers](https://ru.wikipedia.org/wiki/Protocol_Buffers).

Для работы с запросами необходимо импортировать *.proto, это можно сделать двумя способами:
1. Нажать на три точки рядом с плюсом - выбрать Импорт - перетащить файл в окно импорта
2. Создать gRPC-запрос => Service definition => Import a proto.file => Select protobuf.proto 

Для создания запроса необходимо нажать плюс и выбрать gRPC  

Скрипты:

```
const userId = pm.request.messages.all()[0].data.id;
const userName = pm.request.messages.all()[0].data.name;

console.log("ID:", userId);
console.log("Name:", userName);

pm.collectionVariables.set("id", userId);
pm.collectionVariables.set("name", userName);

pm.test('Status code is 0', function () {
    pm.response.to.have.statusCode(0);
});
pm.test('Response message exists', function () {
    pm.response.to.have.message({
        message: "Person added successfully"
    });
});
```