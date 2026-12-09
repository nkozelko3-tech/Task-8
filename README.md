Задания для закрепления

**Тема 1. Классы, инкапсуляция, методы и геттеры/сеттеры**


1. **Инкапсулированный термостат:** Создайте класс `Thermostat` с приватным полем `_temperatureCelsius`. Реализуйте геттер температуры в градусах Фаренгейта и сеттер с ограничением диапазона от -50 до +100 °C.

<img width="1920" height="1080" alt="2026-10-30_08-42-26" src="https://github.com/user-attachments/assets/6e3d184b-c5f3-4ac3-8fb0-aa929ddbdc81" />

```dart
class Thermostat {

  double _temperatureCelsius = 0.0;


  double get temperatureFahrenheit => (_temperatureCelsius * 9 / 5) + 32;


  set temperatureCelsius(double value) {
    if (value < -50 || value > 100) {
      throw ArgumentError('Температура должна быть в диапазоне от -50 до +100 °C. Получено: $value');
    }
    _temperatureCelsius = value;
  }
}

void main() {
  var thermostat = Thermostat();
  thermostat.temperatureCelsius = 25.0;
  print('Температура в Фаренгейтах: ${thermostat.temperatureFahrenheit}°F'); // 77.0°F
  
}
```

2. **Счетчик шагов с защитой от скручивания:** Разработайте класс `Pedometer`, где текущие шаги можно только увеличивать через метод `addSteps(int count)`, а уменьшать нельзя.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1bd99980-4428-45b8-b208-9ee6342c2311" />

```dart
class Pedometer {
  int _steps = 0;

 
  int get steps => _steps;

  
  void addSteps(int count) {
    if (count <= 0) {
      
      throw ArgumentError('Количество добавляемых шагов должно быть больше нуля.');
    }
    _steps += count;
  }
}

void main() {
  var pedometer = Pedometer();
  pedometer.addSteps(100);
  pedometer.addSteps(50);
  print('Пройдено шагов: ${pedometer.steps}'); // 150
  
  
}
```

3. **Модель книги с расчетом времени чтения:** Класс `Book` содержит поля названия и числа страниц. Добавьте вычисляемый геттер `estimatedReadingHours`, считающий время из расчета 1 страница в 2 минуты.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5722e02d-f1e3-44b6-94f1-ffddd97d21f8" />

```dart
class Book {
  final String title;
  final int pages;

  Book(this.title, this.pages);


  double get estimatedReadingHours => (pages * 2) / 60;
}

void main() {
  var book = Book('Dart для профи', 300);
  print('Книга: "${book.title}"');

  print('Примерное время чтения: ${book.estimatedReadingHours} часов'); 
}
```

4. **Валидатор пароля в сеттере:** Класс `UserCredentials` с приватным паролем `_passwordHash`. Сеттер принимает сырую строку, проверяет ее длину (\(\ge 8\) символов) и сохраняет псевдо-хэш.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f004263-1f5c-48ca-8fcb-9608c5804cf1" />

```dart
import 'dart:convert';

class UserCredentials {
  String? _passwordHash;

  String? get passwordHash => _passwordHash;

  
  set password(String rawPassword) {
    if (rawPassword.length < 8) {
      throw ArgumentError('Пароль должен содержать минимум 8 символов.');
    }
    
   
    _passwordHash = base64Encode(utf8.encode(rawPassword));
  }
}

void main() {
  var user = UserCredentials();
  user.password = 'supersecret123';
  print('Сохраненный хэш: ${user.passwordHash}');
  
  
}
```

5. **Статический счетчик экземпляров:** Добавьте в класс `DeviceSession` статическое поле `static int activeSessionsCount`, которое увеличивается при создании каждого нового объекта.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0def82b8-a749-4eda-9810-543b23cd2482" />

```dart
class DeviceSession {
  
  static int activeSessionsCount = 0;

  
  DeviceSession() {
  
    activeSessionsCount++;
  }
}

void main() {
  print('Начальное количество сессий: ${DeviceSession.activeSessionsCount}'); 
  
  var session1 = DeviceSession();
  var session2 = DeviceSession();
  var session3 = DeviceSession();
  
  print('Количество сессий после создания трех объектов: ${DeviceSession.activeSessionsCount}');
}

Тема 2. Все виды конструкторов: Named, Initializer List, Factory, Const


Задания для закрепления

1. Именованные конструкторы цвета: Создайте класс `AppColor` с конструкторами `AppColor.fromHex(String hex)` и `AppColor.fromRGBO(int r, int g, int b, double o)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b24f2b5-8808-4f5d-847d-14e11400e3d5" />

