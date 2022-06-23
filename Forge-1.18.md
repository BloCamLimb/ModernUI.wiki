The Minecraft Forge extension is released simultaneously with Modern UI core. The extension adds the compatibility layer and the extension layer to coordinate Modern UI with Minecraft. This chapter introduces ways to use the extended API for Minecraft mod development.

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