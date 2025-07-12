<img src="https://media1.tenor.com/m/PVJaVpc_qyYAAAAd/cat-generator-cat.gif" height="250px"/>
<br/><img src="https://media1.tenor.com/m/nEW5PflRNCUAAAAd/cat-stealer.gif" height="250px"/>

Lets make a 2D vector class that have a x and y value:

```cpp
class 2DVector {
  public:
    2DVector(double x, double y);
    double x;
    double y;
};
```

very simple class.

now imagine we want to do some calculations with the vectors...

```cpp
int main() {
    2DVector first(1.3, 2.5);
    2DVector second(0.2, 4.2);

    // we want to add the vectors
    2DVector sum(first.x + second.x, first.y + second.y); // very ugly
}
```

we dont want to do that... what if we could use the '+' operator... this would be awsome !<img src="https://content.imageresizer.com/images/memes/Cool-cat-meme-2.jpg" height="30px"/>

**SPOILER**: We can do it !!!

just make an operator overloading like this

```cpp
2DVector operator+(const 2DVector &other) {
    return 2DVector(this->x + other.x, this->y + other.y);
}
```
```cpp
int main() {
    2DVector first(1.3, 2.5);
    2DVector second(0.2, 4.2);

    // we want to add the vectors
    2DVector sum = first + second; // very cool
}
```

> [!NOTE]
> you can overload a lot of operators...

here is the [cppref page](https://en.cppreference.com/w/cpp/language/operators.html) about operator overloading.
