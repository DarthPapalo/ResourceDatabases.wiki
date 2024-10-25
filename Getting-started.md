> [!NOTE]
> This page will teach you how to use the plugin and how to implement it in your development with Godot Engine.

# Creating a new database 💾
When you first enable the plugin, you will see the start screen. Start by creating a ***new database***:

<img src="https://github.com/user-attachments/assets/2a54a804-af3d-481b-89b8-c1220ade9ce4" width="800">

Here you can see the interface of a loaded database:

<img src="https://github.com/user-attachments/assets/84207f98-a76f-4a3b-bd58-ccf0c2a0859e" width="800">

1. **Top bar**: Holds the button of database options (left), and the path of the current loaded database (right), if one is loaded. If there are unsaved changes the path will be in italic and prefixed with a "*".

2. **Collections list**: Displays the list of the collections present in the database. You can create a new one by introducing a valid name in the text box above and by clicking the add button.

3. **Entries view**: Displays entries inside the selected collection. It's the most important part of the editor and will be explained in more depth later.

4. **Filters**: This panel contains different methods to filter which entries displayed. It will be explained later with examples of how easy is to manage lots of resources with filters.

***

Now you can create a ***new collection***:

<img src="https://github.com/user-attachments/assets/9a84d1f2-625c-4c98-8910-789a4b10c4da" width="800">


# Managing a collection 📄
The collections view is the ***most important*** part of the editor. It displays all the *entries* (resources) of the selected collection within the loaded database.

This is how the interface looks like:

<img src="https://github.com/user-attachments/assets/73c1cc74-7767-4f6a-8fbf-321d874fe847" width="800">

1. **Collection name**: The name of the displayed collection.

2. **Integer IDs**: The Integer IDs of each entry are displayed here.

3. **String IDs**: The String IDs of each entry are displayed here.

4. **Resource locators**: The string used to locate each resource, it can either be its *file path* or a *resource UID* if its available.

5. **Entry options**: Different options to manage each entry.

6. **Search and view page**: Use the text box to search for specific String IDs. You can use the arrows below to travel through all the entries.

7. **Collection options button**: You can access the collection settings and categories from here.

8. **Selection options button**: Different options to select and do stuff with the selected entries.

9. **Filters button**: Check it to activate the entry filters, they will be explained later in this guide.

## Adding new resources
You can simply drag and drop resources or entire folders into the collection view.

<img src="https://github.com/user-attachments/assets/7d2e923d-bb5d-4e8d-8648-5a70a0a4ba6a" width="800">

> [!TIP]
> You can go into **Settings** > **Resource databases** > ***Recursive folder search*** to enable adding all reasources from a directory and its subfolders.

***

Just like that you have created a new database and added your resources inside. You can save your database using the button in the top bar.