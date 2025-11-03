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
```
\#pragma once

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

