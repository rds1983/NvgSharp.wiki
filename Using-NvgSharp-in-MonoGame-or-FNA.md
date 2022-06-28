## Adding Reference
There are two ways of referencing NvgSharp in the project:
1. Through nuget(works only for MonoGame): 
    * https://www.nuget.org/packages/NvgSharp.MonoGame/
    * https://www.nuget.org/packages/NvgSharp.Text.MonoGame/ (optional reference, if you want the text rendering)
2. As source code(works for all supported engines):
    
    a. Clone this repo.
    
    b. Add following projects to the solution:
         * src/XNA/NvgSharp.{Engine}.csproj
         * src/NvgSharp.Text/NvgSharp.Text.{Engine}.csproj to the solution (optional reference, if you want the text rendering)

    c. If FNA was used and the NvgSharp.Text.FNA.csproj was referenced, then [FontStashSharp](https://github.com/FontStashSharp/FontStashSharp) should be cloned too. The overall folder structure is expected to be following: [[images/FolderStructure.png]]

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
```

## Context Creation
Add following field to the Game class:
```c#
	private NvgContext _context;
```

And following code to the LoadContent method:
```c#
	_context = new NvgContext(GraphicsDevice);
```

## Drawing
Add following code to Draw method to render a red circle:

```c#
	_context.BeginFrame(_graphics.PreferredBackBufferWidth, _graphics.PreferredBackBufferHeight, 1.0f);

	_context.FillColor(Color.Red);
	_context.Circle(100, 100, 20);
	_context.Fill();

	_context.EndFrame();
```

# Sample
https://github.com/rds1983/NvgSharp/tree/master/samples/NvgSharp.Samples.Demo