# CustomL - v0.x (Development)
**CustomL (primitive) - v0.1**

Have basic logging function (can log message to console but unable to write to file and log timestamp yet).

**Key Features:**

* Custom log level define mechanism

**Details:**

The current version utilizes the standard c++ `std::cout` and with the `std::osstream` creates the custom log message:
``` c++
os << fg_color << bg_color << #level << ": " << Custom::Log::GET_string(message...) << RESET_COLOR;
std::cout << os.str() << NEW_LINE;
```
and with the help of the argument template `template <typename... Args>` enables type safety which will also allow the user to create an argument as the message. There is also the option to create an object structure compatible with the logging system by using the following `concept`:
``` c++
template <typename T>
concept Streamable = requires(std::ostream& os, const T& t) {
	os << t;
};
```
The log definition uses the compile-time optimization and macro-based definition `#define DEFINE_LOG_LEVEL(level, fg_color, bg_color)` to create the function for the logging system:
``` c++
#define DEFINE_LOG_LEVEL(level, fg_color, bg_color) \
namespace Custom { \
	namespace Log { \
		template <typename... Args> \
		inline constexpr void level(const Args&... message) { \
			std::stringstream os; \
			os << fg_color << bg_color << #level << ": " << Custom::Log::GET_string(message...) << RESET_COLOR; \
			std::cout << os.str() << NEW_LINE; \
		} \
	} \
}
```
and the message will be created on run-time with this framework:
``` c++
template <typename T>
inline std::string GET_stream(const T& val) {
	if constexpr (std::is_convertible_v<T, std::string>) return val;
	else if constexpr (Streamable<T>) {
		std::ostringstream oss;
		oss << val;
		return oss.str();
	} else return "[ERROR]";
}

template <typename... Args>
inline std::string GET_string(const Args&... args) {
	std::ostringstream oss;
	((oss << GET_stream(args)), ...);
	return oss.str();
}
```