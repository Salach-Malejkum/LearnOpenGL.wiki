# Overview
Introduction to shaders: creating, compiling, and using vertex and fragment shaders to control how your geometry is rendered.
Covers basic concepts like inputs (`in`), outputs (`out`), and uniforms.

# Key points
* Shader compilation
* Swizzling (e.g., `.xyz`, `.rgba`) is very useful
* Shader inputs (`in`) and outputs (`out`)
* Using uniforms to pass data from CPU to GPU
* Passing additional data to vertex shaders

# Notes
* I prefer using the file name to indicate the shader type (e.g., `vertex.glsl`) rather than relying on the extension
* Many transformations are simpler in shader code compared to raw OpenGL calls
* Uniforms provide a clean way to send dynamic data (colors, matrices, flags) from the program to the shader

# Snippet
### Vertex Shader
```glsl
#version 330 core
layout (location = 0) in vec3 aPos;
layout (location = 1) in vec3 aColor;

out vec3 ourColor;

void main()
{
	gl_Position = vec4(aPos, 1.0);
	ourColor = aColor;
}
```

### Fragment Shader
```glsl
#version 330 core
out vec4 FragColor;

in  vec3 ourColor;

uniform vec4 uColor;
uniform bool uUseColor;


void main()
{
	if (uUseColor)
		FragColor = uColor;
	else
		FragColor = vec4(ourColor, 1.0);
}
```

### Using Shader in code
```cpp
Shader shaderProgram("vertex.glsl", "fragment.glsl");
shaderProgram.use();
shaderProgram.setVec4("uColor", 1.0f, 1.0f, 0.0f, 1.0f);
shaderProgram.setBool("uUseColor", true);
```