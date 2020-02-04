# `ljl::Function<T>`
Its the class template that contains your code. Its responsible of making your code executable, that includes appending epilogs, prologs, setting up the page, etc.

## Building
```cpp
ljl::Function <T> myFunctionName;
```

With `T` being the return type of your function. No further parameters are needed. The epilog will be automatically generated

## Code manipulation
`ljl::Function<T>` is just a class template derived from `std::vector <uint_least8_t (aka unsigned char)>`, and so, all public methods and objects of `std::vector` are equally accessible from this class.

However, I included some helper functions that better suit code generation:

### append(std::initializer_list<uint_least8_t>)
***
This function appends code in the form of an initializer_list.

Example: `myFunction.append( { 0x00, 0x01, 0x02, 0x03 } );`

### template <class T> append(T)
***
This function template appends an integer literal of type `T` (ordered as defined by `LJL_ARCH_ORDER`)

Example: `myFunction.append((ljl::u32)0xdeadbeef);`

### template <class T> append(ljl::Address<T>)
***
This function template appends an address of an object of type `T` as  (ordered as defined by `LJL_ARCH_ORDER`)

Example: `myFunction.append(ljl::Address(myObject));`

## Making and calling
A simple call to `make()` will generate a prolog, and make the function executable. After making the function, it becomes callable like any other function: i.e. `myFunction();`

_Note: Calling the function without first calling_ `make()` _will generate an **assertion failure**, preventing an access violation._