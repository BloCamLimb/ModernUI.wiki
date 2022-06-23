The Minecraft Forge extension is released simultaneously with Modern UI core. The extension adds the compatibility layer and the extension layer to coordinate Modern UI with Minecraft. This chapter introduces ways to use the extended API for Minecraft mod development.

# Threading
You need to know three important threads, which are different threads in Minecraft extension.
## Main Thread
Main thread, also the JVM main thread, is the thread calls main function. The thread is used for handling events from the operating system. For example, mouse events, window resizing events, clipboard accessing. This thread contains an event loop that can poll the operating system events and is used as the main event loop of the application. It's provided by GLFW and cannot be shared with AWT, etc.
## Render Thread
Because Minecraft uses OpenGL, usually only one thread can make the final API calls. Most of the functions of the underlying 3D graphics API will be called on this thread in a specific order. Render thread, which has the 3D graphics context shared between windows. In Minecraft, render thread is the same thread as main thread. Modern UI also uses this thread for final rendering.
## UI Thread
The UI thread is used for handling UI events and recording drawing contents for the UI on application side, there will no graphics context on this thread. All input events from the window for UI should be posted to this thread. UI thread can be main thread or render thread. In Minecraft, UI thread is a separated thread managed by UIManager. Your UI operations, such as click events, will be called on this thread. You cannot directly operate Minecraft game objects, such as entities, blocks, containers, and items.
## Thread Scheduling
In the UI component of Modern UI, you cannot use any rendering methods provided by Minecraft, such as `Screen.fill`, `Screen.blit`, `Font.draw` or `ItemRenderer.renderAndDecorateItem`. You can only use Modern UI's own rendering engine, `Canvas`. To post a task to main thread, use `Minecraft.getInstance().tell` or `execute`, to post a task to UI thread, use `MuiForgeApi.postToUiThread`.

# Interaction Models
Interaction models can be broadly divided into two categories, local and client/server.
## Local
The local model means that the UI is initiated on the client without notifying the server. Such a model can be used for game settings, main menu.
## Client/server
The client/server model means that the UI is initiated on the server, and then notifies the client. Such a model involves the communication between client and server, a container menu is used as the communication medium. It can be used for server management, container items interaction, crafting items.

# Create a Menu Screen

## Register your MenuType
See [ForgeDoc](https://mcforge.readthedocs.io/en/1.18.x/concepts/registries/)  
Example:
```
@Mod.EventBusSubscriber(modid = "my_modid", bus = Mod.EventBusSubscriber.Bus.MOD)
public class Registration {
    @SubscribeEvent
    public static void registerMenus(@Nonnull RegistryEvent.Register<MenuType<?>> event) {
        event.getRegistry().register(IForgeMenuType.create(IContainerFactory).setRegistryName("my_menu"));
    }
}
```
Reference to the registry entry:
```
@ObjectHolder("my_modid:my_menu")
public static MenuType<?> MY_MENU;
```

## Open the Menu
Server side:  
Replace your `NetworkHooks.openGui` with `MuiForgeApi.openMenu`

Client side:  
Subscribe `OpenMenuEvent` on your mod event bus

See javadoc for details