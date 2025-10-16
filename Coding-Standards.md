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
| _Namespace Case_ | Namespace case is variant of Snake Case that is used when prefixing a C symbol with its logical namespace. Namespace case uses an underscore to separate words like snake_case, but the first letter of each namespace is upper case, e.g. `Foo_Bar_hello_world`, where `Foo::Bar` is the logical namespace. |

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

### REQ-05: No Explicit Constants
Do not write explicit constants into code, except to establish identifiers to represent them. The exception to the rule is there constants `0` and `1`. Always use the keywords `true` and `false` for Boolean values. For C code, this means you must include `<stdbool.h>`.

### REQ-06: No `goto` Statements 
The use of the `goto` statement is not allowed. 

### REQ-07: Use `nullptr` 
C++ code must use the `nullptr` keyword instead of zero or the `NULL` macro when assigning a null value to a pointer. 

### REQ-08: Conditionally Compiled Code is Not Allowed Within a Function Body
Do not use the preprocessor `#ifdef`/`#ifndef` constructs to support platform-, hardware-, or system-dependent code within a function body. All platform-, hardware-, and system-dependent code must be isolated into individual files that are specific to the dependencies. This means the developer, at the design stage, must identify and plan for handling these dependencies.

### REQ-09: Virtual Destructors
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
### REQ-10: [Rule of Five](https://en.cppreference.com/w/cpp/language/rule_of_three)
This standard only applies to situations where a deviation from the “No Dynamic Memory Allocation” standard has been approved. It requires that classes that utilize dynamic storage implement the following five methods to ensure proper and efficient data handling when copying and moving the class’s dynamic data:  
- Destructor
- Copy constructor
- Copy assignment operator
- Move constructor
- Move assignment operator

Here are examples:
```
class Foo
{
private:
  char* m_string; 

public:
  /// Constructor
  Foo(const char* src = "") 
  : m_string(nullptr) { 
    if (src) {
      m_string = new char[strlen(src) + 1];   
      strcpy(m_string, src ); 
    } 
  }

  /// Destructor
  ~Foo() {
    delete[] m_string; 
  }

  /// Copy Constructor
  Foo(const Foo& other) 
  : Foo(other.m_string) {
  }

  /// Copy assignment
  Foo& operator=(const Foo& other) {
    if ( this != &other ) {
      delete[] m_string;
      m_string = new char[strlen(other.m_string) + 1];   
      strcpy(m_string, other.m_string); 
    }
    return *this;
  }

  /// Move constructor
  Foo(Foo&& other) noexcept 
    : m_string(other.m_string) {
    other.m_string = nullptr;
  }

  /// Move assignment
  Foo& operator=(Foo&& other) noexcept {
    if ( this != &other ) {
      delete[] m_string;
      m_string = other.m_string;
      other.m_string = nullptr;
    }
    return *this;
  }
};
```
### RCM-03: Pass and Return Objects by Reference
References provide stricter semantics than raw pointers. That is, a reference requires that the object it points to exists while a raw pointer does not. If the interface semantics are such that the object must always exist, use references in the interface even if the internal implementation is using pointers. By using references in interfaces whenever possible, the compiler can enforce more of the semantics of the interface.

### REQ-11: Protect Header Files with the `#ifndef` Read-Once Latch 
Use the following templates when implementing the read-once latch, In this example `NAMESPACE` maps to the directory path (relative to the root `src/` directory) and `CLASS_NAME` maps to the file name.
```
#ifndef NAMESPACE_CLASS_NAME_H_
#define NAMESPACE_CLASS_NAME_H_
…
#endif

#ifndef CPL_SYSTEM_WIN32_THREAD_H_
#define CPL_SYSTEM_WIN32_THREAD_H_
…
#endif
```
### REQ-12: Minimize the #include Statements in Your Header Files 
Headers files should only include those (additional header) files that are required for the header file to compile. Do not include files that are only used by the associated `.cpp`|`.c` file. The `#include` statements in your header files define the dependencies of the file. And the fewer dependencies the better.

### RCM-04: Avoid the Global namespace Unless Absolutely Necessary.
It should be obvious why you want to avoid polluting the global namespace. If you ever “import” code from a developer, department, third party vendor, etc. there is potential for collision in the global namespace. If a collision occurs, someone’s code must change—and in most cases it will be yours. As modifying proven code is always a bad thing, the two common options to avoiding polluting the global namespace are: 
- Nest enumerations, constants, helper classes, etc. inside of existing classes.
- Use the C++ namespace feature. 

### REQ-13: Use Standard Integer Types 
When using types that need to be a specific number of bits, use the language standard integer types, e.g., `int8_t`, `uint32_t`.

