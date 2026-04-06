## Explanation
Normally I wouldn't do a new page on logger because u should know how normal loggers work and what they do \
what they used for but in **GlassEngine** we have some addition from that

```cpp
namespace ge {
	class Logger {
	public:
		static void Init() {
			auto consoleSink = std::make_shared<spdlog::sinks::stdout_color_sink_mt>();
			spdlog::set_pattern("%^[%T] %n: %v%$");

			s_coreLogger = std::make_shared<spdlog::logger>("CORE", consoleSink);
			s_coreLogger->set_level(spdlog::level::trace);
			
			s_graphicsLogger = std::make_shared<spdlog::logger>("GRAPCHICS", consoleSink);
			s_graphicsLogger->set_level(spdlog::level::trace);
			
			s_applicationLogger = std::make_shared<spdlog::logger>("APPLICATION", consoleSink);
			s_applicationLogger->set_level(spdlog::level::trace);
			
			s_scriptingLogger = std::make_shared<spdlog::logger>("SCRIPT", consoleSink);
			s_scriptingLogger->set_level(spdlog::level::info);
		}
		static void Destroy() {
			s_coreLogger = nullptr;
			s_graphicsLogger = nullptr;
			s_applicationLogger = nullptr;
			s_scriptingLogger = nullptr;
		}
		inline static std::shared_ptr<spdlog::logger>& GetCoreLogger() { return s_coreLogger; }
		inline static std::shared_ptr<spdlog::logger>& GetGraphicsLogger() { return s_graphicsLogger; }
		inline static std::shared_ptr<spdlog::logger>& GetApplicationLogger() { return s_applicationLogger; }
		inline static std::shared_ptr<spdlog::logger>& GetScriptingLogger() { return s_scriptingLogger; }
	private:
		static inline std::shared_ptr<spdlog::logger> s_coreLogger = nullptr;
		static inline std::shared_ptr<spdlog::logger> s_graphicsLogger = nullptr;
		static inline std::shared_ptr<spdlog::logger> s_applicationLogger = nullptr;
		static inline std::shared_ptr<spdlog::logger> s_scriptingLogger = nullptr;
	};
}
```
in this logger class you can see that we are using [spdlog](https://github.com/gabime/spdlog) and wanting to implement sinks after the \
imgui and GUI classes but for now only thinks u have to know how to use it correct 

## Macros and loggers
```cpp
static inline std::shared_ptr<spdlog::logger> s_coreLogger = nullptr; // Core engine logger (example: memory class errors)
static inline std::shared_ptr<spdlog::logger> s_graphicsLogger = nullptr; // Graphics and renderer logger (example: RenderContext errors/infos)
static inline std::shared_ptr<spdlog::logger> s_applicationLogger = nullptr; // Application logger (example: editor)
static inline std::shared_ptr<spdlog::logger> s_scriptingLogger = nullptr; // From scripting engine (example: in C# code)
```
now that you know what this classes used for these are the macros to log infos/errors
```cpp
#define GE_CORE_TRACE(...) ge::Logger::GetCoreLogger()->trace(__VA_ARGS__)
#define GE_APPLICATOIN_TRACE(...) ge::Logger::GetApplicationLogger()->trace(__VA_ARGS__)
#define GE_GRAPCHICS_TRACE(...) ge::Logger::GetGraphicsLogger()->trace(__VA_ARGS__)
#define GE_SCRIPT_TRACE(...) ge::Logger::GetScriptingLogger()->trace(__VA_ARGS__)
```
base trace logging macros you can change **_TRACE** to for example **_ERROR**, **_INFO** but keep in mind only grapchics and core have **_CRITICAL**