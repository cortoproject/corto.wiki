This is a place to capture ideas for the C++ language binding. Ideas from this page will iteratively make it into the corto codebase.

## High level vision
Since the C++ type system and Corto have many things in common, the mapping should aim to be as native as possible. Things like classes, inheritance, references, overloading, overriding, virtual methods can be mapped 1-1 from corto to C++.

There are a number of topics which require specific attention (to be filled out):

### Memory management
The following example is a likely candidate for how the C++ API will handle references. corto::Object is going to be the base class for all mapped C++ classes:
```c++
class Object {
public:
    Object(corto::Object parent, std::string name, corto::Type type) {
        m_o = cx_createChild(parent->m_o, name.c_str(), type->m_o);
        m_own = true;
    }

    corto::Object resolve(std::string name) {
        cx_object o = cx_resolve(m_o, name.c_str());
        return corto::Object(o);
    }

    ~Object() {
        if (m_own) {
            cx_delete(m_o);
        } else {
            cx_release(m_o);
        }
    }

private:
    Object(cx_object o) {
        m_o = o;
        m_own = false;
    }

    bool m_own;
    cx_object m_o;
};
```
### Procedure mapping
The API needs a way whereby callbacks can be used with the Corto notification API and with delegates. The std::function class can help out here. Consider the following delegate definition in Corto:
```
void SayHello(string name) delegate
```
A potential mapping to C++ could be:
```c++
class SayHello: corto::Object {
public:
    // This code will allow a C++ function to be called from the corto shell & other bindings
    void bindWithCorto() {
        if (m_instance.m_o) cx_claim(m_instance.m_o);
        m_delegate.instance = m_instance.m_o;
        m_delegate.procedure = cx_function_declareAnonymous(cx_void_o, FALSE, SayHello->parameters);
        m_delegate.procedure->impl = SayHello_o::fromcorto;
        m_delegate.procedure->implData = this;
        cx_define(m_delegate.procedure);
    }

    SayHello(corto::Object instance, std::function<void(const corto::Object&, std::string)> function) {
        m_instance = instance;
        m_method = function;
        bindWithCorto();
    }

    SayHello(std::function<void(std::string)> function) {
        m_instance = corto::Object(NULL);
        m_function = function;
        bindWithCorto();
    }

    // This method can invoke delegates that are implemented in other languages
    void call(std::string name) {
        if (m_delegate.instance) {
            cx_call(m_delegate.procedure, NULL, m_delegate.instance, name.c_str());
        } else {
            cx_call(m_delegate.procedure, NULL, name.c_str());
        }
    }

private:
    // A bit of pointer magic to translate from a corto param buffer to the function call
    static fromcorto(cx_function f, void *result, void* params) {
        SayHello *_this = f->implData;
        if (_this->m_delegate.instance) {
            m_method(
                *(cx_object*)params),
                std::string(*(cx_string*)(cx_word)params + sizeof(cx_object)));
        } else {
            m_function(std::string(*(cx_string*)params));
        }
    }

    corto::Object m_instance;
    std::function<const corto::Object&, std::string> m_method;
    std::function<std::string> m_function;
    cx_SayHello m_delegate;
}
```
Usage:
```c++
SayHello myDelegate ([](std::string name) {
    std::cout << "Hello " << name << std::endl;
});

myDelegate.call("Sander");
```

### C++11
Will the API use C++11 features, or will this cause issues with respect to interoperability?

### Proxy API vs. local copy
Will the C++ API keep local copies of objects, or will it create proxy objects that wrap around the C objects?

### What else...

## Example mapping
The following code shows a simple example mapping from a Corto type definition to C++ structures:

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