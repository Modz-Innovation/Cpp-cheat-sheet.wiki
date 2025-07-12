<img src="https://external-preview.redd.it/SA8Bi52vaX9D2uRBzE1Qkke4ljZH-nwAG2VlisOuy30.jpg?auto=webp&s=c0ac221ba455cd25138abd5d03cb230c5b2082ed" height="400px"/>

In C, when you wanted to make a struct interact with multiple data types, you had to make multiple symbols to define them:
```c
void player_eat_meat(player_t *player, const meat_t *meat);
void player_eat_veggie(player_t *player, const veggie_t *veggie);
void player_eat_cheese(player_t *player, const cheese_t *cheese);
```

with all these functions doing a slightly different thing based on the type of the food.

in C++, you can define multiple methods that can have the same name and take different parameters.

```cpp
class Player {
  public:
  void eat(const Meat &);
  void eat(const Veggie &);
  void eat(const Cheese &);
};
```

it leads to a more readable code and more intuitive.

> [!NOTE]
> you can also apply polymorphism on constructors

### Templates

Polymorphism is cool, but... what if you actually does not care about the type you are taking, what if you want to make a very generic function that can accept any type...

**We are using templates**
```cpp
template<typename T>
class Storage {
  public:
    Storage(const T &item): item_(item) {}
    const T &getItem(void)
  private:
    T item_;
};
```
This class can store absolutly anything

> [!NOTE]
> for exemple, std::vector, std::map, std::pair and so on are using templates for you to use the type you want.

<img src="https://media.tenor.com/GdBdf4gALMgAAAAM/dormir1.gif"/>