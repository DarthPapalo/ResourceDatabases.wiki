# Welcome to the Resource Databases documentation!

> [!NOTE]
> The documentation is a work in progress. Currently, the plugin is very simple and straightforward, the documentation aims to help understand all the features and how they can be useful in your development with the Godot Engine.

## Introduction 📝
### 1. Why should you use the plugin? 🤔
The ***Resource Databases*** plugin for Godot Engine enables developers to handle static data in their projects using the resources system. *Resources* are data containers that can handle all types supported by Godot, that's why they are the preferred option to handle static data in Godot projects.

> [!TIP]
> Check the official Godot [documentation page](https://docs.godotengine.org/en/stable/tutorials/scripting/resources.html#creating-your-own-resources) about resources to learn more about them, and why you should use them to handle your data.

The current problem with Godot is that is ***hard*** to manage lots of resources. It's currently possible to edit multiple resources at the same time in a spreadsheet manner using [plugins](https://godotengine.org/asset-library/asset/1479) (Credits to @don-tnowe), but, what about accessing them at runtime?

Godot expects resources to be accessed from file paths or UIDs, things that during the development of projects *can change a lot*. Users who rely on resources to manage the data of their projects often create a class (usually an autoload) in charge of loading this data from files and loading it at the beginning of the execution. This autoload usually provides methods to obtain the resources from a dictionary populated at the beginning of the game. While this method works, it often relies on hardcoding resource paths or using undocumented behaviour to access the resources during runtime, this plugin aims to make the use of resources a much more enjoyable experience and provide developers tools to organize and manage all of their data in one place.

> [!NOTE]
> The development of this plugin is focused on making it as integrated as possible with Godot. The plugin embraces the use of resources as data containers as this is the preferred way of managing data inside the engine.

### 2. How does the plugin manage resources? 📦
The plugin introduces a new resource, the ***Database*** (This class is well documented inside the engine, you can look for it inside the help search). The database resources are edited inside the editor that the plugin adds at the top of the editor interface:

![image](https://github.com/user-attachments/assets/de466d66-c925-45eb-8904-eaa902983cc5)

Each database can have multiple **collections**, and in each collection, we can have several entries that represent the resources that hold the data. The database class has useful methods to access the entries from the different collections of the database and for loading the resources at runtime.

### 3. How can I organize my data? 🗂
In each database you can have several collections, for example, you can have an "items" collection. Inside each collection, you can also have categories, that will help you organize your collections further.

Categories work like tags, later you can filter entries that have a tag, exclude another one, etc...

![image](https://github.com/user-attachments/assets/6baf1a15-1bb1-447c-9d53-2a6224a6ccb3)