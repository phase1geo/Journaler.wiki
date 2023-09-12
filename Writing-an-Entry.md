Every journal entry can consist of the following pieces of information:

- Title (optional)
- Date (required)
- Creation Time (required)
- Tags (optional)
- Text (required)
- Images (optional)

The text portion of the entry is the primary input.

## Markdown Support

The text can be formatted using Markdown syntax.  Markdown syntax will be automatically highlighted when it is input.  The following formatting can be applied:

### Bold

The **Control-b** keyboard shortcut can be invoked to either insert the bold Markdown syntax (if text is not selected) or to surround selected text with the bold syntax.  If the shortcut is used when no text is selected, four '*' characters will be inserted and the cursor will be placed between the second and third '*' character.  After you have entered the text that will be bolded, pressing that **Tab** key will jump the cursor to the location to the right of the fourth '*' character.  If text is selected, two '*' characters will be inserted just before the first non-whitespace character in the selection and two '*' characters will be inserted just after the last non-whitespace character in the selection.

### Italics

The **Control-i** keyboard shortcut can be invoked to either insert the italicized Markdown syntax (if text is not selected) or to surround selected text with the italicized syntax.  This works just like the bold syntax insertion, except that a single '_' character will precede and follow text instead of two '*' characters.

### Monospace (i.e., code or code block)

The **Control-m** keyboard shortcut can be invoked to either insert the monospace Markdown syntax (if text is not selected) or to surround selected text with the monospace syntax.  If no text is selected, two '`' (backtick) characters will be inserted at the cursor position, placing the cursor in-between the two characters.  Once the user has entered the monospaced text, pressing the **Tab** key will jump the cursor to the position just beyond the second '`' character.  If text is selected and the start and end of the selection lands on the start and end of a line, respectively, a code block will be inserted, placing three '`' characters plus a newline at the beginning of the text and a newline plus three '`' characters at the end of the selected text.  If text is selected but the selection is not line based, the selected text will be checked to see if one or more '`' characters exist within that text and if they exist, two '`' characters will be inserted at the beginning of the text and two '`' characters will be inserted at the end of the text; otherwise, single '`' characters will surround the selected text.

### Header (1-6)

The **Control-1** through **Control-6** keyboard shortcuts will insert one to six '#' characters, followed by a single space character at the beginning of the line containing the cursor.  If header syntax already exists on the line, it will be replaced with the new header.  This makes it simple to change the style of the header, using only keyboard shortcuts.  If text is selected, the header syntax will be inserted at the beginning of each selected line that is not a blank line.

### Underline header (1-2)

The **Control-=** keyboard shortcut will insert a series of '=' characters in the line below the current insertion cursor, such that the number of '=' characters will match the number of characters on the current line.  The **Control--** keyboard shortcut will do the same, except with the '-' character.  If text is selected, each non-blank like will be given the same treatment.

### Horizontal rule

The **Control-h** keyboard shortcut will insert three '-' characters at the beginning of text, followed by a newline character, which will have the effect of inserting a horizontal rule.  If text is selected, each selected line that is blank, will have the horizontal rule string inserted.

### Ordered list items

The **Control-#** keyboard shortcut will insert an incrementing number (starting at one) followed by a period and a space character before the current line.  If text is selected, these numbers will be placed before each non-blank line within the selection.

### Unordered list items

The **Control-\*** keyboard shortcut will insert a single '*' character at the beginning of the current line or at the beginning of each non-blank line if text is selected.

### Tasks

The **Control-[** keyboard shortcut will insert the string "[ ] " at the beginning of the current line.  If text is selected, this string will be inserted at the beginning of each non-blank line within the selection.  If the line contains a completed task (i.e., "[x]" or "[X]"), this will be replaced.

### Completed tasks

The **Control-]** keyboard shortcut will insert the string "[x] " at the beginning of the current line.  If text is selected, this string will be inserted at the beginning of each non-blank line within the selection.  If the line contains an uncompleted task (i.e., "[ ]"), this will be replaced.

### Link

The **Control-K** keyboard shortcut will insert a Markdown link.  If no text is selected and the clipboard contains a valid URL, the string "[](" will be inserted at cursor location, followed by the URL from the clipboard, followed by a ')' character and the insertion cursor will be placed between the two square bracket characters.  After entering text between the square brackets, entering the **Tab** key will move cursor to just after the inserted text.  If no text is selected and the clipboard does not contain a valid URL, the string "[]()" will be inserted at the insertion location and the cursor will be placed between the two square brackets.  After text has been entered between the square brackets, pressing the **Tab** key will jump the cursor to between the parenthesis, allowing the user to specify the link URL.  Pressing **Tab** again will jump the cursor to just after the last parenthesis.  If text is selected and the selected text is a valid URL, the string "[](" will be placed just before the selection and a ')' character will be placed after the selected text and the insertion cursor will be placed between the square brackets.  If text is selected and the selected text is not a valid URL, the '\[' character will be placed before the selection and the string "]()" will be placed after the selection, placing the cursor between the two parenthesis.

### Image

The **Control-Shift-K** keyboard shortcut will insert a Markdown image.  If no text is selected and the clipboard contains a valid image URL, the string "![](" will be inserted at cursor location, followed by the URL from the clipboard, followed by a ')' character and the insertion cursor will be placed between the two square bracket characters.  After entering text between the square brackets, entering the **Tab** key will move cursor to just after the inserted text.  If no text is selected and the clipboard does not contain a valid URL, the string "![]()" will be inserted at the insertion location and the cursor will be placed between the two square brackets.  After text has been entered between the square brackets, pressing the **Tab** key will jump the cursor to between the parenthesis, allowing the user to specify the link URL.  Pressing **Tab** again will jump the cursor to just after the last parenthesis.  If text is selected and the selected text is a valid image URL, the string "![](" will be placed just before the selection and a ')' character will be placed after the selected text and the insertion cursor will be placed between the square brackets.  If text is selected and the selected text is not a valid URL, the "![" string will be placed before the selection and the string "]()" will be placed after the selection, placing the cursor between the two parenthesis.

When images are input, Journaler will detect their input and, if the image URI is correct and the image extension is supported, the image will be copied to a special location within the user's home directory, the localized pathname will replace the original pathname, and the image will be displayed in the image list within the entry.

### Tables

Markdown table syntax can also be added to your text.  Though there currently are no keyboard shortcuts for this feature, the Journaler Markdown renderer will display this table data as a properly formatted table when viewing the entry in Review Mode.  Markdown table syntax looks like the following:

```
| Column Header | Column Header |
| - | - |
| Row 1, Column 1 text | Row 1, Column 2 text |
| Row 2, Column 1 text | Row 2, Column 2 text |
...
```

Of important note in the syntax is the existence of the vertical bar (|) and horizontal dash (-) characters.  You can create tables of any column and row count using this syntax.  _Look for future keyboard shortcut support for dealing with tables._

### Removing Markdown syntax

If text is selected, Markdown syntax can be removed from the selection by using the **Control-r** keyboard shortcut.

## Format menu

In addition to using the keyboard shortcuts, you may also access the built-in Markdown functionality with the contextual menu.  Simply right-click within the text area to display the contextual menu, select the **Format Text** option and select any of the Markdown functions from there.
