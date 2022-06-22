## Adding Reference
There are two ways of referencing NvgSharp in the project:
1. Through nuget(works only for MonoGame and Stride): 
    * https://www.nuget.org/packages/NvgSharp.MonoGame/
2. As source code(works for all supported engines):
    
    a. Clone this repo.
    
    b. Add src/XNA/NvgSharp.{Engine}.csproj to the solution.

      * If FNA is used, then the folder structure is expected to be following: [[images/FolderStructure.png]]

## Stencil
NvgSharp requires Game to be created with stencil.
That could be archived by setting PreferredDepthStencilFormat to DepthFormat.Depth24Stencil8 in the GraphicsDeviceManager creation.

I.e.
```c#
public Game1()
{
	_graphics = new GraphicsDeviceManager(this)
	{
		PreferredBackBufferWidth = 1000,
		PreferredBackBufferHeight = 600,
		PreferredDepthStencilFormat = DepthFormat.Depth24Stencil8
	};
}
