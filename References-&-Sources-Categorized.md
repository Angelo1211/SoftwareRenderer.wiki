These are most of the links I referenced during my project organized by topic. I saved them for two reasons, either because they helped during debugging or because they were great learning resources that helped me build good intuitions. I hope that by categorizing these and organizing them I might help others who are also building similar projects or just want to learn about how to debug or implement a specific topic in CG.

Also, although some sources discuss implementation details using a graphics library such as DirectX or OpenGL &mdash; like in any tutorial from LearnOpenGL or Modern OpenGL &mdash; they are included because they've done a fantastic job explaining concepts in such a way that they can be implemented independent of whatever library you're using. Hope this helps!

***



***
# 1.0 - Computer Graphics & Rendering
## 1.1 - CG Courses
* [Learn OpenGL](https://learnopengl.com/Introduction)
* [TinyRenderer](https://github.com/ssloy/tinyrenderer/wiki)
* [3D software Engine from Scratch David Rousset](https://www.davrous.com/2013/06/13/tutorial-series-learning-how-to-write-a-3d-soft-engine-from-scratch-in-c-typescript-or-javascript/)
* [Modern OpenGL Tutorials](http://ogldev.atspace.co.uk/index.html)
* [CSC 471:Introduction to computer graphics](https://iondune.github.io/csc471/index.html)
* [Stanford CS248: Interactive Computer Graphics](http://graphics.stanford.edu/courses/cs248-18-spring/)
* [EDAN35 - High Performance Computer Graphics](http://cs.lth.se/edan35/)
* [Computer Graphics From Scratch - Gabriel Gambetta](http://www.gabrielgambetta.com/computer-graphics-from-scratch/introduction.html)
* [Rendering - CatLikeCoding](https://catlikecoding.com/unity/tutorials/rendering/)

## 1.2 - Graphics Pipeline Overviews
* [A trip through the Graphics Pipeline 2011 - Fabian Giesen](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/)
* [OpenGL Rendering Pipeline -  Song Ho Ahn ](http://www.songho.ca/opengl/gl_pipeline.html)
* [Life of a triangle - NVIDIA's logical pipeline](https://developer.nvidia.com/content/life-triangle-nvidias-logical-pipeline)
* [The lost art of 3D rendering without shaders by Matthijs Hollemans](http://machinethink.net/blog/3d-rendering-without-shaders/)

## 1.3 - Rasterization
* []()
* []()
* []()


# 2.0 - Mathematics
## 2.1 - Linear Algebra & Vectors
* [Essence of linear algebra - 3Blue1Brown's (Must subscribe if you haven't yet!)](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
* [Explaining Homogeneous Coordinates & Projective Geometry - Tom Dalling](https://www.tomdalling.com/blog/modern-opengl/explaining-homogenous-coordinates-and-projective-geometry/)
* [Geometry by Scratchapixel](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry)
* [Transformations - LearnOpenGL](https://learnopengl.com/Getting-started/Transformations)
* [Bubba's insightful answer about translation without homogeneous coordinates](https://math.stackexchange.com/questions/533169/translation-matrix-without-homogeneous-coordinates)

# 3.0 - Software Development
## 3.1 - Understanding CMake 
* [How to Build a CMake-Based Project - Jeff Preshing](http://preshing.com/20170511/how-to-build-a-cmake-based-project/)
* [C++ Development using Visual Studio Code, CMake and LLDB - Iván Mejía](https://medium.com/audelabs/c-development-using-visual-studio-code-cmake-and-lldb-d0f13d38c563)
* [Basic CMake usage - Martin Hořeňovský](https://codingnest.com/basic-cmake/)

## 3.2 - SDL2 Single Pixel access
* [Pixel Manipulation and Surface Flipping - LazyFoo](http://lazyfoo.net/SDL_tutorials/lesson31/index.php)
* [Texture Manipulation - LazyFoo ](http://lazyfoo.net/tutorials/SDL/40_texture_manipulation/index.php)
* [SDL2 PIXEL DRAWING -GIGI](http://gigi.nullneuron.net/gigilabs/sdl2-pixel-drawing/)

## 3.3 - Image Reading / Loading
* [PNG Basics - Greg Roelofs](http://www.libpng.org/pub/png/book/chapter08.html)
* [STB single-file public domain C++ header libraries - nothings ](https://github.com/nothings/stb)

## 3.4 - Writing a Vector Math Library
* [On Vector Math Libraries - Nathan Reed](http://www.reedbeta.com/blog/on-vector-math-libraries/)
* [C++ 3D Vector Implementation - Various](https://codereview.stackexchange.com/questions/62764/c-3d-vector-implementation)

## 3.5 - Understanding SIMD & Autovectorization
* [Performance Optimization, SIMD and Cache - 
Sergiy Migdalskiy](https://www.youtube.com/watch?v=Nsf2_Au6KxU)
* [Arrays, Part III: Vectorization - insideLoop](http://www.insideloop.io/blog/2014/10/14/arrays-part-iii-vectorization/)
* [A Guide to Vectorization with Intel® C++ Compilers](https://d3f8ykwhia686p.cloudfront.net/1live/intel/CompilerAutovectorizationGuide.pdf)
* [Thread: my SSE code is slower than normal. why?](https://www.opengl.org/discussion_boards/showthread.php/159586-my-SSE-code-is-slower-than-normal-why)
* [A practical guide to SSE SIMD with C++ - Thomas Tonteri](http://sci.tuomastonteri.fi/programming/sse)
* [SSE Arithmetic - Stefano Tommesani](http://www.tommesani.com/index.php/simd/46-sse-arithmetic.html)

## 3.6 - Multithreading & OpenMP in C++
* [A “Hands-on” Introduction to OpenMP - Tim Mattson & Larry Meadows](https://www.openmp.org/wp-content/uploads/omp-hands-on-SC08.pdf)
* [Introduction to OpenMP - Tim Mattson (Intel)](https://www.youtube.com/watch?v=cMWGeJyrc9w&t=1s)
* [Loop parallelism - Victor Eijkhout](http://pages.tacc.utexas.edu/~eijkhout/pcse/html/omp-loop.html)

## 3.7 - Pros & Cons of Design Patterns
* [Game Programming Patterns - Bob Nystrom](http://gameprogrammingpatterns.com/)
* [Singleton Considered Stupid - Steve Yegge](https://sites.google.com/site/steveyegge2/singleton-considered-stupid)
* [So Singletons are bad, then what? - Thread](https://softwareengineering.stackexchange.com/questions/40373/so-singletons-are-bad-then-what)

## 3.8 - Getting better at Object-Oriented Design
* [CppCon 2014:"Data-Oriented Design and C++" -  Mike Acton](https://youtu.be/rX0ItVEVjHc)
* [Data-Oriented Design (Or Why You Might Be Shooting Yourself in The Foot With OOP) - Noel llopis](http://gamesfromwithin.com/data-oriented-design)
* [Object-Oriented Programming: A Disaster Story - Brian Will](https://medium.com/@brianwill/object-oriented-programming-a-personal-disaster-1b044c2383ab)

## 3.9 - How to make better software architecture choices 
* [Should game objects render themselves, or should an object manager render them? - Thread](https://www.gamedev.net/forums/topic/645295-should-game-objects-render-themselves-or-should-an-object-manager-render-them/)
* [Game Engine Layout - Thread](https://www.gamedev.net/forums/topic/645442-game-engine-layout/)
* [Separating game data/logic from rendering - Thread](https://gamedev.stackexchange.com/questions/62980/separating-game-data-logic-from-rendering)
* [How to Write Your Own C++ Game Engine - Jeff Preshing](http://preshing.com/20171218/how-to-write-your-own-cpp-game-engine/)







