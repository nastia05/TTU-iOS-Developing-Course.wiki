## Projects application

Current demo application displays a list of projects and has an ability to create a new project. But each project doesn't have any associated task.

Your task is to create a similar application but with the corresponding functionality:
- it should display a list of all tasks divided into sections based on projects. Section's header title is a Project name.
Important: in order to implement this you have to implement the appropriate NSFetchedResultsControllerDelegate methods, so take a look at them.

- a user should be able to add a new Project or a new Task to the project. You can create any reasonable UI for this (one of the options for this is described at the end of this page)

**Important**: Create a new empty project and **add a model by yourself**. You can create a similar to a demo model if you want to, but you have to make it from scratch so that you learn how to add entities, attributes and relationships. (Hint: to create a core data model file press **cmd+N** and choose a **Data Model** in Core Data section).


HOW TO ADD NEW PROJECT/TASK:

1. Add a "+" uibarbuttonitem in the navigation bar (this is implemented in Lecture 11 demo app)
2. On press on "+" button show UIAlertController of style "sheet" with two options - "Task" and "Project".
3. On clicking "Project" show a new view controller which creates a new Project (this is implemented in Lecture 11 demo app).
4. On clicking "Task" show a new view controller. To add an ability to choose a project there you can show a UIPickerView or a table view. In order to show all available Projects in picker or table view you have to fetch them first from the Core Data (you can just fetch them and save as an array OR you can use NSFetchedResultController to fetch them here as well).

Image that describes step 4: [image](https://github.com/nastia05/TTU-iOS-Developing-Course/blob/master/Lecture%2011/IMG_0587.jpg)
