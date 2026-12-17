# Card automation

Use **Card Actions** to create, look up, move, and manage cards. In the **Hornbill Automation** node, set **Entity Name** to **Card** and **Type** to **Card Actions**.

The **Key** identifies the source item associated with a card. For a Service Manager request card, use the request ID as the key. The **Card Id** identifies the card on a particular board. If the same request appears on multiple boards, look up the card on the board you intend to change. Tasks that ask for a lane take its name.

## Where to configure

Add a Board Automation node to your workflow with the following settings.

| Option | Value |
| --- | --- |
| Application | Board Manager |
| Scope | Entity |
| Entity Name | Asset |
| Type | Card Actions |
| Task | \<select a task\> |

## Available tasks

| Task | Description |
| --- | --- |
| [Add Card To Board](#add-card-to-board) | Create a card on a board and return its Card Id. |
| [Get Card Information](#get-card-information) | Use the board and key to find a card and retrieve its ID and details. |
| [Move Card On Board](#move-card-on-board) | Move a card to another lane on the same board. |
| [Remove Card From Board](#remove-card-from-board) | Archive a card or remove it permanently. |
| [Tag Card](#tag-card) | Apply a tag to a card. |
| [Untag Card](#untag-card) | Remove a tag from a card. |
| [Update Card](#update-card) | Change card details such as its status, progress, or custom fields. |

## Task details

### Add Card To Board

Create a card on a board and use the returned **Card Id** in later card actions. Supply the target board and a **Key**. If you omit **Lane**, the card goes into the board’s first lane.

Set **Originating Application** to populate card details from the source application. For example, use Service Manager and the request ID to create a card for a request. The source application can override values entered for **Title**, **Content**, **Link**, and **Card Type**. To supply these details yourself, leave **Originating Application** unset.

Use **Lane Column** to choose a column in a multi-column lane. Column numbering starts at `0`, and omitting the column places the card in the first column. If you omit **Order**, the card is placed at the top of the lane. Use **Next Card Position** from **Get Lane Information** to place it after the existing cards.

### Get Card Information

Find a card by its board and key. Supply **Lane** to narrow the lookup when cards of different types share a key on the same board. The task returns the card ID and information such as its lane, order, and progress.

Use **Card Id** in later nodes to move, update, tag, untag, or remove the card. If a subsequent decision needs the card’s new lane or progress after an update, run another lookup to read the current values.

| Options | Description |
| --- | --- |
| Board | The ID of the board containing the card. You can find the board ID in the URL when you view the board or when editing the Board using the Board Config option. |
| Lane | Specify the card's lane by name. Set this optional field only when multiple cards on the same board share the same key. |
| Key | The card's key. For example, use the request ID as the key for a Service Manager request card. |

### Move Card On Board

Move an existing card to another lane on the same board. Supply the **Card Id** and the destination lane name. To place the card in a specific column, use **Lane Column**, starting at `0` for the first column.

If you omit **Order**, the card is placed at the top of the destination lane. To place it after the existing cards, look up **Next Card Position** for the destination lane and pass it to **Order**.

### Remove Card From Board

Remove the card identified by **Card Id** from its board. By default, the task archives the card so it can be restored from the board’s archived cards. Set **Remove Completely** to true for permanent removal.

For example, archive a card when its linked request is closed so the team can restore the card if the request reopens.

| Options | Description |
| --- | --- |
| Card ID | The ID of the card to remove. The card ID can be obtained from the **Get Card Information** task using the output variable **&\[global\["flowcoderefs"\]\["getCardInformation"\]\["cardId"\]\]**. |
| Remove Completely | Set to true to permanently remove the card. By default, the card is archived and can be restored later. |

### Tag Card

Apply a tag to a card. Supply the board ID, the **Card Id** for that board, and the tag text. For example, apply a `Blocked` tag when a workflow detects an outstanding dependency.

### Untag Card

Remove a tag from a card by supplying the board ID, the **Card Id**, and the tag text. For example, remove the `Blocked` tag when the dependency is resolved.

### Update Card

Change details on an existing card using its **Card Id**. Set the fields you want to update, such as its title, content, color, progress, displayed status, or custom fields. **Progress** takes a whole number from `0` to `100`.

For example, update a card’s status and progress when the linked request reaches a milestone.

## Using Board Manager automations together

A Service Manager workflow can add an approved request to the end of a delivery queue and mark it for review.

1. Use **Get Board Information** to look up the delivery board and retrieve its **Board Id**.
2. Use **Get Lane Information** with that **Board Id** and the destination lane name to retrieve **Next Card Position**.
3. Use **Add Card To Board** with the board ID and lane name. Set **Originating Application** to Service Manager, use the request ID as the **Key**, and pass **Next Card Position** to **Order**.
4. Use the returned **Card Id** and the same board ID in **Tag Card** to apply a `Ready for review` tag.
