## Introduction

LabUtil-Inventories is a library that allows you to create custom inventory interfaces with custom actions and events for each item, as well as translatable placeholders for display names and lores. LabUtil-Inventories also supports open and close events for the inventory as a whole
all thanks to a simple Config.YAML file!

## Getting Started

To get started with LabUtil-Inventories, you will need to select a res/SubFolder which contains the inventories YAML files.
To do that, use the following code inside your ```onEnable()``` method:

```java 
new InvData("subFolder", new String[]{"inventoryNameOne", "inventoryNameTwo"}, this).load();
```
<i>Inventory names have to be the same as the YAML file name.</i>

## Prerequisites

LabUtil-Inventories requires Java 16 or higher to run.
(Tested on Minecraft 1.19+)

## Installing

To use LabUtil-Inventories in your project, add the following dependency to your pom.xml file:

```XML
<repository>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repository>

<dependency>
  <groupId>com.github.MichealsLab</groupId>
  <artifactId>LabUtil-Inventories</artifactId>
  <version>RELEASE-VERSION</version>
</dependency>
```

You can also download the latest release from the [GitHub releases page](https://github.com/MichealsLab/LabUtil-Inventories/releases).

## Usage

Here is an example of how to use LabUtil-Inventories in your project:

```java 
// Register a listener class
EventsManager firstInventoryManager = ExecutorUtil.registerEvent(new EventClass(), "inventoryName", plugin);

// Generate an Inventory from a YAML file
Builder builder = new Builder("inventoryName", new Holder()); // Holder is the InventoryHolder
CustomInventory inventory = builder.build();

// Adding events to the custom inventory
firstInventoryManager.registerEvents("inventoryName", inventory);

// Open the inventory to a player
player.openInventory(inventory.getBukkitInventory());
```

To handle events, you can use the ```@OpenEvent```, ```@CloseEvent```, and ```@ClickEvent``` annotations in the inventory's declared event class:

```java 
@CloseEvent
public void onClose(InventoryCloseEvent event) {
//Do something
}

@OpenEvent
public void onOpen(InventoryOpenEvent event) {
//Do something
}

@ClickEvent(action = "EXAMPLE_ACTION")
public void onClick(InventoryClickEvent event) {
//Do something
}
```

## Contributing

We welcome contributions to LabUtil-Inventories! If you have an idea for a new feature or have found a bug, please open an issue on the [GitHub repository issues page](https://github.com/MichealsLab/LabUtil-Inventories/issues).
License


I hope this helps! Let me know if you have any questions or need further assistance.
YAML Config guide is <b>[here](https://github.com/MichealsLab/LabUtil-Inventories/wiki/Wiki---YAML-Config-Inventories)</b>!