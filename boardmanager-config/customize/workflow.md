# Board Manager automation overview

Use Board Manager automations to look up boards, cards and lanes, post timeline updates, and manage cards as work progresses. The tasks are available to be used in [Auto Tasks](/boardmanager-config/customize/auto-tasks), and in workflows for other Hornbill applications.

| Entity | Type |
| --- | --- |
| Board | [Board Actions](/boardmanager-config/customize/board-automation) |
| Lane | [Lane Actions](/boardmanager-config/customize/lane-automation) |
| Card | [Card Actions](/boardmanager-config/customize/card-automation) |

## Configuring Board automation

Add a **Hornbill Automation** node and configure it as follows.

| Option | Value |
| --- | --- |
| Application | Board Manager |
| Scope | Entity |
| Entity Name | Board, Card or Lane |
| Type | Board Actions, Card Actions or Lane Actions, depending on the entity |
| Task | Select the action you want the node to perform. |

To pass an output to another node, set the receiving input to **Variable** and use the variable picker to select the earlier node’s output. In a workflow with multiple stages, keep a lookup and the nodes that use its outputs in the same stage. For more about stage behavior, see [Workflow Designer](/esp-config/automation/workflow-designer).

## Built-in help

Open the **Hornbill Automation** node, select a task, then select the **Help** button (question mark) in the **Process** section. The dialog shows the selected task’s inputs and outputs, identifies mandatory parameters, and lists outcomes where they are documented.

![Hornbill Automation node help](/_books/boardmanager-config/customize/images/workflow-automation-help.png)

* The Board Manager Workflows are used to automate the creation, movement, and management of Boards, Lists and Cards.

* Board Manager tasks can be used in other Hornbill Applications through the Workflow Designer.
