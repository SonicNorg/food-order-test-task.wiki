## Общее описание

Имеется бизнес-процесс "Заказ еды на дом". Система поддерживает работу с конфигурируемым числом ресторанов.
Есть два сценария:
1) [Просмотр ассортимента с ценами](https://github.com/SonicNorg/food-order-test-task/wiki/%D0%9F%D0%BE%D0%BB%D1%83%D1%87%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B0%D1%81%D1%81%D0%BE%D1%80%D1%82%D0%B8%D0%BC%D0%B5%D0%BD%D1%82%D0%B0-%D0%B8-%D1%86%D0%B5%D0%BD)
2) [Оформление заказа](https://github.com/SonicNorg/food-order-test-task/wiki/%D0%9E%D1%84%D0%BE%D1%80%D0%BC%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5-%D0%B7%D0%B0%D0%BA%D0%B0%D0%B7%D0%B0)

## Требуется:
1. Создать многомодульный gradle-проект со следующими модулями: RestaurantAPI, RestaurantService, FoodOrderService
1. Каждый модуль должен собираться в jar-артефакт, API не должен содержать метод main (он будет использоваться только как зависимость: FoodOrderService будет юзать оттуда клиент, а RestaurantService - имплементить это АПИ в своем @RestController.

### Запуск и взаимодействие:
Рестораны запускаются с передачей имени, под которым они зарегаются в Консуле, и кода ресторана (тип int), переданного в `main(String[] args)`:  
`java -Dspring.application.name="BurgerKing" -jar restaurant.jar 1001`  
`java -Dspring.application.name="KFC" -jar restaurant.jar 1002`  
Сервис запускается с дефолтным именем, заданным в конфиг-файле в коде проекта:  
`java -jar food.jar`  
