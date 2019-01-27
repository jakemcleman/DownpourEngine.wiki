The Singleton pattern utility class is designed to make implementing classes that use the singleton design pattern fast and easy to implement. 

Simply have a class publicly inherit from Singleton<T>. This will cause an instance to be created when it is first requested and then persist for the lifetime of the program and is destroyed as the program is shut down.

`T::GetInstance()` is the way to access the instance of the singleton.

Attempting to construct a second instance of the singleton class is an error (it will throw a SingletonException error, which contains information about the existing, instance of the singleton class) so it is recommended to have a private/protected constructor and add the Singleton<T> class as a friend.