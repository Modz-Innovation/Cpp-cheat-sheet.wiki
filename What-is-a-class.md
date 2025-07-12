### Syntax

```cpp
class Person {
  public:
    Person(const std::string &name) noexept;
    ~Person() = default;
    const std::string &getName() const noexept;
    void changeName(const std::string &) noexept;
  private:
    std::string name_;
};

...

int main() {
    Person person("Johnny");

    std::cout << person.getName() << std::endl; // in stdout: Johnny
}
```

This, ladies and gentleman, is a class ! (and a little exemple on how to use it)  <img src="https://i.pinimg.com/736x/e3/28/8f/e3288f72ccd9bc0ddac441a2f12f59db.jpg" height="30px"/>

it is composed of:

- A symbol `class Person`, this is her name

- an access specifyer `public:` this is a keyword to specify from where i can use the following methods or variables. there is actually 3 of them: `public`, `private` and `protected` ([the best site of all time](https://en.cppreference.com/w/cpp/language/access.html))

- A constructor `Person()` this have the name of the class and define the behavior of the creation of the object, here, the constructor look like this: 
```cpp
Person::Person(const std::string &name) noexept: name_(name) {}
```
Here the name passed in argument of the creation of the class is copied to the member variable `name_`

- Methods `const std::string &getName() const noexept;` this is a method, also called a member function. this is a function that have access to all the data and methods inside the member class (with the keyword `this`): here is an exemple of the previous method:
```cpp
const std::string &Person::getName() const noexept {
    return this->name_;
}
```

- A variable `std::string name_;` this is a variable linked to the class, it is very rare to have public variables.

this class is very basic, i invite you to quickly read the [std::string page](https://en.cppreference.com/w/cpp/string/basic_string.html)

<img src="https://static.wikia.nocookie.net/lore-de-lakaka/images/4/44/Le_Mastermind.png/revision/latest/smart/width/250/height/250?cb=20250424145718&path-prefix=fr" height="400px"/> 
