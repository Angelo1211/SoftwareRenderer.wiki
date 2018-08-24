Here are some of the sources that I found while developing my software Renderer. I hope that by categorizing these and organizing them I might help others who are also building similar projects or just want to learn about some specific beginner topics in CG.

Note that although some sources discuss implementation details using a graphics library such as DirectX or OpenGL &mdash; like in any tutorial from LearnOpenGL or Modern OpenGL &mdash; I believe they are still relevant even if you are not planning on using any libraries. They are included because they've done a fantastic job explaining concepts in such a way that they can be implemented independent of whatever library you're using. 

Feel free to message me with any corrections or dead links you find!

***
   * [1.0 - Computer Graphics &amp; Rendering](#10---computer-graphics--rendering)
         * [1.1 - CG Courses](#11---cg-courses)
         * [1.2 - Graphics Pipeline Overviews](#12---graphics-pipeline-overviews)
         * [1.3 - Rasterization](#13---rasterization)
         * [1.4 - Matrix Transforms](#14---matrix-transforms)
         * [1.5 - Reverse Z projection Matrix](#15---reverse-z-projection-matrix)
         * [1.6 - Backface Culling](#16---backface-culling)
         * [1.7 - View Frustrum Culling](#17---view-frustrum-culling)
         * [1.8 - Shading &amp; Illumination Models](#18---shading--illumination-models)
         * [1.9 - Perspective Correct Texture Mapping](#19---perspective-correct-texture-mapping)
         * [1.10 - Tangent Space Normal Mapping](#110---tangent-space-normal-mapping)
         * [1.11 - Understanding Physically Based Rendering](#111---understanding-physically-based-rendering)
         * [1.12 - Testing Models &amp; Textures Resources](#112---testing-models--textures-resources)
   * [2.0 - Mathematics](#20---mathematics)
         * [2.1 - Linear Algebra &amp; Vectors](#21---linear-algebra--vectors)
         * [2.2 - Homogeneous coordinates](#22---homogeneous-coordinates)
   * [3.0 - Software Development](#30---software-development)
         * [3.1 - Understanding CMake](#31---understanding-cmake)
         * [3.2 - SDL2 Single Pixel access](#32---sdl2-single-pixel-access)
         * [3.3 - Image Reading / Loading](#33---image-reading--loading)
         * [3.4 - Writing a Vector Math Library](#34---writing-a-vector-math-library)
         * [3.5 - Understanding SIMD &amp; Autovectorization](#35---understanding-simd--autovectorization)
         * [3.6 - Multithreading &amp; OpenMP in C  ](#36---multithreading--openmp-in-c)
         * [3.7 - Design Patterns](#37---design-patterns)
         * [3.8 - Object-Oriented Design Alternatives](#38---object-oriented-design-alternatives)
         * [3.9 - How to Architect Engines](#39---how-to-architect-engines)



***
# 1.0 - Computer Graphics & Rendering
### 1.1 - CG Courses
* [Learn OpenGL](https://learnopengl.com/Introduction)
* [TinyRenderer](https://github.com/ssloy/tinyrenderer/wiki)
* [3D software Engine from Scratch David Rousset](https://www.davrous.com/2013/06/13/tutorial-series-learning-how-to-write-a-3d-soft-engine-from-scratch-in-c-typescript-or-javascript/)
* [Modern OpenGL Tutorials](http://ogldev.atspace.co.uk/index.html)
* [CSC 471:Introduction to computer graphics](https://iondune.github.io/csc471/index.html)
* [Stanford CS248: Interactive Computer Graphics](http://graphics.stanford.edu/courses/cs248-18-spring/)
* [EDAN35 - High Performance Computer Graphics](http://cs.lth.se/edan35/)
* [Computer Graphics From Scratch - Gabriel Gambetta](http://www.gabrielgambetta.com/computer-graphics-from-scratch/introduction.html)
* [Rendering - CatLikeCoding](https://catlikecoding.com/unity/tutorials/rendering/)

### 1.2 - Graphics Pipeline Overviews
* [A trip through the Graphics Pipeline 2011 - Fabian Giesen](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/)
* [OpenGL Rendering Pipeline -  Song Ho Ahn ](http://www.songho.ca/opengl/gl_pipeline.html)
* [Life of a triangle - NVIDIA's logical pipeline](https://developer.nvidia.com/content/life-triangle-nvidias-logical-pipeline)
* [The lost art of 3D rendering without shaders by Matthijs Hollemans](http://machinethink.net/blog/3d-rendering-without-shaders/)
* [A Crash Course on Programmable Graphics Hardware - Li-Yi Wei](http://graphics.stanford.edu/~liyiwei/courses/GPU/paper/paper.pdf)

### 1.3 - Rasterization
* [Triangle rasterization in practice - Fabian Giesen](https://fgiesen.wordpress.com/2013/02/08/triangle-rasterization-in-practice/)
* [Rasterization Rules - Microsoft](https://docs.microsoft.com/en-us/windows/desktop/direct3d11/d3d10-graphics-programming-guide-rasterizer-stage-rules)
* [The Bresenham Line Algorithm- Tom Carter](https://csustan.csustan.edu/~tom/Lecture-Notes/Graphics/Bresenham-Line/Bresenham-Line.pdf)
* [A Parallel Algorithm for Polygon Rasterization - Juan Pineda](https://www.cs.drexel.edu/~david/Classes/Papers/comp175-06-pineda.pdf)
* [Rasterization - Michael Doggett](http://fileadmin.cs.lth.se/cs/Education/EDAN35/lectures/L2-rasterization.pdf)

### 1.4 - Matrix Transforms
* [The camera Transform - UC Davis](https://youtu.be/mpTl003EXCY)
* [Frames of Reference and Projection - CGLearn](https://cglearn.codelight.eu/pub/computer-graphics/frames-of-reference-and-projection)
* [Projection Transform - Microsoft](https://docs.microsoft.com/en-us/windows/desktop/direct3d9/projection-transform)
* [Viewing II: the mathematics of perspective - Marc Levoy ](https://graphics.stanford.edu/courses/cs248-05/persp/persp2.html#Clipping%20before%20versus%20after%20homogenization)
* [Understanding the View Matrix - Jeremiah Van Oosten](https://www.3dgep.com/understanding-the-view-matrix/)
* [The transformation pipeline – a “Spatial Odyssey” - Ana Mihut](http://in2gpu.com/2015/05/13/the-model-matrix/)
* [OpenGL Projection Matrix - Song Ho Ahn](http://www.songho.ca/opengl/gl_projectionmatrix.html)
* [OpenGL Transformation - Song Ho Ahn](http://www.songho.ca/opengl/gl_transform.html)

### 1.5 - Reverse Z projection Matrix
* [Depth Precision Visualized - Nathan Reed](https://developer.nvidia.com/content/depth-precision-visualized)
* [Creating Vast Game Worlds - Emil Persson](http://www.humus.name/Articles/Persson_CreatingVastGameWorlds.pdf)
* [How many floating-point numbers are in the interval [0,1]? - Daniel Lemire](https://lemire.me/blog/2017/02/28/how-many-floating-point-numbers-are-in-the-interval-01/)
* [Projection Matrix Tricks - Eric Lengyel](http://www.terathon.com/gdc07_lengyel.pdf)

### 1.6 - Backface Culling
* [Backface culling - Ken Power](http://glasnost.itcarlow.ie/~powerk/GeneralGraphicsNotes/HSR/backfaceculling.html)
* [A fast real-time back-face culling approach - Vadim Manvelyan](https://pdfs.semanticscholar.org/cfdd/5c1f3c3b253b8f9b7a19a3af7c044d76c240.pdf)
* [A Compact Method for Backface Culling - Osnat Levi](https://www.gamasutra.com/view/feature/131773/a_compact_method_for_backface_.php?print=1)

### 1.7 - View Frustrum Culling
* [Fixing frustum culling - Íñigo Quílez](http://www.iquilezles.org/www/articles/frustumcorrect/frustumcorrect.htm)
* [View frustum culling - Fabian Giesen](https://fgiesen.wordpress.com/2010/10/17/view-frustum-culling/)
* [View Frustum Culling Tutorial - Lighthouse3D](http://cgvr.informatik.uni-bremen.de/teaching/cg_literatur/lighthouse3d_view_frustum_culling/index.html)
* [An Exact Algorithm for Finding Minimum Oriented Bounding Boxes - Jukka Jylanki](http://clb.demon.fi/minobb/minobb_jylanki_2015_06_01.pdf)

### 1.8 - Shading & Illumination Models
* [Illumination Models and Shading - cs155](http://www.cs.brandeis.edu/~cs155/Lecture_16.pdf)
* [Lec 2: Shading Models - Kavita Bala](http://www.cs.cornell.edu/courses/cs5625/2013sp/lectures/Lec2ShadingModelsWeb.pdf)

### 1.9 - Perspective Correct Texture Mapping
* [Perspective Texturemapping - Mikael Kalms](http://www.lysator.liu.se/~mikaelk/doc/perspectivetexture/)
* [Perspective Texture Mapping - Chris Hecker](http://chrishecker.com/Miscellaneous_Technical_Articles)
* [The barycentric conspiracy - Fabian Giesen](https://fgiesen.wordpress.com/2013/02/06/the-barycentric-conspirac/)
* [Perspective correct barycentric coordinates - Thread](https://www.gamedev.net/forums/topic/593669-perspective-correct-barycentric-coordinates/)
* [What's the most efficient way to find barycentric coordinates? - Thread](https://gamedev.stackexchange.com/questions/23743/whats-the-most-efficient-way-to-find-barycentric-coordinates)

### 1.10 - Tangent Space Normal Mapping
* [Normal Transformation - Jason L. McKesson](https://paroj.github.io/gltut/Illumination/Tut09%20Normal%20Transformation.html)
* [BUMPMAPPING WITH GLSL - Fabien Sanglard](http://fabiensanglard.net/bumpMapping/)
* [Textures - Kavita Bala](https://www.cs.cornell.edu/courses/cs4620/2015fa/lectures/22texturesWeb.pdf)

### 1.11 - Understanding Physically Based Rendering
* [SIGGRAPH University - Introduction to "Physically Based Shading in Theory and Practice" - Naty Hoffman](https://www.youtube.com/watch?v=j-A0mwsJRmk)
* [Physically Based Shading - knarkowicz ](https://www.shadertoy.com/view/4sSfzK)
* [Theory - LearnOpenGL](https://learnopengl.com/PBR/Theory)
* [PHYSICALLY-BASED RENDERING, AND YOU CAN TOO! - Joe “EarthQuake” Wilson ](https://marmoset.co/posts/physically-based-rendering-and-you-can-too/)
* [Physically Based Rendering - Cook–Torrance - CodingLabs](http://www.codinglabs.net/article_physically_based_rendering_cook_torrance.aspx)
* [Everything has Fresnel - John Hable](http://filmicworlds.com/blog/everything-has-fresnel/)
* [Background: Physics and Math of Shading - Naty Hoffman](http://blog.selfshadow.com/publications/s2013-shading-course/hoffman/s2013_pbs_physics_math_notes.pdf)
* [Specular BRDF Reference - Brian Karis](http://graphicrants.blogspot.com/2013/08/specular-brdf-reference.html)
* [Using Image Based Lighting (IBL) - Wave Engine Team](https://www.indiedb.com/features/using-image-based-lighting-ibl)
* [Beyond Blinn - Gotanda](http://blog.selfshadow.com/publications/s2012-shading-course/gotanda/s2012_pbs_beyond_blinn_slides_v3.pdf)
* [Microfacet Models for Refraction through Rough Surfaces - Bruce Walter et al](http://www.cs.cornell.edu/~srm/publications/EGSR07-btdf.pdf)
* [Specular Showdown in the Wild West - Stephen Hill](http://blog.selfshadow.com/2011/07/22/specular-showdown/)

### 1.12 - Testing Models & Textures Resources
* [Rendering Resources - Benedikt Bitterli](https://benedikt-bitterli.me/resources/)
* [3D Models - NASA](https://nasa3d.arc.nasa.gov/models)
* [Morgan McGuire, Computer Graphics Archive, July 2017 (https://casual-effects.com/data)](http://casual-effects.com/data/)
* [CC0 Textures - StruffelProductions](https://cc0textures.com/home)
* [High-Resolution Light Probe Image Gallery - VGL](http://gl.ict.usc.edu/Data/HighResProbes/)
* [Cerberus Gun Mesh & Textures by Andrew Maximov](http://artisaverb.info/Cerberus.html)
* [Utah Teapot with closed lid Mesh by Nik Clark](https://en.wikipedia.org/wiki/Utah_teapot#/media/File:Utah_teapot_(solid).stl)
* [Fire Hydrant & Chest by @emackey PBR test models](https://emackey.github.io/testing-pbr/)
* [Louis XIV de France, Louvre, Paris by HoangHiepVu](https://sketchfab.com/models/a0cc0e7eee384c99838dff2857b8158c)
* [Gold, Marble, Painted Metal by CC0Textures.com](https://cc0textures.com/home)
* [Azulejos Texture by João Paulo](https://3dtextures.me/2018/07/09/azulejos-tiles-001/)
* [Elephant, Dragon, Bunny Mesh models from Stanford 3D Scanning Repository](http://graphics.stanford.edu/data/3Dscanrep/)

# 2.0 - Mathematics
### 2.1 - Linear Algebra & Vectors
* [Essence of linear algebra - 3Blue1Brown's (Must subscribe if you haven't yet!)](https://www.youtube.com/watch?v=fNk_zzaMoSs&list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab)
* [Geometry by Scratchapixel](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/geometry)
* [Staring Into The Matrix - Joshuea Barczak](http://www.joshbarczak.com/blog/?p=479)

### 2.2 - Homogeneous coordinates
* [Explaining Homogeneous Coordinates & Projective Geometry - Tom Dalling](https://www.tomdalling.com/blog/modern-opengl/explaining-homogenous-coordinates-and-projective-geometry/)
* [Translation without homogeneous coordinates - Thread](https://math.stackexchange.com/questions/533169/translation-matrix-without-homogeneous-coordinates)
* [Programmer’s guide to homogeneous coordinates - Thread](https://hackernoon.com/programmers-guide-to-homogeneous-coordinates-73cbfd2bcc65)
* [Homogeneous Coordinates - Song Ho Ahn](http://www.songho.ca/math/homogeneous/homogeneous.html)

# 3.0 - Software Development
### 3.1 - Understanding CMake 
* [How to Build a CMake-Based Project - Jeff Preshing](http://preshing.com/20170511/how-to-build-a-cmake-based-project/)
* [C++ Development using Visual Studio Code, CMake and LLDB - Iván Mejía](https://medium.com/audelabs/c-development-using-visual-studio-code-cmake-and-lldb-d0f13d38c563)
* [Basic CMake usage - Martin Hořeňovský](https://codingnest.com/basic-cmake/)

### 3.2 - SDL2 Single Pixel access
* [Pixel Manipulation and Surface Flipping - LazyFoo](http://lazyfoo.net/SDL_tutorials/lesson31/index.php)
* [Texture Manipulation - LazyFoo ](http://lazyfoo.net/tutorials/SDL/40_texture_manipulation/index.php)
* [SDL2 PIXEL DRAWING -GIGI](http://gigi.nullneuron.net/gigilabs/sdl2-pixel-drawing/)

### 3.3 - Image Reading / Loading
* [PNG Basics - Greg Roelofs](http://www.libpng.org/pub/png/book/chapter08.html)
* [STB single-file public domain C++ header libraries - nothings ](https://github.com/nothings/stb)

### 3.4 - Writing a Vector Math Library
* [On Vector Math Libraries - Nathan Reed](http://www.reedbeta.com/blog/on-vector-math-libraries/)
* [C++ 3D Vector Implementation - Various](https://codereview.stackexchange.com/questions/62764/c-3d-vector-implementation)

### 3.5 - Understanding SIMD & Autovectorization
* [Performance Optimization, SIMD and Cache - 
Sergiy Migdalskiy](https://www.youtube.com/watch?v=Nsf2_Au6KxU)
* [Arrays, Part III: Vectorization - insideLoop](http://www.insideloop.io/blog/2014/10/14/arrays-part-iii-vectorization/)
* [A Guide to Vectorization with Intel® C++ Compilers](https://d3f8ykwhia686p.cloudfront.net/1live/intel/CompilerAutovectorizationGuide.pdf)
* [Thread: my SSE code is slower than normal. why?](https://www.opengl.org/discussion_boards/showthread.php/159586-my-SSE-code-is-slower-than-normal-why)
* [A practical guide to SSE SIMD with C++ - Thomas Tonteri](http://sci.tuomastonteri.fi/programming/sse)
* [SSE Arithmetic - Stefano Tommesani](http://www.tommesani.com/index.php/simd/46-sse-arithmetic.html)

### 3.6 - Multithreading & OpenMP in C++
* [A “Hands-on” Introduction to OpenMP - Tim Mattson & Larry Meadows](https://www.openmp.org/wp-content/uploads/omp-hands-on-SC08.pdf)
* [Introduction to OpenMP - Tim Mattson (Intel)](https://www.youtube.com/watch?v=cMWGeJyrc9w&t=1s)
* [Loop parallelism - Victor Eijkhout](http://pages.tacc.utexas.edu/~eijkhout/pcse/html/omp-loop.html)

### 3.7 - Design Patterns
* [Game Programming Patterns - Bob Nystrom](http://gameprogrammingpatterns.com/)
* [Singleton Considered Stupid - Steve Yegge](https://sites.google.com/site/steveyegge2/singleton-considered-stupid)
* [So Singletons are bad, then what? - Thread](https://softwareengineering.stackexchange.com/questions/40373/so-singletons-are-bad-then-what)

### 3.8 - Object-Oriented Design Alternatives
* [CppCon 2014:"Data-Oriented Design and C++" -  Mike Acton](https://youtu.be/rX0ItVEVjHc)
* [Data-Oriented Design (Or Why You Might Be Shooting Yourself in The Foot With OOP) - Noel llopis](http://gamesfromwithin.com/data-oriented-design)
* [Object-Oriented Programming: A Disaster Story - Brian Will](https://medium.com/@brianwill/object-oriented-programming-a-personal-disaster-1b044c2383ab)

### 3.9 - How to Architect Engines 
* [Should game objects render themselves, or should an object manager render them? - Thread](https://www.gamedev.net/forums/topic/645295-should-game-objects-render-themselves-or-should-an-object-manager-render-them/)
* [Game Engine Layout - Thread](https://www.gamedev.net/forums/topic/645442-game-engine-layout/)
* [Separating game data/logic from rendering - Thread](https://gamedev.stackexchange.com/questions/62980/separating-game-data-logic-from-rendering)
* [How to Write Your Own C++ Game Engine - Jeff Preshing](http://preshing.com/20171218/how-to-write-your-own-cpp-game-engine/)







