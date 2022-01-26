This tutorial assumes you have basic understanding of Visual Studio and C++, and using Visual Studio 2019 although other IDEs should work.

If you wish to build Dingo Engine 4 from source and modify it, you will need the following components:
* [GLEW](http://glew.sourceforge.net/) (Download the binaries not the source)
* [GLFW](https://www.glfw.org/) (Again, be sure to download the binaries)
* [OpenAL](https://www.openal.org/downloads/) (Be sure to get the SDK and the installer, you will need both

Create an empty C++ DLL project, naming it whatever you like. Delete all the pre-generated files, you wont be needing them. Download all the code from the [GitHub page](https://github.com/FloppidyDingo/DingoEngine4). Add the files in the headers folder to the project's Header Files filter. Add the contents of the sources folder into the project's Source Files filter. Create a new filter and name it Include. Add DingoEngine4.h from the Include folder to the project's Include filter. You don't need to add Base.vert, Gui.frag, and Ent.frag to your project, those are copies of the shaders in shaders.h and are used to help write shader code. However, you may add them if you like. Your project setup should look like this:

![](https://github.com/FloppidyDingo/FloppidyDingo.github.io/blob/master/images/DE4Tutorial/Project%20Setup.png)

Once you have your files setup, you will need to install all the OpenGL and OpenAL components you downloaded. Download all three preferably in the root folder of the drive you put your projects on. 

# Project Configuration

In your project properties, go to General -> C/C++ Language Standard, and change it to Preview. This will allow the use of the latest C++ features, which this engine uses to work.

Go to C/C++ -> General -> Additional Include Directories. Add the following paths: [GLEW install]\include, [GLFW]\include, and [OpenAL]\include. Then add [project directory]\headers and [project]\Include.

Go to C/C++ -> Precompiled Headers, and set that to Not Using Precompiled Headers. DE4 does not use them.

Go to Linker -> Input -> Additional Dependencies. Add glew32s.lib, glfw3.lib, OpenAL32.lib, and opengl32.lib.

Go to Linker -> General -> Additional Library Directories. Add [glew]\lib\Release\Win32\, [glfw]\lib-vc2019\, and [openal]\libs\Win32\

# Test your build

Compile your project, there shouldn't be any compile errors and a DLL and LIB file should be generated. If there are, double check the steps above. If there are no errors, you can continue to modify the code as you wish!