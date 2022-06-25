To use OpenGL, install [MoltenVK](https://vulkan.lunarg.com/sdk/home#mac) and [Mesa 22.1.2+](https://docs.mesa3d.org/install.html), then use Gallium Zink for LWJGL. You have to build Mesa yourself.

Add JVM args `-Dorg.lwjgl.opengl.libname=.../build/mesa/lib/libGL.1.dylib`.  
Add environment variables `GALLIUM_DRIVER=zink`, `MESA_LOADER_DRIVER_OVERRIDE=zink`.  
Expected function calls: App -> Mesa -> Mesa Pipe -> Mesa Zink -> MoltenVK -> Apple Metal