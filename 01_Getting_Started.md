# Overview
Setup of required libraries (GLFW, GLAD) and initial OpenGL context.
Created a window, configured vertex data, and rendered the first triangle using **VAO **and **VBO **management.

# Key Points
* GLFW + GLAD initialization
* Basic render loop
* Handling VAO/VBO for single and multiple objects
* Clearing the screen and drawing primitives
* The amount of setup just to render one triangle

# Notes
* Unbinding VAO/VBO by calling bind methods with argument 0 was initially unexpected
* Moving shader code into a separate class made abstraction much cleaner
* The number of reusable components involved in drawing a single triangle is surprisingly high

# Snippet
## Shader.h abstraction
Encapsulates shader compilation, linking, and uniform handling. Keeps the main loop clean.
```cpp
#pragma once

#include <glad/glad.h>

#include <iostream>
#include <fstream>
#include <sstream>
#include <string>


class Shader
{
public:
	Shader(const std::string& vertexPath, const std::string& fragmentPath);
	~Shader();
	void use() const;
	GLuint getProgram() const;
	GLint getAndCheckUniformLocation(const char* name) const;
	void setBool(const std::string& name, bool value) const;
	void setInt(const std::string& name, int value) const;
	void setFloat(const std::string& name, float value) const;
	void setVec4(const std::string& name, float x, float y, float z, float w) const;

private:
	GLuint programID = 0;
	void checkShaderCompileErrors(unsigned int shader, const std::string& type);
	void checkProgramLinkErrors(unsigned int program);
	GLuint compileShader(GLenum type, const std::string& source);
	GLuint createProgramFromSources(const std::string& vertexSrc, const std::string& fragmentSrc);
	std::string loadFile(const std::string& path);
};
```

## VAO + VBO setup - two triangles
```cpp
float vertices[] = {
	// first triangle  // colors
	 0.5f,  0.5f, 0.0f, 1.0f, 0.0f, 0.0f,  // top right
	 0.5f, -0.5f, 0.0f, 0.0f, 1.0f, 0.0f, 
	-0.5f,  0.5f, 0.0f, 0.0f, 0.0f, 1.0f
};
float vertices1[] = {
	// second triangle
	-0.5f, -0.5f, 0.0f,
	 0.0f, -0.1f, 0.0f,
	-0.3f,  0.0f, 0.0f
};

unsigned int VBO[2], VAO[2];

// Initialize VAO, VBO
glGenVertexArrays(2, VAO);
glGenBuffers(2, VBO);

// VAO
glBindVertexArray(VAO[0]);

// VBO
glGenBuffers(2, VBO);
glBindBuffer(GL_ARRAY_BUFFER, VBO[0]);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
glVertexAttribPointer(1, 3, GL_FLOAT, GL_FALSE, 6 * sizeof(float), (void*)(3 * sizeof(float)));
glEnableVertexAttribArray(1);

// VAO1
glBindVertexArray(VAO[1]);

// VBO1;
glBindBuffer(GL_ARRAY_BUFFER, VBO[1]);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices1), vertices1, GL_STATIC_DRAW);
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// Unbind
glBindBuffer(GL_ARRAY_BUFFER, 0);
glBindVertexArray(0);
```

## Render loop
```cpp
shaderProgram.use();

// triangle one
shaderProgram.setBool("uUseColor", false);
glBindVertexArray(VAO[0]);
glDrawArrays(GL_TRIANGLES, 0, 3);

// triangle two
shaderProgram.setVec4("uColor", 1.0f, 1.0f, 0.0f, 1.0f);
shaderProgram.setBool("uUseColor", true);
glBindVertexArray(VAO[1]);
glDrawArrays(GL_TRIANGLES, 0, 3);
```

# Result screenshot
<img width="800" height="632" alt="obraz" src="https://github.com/user-attachments/assets/3c50fac9-8cc0-4762-854d-28e31613a48e" />