### RCM-05: Do Not Use Non-Portable Constructs
Avoid any of the following constructs, types, pragmas, etc., since they are not guaranteed by the language standards to be portable across all standard compliant compilers:
- Data structures, or typedefs for defining data structures, that are exchanged between processors since the use and or inclusion of packed bytes within a data structure is not guaranteed by the language standard
- Situations where data-alignment requirements for addressing multibyte words is different between MCUs or CPUs
- Situations that assume endian-ness of multiple byte integers when moving data across MCUs, CPUs, or Platforms
- Bit fields because the ordering of the bit is not a language standard fields (e.g., MSB 0 is bit field 0 vs. MSB 7 is bit field 0 in an octet).
- Non-standard pragmas and preprocessor symbols. For example, `#pack` and `__PRETTY_FUNCTION__` are not language standardized pragmas and preprocessor symbols. Only use C/C++ language defined pragmas and preprocessor symbols.

### REQ-14: Array Indices
Array indices must be guaranteed or explicitly checked to be within the array size prior to use. 

### REQ-15: Pointer Check 
All functions and methods shall validate that all pointer arguments are non-null before dereferencing the point arguments. The use of the `ASSERT()` macro or its equivalent is sufficient to meet this requirement. 

### REQ-35: Protected Scope
For C++ classes, use `protected` scope for all non-public methods and variables, do not use `private` scope.  Yes there are lots of arguments for why `private` should be use.  That said `protected` scope is more efficient, e.g. not 'double' allocating variables (memory footprint is a **big** deal for an embedded application), parent classes providing common 'helper methods' across child classes, etc.). And since the overall design paradigm for the KIT library is to create new code - not edit existing code, that the dangers of child class relying on internal workings of a parent class are reduced.

### REQ-36: No method implementation in header files
Putting function/method implementation (aka 'definition') in header files prevents the separation of the declaration from definition, i.e. burdens the consumers of the header files with unnecessary dependencies that are only needed for the definition implementation.  In addition, having the implementation in header file also increases compile and link time (which matters when it comes to CI build times).

There are exceptions:
1. When the method implementation is one or two line, e.g. getters and setters.  The exception is allowed on the premise that these 'trivial' methods are always more efficient at run-time to be be inline.
   - In addition the exception is only allowed when the method implementation does **not** introduce and additional `#include` statements that would not have been needed if the method implementation was in separate `.cpp` file.
2. Template classes. Due to their nature templates class/methods are almost always are declared and defined in header files.  

### RCM-08: Template classes should be restricted to provide type-safe, not business logic
When templates are instantiated, there are unique implementations based on the type arguments.  For example: Given a template class for a Ring Buffer.  If an application creates and uses a Ring Buffer for a `uint8_t` and for a `uint32_t` - the application binary will contain to two different implementation of the Ring Buffer template class.  Templates can and will cause code bloat.  In this context - it is strongly recommend to only use template classes to provide type safety, not 'logic'.

Template classes should be designed in such a way as their method implementations are one to two lines. For example: Instead of having a single template class that implements a Single Linked List.  Create two classes.  A protected parent class that implements a non-type safe Single linked list using void pointers.  Then create a child class that provides a public type safe 'wrapper' to the parent class.

# Coding Style
The intent of the style guide is to establish a style baseline that all developers are required to follow. This baseline provides consistency across source code files and aids in reading and maintaining the code. In addition, following a common programming style will enable the construction of tools that leverage a knowledge of these standards to assist in the development and maintenance of the code.

This guide specifies only basic requirements; the individual programmer is allowed to impose their own style preferences on top of these requirements. There are only two absolute rules to observe when it comes to creating your own coding style. The first rule is consistency. Establish a style and stick to it. The second is tolerance. When you must modify code written by others that has a different style, adopt their style, do not convert the code to your style.

Style rules tagged with a REQ label should always be followed and any deviations will need to be justified during the code review process. Style rules with the RCM label are strongly recommend, but deviation is allowed (without any justification). Some required style rules explicitly call out exceptions. For these cases, no deviation document in the source is required.

## Comments
### REQ-16: Header Files
Header files must be completely documented. This means every class, method, and data member must have comments. Header files describe the interfaces of the system, and as such, should contain all the information a developer needs to use and understand the interface. 

Header file comments shall not be duplicated in or copied to the `.c`|`.cpp` files.

