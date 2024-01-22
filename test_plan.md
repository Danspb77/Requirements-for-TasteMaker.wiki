# Test plan  of TasteMaker  MVP

Автор: Шурыгин Данил

## Введение
Целью  тестирования сайта TestMaker, предназначенного для добавление, просмотра, поиска и хранения рецептов является проверка соответствия требованиям основного функционала сайта и  повышения качества продукта. Тестирование будет фокусироваться на функциональных аспектах приложения, начиная от процессов регистрации и авторизации, заканчивая функциональностью просмотра, добавления и оценивания рецептов. Также будет произведено тестирование UI/UX интерфейса и usability.

## Тестоввая стратегия

### In scope
* Functional testing
* Usability testing
* User Interface Testing
* API testing

### Out of scope
* Security testing
* Performance testing 
* Stress testing
* Database testing
* Hardware and any other external interfaces
  
### Типы тестирования
* Unit
* API
* Integration
* System
* Acceptance
* Regression
* Smoke
* Retest
* Sanity
  
### Риски

1. Отсутствие доступа к серверу, на котором будет поднято приложение.
    * Воздействие: среднее
    * Решение: иметь возможность развернуть тестовое окружение на другом сервере
2. Риск неудовлетворительной производительности.
   * Воздействие: высокое
   * Решение: понадобиться арендовать еще сервера
3. Отсутствие члена команды в проуесе тестирования в течение недели.
   * Воздействие: среднее
   * Решение: необходимо четко координировать работу и не брать задач больше, чем возможно выполнить
  
## Цель тестирования

1. Проверить, что сайт корректно
   1.  регистрирует пользователя
   2.  авторизовывает пользователя
   3.  показывает рецепты
   4.  добавляет рецепты
2. Проверить, что сайт соответствует usability (понятен пользователю)
3. Проверить, что нет дефектов в UX/UI
   
## Критерии тестирования

### Критерии приостановки тестирования

* Нет тестового окружения
* Неготовые требования, находящиеся в процессе изменения 
* Провал smoke  тестов
* Провал 40% регрессионных тестов 
 
### Критерии выхода из тестирования

* Тестами покрыто 95% требований
* Смоук тесты проходит
* Critical path тесты проходят
* Закрыты все баги с Sevirity выше minor

## Планирование ресурсов

### Manual testers:
* Анастасия 
* Анна


### Automation QA: 
* Данил



### Инструменты:
* DevTools
* Kaiten
* GitHub
* GitHub Wiki
* Docker
* Python
* Pytest
* Selenium
* Requests
* Postman
* Chrome 


## Планирование и расписание


## Результаты тестирования
NEW FUNCTIONALITY
-
PERFORMANCE TESTING
It is not included in the scope/

UAT
Тест кейсы (ссылка) с высоким и средним приоритетом успешно проходят
Test cases with High and Medium priority are passed successfully

INFRASTRUCTURE
Google Chrome Version 119.0.6045.105 (Official Build) (64-bit)
Ubuntu Ubuntu 22.04.3 LTS 64 bit

ASSUMPTIONS + RISK

ASSUMPTIONS 
Access to the test environment will be available 90% of the time.
The infrastructure will support the required browsers.

RISK
Sudden changes in product requirements
Lack of access to third party services