```dart
class AppColor {
  String? hex;
  int? r, g, b;
  double? o;

  AppColor.fromHex(this.hex);
  AppColor.fromRGBO(this.r, this.g, this.b, this.o);
}
```

2. Константная точка на плоскости: Создайте класс `const Point2D(this.x, this.y)`. Создайте два идентичных константных объекта и убедитесь, что `identical(p1, p2) == true`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/45554526-b15c-4d64-a834-a8cf30409f51" />

```dart
class Point2D {
  final double x;
  final double y;

  const Point2D(this.x, this.y);
}

void main() {
  const p1 = Point2D(1.0, 2.0);
  const p2 = Point2D(1.0, 2.0);
  print(identical(p1, p2) == true); // true
}
```

3. Список инициализации с assert: Создайте класс `Rectangle` с полями ширины и высоты. В списке инициализации добавьте проверку `assert(width > 0 && height > 0)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b7ec7d46-3ae6-48fc-bf01-c2fadd89cf7c" />

```dart
class Rectangle {
  final double width;
  final double height;

  Rectangle(this.width, this.height)
      : assert(width > 0 && height > 0);
}
```

4. Фабричный синглтон сетевого клиента: Реализуйте класс `ApiClient` с фабричным конструктором `factory ApiClient()`, гарантированно возвращающим один и тот же приватный экземпляр.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0cfddb2-a6b3-4f16-afb0-3327c07364f8" />

```dart
class ApiClient {
  static final ApiClient _instance = ApiClient._internal();

  factory ApiClient() {
    return _instance;
  }

  ApiClient._internal();
}
```

5. Редирект конструктора (Redirecting constructor): Напишите класс `Circle(this.radius)` и именованный конструктор `Circle.unit() : this(1.0);`, перенаправляющий вызов на основной.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b2b764b-078f-4cc8-bebf-acb6811e5af0" />

```dart
class Circle {
  final double radius;

  Circle(this.radius);
  
  Circle.unit() : this(1.0);
}

Тема 3

1. **Иерархия банковских карт:** Создайте базовый класс `Card` и наследников `DebitCard` (без овердрафта) и `CreditCard` (с лимитом овердрафта).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f0ea649-f797-4317-93ec-e390254193ab" />

```dart
class Card {
  double balance;

  Card(this.balance);

  void withdraw(double amount) {
    if (amount <= balance) {
      balance -= amount;
      print('Успешно снято $amount. Баланс: $balance');
    } else {
      print('Недостаточно средств.');
    }
  }
}

class DebitCard extends Card {
  DebitCard(double balance) : super(balance);
}

class CreditCard extends Card {
  double overdraftLimit;

  CreditCard(double balance, this.overdraftLimit) : super(balance);

  @override
  void withdraw(double amount) {
    if (amount <= balance + overdraftLimit) {
      balance -= amount;
      print('Успешно снято $amount. Баланс: $balance');
    } else {
      print('Превышен лимит овердрафта.');
    }
  }
}
```

2. **Полиморфный список виджетов:** Создайте список `List<BaseScreen>` и в цикле вызовите метод `render()` для каждого элемента независимо от конкретного подтипа.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62ccdc74-4d6c-4289-b5ef-1e0a938143da" />

```dart
abstract class BaseScreen {
  void render();
}

class HomeScreen extends BaseScreen {
  @override
  void render() {
    print('Rendering HomeScreen');
  }
}

class ProfileScreen extends BaseScreen {
  @override
  void render() {
    print('Rendering ProfileScreen');
  }
}

void main() {
  List<BaseScreen> screens = [
    HomeScreen(),
    ProfileScreen(),
  ];

  for (var screen in screens) {
    screen.render();
  }
}
```

3. **Использование super-параметров (Dart 2.17+):** Перепишите конструктор наследника с использованием компактного синтаксиса `SubClass({required super.id, super.title});`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/80dc0494-e067-4686-a51d-e3633a712607" />

```dart
class Parent {
  final int id;
  final String? title;

  Parent({required this.id, this.title});
}

class SubClass extends Parent {
  SubClass({required super.id, super.title});
}

```

