# Work Management

## Notable features

## Other features

### 1. New rule for tracking key Case field changes

Changes to a Case’s **Title**, **Project**, **Project Area**, **Project Milestone**, and **Priority** are now automatically recorded in the **Developments** panel, making important updates easier to trace without using **Change History**.

For more information, see [R101753 - Case: Case Development Info On Key Field Changes](https://docs.erp.net/model/business-rules/R101753.html).

### 2. Tracking users who move Cases between system states

Cases now keep track of the user who moved them to each system state in their lifecycle.

Separate read-only fields record the user who changed the Case System State to BACKLOG, CONSIDER, READY, IN PROGRESS, WAITING, RESOLVED, and CLOSED.

Whenever the System State changes, the corresponding field is automatically updated with the current user. These values are maintained by the system and cannot be manually set, changed, or cleared.

This provides direct visibility into who moved a Case to each state and improves traceability throughout its lifecycle.

For more information, see [R101788 - Case: Set State Change User](https://docs.erp.net/model/business-rules/R101788.html)

### 3. Managing project stakeholders in Agile PM

Agile PM now lets teams record who is involved in a project and what role they play. In a project’s **Stakeholders** panel, teams can assign reusable roles to people and organizations for the whole project or for a specific project area.

Teams can record each stakeholder’s interest, influence, and attitude to decide who to involve in decisions and who to keep informed. Involving the right people early helps teams spot differences in expectations before they lead to rework.

For more information, see [Project stakeholders](../../../modules/work-management/agile/configuration-and-structure/project-definitions/projects.md#project-stakeholders) and [Stakeholder Roles](../../../modules/work-management/agile/configuration-and-structure/project-definitions/stakeholder-roles.md).

### 4. Project start and end dates

Projects now have three optional fields: **Start Date**, **Target End Date**, and **Actual End Date**. Project managers can compare target and actual end dates to see which projects finished on time and use that information to plan future projects.

For more information, see [Projects](../../../modules/work-management/agile/configuration-and-structure/project-definitions/projects.md).

### 5. Activity types and billable time in Agile PM

Teams can now define their own **Activity Types** to describe the work they do. When logging time against a Case, users can select one of the configured types and indicate whether the entry is **Billable**.

This helps project managers see how time is spent across different kinds of work and distinguish billable from non-billable hours when reviewing time for client invoicing.

For more information, see [Time tracking](../../../modules/work-management/agile/advanced-features/time-tracking.md) and [Activity Types](../../../modules/work-management/agile/configuration-and-structure/project-definitions/activity-types.md).

### 6. Easier navigation in case hierarchies

During project reviews, teams can now scan the **Case Hierarchy** panel to see what kind of Case each item is and where it stands, without opening Cases one by one. The icon next to each Case combines its category icon with a colored badge for its current system state.

The category icon is selected in the **Case Category** definition, where the **Icon** dropdown previews the available icons. On the **Case** form, colored icons also appear next to the visible system state labels in the status bar, making the workflow stages easier to distinguish.

The **Show closed cases** option in the **Case Hierarchy** panel menu makes large hierarchies easier to scan. Turning it off hides closed Cases and their entire branches.

For more information, see [Case Hierarchy panel](../../../modules/work-management/agile/cases/relationships-and-hierarchy.md#case-hierarchy-panel), [Category details](../../../modules/work-management/agile/configuration-and-structure/main-setup/case-categories.md#category-details), and [System States](../../../modules/work-management/agile/cases/workflow-states.md#system-states).
