## Welcome to the GlassEngine wiki!
this wiki is only for **Contributors or Developers** that is helping the engine

<img width="512" height="512" alt="icon-512" src="https://github.com/user-attachments/assets/6807f368-60cc-4d41-9da1-68977794eb12" />

## Engine types && Macros
in the [Core File](https://github.com/BaDev550/GlassEngine/blob/master/Engine/Source/GlassEngine/Core/Core.h) you can saw we have defines \
custom types and functions so what are they:
```cpp
#define GE_ASSERT(x, ...) \
	if (!(x)) {\
		GE_CORE_CRITICAL(__VA_ARGS__); \
		__debugbreak(); }
#define BIT(x) 1 << x // power of two

template<typename T>
using GEVector = std::vector<T, ge::mem::GE_Allocator<T>>;
using GEString = std::basic_string<char, std::char_traits<char>, ge::mem::GE_Allocator<char>>; // UTF8
// TODO (badev): make a GEWString class using wstring utf16 for localization

template<typename T>
static T* CastChecked(void* ptr) {
	T* result = static_cast<T*>(ptr);
	GE_ASSERT(result, "Cast failed");
	return result;
}
```
Starting of we have
```cpp
#define GE_ASSERT(x, ...) // this works exacly like assert in runtime if it detects the x is false stops the application and logs a critical message to console
GEVector, GEString // getting this classes as one topic because they realy are the same as std::vector and std::string only diffirens is GEVector and GEString are using the custom allocator on the engine
static T* CastChecked(void* ptr) // preforms a static_cast and if it fails again stops the program.
```