4. **Ковариантный параметр метода (`covariant`):** Покажите пример сужения типа аргумента в переопределенном методе подкласса с помощью ключевого слова `covariant`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ff9a3078-8353-475b-9e27-d6e56fe218f4" />

```dart
class Animal {
  void interact(Animal other) {
    print('Животное взаимодействует с животным');
  }
}

class Dog extends Animal {
  @override
  void interact(covariant Dog other) {
    print('Собака взаимодействует с собакой');
  }
}
```

5. **Предотвращение переопределения через `@nonVirtual`:** Создайте метод критической проверки лицензии в базовом классе и запретите его изменение в наследниках.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/16ed52a1-e367-4394-b1f3-5ca7af62bef2" />

```dart
import 'package:meta/meta.dart';

class BaseProduct {
  @nonVirtual
  void verifyLicense() {
    print('Лицензия проверена. Доступ разрешен.');
  }
}

class ProProduct extends BaseProduct {
  // Попытка переопределить метод verifyLicense() 
  // вызовет ошибку на этапе анализа кода.
}

Тема 4

1. **Контракт локального кэша:** Объявите интерфейс `StorageService` с методами `save(String key, String val)`, `read(String key)`, `delete(String key)`. Реализуйте класс `MemoryStorageService` через `implements`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c4bd8c64-abae-446a-8a31-f58e65833eee" />

```dart
abstract interface class StorageService {
  void save(String key, String val);
  String? read(String key);
  void delete(String key);
}

class MemoryStorageService implements StorageService {
  final Map<String, String> _storage = {};

  @override
  void save(String key, String val) {
    _storage[key] = val;
  }

  @override
  String? read(String key) {
    return _storage[key];
  }

  @override
  void delete(String key) {
    _storage.remove(key);
  }
}
```

2. **Множественная реализация интерфейсов:** Создайте класс `SmartTv`, реализующий сразу два несвязанных интерфейса: `Displayable` и `NetworkConnectable`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/02c5cec7-c0b8-4c80-88d0-3c969dbad3d1" />

```dart
abstract interface class Displayable {
  void display();
}

abstract interface class NetworkConnectable {
  void connect();
}

class SmartTv implements Displayable, NetworkConnectable {
  @override
  void display() {}

  @override
  void connect() {}
}
```

3. **Sealed-иерархия авторизации:** Создайте `sealed class AuthState` с наследниками `Unauthenticated`, `Authenticating`, `Authenticated(User user)` и `AuthFailed(String reason)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/706747bf-0c4b-41c0-a4ed-59f2e1f848c2" />

```dart
class User {}

sealed class AuthState {}

class Unauthenticated extends AuthState {}

class Authenticating extends AuthState {}

class Authenticated extends AuthState {
  final User user;
  Authenticated(this.user);
}

class AuthFailed extends AuthState {
  final String reason;
  AuthFailed(this.reason);
}
```

4. **Модификатор `base class`:** Создайте класс `base class Engine`, гарантирующий, что сторонние библиотеки смогут только наследовать его (`extends`), но не смогут реализовать его как чистый интерфейс (`implements`).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dd195c7f-1586-4577-ace6-d5663591033b" />

```dart
base class Engine {
  void start() {}
}
```

5. **Модификатор `interface class`:** Создайте чистый интерфейсный контракт, исключающий прямое наследование реализации вне родной библиотеки.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a5a83b7f-4b79-4109-89ad-9ef70e5f52f6" />

```dart
interface class DeviceContract {
  void initialize() {}
}

Тема 5

1. **Миксин сериализации в JSON:** Создайте миксин `JsonPrintable`, добавляющий любому классу метод `printAsJson()`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5bee927d-3804-4909-8d9e-3c4715e2775c" />

```dart
import 'dart:convert';

mixin JsonPrintable {
  void printAsJson() {
    print(jsonEncode(this));
  }
}
```

2. **Ограничение миксина на ChangeNotifier:** Создайте миксин `AutoDisposer on ChangeNotifier`, добавляющий флаг `bool isDisposed` и проверяющий его в методах.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bed1e1a8-1b56-4d66-8f1b-6e0e8cb8f4a5" />

```dart
class ChangeNotifier {
  void notifyListeners() {}
  void dispose() {}
}

