---
uid: relationships-and-hierarchy
---
## Relationships & hierarchy

### Parent case logic

Cases in **Agile PM** can be structured in hierarchical relationships, allowing teams to break down complex work into smaller, interrelated tasks.

A relationship is established when a Case is linked to a parent Case via the **Parent** field.

The **Parent** dropdown lists only those Cases whose **Category is explicitly allowed** to act as a parent to the **Category of the current Case**, based on the configured category relationship rules.\
These rules are defined at the Case Category level to enforce logical and consistent structures.
*For configuration details, see Case Categories –> Main settings –> Allowed parent categories*.

 ![Parent Field](pictures/case-parent.png)


When a parent Case is selected, the following project-related fields are automatically populated with the corresponding values from the parent Case *(if still empty in the current Case)*:\
**Project, Project Area, and Project Milestone.**\
This ensures consistency across sub-cases, reduces manual input, and streamlines the subcase creation process.

> [!Note]
> If the selected Case Category is configured with the **Requires Parent** option, the system enforces a validation rule that ensures the **Parent** field is populated before the Case can be saved.  
> *For configuration details, see Case Categories –> Advanced settings –> Requires parent setting.*


### Case Hierarchy panel

The **Case Hierarchy** panel displays related Cases as a tree based on their **Parent** links. The tree starts with the top-level Case. The panel is available from the side menu of both the Case navigator and the Case form.

The combined icon next to each Case shows its category and current system state without requiring you to select the Case. The main icon represents the category, and the smaller colored badge represents the system state. If no category icon is configured, a generic icon is displayed. Selecting a Case shows additional details, such as its assignee, milestone, and priority.

**Show closed cases** is enabled by default in the panel menu. When this option is off, the panel hides each closed Case and its entire branch, including any subcases that are not closed.

 ![Hierarchy Panel](pictures/case-hierarchy2.png)


