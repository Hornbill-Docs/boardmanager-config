# Lane automation

Use **Lane Actions** to look up a lane and determine where to place the next card. In the **Hornbill Automation** node, set **Entity Name** to **Lane** and **Type** to **Lane Actions**.

## Where to configure

Add a Board Automation node to your workflow using the following configure options:

| Option | Value |
| --- | --- |
| Application | Board Manager |
| Scope | Entity |
| Entity Name | Lane |
| Type | Lane Actions |
| Task | \<select a task\> |

## Lane Actions available tasks

| Task | Description |
| --- | --- |
| [Get Lane Information](#get-lane-information) | Retrieve a lane’s details and the next available card position. |

## Lane Actions task details

### Get Lane Information

Retrieve details for a named lane on a specified board. Use **Next Card Position** as the **Order** input in **Add Card To Board** or **Move Card On Board** to place a card after the existing cards. The separate **Order** output describes the lane’s position on the board.
