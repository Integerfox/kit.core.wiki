# Overview
This page defines the C++ coding standards and style for developing embedded software. Coding standards and coding style are often mixed together, which is unfortunate.
Coding standards should be reserved for coding practices which bear directly on the reliability of code. This means that violating a coding standard puts your code at risk for errors. Because it is unacceptable, for example, for embedded software to periodically reboot because of exhausted or squandered resources (e.g., no memory available), adhering to coding standards specifically tailored to working in an embedded environment support the robustness and reliability of the software.

Coding style guidelines, on the other hand, address issues like formatting and naming conventions. Deviating from the style guidelines doesn’t necessarily introduce errors, but it does affect the readability and maintainability of your code and the establishment of a common coding style can facilitate 
 - understanding and maintaining code developed by more than one programmer
 - team cooperation in the development of the same program
 - someone other than the code’s author understanding and being able to maintain the code
The document defines a minimum set of standard and style guidelines for embedded development that are practical to implement. The goal here is to maximize “bang for the buck.” The more onerous an organization’s standards and styles are, the less likely it is that the developers will faithfully follow them. So these guidelines focus on things that really make a difference. 

# Deviation from the Standard
The standards documented here are targeted at reducing errors while developing code. This includes both compile time and run time errors. For the standards to be effective, strict enforcement is required. This is usually accomplished through code reviews which are a requirement for merging code branches.

Whenever a standard is not followed, it must be clearly documented in the source code. This documentation serves two purposes: first it provides crucial information to other developers who may end up maintaining the code, and, second, it forces the original programmer to think through the justification for why the standards did not apply. 

When commenting on a deviation in the source code, the comment block should start with `C-STD-EXECPTION` marker. 

While deviations in style are frowned upon, they are not required to be documented.

# Glossary
| Term | Definition |
|------|------------|
| _Camel Case_ | Camel case is used to eliminate white space in symbol names by using mixed case to separate words. The first word starts with a lower-case letter, e.g., `camelCase`.|
| _Pascal Case_ | Pacal case is used to eliminate white space in symbol names by using mixed case to separate words. The first word starts with a upper-case letter, e.g., `PascalCase`. |
| _Snake Case_| Snake case is used to eliminate white space in symbol names by using an underscore to separate words. Snake case is all lower case, e.g. `snake_case`.|
| Namespace Case | Namespace case is variant of Snake Case that is used when prefixing a C symbol with its logical namespace. Namespace case uses an underscore to separate words like snake_case, but the first letter of each namespace is upper case, e.g. `Foo_Bar_hello_world`, where `Foo::Bar` is the logical namespace. |

# Coding Standards
Standards tagged with a REQ label must always be followed, and any deviations must be documented in the source code. Standards with a RCM label are strongly recommended, but deviation is allowed (without documenting the deviation). Some required standards explicitly call out exceptions. For these cases, no deviation documentation is required.

### REQ-01: Language
All C++ code shall be compliant with the C++11 standard (ISO/IEC 14882:2011). All C code shall be compliant with C11 standard (ISO/IEC 9899:2011). Language features defined in a newer language standard shall not be used. Note that older standards are intentionally used to facilitate a broader range of tools and legacy platforms.

### REQ-02: No Dynamic Memory Allocation 
To prevent memory leaks and fragmentation, no dynamic memory allocation is allowed. The application may allocate memory from the heap at start-up. But after the system is “up and running” the application shall not allocate memory from the heap. This practice guarantees the system will not fail over time due to lack of memory. 

For objects that must be dynamically created or deleted, the application programmer is required to pre-allocate a memory pool (on a per object type basis) that will be used to construct objects at run-time. This requires the developer to use the “placement new” operator to create an object. To delete an object, the developer must explicitly call the object’s destructor and then return the memory back to its associated memory pool.

The use of `malloc()`, `calloc()`, `realloc()`, `reallocarray(`) and `free()` functions shall be restricted in the same way as the `new` and `delete` operators.

### REQ-03: No Recursion 
Recursion shall not be used. Recursion is simply dynamic memory allocation in disguise. That is, it uses the stack instead of the heap as the memory source. Recursion is also more dangerous because instead of a failure indication when memory is exhausted, a stack overrun simply overwrites other memory. A stack overrun is even more likely on embedded systems since the range of stack sizes on embedded platforms are typically small (e.g. 0.5K to 4K).

Note that in some cases, the recursion is bounded. That is, maximum stack usage can be statically determined. Nevertheless, these scenarios are not allowed because it opens up the potential of future failures as the code is maintained and extended.

### RCM-01: Use `const` Whenever Possible
Every possible modification of data should occur according to explicit relaxation of the default read-only policy. In this context, think `const`. Member functions should be `const` by default. Only when you have a clear, explicit reason should you omit the const modifier on member functions. 

### RCM-02: No Type Casting
Take every possible measure to avoid type casting. Errors caused by casts are among the most pernicious, particularly because they are so hard to recognize. Strict type checking is your friend; take full advantage of it! Here are the exceptions that are allowed:
- The use of `void*` pointers in C code in interfaces (in lieu of abstract classes). 
- Casting within a class or module is allowed (though strongly discouraged) as long as casting is not exposed to consumers of the class or module

### REQ-04: No Compiler Warnings 
Code that compiles with warnings will not be accepted for integration. While developing code, eliminate the warnings as soon as possible as the warnings tend to be the source of logic and run-time errors. Build scripts are required to enable the compiler options to treat warnings as errors. 

### REQ-05: No `goto` Statements 
The use of the `goto` statement is not allowed. 

### REQ-06: Use `nullptr` 
C++ code must use the `nullptr` keyword instead of zero or the `NULL` macro when assigning a null value to a pointer. 

### REQ-07: Conditionally Compiled Code is Not Allowed Within a Function Body
Do not use the preprocessor `#ifdef`/`#ifndef` constructs to support platform-, hardware-, or system-dependent code within a function body. All platform-, hardware-, and system-dependent code must be isolated into individual files that are specific to the dependencies. This means the developer, at the design stage, must identify and plan for handling these dependencies.

### REQ-08: Virtual Destructors
If a class has at least one virtual function, you must also declare the destructor as virtual.
```
class Foo
{
public:
  /// Constructor
  Foo( .... );  

  /// Destructor
  virtual ~Foo();

public:
  /// A virtual do something function
  virtual void doSomething( .... );
  ...
};
```


