The `Assertion` class is used for performing assertion testing during software development. Assertion testing is a process of testing whether the code is behaving as expected, by comparing the actual output with the expected output.

# Preprocessor Definition

The `assertion.hpp` file defines several preprocessor macros that simplify writing assertions in C++ code. These macros are `assertTrue`, `assertFalse`, `assertEquals`, `assertThrown`, and `assertNotThrown`. All preprocessor macros provide the line number and the file name where the assertion was made, along with the arguments that were passed to the assert functions.

```C++
#define assertTrue(condition) \
    __assertTrue(#condition, condition, __LINE__, __FILE__)

#define assertFalse(condition) \
    __assertFalse(#condition, condition, __LINE__, __FILE__)

#define assertEquals(expected, actual) \
    __assertEquals(#expected, #actual, expected, actual, __LINE__, __FILE__)

#define assertThrown(error, function, ...) \
    __assertThrown<error>(__LINE__, __FILE__, #error, #function, function, ##__VA_ARGS__)

#define assertNotThrown(error, function, ...) \
    __assertNotThrown<error>(__LINE__, __FILE__, #error, #function, function, ##__VA_ARGS__)
```

# Class Definition

The `Assertion` class contains static methods that are used by the preprocessor macros to implement the assertions.

## __assertTrue

The `__assertTrue` function checks if a condition is true and throws an exception if it is false.

```C++
void Assertion::__assertTrue(const char *condition_str, bool condition, int line, const char *file)
{
    std::stringstream error;
    if (!condition)
    {
        insertLocation(error, line, file);
        error << "expecting true but it is false: " << condition_str;
        throw(Exception(error.str()));
    }
}
```
## __assertFalse

The `__assertFalse` function checks if a condition is false and throws an exception if it is true.

```C++
void Assertion::__assertFalse(const char *condition_str, bool condition, int line, const char *file)
{
    std::stringstream error;
    if (condition)
    {
        insertLocation(error, line, file);
        error << "expecting false but it is true: " << condition_str;
        throw(Exception(error.str()));
    }
}
```

## __assertEquals

The `__assertEquals` function compares the values of the `expected` and `actual` booleans and throws an exception if they are not the same.

```C++
void Assertion::__assertEquals(const char *expected_str, const char *actual_str, bool expected, bool actual, int line, const char *file)
{
    std::stringstream error;
    if (expected != actual)
    {
        insertLocation(error, line, file);
        error << "expecting " << expected_str << " to be equal to " << actual_str << ", but it is different";
        throw(Exception(error.str()));
    }
}
```

## __assertThrown

This is a C++ template function that is designed to check if a specific exception of type `ExceptionType` is thrown when a given function is executed with certain arguments. If the exception is not thrown, it throws an exception with an error message.

```C++
template <typename ExceptionType, typename FunctionType, typename... Args>
void Assertion::__assertThrown(int line, const char *file, const char *error_str, const char *function_str, FunctionType &&function, Args &&...args)
{
    std::stringstream error;
    try
    {
        function(std::forward<Args>(args)...);
    }
    catch (const ExceptionType &)
    {
        // Expected exception was thrown
        return;
    }
    catch (...)
    {
        // Unexpected exception was thrown
        insertLocation(error, line, file);
        error << "unexpected exception was thrown at the function " << function_str;
        throw(Exception(error.str()));
    }
    // No exception was thrown
    insertLocation(error, line, file);
    error << "expected exception (" << error_str << ") was not thrown at the function " << function_str;
    throw(Exception(error.str()));
}
```
## __assertNotThrown

This is a C++ template function that is designed to check if a specific exception of type `ExceptionType` is not thrown when a given function is executed with certain arguments. If the exception is thrown, it throws an exception with an error message.

```C++
template <typename ExceptionType, typename FunctionType, typename... Args>
void Assertion::__assertNotThrown(int line, const char *file, const char *error_str, const char *function_str, FunctionType &&function, Args &&...args)
{
    std::stringstream error;
    try
    {
        function(std::forward<Args>(args)...);
    }
    catch (const ExceptionType &)
    {
        // Expected exception was thrown
        insertLocation(error, line, file);
        // if ExceptionType == Error:
        error << "expected exception (" << error_str << ") was thrown at the function " << function_str;
        throw(Exception(error.str()));
        return;
    }
    catch (...)
    {
        // Unexpected exception was thrown
        insertLocation(error, line, file);
        error << "unexpected exception was thrown at the function " << function_str;
        throw(Exception(error.str()));
    }
    // No exception was thrown
    return;
}
```

## insertLocation

This method is used by the other methods to insert the line number and file name of the assertion into an error message.

```C++
void Assertion::insertLocation(std::stringstream &error, int line, const char *file)
{
    error << "assertion: line " << line << ", file " << file << std::endl;
}
```

# Usage

To use the assertions provided by assertion.hpp, simply include the header file in your C++ code and use the preprocessor macros. For example:

```C++
#include "assertion.hpp"

bool IsGreaterThan3(int num)
{
    if (num <= 3)
    {
        return false;
    }
    return true;
}

int main()
{
    try
    {
        Assertion::assertThrown(Error, IsGreaterThan3, 1);
    }
    catch (Error &error)
    {
        std::cout << error.message() << std::endl;
    }

    return 0;
}
```

The terminal should display something like:

```bash
assertion: line 16, file src/Debug.cpp
expected exception (Error) was not thrown at the function IsGreaterThan3
exception at line 24, include/../tpl/assertion.tpp
```


