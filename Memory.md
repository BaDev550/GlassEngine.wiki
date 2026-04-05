## Classes && Structs
Glass Engine uses custom memory allocator with pool and normal malloc together lets talk about that

in our allocation and free's we have to keep tack of the used memory total allocated
total freed to do this we have a static global structure called **AllocationMetrics** in our memory header
witch defined as:

```cpp
struct AllocationMetrics { 
  	size_t totalAllocated = 0;
  	size_t totalFreed = 0;
  	size_t CurrentUsage() const { return totalAllocated - totalFreed; }
} static inline s_allocationMetrics;
```
by the names of variables ig you can understand what they do and how to use them.\
now the fun part **allocFunc** namespace that has all of the allocation functions in it \
this functions are "**GE_Allocate**, **GE_Reallocate**, **GE_Free**" we also have some aligned allocate and free functions \
but they are the same as this ones so I'm not gonna dive deep into that ones. Inside of the namespace we have 
```cpp
static void* GE_Allocate(size_t size) {
	s_allocationMetrics.totalAllocated += size;
#if GE_MEMORY_ALLOCATOR_DEBUG_ALLOCATION_FREE
	std::cout << "[MEMORY] Allocated: " << size << std::endl;
#endif
	return malloc(size);
}
```
this function increments the ***totalAllocated*** by the size of the allocation then uses a malloc \
now we need to have a allocator class to use this functions for good and we have that class
```cpp
template<typename T>
class GE_Allocator {
public:
	typedef T value_type;
	GE_Allocator() noexcept {}
	template<typename U>
	GE_Allocator(const GE_Allocator<U>&) noexcept {}

	T* allocate(std::size_t n) {
		return static_cast<T*>(allocFuncs::GE_Allocate(n * sizeof(T)));
	}
	void deallocate(T* p, std::size_t n) noexcept {
		allocFuncs::GE_Free(p, n * sizeof(T));
	}
};
```
**GE_Allocator** is a template class so it can only allocate a certain type witch we use in our **GEVector** and **GEString** \
to override the stl's base std::allocator

## Vulkan memory allocation
Glass engine uses VMA for vulkan memory allocations but also uses a callback class for linking \
allocation and free oprations into our memory allocator 
```cpp
class Vulkan_AllocatorCallbacks {
public:
	static void InitCallbacks() {
		_allocationCallbacks.pUserData = nullptr;
		_allocationCallbacks.pfnAllocation = &Allocator;
		_allocationCallbacks.pfnReallocation = &Reallocation;
		_allocationCallbacks.pfnFree = &Free;
	}

	static inline VkAllocationCallbacks& GetCallbacks() {
		return _allocationCallbacks;
	}
	inline VmaDeviceMemoryCallbacks& GetDeviceCallbacks() {
		// TODO (0x): implement
	}
private:
	static void* VKAPI_CALL Allocator(void* pUserData, size_t size, size_t aligment, VkSystemAllocationScope allocationScope) {
		return ge::mem::allocFuncs::GE_AllocateAligned(size, aligment);
	}
	static void* VKAPI_CALL Reallocation(void* pUserData, void* pOriginal, size_t size, size_t aligment, VkSystemAllocationScope allocationScope) {
		return ge::mem::allocFuncs::GE_ReallocateAligned(pOriginal, size, aligment);
	}
	static void  VKAPI_CALL Free(void* pUserData, void* pBlock) {
		ge::mem::allocFuncs::GE_FreeAligned(pBlock, 0, 0); // TODO (badev): pass actual size of object freed
	}
	static inline VkAllocationCallbacks _allocationCallbacks;
	static inline VmaDeviceMemoryCallbacks _deviceMemoryCallbacks;
};
```
as you can see this class only adds the callback functions for the vulkan the actual magic happens in 
```cpp 
class Vulkan_Allocator {
public:
	Vulkan_Allocator() : _allocator(VK_NULL_HANDLE) {}
	~Vulkan_Allocator() {
		vmaDestroyAllocator(_allocator);
	}
	Vulkan_Allocator(const Vulkan_Allocator&) = delete;
	Vulkan_Allocator& operator=(const Vulkan_Allocator&) = delete;
	Vulkan_Allocator(Vulkan_Allocator&&) = delete;
	Vulkan_Allocator&& operator=(Vulkan_Allocator&&) = delete;

	void CreateAllocator(VkInstance& instance, VkPhysicalDevice& physicalDevice, VkDevice& device) {
		VmaAllocatorCreateInfo createInfo{};
		createInfo.device = device;
		createInfo.instance = instance;
		createInfo.physicalDevice = physicalDevice;
		createInfo.pAllocationCallbacks = &Vulkan_AllocatorCallbacks::GetCallbacks();
		createInfo.vulkanApiVersion = VK_API_VERSION_1_3;
		vmaCreateAllocator(&createInfo, &_allocator);
	}
	void AllocateBuffer(VkBuffer& buffer, VmaAllocation& allocation, VkBufferCreateInfo& createInfo, VmaMemoryUsage usage) {
		VmaAllocationCreateInfo allocInfo = {};
		allocInfo.usage = usage;
		vmaCreateBuffer(_allocator, &createInfo, &allocInfo, &buffer, &allocation, nullptr);
	}

	void AllocateImage(VkImage& buffer, VmaAllocation& allocation, VkImageCreateInfo& createInfo, VmaMemoryUsage usage) {
		VmaAllocationCreateInfo allocInfo = {};
		allocInfo.usage = usage;
		vmaCreateImage(_allocator, &createInfo, &allocInfo, &buffer, &allocation, nullptr);
	}
	VmaAllocator GetAllocator() const { return _allocator; }
private:
	VmaAllocator _allocator;
};
```
this class allocates the buffer and images using the vma

