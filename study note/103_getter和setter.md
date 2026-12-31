<!-- 103_getter和setter -->

lass Person:
    max_age = 120
    def __init__(self, name, age, idcard):
        self.name = name        
        self._age = age         
        self.__idcard = idcard 

# 注册受限制age属性getter方法，使用@property装饰
    @property
    def age(self):
        return self._age

# 注册受限制age属性setter方法，@age.setter装饰
    @age.setter
    def age(self, value):
        if value <= Person.max_age:
            self._age = value