mixin AutoDisposer on ChangeNotifier {
  bool isDisposed = false;

  @override
  void notifyListeners() {
    if (!isDisposed) {
      super.notifyListeners();
    }
  }

  @override
  void dispose() {
    isDisposed = true;
    super.dispose();
  }
}
```

3. **Аналитический трекер кликов:** Напишите миксин `AnalyticsTracker` с методом `trackEvent(String eventName)` и примените его к классу кнопки `CustomButton`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b4109ec-5d37-4c02-9c21-bbbe2c428b4f" />

```dart
mixin AnalyticsTracker {
  void trackEvent(String eventName) {
    print('Tracked event: $eventName');
  }
}

class CustomButton with AnalyticsTracker {
  void onClick() {
    trackEvent('button_clicked');
  }
}
```

4. **Порядок линеаризации миксинов:** Создайте класс с двумя миксинами, реализующими одинаковый метод `execute()`. Покажите на практике, метод какого миксина выполнится первым (принцип правого приоритета).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b39e49ab-1ac1-4b2f-b300-58dc702cd6ae" />

```dart
mixin MixinA {
  void execute() => print('MixinA');
}

mixin MixinB {
  void execute() => print('MixinB');
}

class MixedClass with MixinA, MixinB {}

void main() {
  MixedClass().execute();
}
```

5. Миксин кэширования вычислений: Создайте миксин `MemoizationMixin`, сохраняющий результаты тяжелых математических функций в словарь по строковому ключу аргументов.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dfea7ef7-5f51-4356-ac8e-e77b88e244b5" />
dart
mixin MemoizationMixin {
  final Map<String, dynamic> _cache = {};

  dynamic memoize(String key, dynamic Function() computation) {
    if (_cache.containsKey(key)) {
      return _cache[key];
    }
    final result = computation();
    _cache[key] = result;
    return result;
  }
}

class MathSolver with MemoizationMixin {
  int heavyCalculation(int n) {
    return memoize('heavy_$n', () {
      int sum = 0;
      for (int i = 0; i < n * 1000000; i++) {
        sum += i;
      }
      return sum;
    });
  }
}

# 50 дополнительных заданий по ООП
Эти практические задачи охватывают типовые ситуации разработки Flutter-приложений: модели данных, интерфейсы, сетевое взаимодействие, состояние интерфейса, аналитику и безопасность.
## Раздел 1: Модели данных, DTO и конструкторы

<img width="1916" height="968" alt="image" src="https://github.com/user-attachments/assets/76c22bb3-00b5-4182-9f63-8ede28397559" />

<img width="1892" height="919" alt="image" src="https://github.com/user-attachments/assets/64c0bc50-2084-473d-a924-d4e39dd2416e" />

<img width="1916" height="920" alt="image" src="https://github.com/user-attachments/assets/c4ca8c84-276f-4a4f-8688-acc0acc087dd" />

<img width="1908" height="948" alt="image" src="https://github.com/user-attachments/assets/01ed1192-f532-49ef-9710-67169477e860" />

<img width="1918" height="939" alt="image" src="https://github.com/user-attachments/assets/ac527025-2f63-4960-989d-3d5bf974c54a" />

<img width="1919" height="957" alt="image" src="https://github.com/user-attachments/assets/b36ea93b-6562-48dd-b2ae-71228c8dc12c" />

Блок 2: Наследование и иерархия UI-компонентов

<img width="1920" height="934" alt="image" src="https://github.com/user-attachments/assets/c176e854-4199-4be3-a906-80001c464e47" />

<img width="1920" height="942" alt="image" src="https://github.com/user-attachments/assets/f7ba90fc-b7f3-4839-930c-80d003d84496" />

<img width="1915" height="939" alt="image" src="https://github.com/user-attachments/assets/b04a0e40-ea4a-4377-8160-7cf96931a52c" />

<img width="1919" height="963" alt="image" src="https://github.com/user-attachments/assets/100a3e9d-06d7-4cdb-865c-74a493d9adeb" />

Блок 3: Абстрактные контракты, интерфейсы и репозитории

<img width="1493" height="950" alt="image" src="https://github.com/user-attachments/assets/3fc7a8ad-e027-411d-b116-e51e573c3854" />

<img width="1432" height="964" alt="image" src="https://github.com/user-attachments/assets/3dbf536d-edeb-4513-b0f9-05415acbd8d4" />

<img width="1445" height="956" alt="image" src="https://github.com/user-attachments/assets/8f028893-bc22-4579-8ebd-64371a85f91d" />

<img width="1464" height="955" alt="image" src="https://github.com/user-attachments/assets/1fa63c85-2ed3-4a4f-b99c-428cf0e12003" />





















