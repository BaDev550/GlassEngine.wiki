## Asset Class and enums
asset classes and enums defined in **"GlassEngine/Asset/Asset.h"**
```cpp
enum class AssetType : uint8_t {
	Unknown = 0,
	SourceMesh,
	SourceTexture,
	SourceShader,
	CompiledAsset,
	Texture,
	StaticMesh,
	Material,
	Scene
};
```
"SourceMesh, SourceTexture, SourceShader" this source types are used for serializers input variables to know what serializer to call \
for example **"SourceTexture"** calls **"SourceTextureSerialzer"** for types **".png, .jpeg, .jpg"** this extensions can be changed and added in \
 **"GlassEngine/Asset/AssetExtensions.h"**