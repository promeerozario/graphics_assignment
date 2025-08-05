 OpenGL Cyan Square & Triangle Project
 Developed by: Promee Rozario
 ID: 0432310005101061
 
 Description
This is a simple OpenGL project built using C++ with GLFW and GLAD, where:

A cyan-colored square is displayed on a white background.

A cyan triangle is drawn on top of the square, sharing two corners of the square.

The window title is set to Promee Rozario.

Pressing the 'P' key (first letter of "Promee") closes the window.


 Requirements
C++ compiler (GCC/Clang/MSVC)

OpenGL 3.3+

GLFW

GLAD

CMake (optional but recommended)


 How to Build and Run
Install dependencies (GLFW & GLAD).

Compile the program:

Example using g++:

bash
Copy
Edit
g++ main.cpp -o OpenGLProject -lglfw -ldl -lGL
Run the executable:

bash
Copy
Edit
./OpenGLProject

 Output Preview
A cyan square is drawn.

A triangle (cyan) appears on top, pointing upwards.

White background.

Window title: Promee Rozario.

 Controls
Press P → Exit window (first letter of name)