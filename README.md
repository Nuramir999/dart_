# dart_


abstract class Transport {
  String name;
  double _speed;

  Transport(this.name, this._speed);

  double get speed => _speed;

  set speed(double value) {
    if (value >= 0) {
      _speed = value;
    } else {
      print('Скорость не может быть отрицательной!');
    }
  }

  void move();

  void showInfo() {
    print('Название: $name');
    print('Скорость: $_speed км/ч');
  }
}

abstract class Refuelable {
  void refuel();
}

class Car extends Transport implements Refuelable {
  String brand;

  Car(String name, double speed, this.brand)
      : super(name, speed);

  @override
  void move() {
    print('Автомобиль едет по дороге');
  }

  @override
  void refuel() {
    print('Автомобиль заправлен');
  }
}

class Bicycle extends Transport {
  String type;

  Bicycle(String name, double speed, this.type)
      : super(name, speed);

  @override
  void move() {
    print('Велосипед движется');
  }
}

class Motorcycle extends Transport implements Refuelable {
  String brand;

  Motorcycle(String name, double speed, this.brand)
      : super(name, speed);

  @override
  void move() {
    print('Мотоцикл едет по дороге');
  }

  @override
  void refuel() {
    print('Мотоцикл заправлен');
  }
}

void main() {
  Car car1 = Car('BMW', 120, 'BMW');
  Car car2 = Car('Mercedes', 140, 'Mercedes');
  Car car3 = Car('Toyota', 100, 'Toyota');

  Bicycle bicycle1 = Bicycle('Горный велосипед', 25, 'Горный');
  Bicycle bicycle2 = Bicycle('Спортивный велосипед', 30, 'Спортивный');

  Motorcycle motorcycle = Motorcycle('Kawasaki', 160, 'Kawasaki');

  List<Transport> transports = [
    car1,
    car2,
    car3,
    bicycle1,
    bicycle2,
    motorcycle
  ];

  print('Список транспорта');

  for (var transport in transports) {
    transport.showInfo();
    transport.move();
    print('----------------');
  }

  print('ЗАПРАВКА');

  car1.refuel();
  motorcycle.refuel();

  print('Изменение скорости');

  car1.speed = 150;
  car1.showInfo();

  car1.speed = -50;
  car1.showInfo();
}
