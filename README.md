class car:
    def __init__(self, brand, model):
        self.brand = brand
        self.model = model

    def drive(self):
        print (f'{self.brand} , {self.model} is driving')

my_car = car('toyota', 'vios')
my_car.drive()


class ElectricCar(car):
    def __init__(self, brand, model, battery_size):
        super().__init__(brand, model)   

        self.battery_size = battery_size

    def charge(self):
        print(f"The {self.battery_size}kWh battery is charge")
my_car = Car('Toyota', 'Vios')
my_car.drive()
my_ev = ElectricCar('Tesla', 'Model 3', 75)
my_ev.drive()
my_ev.charge()
