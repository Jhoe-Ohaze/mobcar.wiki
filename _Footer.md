# **Aplicação de Clean Architecture em Dart**

O objetivo deste artigo é aplicar de forma básica e didática os conceitos de Clean Architecture em uma aplicação, utilizando a linguagem Dart.

---

Imagine que você tem uma aplicação que depende de uma requisição REST de dados de um item qualquer:

```Dart
// main.dart
final RestFunctions database = RestFunctions();

void main() async {
  final Map<String, dynamic> item = await database.getItem();
  
  print('id: ${item['id']}');
  print('name: ${item['name']}');
  print('tag: ${item['tag']}');
  print('active: ${item['active']}');

  if(item['active'] == true) {
	showItemCard(
	  id: item['id'],
	  name: item['name'],
	  tag: item['tag'],
	);
  }
}

class RestFunctions {
  Future<Map<String, dynamic>> getItem() async {
	final response = await http.get('http://thisisanexamp.le/item/');
	return response.body;
  }
}
```

Podemos observar que a execução da aplicação está fortemente acoplada à implementação de requisição em `RestFunctions` e seu retorno de dados, e qualquer alteração nela irá impactar toda a codificação na `main()` .

Para promover o desacoplamento de nossa aplicação, devemos seguir alguns passos:

1. **Criar uma entidade**

   A entidade define qual conjunto de dados será utilizado pela nossa aplicação.

   ```Dart
   // entities/item_entity.dart
   class ItemEntity {
     final int id;
     final String name;
     final String tag;
     final bool active;
   
     const ItemEntity({
   	required this.id,
   	required this.name,
   	required this.tag,
   	required this.active,
     });
   }
   ```
2. **Criar um caso de uso da requisição**

   O caso de uso definirá como deverá ocorrer a requisição feita pela aplicação. Este caso de uso utilizará uma interface de gateway que será criada logo em seguida.

   ```Dart
   // use_cases/get_item_usecase.dart
   class GetItemUsecase {
     final IDataGateway gateway;
   
     GetItemUsecase(this.gateway);
   
     Future<ItemEntity> getItem() async {
   	return await gateway.getItem();	
     }
   }
   ```
3. **Criar um interfaceamento do portal de acesso (Gateway)**

   O interfaceamento permirá que nossa main não dependa de um serviço específico, e sim de um contrato que poderá ser implementado por qualquer serviço.

   ```Dart
   // gateways/data_gateway.dart
   abstract interface class IDataGateway {
     Future<ItemEntity> getItem();
   }
   ```
4. **Use um adaptador de dados**
   É necessário converter os dados recebidos para obedecer as regras de negócio da aplicação (Entidades).

   ```Dart
   // adapters/item_mapper.dart
   class ItemMapper {
     static ItemEntity fromMap(Map<String, dynamic> map) {
   	return ItemEntity(
   	  id: map['id'],
   	  name: map['name'],
   	  tag: map['tag'],
   	  active: map['active'],
   	);
     }
   }
   ```
5. **Implementar o interfaceamento e utilizar o adaptador**

   ```Dart
   // gateways/rest_gateway.dart
   class RestGateway implements IDataGateway {
     @override
     Future<ItemEntity> getItem() async {
   	final response = await http.get('http://thisisanexamp.le/item/');
   	return ItemMapper.fromMap(response.body);
     }
   }
   ```

Concluindo estes passos e aplicando as devidas substituições, podemos observar que a nossa `main.dart`  ficará desta forma:

```Dart
// main.dart
final IDataGateway database = RestGateway();
final GetItemUsecase usecase = GetItemUsecase(database);

void main() async {
  final ItemEntity item = await usecase.getItem();
  
  print('id: ${item.id}');
  print('name: ${item.name}');
  print('tag: ${item.tag}');
  print('active: ${item.active}');

  if(item.active == true) {
	showItemCard(
	  id: item.id,
	  name: item.name,
	  tag: item.tag,
	);
  }
}
```

Agora, nossa aplicação não é mais dependente de `RestFunctions()`, podendo este ser substituido por qualquer serviço que cumpra o contrato de `IDataGateway` definido pela aplicação. Qualquer alteração no retorno de dados não impactará diretamente na aplicação, pois apenas o adaptador de dados precisará ser ajustado, evitando que o código em `main()` precise ser modificado.
Por fim, a aplicação foi dividida em 4 camadas de responsabilidade, e a organização de arquivos do seu projeto será algo similar a isto:

```
lib
  - main.dart
  \adapters
    - item_mapper.dart
  \entities
    - item_entity.dart
  \gateways
    - data_gateway.dart
    - rest_gateway.dart
  \use_cases
    - get_item_usecase.dart
```