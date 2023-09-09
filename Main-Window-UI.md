The following image displays the main window UI when the application is in writing mode:

![Main Window](https://github.com/phase1geo/Journaler/blob/main/data/screenshots/screenshot-entry-solarized.png)

## Header Bar

At the top of the window is the header bar which contains a few buttons to quickly perform common application actions.  In writing mode, all buttons in the header bar will be accessible; however, in other cases, when these actions are not valid for the current display, some buttons may be greyed out.

Working from left to right, the first button is the Today button.  Clicking this button will display the current day's journal entry and place the application in writing mode.

The next button on the right side of the application is the lock button, clicking this button will lock the application if a password has already been set, keeping any prying eyes from being able to view/interact with the application.  If the password has not been set for the application previously, clicking the lock button will display a password input, entering the same password in both input fields and clicking the **Set Password** button will allow the application to be locked when the lock button is pressed.  If the application has a password set for it, entering the password in the input field will unlock the application allowing it to be used freely.  The password is encrypted on your local filesystem.  The application can also be automatically locked within preferences, but more on that later.

The next button is the review button.  Clicking this button when in writing mode will change the application to be in review mode.  When in review mode, any displayed entries cannot have this content modified.  Review mode allows you to select entries within specific journals, with specific tags, written during a time period and, optionally, containing certain text in their titles or content areas to be read.  While in review mode, journal entries are displayed in their rendered state.  More on review mode can be seen [[here|Review Mode]].

To the right of the review button is the global menu button.  Clicking this button will display other application features such as writing/managing journal templates, viewing achieved and unachieved writing awards, displaying keyboard shortcuts, and application preferences.

## Entry Panel

The main content area of the application will display a journal entry that will be placed in writing mode.  When Journaler starts up, the application immediately creates a new empty journal entry or, if you already started working on a daily entry, displays that entry for additional editing.  If you select a journal entry in the sidebar to the left of the entry panel (either in the list of entries or in the calendar selector), that day's entry will be displayed in the entry panel.

The entry panel is comprised of seven main elements.  From top to bottom, these elements are the following:

* [[Entry title|Entry Title]]
* Date and time the entry was created
* [[Entry tags|Entry Tags]]
* [[Daily inspirational quotation|Daily Inspirational Quotation]]
* [[Main entry text pane|Entry Text Pane]]
* [[Entry image gallery|Image Gallery]]
* [[Entry statistics bar|Entry Statistics]]

## Journal Sidebar

To the right of the entry panel is the journal sidebar.  This area is used for creating/editing journals, switching between journals, selecting journal entries to edit, or selecting days in a calendar widget containing entries to edit.