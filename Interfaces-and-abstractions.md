<img src="https://media2.giphy.com/media/v1.Y2lkPTZjMDliOTUyOGdhMGo3OWRhd2k0djF6MjlpZ2F1NjZjdzlncGVhb2pnOHY2dWV2diZlcD12MV9naWZzX3NlYXJjaCZjdD1n/BcsP48Gi2cqLS/source.gif"/>

When doing OOP, we always want to simplify everything by making it generic.

Now, lets make a class that contain multiple vectors of different similar datatypes.

```cpp
class Zoo {
  public:
     void feedTheAnimals();
  private:
     std::vector<Lion> lions_;
     std::vector<Penguin> penguins_;
     std::vector<Elephant> elephants_;
     std::vector<Crocodile> crocodiles_;
     std::vector<Monkey> monkeys_;
     ...
};

void Zoo::feedTheAnimals() {
   for (Lion &l : this->lions_) l.eat();
   for (Lion &p : this->penguins_) p.eat();
   for (Lion &e : this->elephants_) e.eat();
   for (Lion &c : this->crocodiles_) c.eat();
   for (Lion &m : this->monkeys_) m.eat();
   ...
}
```

This is very unpleasant, this mean that you have to add a line in both the class, the functions, and basicly everywhere the animals are parsed. what if we treated the animals in a common data structure ?

### Interfaces

Welcome to the world of OOP, where you can make abstractions for your classes, calling them without actually knowing what they really are.

Lets retake the example above with a new class:
```cpp
class IAnimal {
  public:
    virtual void eat() = 0;
};

class Lion: public IAnimal {
  public:
    void eat() override;
};

...

class Zoo {
  public:
    void feedTheAnimals();
  private:
    std::vector<std::unique_ptr<IAnimal>> animals_;
};

void Zoo::feedTheAnimals() {
    for (auto &a : this->animals_) a.eat();
}
```

ahhh this is better. Lets break it down.

we have a class called an "Interface": ```class IAnimal```, this class is only composed of "pure virtual" methods, that are by definition not defined. (pure virtual are wrote ```virtual *prototype* = 0;```).

> [!NOTE]
> an Interface cannot be declared, you can not store a `IAnimal`, this is why we are using pointers.

`virtual` keyword means that it can be replace in child classes, and `override` means that the method replace the one from the parent class.

for more infos about [how it works](https://pabloariasal.github.io/2017/06/10/understanding-virtual-tables/)

### Abstract classes

An abstract class is defined by "a class with at least one pure virtual method". They are meant to give "default methods" or define generic behavior to all of the child classes classes.

```cpp
class IAnimal {
  public:
    virtual void eat() = 0;
};

class AMammal: public IAnimal {
  protected:
    int hairNb_;
};

class AAquaticMammal: public AMammal {
  public:
    virtual void swim() {
        std::cout << "life could be a dream !" << std::endl;
    }
};

class Wale: public AAquaticMammal {
  public:
    void eat() override {
      std::cout << "try find a fish to eat" << std::endl;
      this->swim();
      std::cout << "fish found: gnom gnom gnom..." << std::endl;
      std::cout << "btw i have " << this->hairNb_ << " number of hair" << std::endl;  
    }
};
```

And just like that, we created a new class that keeps the generic behaviour of the parent classes and only define the specificity that belong to her :)

<img src="https://i.imgflip.com/6rgla7.gif"/>