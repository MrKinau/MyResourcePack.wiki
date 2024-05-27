# What exactly is this?
This is a Minecraft Fabric mod, which can be used to give you full control over server resource packs. It allows you to ignore, re-order or just partially apply server packs, giving you full control, which parts of the pack you want to use.

# Features

## Feature 1: Completely ignore a server pack
When joining a server which requires a resource pack, you can simply ignore this requirement by pressing the `Ignore` button in the resource pack prompt. This propt will only be shown, if the server resource pack settings in the server entry are set to `Prompt` or `Disabled`.
<details>
  <summary>Screenshot of the Prompt</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/08bced60-1db1-40dc-90cf-752d580a6b4e" alt="Screenshot of the Prompt">
</details>
<details>
  <summary>Screenshot of the Server Entry</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/fd02da9f-71de-4246-b627-27388d062c54" alt="Screenshot of the Server Entry">
</details>

## Feature 2: Re-Order Server Resource Packs
After at least one server resource pack is loaded, you normally can't change the order. With the mod installed, you can. The restriction of moving down a server resource pack is removed, which can be useful for testing with a local pack.

> [!NOTE]
> The order will be saved: Everytime you receive this server pack, it will be loaded in the same order.

<details>
  <summary>A server pack moved all the way down</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/af1e5363-930c-49a1-aa3d-35641a455f42" alt="A server pack moved all the way down">
</details>

## Feature 3: Prevent Overriding Vanilla Resources
Resource packs can add new resources (using Custom Model Data, sounds.json, …) or replace vanilla resources (changing the dirt block texture, changing the damage sound). With the mod installed you can choose to only apply the resources of a server pack, which do not override vanilla resources. To do so:

Either: Join a server with the server resource pack setting set to `Prompt` or `Disabled` and untick the checkbox `Allow the server pack to override client resources`

<details>
  <summary>Using the server resource pack prompt</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/00e0c24d-94ff-41a6-aebb-042cbbe6e91a" alt="Using the server resource pack prompt">
</details>

Or: While connected to a server with a server resource pack, open your resource pack selection (`Options` » `Resource Packs…`) and toggle the `My Resource Pack` toggle beneath the `Done` Button and click the `Done` button. 

<details>
  <summary>Using the Resource Pack Selection</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/168932f6-7575-49ce-93ba-823246f1d129" alt="Using the Resource Pack Selection">
</details>

> [!NOTE]
> The setting will be saved for this server pack, untoggle the toggle to reset it.

> [!NOTE]
> The default settings are a trade-off between usability and actually not overriding vanilla resources. If a server wants to add a custom item with a new texture this should be possible, although an item model needs to be adjusted to add the custom model data predicate. This is just an example, which applies for all other aspects of resourcepacks. Basically it still allows the server pack to override models, shaders and blockstates with some [exceptions](https://github.com/MrKinau/MyResourcePack/blob/1.20.5/src/main/java/dev/kinau/myresourcepack/utils/ResourceBlockingUtils.java#L84-L111).

## Feature 4: Manually Choose which resources should be overridden

> [!WARNING]
> Manually choosing which resources should be applied from a resource pack may cause the resource pack to fail validation and therefore not be able to load at all (e.g. only applying some shaders, which depend on eachother).

To further tweak, which resources from a server pack should be used, you can enter the manual resource editing screen to choose for each file separately if you want it applied or not. The contents of the resource pack are listed in a treeview with a checkbox beneath each file and directory to switch between the overriding modes. The following overriding modes are available:
1. `Allow override`/`Allow Addition` – This mode allows the resource / resource directory to override vanilla resources (or for additional resources: to be added)
2. `Block Override`/`Block Addition` – This mode prevents the resource / resource directory to override vanilla resources (or for additional resources: blocks the resource as if it was not present in the pack)
3. `Merge Files` – Once activated it merges the server pack JSON with the vanilla resource JSON, conflicts will be resolved by priotizing the vanilla JSON. (Example: A server pack adds new translation strings and replaces some translation strings (in the lang directory), when the merge mode is enabled for this language file it will only keep the added translations, while the replaced ones will be discarded). This mode is only available for JSON files, which would override a vanilla JSON file.

<details>
  <summary>Resource selection screen</summary>
  <img src="https://github.com/MrKinau/MyResourcePack/assets/13185260/e495e0b9-b2c6-4ae9-bf81-7b8de428f39a" alt="Resource selection screen">
</details>

# Bugfix: Unnecessary Resource Reload
Additionally this mod fixes a bug, which causes the game resources to reload when exiting the resource pack selection screen, without changing anything.