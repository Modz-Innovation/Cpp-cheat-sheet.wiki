<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcQnBfmMAKym4gZvaXOY4KF8M2EISsbT9n3TbA&s"/>

[Here](https://riceset.com/C++/The-Orthodox-Canonical-Class-Form) is a basic definition of the cannonical form.

## Different types of constructors.

This page is not really about canonical form, it is more about different types of constructors but is is nice to know what is a canonical form before starting.

### Default constructor

A default constructor is a constructor that take no parameters, to init the instance without anything.

```cpp
NameOfClass();
```

### Parametized constructor

A parametized constructor is a constructor that take arguments

```cpp
NameOfClass(const std::string &name);
```

### Copy Constructor

A copy constructor take a const ref to another instance to create a copy of her

```cpp
NameOfClass(const NameOfClass &);
```

### Move Constructor

A move constructor take the rvalue of another instance to move all the data from the first class to the other (its up to you to define the behavior of the moving)

```cpp
NameOfClass(NameOfClass &&); // && means rvalue
```

<img src="https://i.chzbgr.com/full/6610649600/h186BB166/who-dares-enter-my-lego-nest" />