### REQ-17: Use Doxygen Comments in Header Files
Document your code so that the Doxygen tool can extract the information stored in your header file comments. Detailed information about Doxygen can be found at: [http://www.doxygen.nl](https://www.doxygen.nl/). Here are examples of a Doxygen comments.

```
/** This abstract class …
 */
class FooBar {
public:
   /// Enables the Widget to begin sending data
   virtual void enableWidget() =0;
};
```

### RCM-06: C|CPP Files
The quantity and quality of the comments in a CPP file is left to the individual developers to decide. Comments in the `.c`|`.cpp` files should be limited to implementation detail, not the semantics and usage of the functions, methods, classes, etc. (as these are commented in header files).

Add comments whenever you feel that the code is complex, non-standard, or clever. Remember if you want the luxury of having other people maintaining your code, they must be able to understand it.

## File Organization
### REQ-18: Organize by namespace 
Organize your files by component dependencies, not by project. That is, do not create your directory structure to reflect a top-down project decomposition. Rather, organize your code by namespaces where nested namespaces are reflected as subdirectories in their parent namespace directory. By having the dependencies reflected in the directory structure, it is a quick and visual sanity check to avoid undesired and cyclical dependencies.
 
File names (`.h`|`.c`|`.cpp` files) do not have to be globally unique. The file names only need to be unique within a given directory and namespace. Directories and namespaces are your friends when it comes to naming because they provide a simple mechanism for avoiding future naming collisions.

The C programming language standard does support namespaces. However, the concept of namespace can still be implemented with C by applying the following convention: 
- For all functions, types, enums, variable names, preprocessor symbols, etc. that appear in header files, prefix the namespace to the symbol name. For example, for a hypothetical function `hello_world()` in the `Foo::Bar namespace`, the function name would be: `Foo_Bar_hello_world()`. The `hello_world()` function definition would be in a header file in the directory `Foo/Bar/`. The prefixing rule does not apply to symbols that are exclusive to a `.c` file (e.g., static functions and variables).

### REQ-19: README.txt
Each namespace directory shall contain a `README.txt` file that describes the purpose or content of the namespace. The file should provide descriptions, comments, usage semantics, etc. that span multiple files and classes in the namespace.

The file is required to include a Doxygen-readable comment that describes the namespace. For example, 
```
/** @namespace Cpl::System

The System namespace contains platform independent foundation abstractions and classes related 
to program execution. The interfaces and abstractions are designed to support multi-threaded 
application. 

*/ 
```
### REQ-20: Non-namespace Directories 
Non-namespace directories can be created for organizational purposes. Non-namespace directories shall start with leading underscores (`_`). For example, given the directory path of `Cpl/Container/_0test`, the `_0test/` directory would be a non-namespace directory.

### REQ-21: Namespace Directories
Namespace directories names shall match—including case—the namespace they represent or contain.

### REQ-22: Files
The file names for `.h` and `.cpp` files that define a C++ class, shall match the contained class (including case). If multiple classes are contained in a single file, the recommendation is to name the file after the primary class in the file.

### RCM-07: Single Module or Class in a Namespace
Often you will have a case where the natural naming of module of class within a namespace is the same name as the namespace. For example, consider a scenario where the namespace is `Foo` and the logical class module would also be `Foo`. To avoid “stuttering” (e.g. `Foo::Foo`) in the naming, the recommendation would be that the module or class be named `api.h`|`.c` (for C) or `Api.h`|`.cpp` (for C++). In turn, the module or class name is also `api` and `Api` respectively.

### REQ-23: Keep Header and Source Files Together 
Place header files (`.h`) and their corresponding `.c`|`.cpp` files in the same directory. Do not create separate `source/` and `include/` directories. This rule does not apply to header files that declare an interface (e.g., a pure abstract class) where there are, or where there will be, multiple implementations of the interface.

### REQ-24: Fully Qualified Header include Statements 
Reference header files with a full path relative to the root of the source tree. This means that your `#include` for header files will contain the relative directory path for each header file. Here is an example of `#includes` with full paths:
```
src
└───Storm
    ├───Component
    │   ├───Equipment
    │   │   ├───Stage
    ├───Dm
    │   └───_0test
    ├───Thermostat
    │   ├───Main
    │   │   ├───_adafruit_grand_central_m4
    │   │   └───_win32
    │   ├───SimHouse
    │   └───_file_logger
    ├───TShell
    ├───Type
    └───Utils
```

File: Storm/Component/AirFilterMonitor.h
```
#include "Storm/Component/Base.h"
#include "Storm/Dm/MpSimpleAlarm.h"
#include "Storm/Dm/MpVirtualOutputs.h"
```

File: Storm/Component/Equipment/Cooling.h
```
#include "Storm/Component/Control.h"
#include "Storm/Component/Equipment/StageApi.h"
```

This rule only applies to `#include` statements in header files. `#include` statements in `.c`|`.cpp` files are not required to use directory paths for files in the same directory.

## Naming
In general C++ names use camel and pascal case, while C names use snake and namespace case. Refer to the glossary for definitions of the case terminology.

### REQ-25: C++ Namespaces, Classes, Methods, and Variables 
- Namespace names are nouns, should be single words, and shall use Pascal Case.
  - Namespace names should be singular, e.g. Use `Jcl::Container` instead of `Jcl::Containers`.
- Class names are nouns and use Pascal Case.
  - Classes that are abstract interfaces shall start with a leading 'I', e.g. `class IMyAbstractClass`
    - Only applies to classes that are **pure** virtual classes
- Class methods shall contain a verb and use Camel Case.
- Class data member names start with a leading `m_` followed by a Camel Case, e.g., `int m_myCount`;
- Static class data member names start with a leading `g_` followed by Camel Case, e.g. `static int g_instanceCounts`;
- Typedefs, enums, and structs use Pascal Case.
  - structs shall have a trailing `_T` to differentiate them classes, e.g. `struct MyStruct_T {...};`
- Do not abbreviate names or words; long names are preferred over cryptic abbreviations.

### REQ-26: C functions, variables, typedefs, and struct
- Snake Case or Namespace Case shall be used for all C functions, variables, typedefs and structs.
- Function names shall contain a verb.

### REQ-27: Preprocessor and Macros 
Preprocessor symbols and macros shall be all upper case with underscores to separate words.

### REQ-28: Statically scoped variables
Statically scoped variables in `.cpp` files use Camel Case. Statically scoped variables in `.c` files use Snake Case. In addition, all statically scoped variables shall have a trailing underscore (`_`)appended to their name to indicate that they are statically scoped (e.g., `static int foo_;`).

### REQ-29: Global variables 
Globally scoped C++ variables use Camel Case with a leading `g_` prefixed to the name,  e.g., `int g_fooBar;`. Globally scoped C variables use Snake Case with a leading `g_` prefixed to the name. e.g. `int g_foo_bar;`. The exception to this rule is when the variable instance is encapsulated inside a namespace (that is not the standard namespace).

### REQ-30: Reserved Function and Method Names 
- Functions or methods that perform in-thread initialization of an object shall be named `start(...)`
- Functions or methods that perform in-thread shutdown of an object shall be named `stop(...)`
- Functions or methods that invoke ITC (inter-thread-communication) initialization (e.g. invoke initialization across thread boundaries) shall be named `open(...)`
- Functions or methods that perform ITC shutdown (e.g., reclaiming resources across thread bounders) shall be named `close(...)`

## Formatting
### REQ-37 Use the repo's clang format file for formatting.
The formatting (whitespace, spacing, alignment of assignment operators, etc.) shall confirm to the clang formatting rules define the repo's `.clang-format` file. **NOTE** you are not required to use VSCode as long you comply with the defined clang formatting.

### REQ-38 Use newline to separate code blocks
Whitespace (especially newline) is your friend.  Visually 'pretty' source code is easier read.  Easy to read code is easier to maintain.  This means newlines are require to separate comment and code blocks

  **Not allowed
  ```
    /// Current tick count for the divider
    static uint32_t m_currentTick;
    /// Flag indicating if watchdog system is enabled    -->Not allowed (missing newline)
    static bool m_isEnabled;
    ...
    {
        if ( !m_isActive )
        {
            return;  // Not started
        }
        // Stop the health check timer    -->Not allowed (missing newline)
        m_timer.stop();
        // Unregister from the supervisor  -->Not allowed (missing newline)
        Supervisor::endWatching( *this );
        m_isActive = false;
    }
  ```
  **Allowed**
  ```
    /// Current tick count for the divider
    static uint32_t m_currentTick;

    /// Flag indicating if watchdog system is enabled    
    static bool m_isEnabled;
    ...
    {
        if ( !m_isActive )
        {
            return;  // Not started
        }

        // Stop the health check timer
        m_timer.stop();

        // Unregister from the supervisor
        Supervisor::endWatching( *this );
        m_isActive = false;
    }
   ```
  
### REQ-31: Indenting Spacing
Tabs stops will be set to 4, and spaces shall be used for indenting. It is recommended that developers configure their editor and IDE to insert spaces for tabs.

### REQ-32: The [Allman brace style](https://en.wikipedia.org/wiki/Indentation_style) and indenting shall be used.  
For example:
```
while (x == y)
{
    something();
    somethingElse();
}

finalThing();
```

### REQ-33: Flow Control Statements
The flow control primitives `if`, `else`, `while`, `for` and `do` should be followed by a block, even if it is an empty block or a single statement. For example:
```
while( /* do something */ )  // NOT Allowed
  ; 

while( /* do something */ )  // Good
{
}

if( isOpened() )       // NOT Allowed
    foobar();
 
if( isOpened() )       // Good
{
    foobar();
}
```

### REQ-34: Elimination of Dead Code
All dead code shall be eliminated from the source code. In addition, no blocks of commented out code shall be in a source file when the file is merged to a stable branch in the repository. 
