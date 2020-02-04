`ljl::Address` is a simple helper class that represents a pointer to an object of type `T`, in a form that's usable on your assembly code.

## Usage
### Building
`ljl::Address myAddress(myObject);`

### Using with `ljl::Function::append`
`ljl::Function::append` has an overload that accepts `ljl::Address`. 

Use it like this:
```c++
myFunction.append(myAddress);
```
or
```c++
myFunction.append(ljl::Address(myObject));
```