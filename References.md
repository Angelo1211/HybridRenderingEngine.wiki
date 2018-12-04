Most of the time spent building a project like this is actually not dedicated to coding or bug fixing but mostly focused on researching and understanding the background of whatever feature you're trying to implement. Naturally, you end up accruing a huge list of links to blogs or papers or other miscellaneous articles that you referenced at some point or another, which usually end up being abandoned after you move on. I think it would be a shame if that were the case, so I've categorized and kept track of all the links I found useful with the hope that I might help others who are also building similar projects or just want to learn about some specific topics in Computer graphics (CG). 

I did something similar during my previous project too! [You can check it out here](https://github.com/Angelo1211/SoftwareRenderer/wiki/Rendering-References). Although there's some overlap between both projects, there are some links to more foundational topics in CG over there that might be more useful if you're just starting out or have a particular interest in Software Rendering.

Feel free to message me with any corrections, dead links or cool articles that I haven't included but you think I totally should!

***
# Table of contents
- [1.0 Computer Graphics Techniques](#10-computer-graphics-techniques)
    + [1.1 Shading Algorithm Overviews](#11-shading-algorithm-overviews)
    + [1.2 Deferred Shading](#12-deferred-shading)
    + [1.3 Cluster Forward Rendering](#13-cluster-forward-rendering)
    + [1.4 General Purpose learning Resources](#14-general-purpose-learning-resources)
    + [1.5 Image Based Lighting](#15-image-based-lighting)
    + [1.6 Physically Based Rendering](#16-physically-based-rendering)
    + [1.7 Shadow Mapping](#17-shadow-mapping)
    + [1.8 Normal Mapping](#18-normal-mapping)
    + [1.9 ZBuffer](#19-zbuffer)
    + [1.10 High Dynamic Range (HDR)](#110-high-dynamic-range--hdr-)
    + [1.11 Screen Space Ambient Occlusion](#111-screen-space-ambient-occlusion)
    + [1.12 Screen Space Reflections](#112-screen-space-reflections)
    + [1.13 Screen Space Pixel Shaders](#113-screen-space-pixel-shaders)
    + [1.14 Global Illumination](#114-global-illumination)
- [2.0 GPU Programming and Parallel Computer Architectures](#20-gpu-programming-and-parallel-computer-architectures)
    + [2.1 Understanding Parallelism](#21-understanding-parallelism)
    + [2.2 Compute Shaders](#22-compute-shaders)
    + [2.3 GPU architecture](#23-gpu-architecture)
    + [2.4 Shader Debugging](#24-shader-debugging)
- [3.0 Software Development](#30-software-development)
    + [3.1 SDL2](#31-sdl2)
    + [3.2 Data Oriented Design](#32-data-oriented-design)
- [4.0 OpenGL](#40-opengl)
    + [4.1 Learning resources](#41-learning-resources)
    + [4.2 OpenGL talks](#42-opengl-talks)
    + [4.3 Specific OpenGL quirks/issues I've run into](#43-specific-opengl-quirks-issues-i-ve-run-into)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>
# 1.0 Computer Graphics Techniques
### 1.1 Shading Algorithm Overviews
* [Clustered Shading vs Deferred Shading by Matias](http://www.yosoygames.com.ar/wp/2016/11/clustered-forward-vs-deferred-shading/)
* [Tiled Forward Shading links by Aras Pranckevičius](https://aras-p.info/blog/2012/03/27/tiled-forward-shading-links/)
* [The real time rendering Continuum by Angelo Pesce](http://c0de517e.blogspot.com/2016/08/the-real-time-rendering-continuum.html)
* [Forward vs Deferred vs Forward+ Rendering with DirectX 11 by Jeremiah Van Oosten](https://www.3dgep.com/forward-plus/)


### 1.2 Deferred Shading
* [Rendering in Battlefield 3 by Johan Andersson](https://www.slideshare.net/DICEStudio/directx-11-rendering-in-battlefield-3)
* [Screen-space classification for efficient deferred shading by Seong Min In](https://www.slideshare.net/kyruie/geg2-4-screenspace-classification-for-efficient-deferred-shading)
* [Great stackoverflow answer as to what are the benefits of deferred rendeering by Neverender](https://gamedev.stackexchange.com/questions/74/what-is-deferred-rendering)
* [Lighting Alpha Objects in Deferred Rendering Environments by Kostas Anagnostou](https://interplayoflight.wordpress.com/2013/09/24/lighting-alpha-objects-in-deferred-rendering-contexts/)



### 1.3 Cluster Forward Rendering
* [Efficient Real time shading with Many lights](https://www.zora.uzh.ch/id/eprint/107598/1/a11-olsson.pdf)
* [Clustered Shading in the wild by Ola Olsson](http://efficientshading.com/blog/)
* [Clustered Deferred and Forward Shading by Ola Olsson, Markus Billeter and Ulf Assarsson](http://www.cse.chalmers.se/~uffe/clustered_shading_preprint.pdf)
* [Volume Tiled Forward Shading by Jeremiah Van Oosten](https://www.3dgep.com/volume-tiled-forward-shading/)
* [Doom(2016) - Graphics Study by Adrian Courreges](http://www.adriancourreges.com/blog/2016/09/09/doom-2016-graphics-study/)
* [The devil is in the details id Tech666 by Tiago Sousa and Jean Geffroy](https://www.slideshare.net/TiagoAlexSousa/siggraph2016-the-devil-is-in-the-details-idtech-666)
* [Practical Clustered Shading by Emil Persson](http://www.humus.name/Articles/PracticalClusteredShading.pdf)
* [The rendering Technology of Detroit: Become Human by Ronan Marchalot](https://www.gdcvault.com/play/1025420/Cluster-Forward-Rendering-and-Anti)
* [Forward+: Bringing Deferred Lighting to the Next Level by Takahiro Harada, Jay McKee and Jason C. Yang](https://takahiroharada.files.wordpress.com/2015/04/forward_plus.pdf)
* [Efficient virtual shadow maps for many lights by Ola Olsson et al.](http://www.cse.chalmers.se/~uffe/ClusteredWithShadows.pdf)



### 1.4 General Purpose learning Resources
* [Learn OpenGL](https://learnopengl.com/Introduction)
* [Real Time Rendering 4th edition](http://www.realtimerendering.com/blog/)
* [HandMade Hero by Casey Muratori](https://handmadehero.org/watch)
* [TinyRenderer](https://github.com/ssloy/tinyrenderer/wiki)
* [Modern OpenGL Tutorials](http://ogldev.atspace.co.uk/index.html)
* [Stanford CS248: Interactive Computer Graphics](http://graphics.stanford.edu/courses/cs248-18-spring/)
* [ScratchaPixel](https://www.scratchapixel.com/index.php?redirect)

### 1.5 Image Based Lighting
* [Hammersley Points on the Hemisphere by Holger Dammertz](http://holger.dammertz.org/stuff/notes_HammersleyOnHemisphere.html)
* [Localized - IBL Implementation by Chosker](https://forums.unrealengine.com/development-discussion/rendering/1493669-localized-ibl-implementation)
* [Image Based Lighting GPU GEMS by Kevin Bjorke](http://developer.download.nvidia.com/books/HTML/gpugems/gpugems_ch19.html)
* [Mathematical Foundations of Monte Carlo Methods](https://www.scratchapixel.com/lessons/mathematics-physics-for-computer-graphics/monte-carlo-methods-mathematical-foundations)

### 1.6 Physically Based Rendering
* [Introduction to "Physically Based Shading in Theory and Practice" by Naty Hoffman](https://www.youtube.com/watch?v=j-A0mwsJRmk&t=1s)
* [Moving Frostbite to PBR 3.0 by Sebastien Lagarde](https://seblagarde.files.wordpress.com/2015/07/course_notes_moving_frostbite_to_pbr_v32.pdf) 
* [Real Shading in Unreal engine 4 by Brian Karis](https://blog.selfshadow.com/publications/s2013-shading-course/karis/s2013_pbs_epic_notes_v2.pdf)
* [Physically Based Rendering: From Theory to implementation by Matt Pharr, Wenzel Jakob and Greg Humphreys.](http://www.pbr-book.org/) So good it literally won an oscar!




### 1.7 Shadow Mapping
* [Soft Shadow Mapping by Florian Boesch](http://codeflow.org/entries/2013/feb/15/soft-shadow-mapping/)
* [Contact-hardening Soft Shadows Made Fast by Wojciech Sterna](https://www.gamedev.net/articles/programming/graphics/contact-hardening-soft-shadows-made-fast-r4906/)
* [Deferred Rendering Shadow Mapping by codinglabs](http://www.codinglabs.net/tutorial_opengl_deferred_rendering_shadow_mapping.aspx)
* [Using texture Atlases by David Rosen](http://blog.wolfire.com/2010/03/Using-texture-atlases)
* [What is the best way to handle multiple point lights and shadow maps reddit thread](https://www.reddit.com/r/opengl/comments/7yl8qu/what_is_the_best_way_to_handle_multiple_point/)
* [D3D11 sample app that demonstrates several techniques for rendering real-time shadow maps by MJP](https://github.com/TheRealMJP/Shadows)
* [The Witness Graphics Tech: Shadow Maps by Jonathan Blow](http://the-witness.net/news/2010/04/graphics-tech-shadow-maps-part-2-save-25-texture-memory-and-possibly-much-more/)
* [Improved shadows using dithering and temporal supersampling by Alexandre Pestana](http://www.alexandre-pestana.com/shadows-using-dithering-and-temporal-supersampling/)


### 1.8 Normal Mapping
* [Frame analysis of the sponza model, helped me see if my normals were generated correctly](https://blogs.igalia.com/itoral/2018/04/17/frame-analysis-of-a-rendering-of-the-sponza-model/)
* [Normal Map online generation](http://cpetry.github.io/NormalMap-Online/)
* [Normal mapping techniques for hte mathematically uninclined by Robert Basler](https://www.gamasutra.com/blogs/RobertBasler/20131122/205462/Three_Normal_Mapping_Techniques_Explained_For_the_Mathematically_Uninclined.php?print=1)
* [A reference picture of normal mapping for sponza](http://p-engine.blogspot.com/2012/03/quick-word-on-normal-mapping.html)

### 1.9 ZBuffer
* [Position from depth by MJP](https://mynameismjp.wordpress.com/2010/09/05/position-from-depth-3/)
* [Useful bug fixing thread in Opengl discussion boards](https://www.opengl.org/discussion_boards/showthread.php/200011-Cannot-read-from-depth-buffer-in-FS)
* [Attack of the Depth buffer by MJP](https://mynameismjp.wordpress.com/2010/03/22/attack-of-the-depth-buffer/)
* [Thread that fixed the most maddening bug ever.](https://stackoverflow.com/questions/46914862/z-fighting-after-depth-prepass-on-gtx-980)

### 1.10 High Dynamic Range (HDR)
* [Uncharted 2: HDR Lighting by John Hable](https://www.slideshare.net/ozlael/hable-john-uncharted2-hdr-lighting)
* [Does HDR rendering have any benefits if bloom won't be applied? answer by Nathan Reed](https://gamedev.stackexchange.com/questions/62836/does-hdr-rendering-have-any-benefits-if-bloom-wont-be-applied)
* [OpenGL, srgb and gamma correction by derhass](https://stackoverflow.com/questions/46113577/does-opengl-framebuffer-blitting-take-into-account-gamma-correction-when-enabled)
* [Color banding issues- Reddit thread](https://www.reddit.com/r/gamedev/comments/3b9oau/color_banding_question/)

### 1.11 Screen Space Ambient Occlusion
* [SSAO tutorial by John Chapman](http://john-chapman-graphics.blogspot.com/2013/01/ssao-tutorial.html)
* [Compact Normal Storage by Aras Pranckevičius](https://aras-p.info/texts/CompactNormalStorage.html)
* [Applying SSAO to screens](https://electronicmeteor.wordpress.com/2011/12/26/applying-ssao-to-scenes/)
* [SSAO by Íñigo Quilez](https://iquilezles.org/www/articles/ssao/ssao.htm)
* [Blending vs Texture Sampling by EnoughTea](https://gamedev.stackexchange.com/questions/97464/blending-vs-texture-sampling)
* [How is screen space ambient occlusion implemented by Nathan Reed](https://computergraphics.stackexchange.com/questions/376/how-is-screen-space-ambient-occlusion-implemented)
* [A simple and Practical approach to SSAO by Jose Maria Mendez](https://www.gamedev.net/articles/programming/graphics/a-simple-and-practical-approach-to-ssao-r2753)

### 1.12 Screen Space Reflections
* [Screen Space Reflections by ?(let me know!)](http://www.cse.chalmers.se/edu/course/TDA361/Advanced%20Computer%20Graphics/Screen-space%20reflections.pdf)
* [Stochastic Screen-space Reflections by Tomasz Stachowiak](https://www.ea.com/frostbite/news/stochastic-screen-space-reflections)
* [The future of screenspace reflections by Bart Wronski](https://bartwronski.com/2014/01/25/the-future-of-screenspace-reflections/)

### 1.13 Screen Space Pixel Shaders
* [Shadertoy](https://www.shadertoy.com/)
* [The book of Shaders by Patricio Gonzalez Vivo](https://thebookofshaders.com/)
* [shaderific](http://www.shaderific.com/)

### 1.14 Global Illumination
* [Global Illumination and Path Tracing by scratchapixel](https://www.scratchapixel.com/lessons/3d-basic-rendering/global-illumination-path-tracing/introduction-global-illumination-path-tracing)
* [Modern Foundations of Light Transport Simulation
by Christian Lessig](http://isgwww.cs.uni-magdeburg.de/graphics/projects/dissertation/)
* [Global illumination using photon ray splatting](http://people.mpi-inf.mpg.de/alumni/d4/2016/rherzog/Papers/herzog07report.pdf)
* [Interactive Indirect Illumination Using Voxel Cone Tracing by Cyril Crassin Et al.](https://research.nvidia.com/sites/default/files/pubs/2011-09_Interactive-Indirect-Illumination/GIVoxels-pg2011-authors.pdf)
* [SG SERIES PART 1: A BRIEF (AND INCOMPLETE) HISTORY OF BAKED LIGHTING REPRESENTATIONS by MJP](https://mynameismjp.wordpress.com/2016/10/09/sg-series-part-1-a-brief-and-incomplete-history-of-baked-lighting-representations/)
* [Real-Time Global Illumination using Precomputed Light Field Probes by McGuire Et al.](http://casual-effects.com/research/McGuire2017LightField/McGuire2017LightField.pdf)


#  2.0 GPU Programming and Parallel Computer Architectures
### 2.1 Understanding Parallelism
* [Parallel Computer Architecture and Programming by Prof. Kayvon Fatahalian](http://15418.courses.cs.cmu.edu/tsinghua2017/)
* [Intro to Parallel Programming](https://www.youtube.com/watch?v=F620ommtjqk&index=2&list=PLGvfHSgImk4aweyWlhBXNF6XISY3um82_&t=0s)
* [Scientific Computation by Prof. Will French](https://sc3260s17.github.io/)

### 2.2 Compute Shaders
* [Render Hell – Book II by Simon](https://simonschreibt.de/gat/renderhell-book2/)
* [Compute Shaders: Optimize your engine using compute / Lou Kramer, AMD ](https://www.youtube.com/watch?time_continue=2&v=0DLOJPSxJEg)
* [Optimizing GPU occupancy and resource usage with large thread groups by Sebastian Aaltonen](https://gpuopen.com/optimizing-gpu-occupancy-resource-usage-large-thread-groups/)
* [Compute shaders by Christian Hafner](https://www.cg.tuwien.ac.at/courses/Realtime/repetitorium/VU.WS.2014/rtr_rep_2014_ComputeShader.pdf)
* [Introduction to Compute Shaders by Anteru](https://anteru.net/blog/2018/intro-to-compute-shaders/index.html)
* [It's More Fun to Compute
An Introduction to Compute Shaders by Anton Gerdelan](http://antongerdelan.net/opengl/compute.html)
* [How to teach and use Compute shaders by Mike Bailey](https://www.khronos.org/assets/uploads/developers/library/2014-siggraph-bof/KITE-BOF_Aug14.pdf)
* [DirectCompute
Optimizations and Best Practices by Eric Young](http://on-demand.gputechconf.com/gtc/2010/presentations/S12312-DirectCompute-Pre-Conference-Tutorial.pdf)
* [GPU Performance Analysis and Optimization by Paulius Micikevicius](http://on-demand.gputechconf.com/gtc/2012/presentations/S0514-GTC2012-GPU-Performance-Analysis.pdf)
* [Scalarization and wave intrinsics by Kostas Anagnostou](https://twitter.com/KostasAAA/status/1063075770761916416)

### 2.3 GPU architecture
* [Life of a triangle](https://developer.nvidia.com/content/life-triangle-nvidias-logical-pipeline)
* [Nvidia Turing CPU architecture](https://www.nvidia.com/content/dam/en-zz/Solutions/design-visualization/technologies/turing-architecture/NVIDIA-Turing-Architecture-Whitepaper.pdf_)
* [A trip through the Graphics Pipeline 2011 - Fabian Giesen](https://fgiesen.wordpress.com/2011/07/09/a-trip-through-the-graphics-pipeline-2011-index/)
* [OpenGL Rendering Pipeline -  Song Ho Ahn ](http://www.songho.ca/opengl/gl_pipeline.html)


### 2.4 Shader Debugging
* [**Renderdoc** by Baldur Karlsson](https://github.com/baldurk/renderdoc) If I ever win an Oscar Renderdoc gets thanked first.
* [Shader Playground by Tim jones](http://shader-playground.timjones.io/)
* [Code XL by amd](https://gpuopen.com/compute-product/codexl/)

#  3.0 Software Development
### 3.1 SDL2
* [OpenGL using SDL2 by Olevegard](http://headerphile.com/sdl2/opengl-part-1-sdl-opengl-awesome/)
* [Multiple Keypressese in SDL2](https://stackoverflow.com/questions/1252976/how-to-handle-multiple-keypresses-at-once-with-sdl)
* [Key Repeat delay fix](https://stackoverflow.com/questions/21311824/sdl2-key-repeat-delay)
* [Creating an OpenGL 4.5 context using SDL2 and Glad by BCMPINC](https://bcmpinc.wordpress.com/2015/08/18/creating-an-opengl-4-5-context-using-sdl2-and-glad/)

### 3.2 Data Oriented Design
* [CppCon 2014:"Data-Oriented Design and C++" -  Mike Acton](https://youtu.be/rX0ItVEVjHc)
* [How I doubled the speed of my game by giving up on c++ - Chris Parsons](http://chrismdp.com/2015/04/how-i-doubled-the-speed-of-my-game-by-giving-up-on-c-plus-plus/)
* [code::dive conference 2014 - Scott Meyers: Cpu Caches and Why You Care](https://www.youtube.com/watch?v=WDIkqP4JbkE)
* [Data-Oriented Design (Or Why You Might Be Shooting Yourself in The Foot With OOP) by Noel llopis](http://gamesfromwithin.com/data-oriented-design)


# 4.0 OpenGL
### 4.1 Learning resources
* [Starting with OpenGL 4.5 by BCMPINC](https://bcmpinc.wordpress.com/2015/08/15/starting-with-opengl-4-5/)
* [OpenGL Renderer Design by Nicolas Guillemot](https://nlguillemot.wordpress.com/2016/11/18/opengl-renderer-design/)
* [Learn OpenGL by Joey de Vries](https://learnopengl.com/Introduction)
* [OpenGL tutorials](http://www.opengl-tutorial.org/)
* [Modern OpenGL Tutorials](http://ogldev.atspace.co.uk/index.html)
* [OpenGL Shading Language Specification](https://www.khronos.org/registry/OpenGL/specs/gl/GLSLangSpec.4.50.pdf)
* [Handmade Hero by Casey Muratori](https://handmadehero.org/)

### 4.2 OpenGL talks
* [Beyond Porting: how modern OpenGL can Radically Reduce Driver Overhead](http://media.steampowered.com/apps/steamdevdays/slides/beyondporting.pdf)
* [Beyond Porting (video version) by Cass Everitt & John McDonald ](https://www.youtube.com/watch?v=-bCeNzgiJ8I)
* [Moving Your Games to OpenGL by Rich Geldreich, Dan Ginsburg, Peter Lohrmann, Jason Mitchell](https://www.youtube.com/watch?v=45O7WTc6k2Y)

### 4.3 Specific OpenGL quirks/issues I've run into
* [Common OpenGL mistakes](https://www.khronos.org/opengl/wiki/Common_Mistakes)
* [Read & Draw buffer bugs](https://stackoverflow.com/questions/17691702/does-glblitframebuffer-copy-all-color-attachments-if-gl-color-buffer-bit-mask-is)
* [Blending vs texture Sampling](https://gamedev.stackexchange.com/questions/97464/blending-vs-texture-sampling)
* [OpenGL texture orientation when cubemapping]( https://stackoverflow.com/questions/33769539/what-is-the-reason-for-opengl-rotated-textures-when-cube-mapping)
* [When should you use sampler2DShadow and shadow2D](https://stackoverflow.com/questions/22419682/glsl-sampler2dshadow-and-shadow2d-clarification)
* [When to call glEnable Framebuffer SRGB?](https://stackoverflow.com/questions/11386199/when-to-call-glenablegl-framebuffer-srgb)







