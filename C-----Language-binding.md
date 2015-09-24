# C++ Language binding
This is a place to capture ideas for the C++ language bindings. Ideas from this page will iteratively make it into the corto codebase.

## High level vision
Since the C++ type system and Corto have many things in common, the mapping should aim to be as native as possible. Things like classes, inheritance, references, overloading, overriding, virtual methods can be mapped 1-1 from corto to C++.

There are a number of topics which require specific attention (to be filled out):

### Memory management
Will the API provide out of the box memory management, or will it leave it up to the user which C++ primitives to use?

### C++11
Will the API use C++11 features, or will this cause issues with respect to interoperability?

### Proxy API vs. local copy
Will the C++ API keep local copies of objects, or will it create proxy objects that wrap around the C objects?

### What else...

## Prototype concept
The following code shows a simple prototype mapping from a Corto type definition to C++ structures:

```
#package Zoo

enum MoveKind:: Flying, Walking, Swimming

struct Animal::
    int16 construct()
    nickname: string
    move: MoveKind
    bool matesWith(Animal a)

struct Mammal: Animal::
    int16 construct()
    hasFur: bool
    speed: uint32
    bool fasterThan(Mammal m)
```

```c++
using namespace corto;

namespace Zoo {

    enum MoveKind {
        Flying, 
        Walking, 
        Swimming  
    };

    class Animal : corto::Object {
    public:
        // Auto-generated constructors
        Animal(); // declare
        Animal(corto::Object parent, std::string name); // declareChild
        Animal(std::string nickname, MoveKind value); // create
        Animal(corto::Object parent, std::string name, std::string nickname, MoveKind value); // createChild

        // Auto-generated getters & setters
        void nickname(std::string); // Setter
        std::string nickname(); // Getter
        void move(MoveKind value); // Setter
        MoveKind move(); // Getter

        // Auto-generated define & update function
        void define(std::string nickname, MoveKind value);
        void update(std::string nickname, MoveKind value);

        // To be implemented by user
        int16 construct();
        bool matesWith(Animal a);
    };

    class Mammal : public Animal {
    public:
        // Auto-generated constructors
        Mammal(); // declare
        Mammal(corto::Object parent, std::string name); // declareChild
        Mammal(std::string nickname, MoveKind value, bool hasFur, uint32 speed); // create
        Mammal(corto::Object parent, std::string name, std::string nickname, MoveKind value, bool hasFur, uint32 speed); // createChild

        // Auto-generated getters & setters
        void hasFur(bool value);
        bool hasFur();
        void speed(bool value);
        bool speed();

        // Auto-generated define & update function
        void define(std::string nickname, MoveKind value, bool hasFur, bool speed);
        void update(std::string nickname, MoveKind value, bool hasFur, bool speed);

        // To be implemented by user
        int16 construct();
        bool fasterThan(Mammal m);
    };
};
```

Usage:
```c++
Mammal *dog = new Mammal("mans best friend", Walking, true, 20);
std::cout << dog->nickname() << " runs at " << dog->speed() << "mph" << std::endl;
delete dog;
```