In OOP, inheritence is when you want to build a class based on another class

In fact, you can build 2 classes with one shared method to keep behavior without having to rewrite the class

## Simple inheritence

```cpp
class Bird {
  public:
    void sing(); // Every bird can sing :)
  protected:
    Beak beak_; // every bird have a beak :)
};

class FlyingBird: public Bird { // the class flying bird inherit from Bird
  public:
    void fly(); // only flying bird can fly
  protected:
    WingPair wings_; // flying birds have wings
};

class Pigeon: public FlyingBird {}; // a pigeon is a flying bird 
```

here, despite the pigeon having no variables or method, it can sing and can fly.
> [!NOTE]
> the variables are accessible inside the class pigeon because i put them in protected, private variables can only be accessible inside the member functions of the class

<img src="https://pbs.twimg.com/media/GjCgOUzbIAE8hmY.jpg" width="150px"/>

## Virtual inherience

Simple inheritence is very cool, if you want to do linear things... but what if we had a new class

```cpp
class VeryCute: public Bird {
  public:
    void beingVeryCute();
};
```
we also define a constructor for beak class
```cpp
Beak::Beak() {
   std::cout << "the bird have a beak" << std::endl;
}
```
now, we refine the pigeon (he is very cute)
```cpp
class Pigeon: public FlyingBird, public VeryCute {...
```

now, lets create a pigeon

```cpp
int main() {
    Pigeon joeThePigeon;
}
```
in stdout:
```
the bird have a beak
the bird have a beak
```

**Why ?** a pigeon does not have two beaks... <img src="https://media.tenor.com/aE2kxahQBz8AAAAM/ohh.gif" height="40px"/>

this is because two instances of bird are created.

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/04aa7ce8-b4f1-48f7-b975-801168687e2d" />

you see in this schema that either the FlyingBird and the VeryCute instances create a separate bird instance, it can lead to behavior where a method from VeryCute changes the beak but a method from FlyingBird will still access a beak that is unchanged, we do not want that.

### Lets use the Virtual inheritence.

Lets rewrite all the classes to make them inherit manually:

```cpp
class Beak {
    public:
    Beak() {
        std::cout << "the bird have a beak" << std::endl;
    }
};

class Bird {
  public:
    void sing(); // Every bird can sing :)
  protected:
    Beak beak_; // every bird have a beak :)
};

class VeryCute: virtual public Bird {
    public:
        VeryCute(): Bird() {}
        void beingVeryCute();
};

class FlyingBird: virtual public Bird { // the class flying bird inherit from Bird
  public:
    FlyingBird(): Bird() {}
    void fly(); // only flying bird can fly
  protected:
    WingPair wings_; // flying birds have wings
};

class Pigeot: virtual public Bird, virtual public FlyingBird, virtual public VeryCute {
  public:
    Pigeot(): Bird(), FlyingBird(), VeryCute() {}
}; // a pigeot is a flying bird
```

Now you can see that i do my inheritence manually, so now, the previous schema looks like this

<img width="300" height="300" alt="image" src="https://github.com/user-attachments/assets/dae3690c-7a57-4d2f-82ce-19f3b6149595" />

and everyone is happy !

<img src="https://i.pinimg.com/564x/16/8c/3f/168c3fa9392c7f3145620fb0efbe17ff.jpg"/>
