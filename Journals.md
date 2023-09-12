A journal is a collection of journal entries such that only one entry can exist per day.  Journaler allows the user have multiple journals.  By default, Journaler will create a journal called "Journal" the first time the user installs and starts the application.

To keep the user interface simple, only one Journal is displayed while editing a journal entry.  The name of that journal is displayed in the upper right-hand corner of the window (at the top of the sidebar).

## Creating a new journal

To create a new journal entry, click on the three-dot menu to the right of the current journal button and select the "Create new journal" option.  This will change the sidebar to reveal the journal detail panel.  At the top of this panel, you will give the journal its name (this field is the only field required to be set to create the journal).  Below the name entry field, you can associated a template for the journal.  A template is just text that will automatically be inserted into every new journal entry when that entry is created.  You can change the template at any time during the journal's lifetime, but the change will only affect journal entries created after the change.  Below the template setting is an optional journal description.  The description text is only used within the journal detail panel.  Clicking the **Save** button will create the new journal and make it the current one.  Clicking on the **Cancel** button will close the journal detail panel without creating the journal.

## Switching to a different journal

To switch to a different journal, select the journal by clicking on the journal button at the top of the sidebar and select the journal name from the drop-down menu.  This will update the journal sidebar contents and display the entry for the current day in the entry editor.

## View/Edit an existing journal

To view/change the journal detail panel contents for a journal, switch to that journal, select the three-dot menu to the right of the journal name, and select the "Edit current journal" option.  This will display the journal detail panel for the journal in the sidebar.  In addition to changing any of the options when creating the journal, editing a journal gives you two other options:

- Hidden:  If this option is activated, the journal will be hidden from the journal sidebar and will also be hidden from the journal list in Review Mode.
- Delete:  Clicking this button and confirming the deletion will permanently remove the journal from your filesystem.  This option is non-recoverable from Journaler's perspective, so use this option with caution.

## Trash

A special journal is called "Trash" which cannot be deleted by the user.  Journal entries from other journals can be "Trashed" which will move those entries from their respective journal to the Trash journal.  Entries moved to the Trash have a memory of which journal they came from before the move, allowing the user to un-trash the file back to the original journal.  If the original journal is deleted and the trashed entry is restored, a new journal with the same name will be created and the entry will be moved to it.

The Trash journal can also be told to empty its contents which will permanently remove all entries.  This operation cannot be undone by Journaler, so use this function with caution.