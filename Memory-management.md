<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcS9wKlByMUjC9wmunRtR-uowEIy6opgHldGVA&s">

In C, to take ownership from a memory zone, you have to wonder when and where you will release it without your program using memory he does not own.

I C++, its basicly the same... **HOWEVER** there is a norm that make it able to be safe and smart.

### First, the pointers.

In c++ there are the `new` and `delete` keywords to allocate memory for you instead of using allocation function.

**They are absolutly forbiden**, just like what we call "raw pointers" (everything that take a "*" in their definition).

instead, we use classes from the standart that are called *smart pointer*, because... they are smart, they manage the memory for you. <img src="https://media.tenor.com/ej_uvg93_v8AAAAM/yippee-iluvmybf.gif" height="30px"/>

they are two types of smart pointers, the [unique pointer](https://en.cppreference.com/w/cpp/memory/unique_ptr.html) and the [shared pointer](https://en.cppreference.com/w/cpp/memory/shared_ptr.html). in fact, we are only using one , the unique_ptr <img src="https://pbs.twimg.com/profile_images/1402998410752397314/LMpSQPm9_400x400.jpg" height="40px"/>, because the smart pointer is very inefficient and have absolutly no advantage compare to the unique if you have a good architecture.

for static arrays, we use `std::array` and for dynamic ones we use `std::vector`, for lists we use `std::list` but you will more often need the `std::queue` class.

### Secondly the encapsulations.

Before, i said row pointers are completely forbiden, i was lying to you. they are some cases where you can have a raw pointer, but it has to follow some rules.

Firstly, **ALLOCATIONS ARE STILL FORBIDEN**

Secondly, you will use raw pointers only in private variables in classes to manage things that are related to C code or C library.

> [!NOTE]
> std::string is an encapsulation of a basic char *

for exemple, I will use the LibDL, witch is a set of function in the C standard library for dynamic library loading.
there is no equivalent in C++, so we can still use it, but we have to create a class for it.

```cpp
class DLLoader {
  public:
    DLLoader(const std::string &fileName) {
        this->lib_ = dlopen(fileName.c_str(), RTLD_LAZY);
    }
    ~DLLoader() {
        dlclose(this->lib_);
    }
  private:
     void *lib_;
};
```
if you read the [class page](), it is not the first time you heard of constructors and destructors.

They are functions that run when the object is created or when the program leave the scope that own him.

in this very simplified case, you see that the pointer is initialized via the dlopen function, in the constructor of the class and destroy in the destructor of the class. (if you want to see what the [real encapsulation](https://github.com/PouletHalal/RayTracer/blob/main/include/libLoaders/LDLoader.hpp) looks like... (no stealing<img src="https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcT4LwAfElFeocswPa0Kr7roKAoeDU4tR1y64w&s" height="20px"/>))

in encapsulations, all the memory allocated in the class have to be destroy at the end of the class, dont let anyone steal your pointers.

<img src="https://www.jetpunk.com/img/user-img/39/3972e3e60b-450.webp"/>