## Defines
we have some macros in our code to help open and close some features fast this macros are: 
```cpp 
#define GE_MEMORY_ALLOCATOR_DEBUG_ALLOCATION_FREE // if this macro is set to 1||true it will write all of the allocation or free's in to console
// (NOTE): This is not the main part of the engine yet it is in **feature/memory-manager** branch
#define GE_USE_MEMORY_GARBAGE_COLLECTOR // if this macro is defined all the "PtrObject"'s are now in the controll of garbace collector
```

## Pool Allocation (Not in main version rn)
Pool allocation is a method to allocate a block in memory at fixed size so it can be accessed it faster \
instead of allocating new component again and again the scene only has to allocate once then access the empty memory block \
and fill it this is still in development and has some issues so it doesnt seem like this feature is going to see the light 
```cpp 
struct FreeNode {
	FreeNode* next;
};
class PoolAllocator {
public:
	PoolAllocator(size_t objectSize, size_t objectCount, const char* debugName = "OBJpool") : _objectSize(objectSize), _debugName(debugName) {
		_objectSize = std::max(objectSize, sizeof(FreeNode));
		_poolStart = allocFuncs::GE_Allocate(_objectSize * objectCount);
		_head = static_cast<FreeNode*>(_poolStart);
		FreeNode* current = _head;
		for (size_t i = 0; i < objectCount - 1; i++) {
			uintptr_t nextAddress = reinterpret_cast<uintptr_t>(current) + _objectSize;
			current->next = reinterpret_cast<FreeNode*>(nextAddress);
			current = current->next;
		}
		current->next = nullptr;
	}
	void* Allocate() {
		if (_head == nullptr) { 
			GE_CORE_CRITICAL("Object pool {} is full!!", _debugName);
			return nullptr; 
		}
		FreeNode* node = _head;
		_head = _head->next;
		return static_cast<void*>(node);
	}
	void Free(void* ptr) {
		FreeNode* node = static_cast<FreeNode*>(ptr);
		node->next = _head;
		_head = node;
	}
private:
	const char* _debugName;
	size_t _objectSize;
	void* _poolStart;
	FreeNode* _head;
};

// example usage of this class
#define MAX_COMPONENT_COUNT_PER_ENTITY 30
#define MAX_ENTITIES 1000

#define MAX_COMPONENTS MAX_ENTITIES * MAX_COMPONENT_COUNT_PER_ENTITY
int main() {
	GEVector<Component*> _components;
	ge::mem::PoolAllocator* _poolAllocator = new ge::mem::PoolAllocator(sizeof(Component), MAX_COMPONENTS, "componentPool");
	for (int i = 0; i < MAX_COMPONENTS + 1; i++) {
		if (Component* comp = static_cast<Component*>(_poolAllocator->Allocate())) {
			_components.push_back(comp);
			_components[i]->pos[0] = 1.0f;
			_components[i]->pos[1] = 4.0f + i;
			_components[i]->pos[2] = 2.0f;
			GE_APPLICATOIN_INFO("x:{}y:{}z:{}", _components[i]->pos[0], _components[i]->pos[1], _components[i]->pos[2]);
		}
	}

	for (auto& comp : _components)
		_poolAllocator->Free(comp);
	}
delete _poolAllocator;
_poolAllocator = nullptr;
return 0;
}
```