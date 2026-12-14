# Board automation

Use **Board Actions** to look up boards and post timeline updates. In the **Hornbill Automation** node, set **Entity Name** to **Board** and **Type** to **Board Actions**.

The **Board** input in **Get Board Information** takes a board name. The task returns a **Board Id** that you can pass to other tasks that take a board ID as their **Board** input.

## Where to configure

Add a Board Automation node to your workflow using the following configure options:

| Option | Value |
| --- | --- |
| Application | Board Manager |
| Scope | Entity |
| Entity Name | Asset |
| Type | Board Actions |
| Task | \<select a task\> |

The selected a Task to determine which input and output parameters are available.

Select the **Help** button within the Hornbill Automation node for descriptions of the available input and output parameters.

## Board Actions available tasks

| Task | Description |
| --- | --- |
| [Get Board Information](#get-board-information) | Retrieve a named board’s ID and details, such as its owner and archive status. |
| [Post to Board Timeline](#post-to-board-timeline) | Post a message to a board or to a specific card on that board. |

## Board Actions task details

### Get Board Information

Retrieve the details of a named board in a specified application. The **Application** input identifies the application the board belongs to. For boards related to a specific record, **Entity** and **Entity Id** let you supply the entity name and the record’s key, such as `Projects` and a project ID.

Use outputs such as **Board Id**, **Owner** or **Archived** in later nodes. For example, a workflow can look up a board by name and use the returned **Board Id** to add a card to it.

### Post to Board Timeline

Post a workflow message to a board’s timeline. Supply the board ID and the message. To post to a specific card, supply its **Card Id**, or use the card’s **Key** if you leave **Card Id** unset.

For example, post an update to a request card when the request passes an approval step.
