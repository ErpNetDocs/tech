---
uid: projects
---

## Projects

A **Project** in **Agile PM** represents a business initiative with a defined goal – such as delivering a product, providing a service, or executing an internal improvement.  
Projects can be client-facing or internal, and they structure the work, timeline, people, and deliverables related to the initiative.

A Project can only be created if [Project Types](../main-setup/project-types.md) have already been defined.  
Each Project belongs to exactly one Project Type.

> [!Note]
> The layout of the Project form may vary depending on the selected Project Type.  
> This allows each Project to display only the fields and panels relevant to its type.  
>  
*For examples of real-world Projects and their types, see [Project Types](../main-setup/project-types.md).

![Projects](pictures/projects.png)


### Responsibility and collaboration settings

Each Project must have a designated **Owner** — the person responsible for its execution and coordination.

**Configuration path:** *Project definition → Basic panel → Owner field*  
*Display panel name:* `Basic`<br>
*System panel name:* `Project`<br>
*Display field name:* `Owner`<br>
*System field name:* `Primary User`

![Project Basic](pictures/project-basic.png)

If the Project is initiated by or serves an external party, a **Customer** can also be specified.  
However, for internal initiatives, this field may remain empty.

Optionally, a **Social Group** may be assigned to the Project.  
This group represents the team or department involved in the discussions and decision-making related to the Project.

**Configuration path:**  
*Project definition → Advanced panel → Customer and Social Group fields*  
*Display panel name:* `Advanced`<br>
*System panel name:* `Project`

![Project Responsibility](pictures/project-responsibility.png)

### Association with Project Groups

Each Project can optionally be associated with a [Project Group](project-groups.md), which enables multiple related projects to share common configurations such as [Project Areas](project-areas.md) and [Project Milestones](project-milestones.md).  
This allows organizations to avoid duplication and manage shared structures more efficiently across related initiatives.  

**For example**:<br>
The **Marketing Projects** group may include projects such as **Website Redesign** and **Campaign Launch**, both benefiting from shared areas and milestones defined at the group level.  

**Configuration path:** *Project definition → Advanced panel → Project Group field*  
*Display panel name:* `Advanced`<br>
*System panel name:* `Project`<br>

![Project Group Association](pictures/group-association.png)

### Project dates

Use **Start Date** to record when the project begins and **Target End Date** to set the planned completion date. Use **Actual End Date** to record when the project actually ends.

All three dates are optional and are not shown in the default Project form layout.


### WIP (work-in-progress) Limits

WIP Limits are an optional tool that restricts the number of Cases that are allowed to remain in specific workflow states within a Project.  
They are designed to prevent:

- Overloading teams or individual employees  
- Cases remaining too long in the same state without progressing

WIP Limits promote balanced work distribution and support more efficient progress by encouraging smart resource allocation.

A separate WIP limit can be defined for each of the following System States:  
**CONSIDER**, **READY**, **IN PROGRESS**

If a limit is exceeded, the system will block transitions to the respective state until the number of Cases in that state within the Case’s Project is reduced.

**Configuration path:** *Project Definition → WIP Limits panel → Consider, Ready, and In Progress fields*  
*Display panel name:* `WIP Limits`<br>
*System panel name:* `Project`<br>

### Template projects

Some Projects can be used as templates for recurring work.

Template projects help teams standardize project initialization by allowing users to create a new project from a template or import Cases from a template project into an existing project.

> [!Note]
> For each Project Type, only one Project can be designated as a template by enabling the **Is Template** option.

**Configuration path:** *Project Definition → Basic panel → Template field*  
*Display panel name:* `Basic`<br>
*System panel name:* `Project`<br>
*Display field name:* `Is Template`<br>
*System field name:* `Template`

![Project Template](pictures/project-template.png)

### Project stakeholders

A Project can include people or organizations that have an interest in it, can influence it, or are affected by its outcome. They do not need to be part of the project team. Recording stakeholders helps the team decide whom to consult, involve in decisions, or keep informed.

In the Project's **Stakeholders** panel, select a person or organization in **Stakeholder Party** and assign a [Stakeholder Role](stakeholder-roles.md). The role describes how the stakeholder is involved.

- Leave **Project Area** blank if the stakeholder's role applies to the entire Project.
- Select a [Project Area](project-areas.md) if the role applies only to that part of the Project.

**Interest, influence, and attitude**

Interest and influence are assessed separately. A stakeholder may be strongly affected by the outcome but have little influence over project decisions.

- **Interest Level** describes how much the stakeholder cares about or is affected by the outcome.
- **Influence Level** describes how much the stakeholder can shape decisions, execution, or outcomes.

Both levels can be set to **Low**, **Medium**, or **High** and default to **Medium**.

**Attitude** describes the stakeholder's current position toward the Project, from **Highly Resistant** to **Highly Supportive**. It can be left blank if the attitude has not been assessed. **Neutral** indicates that it has been assessed and is neither resistant nor supportive.

Use **Notes** to record relevant context, such as a concern to follow up on. New stakeholder records are active by default. Clear **Is Active** when the stakeholder is no longer relevant to the Project.

**Example: Identifying stakeholders in an ERP implementation**

An organization is implementing an ERP system for its finance and warehouse operations. To identify stakeholders, the project team considers who makes decisions for the entire project, who represents each business area, and whose daily work will change.

- **Operations Director — Project Sponsor.** The director approves the budget and resolves decisions that affect both departments. Leave **Project Area** blank because the role applies to the entire project. The director has **High** interest in the rollout and **High** influence over project decisions.
- **Finance Manager — Business Owner.** The manager represents the Finance department and approves its requirements. Select **Finance** as the **Project Area**. The manager has **High** interest in the outcome and **High** influence over decisions in that area.
- **Warehouse Operator — Key User.** The operator tests the new picking workflow and provides feedback but does not approve process changes. Select **Warehouse** as the **Project Area**. The operator has **High** interest because the workflow affects their daily work, but **Low** influence over decisions. If the operator supports the change, set **Attitude** to **Supportive**.

Configuration path: Project definition → Stakeholders panel  
Display panel name: `Stakeholders`

![Project Stakeholders](pictures/stakeholders.png)
