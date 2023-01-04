## Introduction

This library is based on YAMLs files to generate a CustomInventory.
Here's explained how to create them and use them.

## Pre-requisites

You need to declare the Inventories subFolder in your ```onEnable()``` method using ```new InvData()```:

```java 
new InvData("subfolderName", new String[]{"inventoryOne", "inventoryTwo"..}, plugin).load();
```

## Creating a new Inventory
Example of a simple inventory:

```YAML
title: <blue>Gotta test 'em all! # Title of the inventory, colorable using Kyori's MiniMessage Tags.
size: 27 # Size of the inventory, must be 27 or 54.
filler: BLACK_STAINED_GLASS_PANE # Filler item of the inventory, can be any material. Delete this line if you don't want a filler item.
items:
  0:                                                      # Slot of the item.
    material: PAPER                                       # Material of the item.
    customModelData: 10000                                # CustomModelData of the item, can be any number. (Optional)
    displayName: "<blue>MikesLab Industries"              # Display name of the item
    action: PRINT                                         # Action, should be also declared inside the inventory's event class. (Optional)
    lore:                                                 # Lore of the item. (Optional)
      - "<gray>Click to test the plugin!"
  #Example using CustomHeads:
  1:
   material: PLAYER_HEAD  
   texture: YOUR_TEXTURE_VALUE                            # Texture value of the head, can be found on https://minecraft-heads.com/custom-heads
   displayName: "<blue>MikesLab Industries"
   amount: 2                                              # Amount of the item. (Optional)
```   
    
 