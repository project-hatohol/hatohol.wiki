A library of commonly used functions.

# One of the reasons we created this library
* Some functions available on Linux are typically C-style such as sem_wait(), sprintf() etc. By Wrapping them with C++'s features we can make code simple. For example, explicit initialization or free can be automated by a constructor and a destructor.

# Classes
* AtomicValue: Atomic operation
    * get(), set(), add(), sub()
    * internally uses gcc's builtin functions: such as __sync_fetch_and_add().
    * Users can use instances as if they are native type by operator's overload.

        AtomicValue&lt;int> a, b;      
        a = 1;<br>
        b = a;

* SmartTime: holds time (sec and nanosec)
    * Constructor(INIT_CURR_TIME)
    * Constructor(const timespec &ts)
    * Comparators: <, >, <=, >=, ==
    * Add/Sub: +=, -=
* StringUtils
    * sprintf()
    * 