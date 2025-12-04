# Markdown-Formatting
This document shows examples of each formatting option available on Markdown, as well as several Github specific formatting options.

# Headings
In order to create a heading, use "# _____". 
You can include multiple "#" symbols in the line, with the section font being smaller the more "#" you add. 
Below, I will create one of each size header available to you, and then show the formatting used.

# Largest Heading Font
\# Largest Heading Font

## 2nd Largest Heading Font
\## 2nd Largest Heading Font

### 3rd Largest Largest Heading Font
\### 3rd Largest Heading Font

#### Smallest Heading Font
\#### Smallest Heading Font

# Line Breaks and Paragraphs
In order to create a line break, place two spaces at the end of the line where you would like a line break to occur.

Example with line break:  
This sentence occupies two lines,  
with two spaces after the comma.

Example without line break:  
This sentence occupies two lines,
with no spaces after the comma.

In order to create a paragraph, press "enter" twice. Having a blank row in between the last sentence and the new will start a new paragraph.

# Italic, Bold, and Strikethrough
In order to create *italic* words or phrases, place a single "*" on each side of the word or phrase you would like to italicize.

In order to create **bold** words or phrases, place two "*" on each side of the word or phrase you would like to bold.

In order to create an ***italicized bold*** words or phrases, place three "***" on each side of the word or phrase you would like to italicize and bold.

In order to ~~strikethrough~~ words or phrases, place two "~" on each side of the word or phrase you would like to strikethrough.

# Lists
Place a hyphen and a space in order to place a bullet point.
- example
- example #2

Place a number, a period, and then a space in order to create a numbered list.
1. example
2. example #2

# Links
Links will be automatically detected and set as a hyperlink by Markdown.  
For example:  
https://www.example.com/

In order to create an inline link, place two brackets with the visible text inside, and then place the link inside of two parentheses.  
For example:  
[example with an inline link](https://www.example.com)  
\[example with an inline link](https://www.example.com)

# Code
When placing a line of code inside of a sentence, put a backtick (\`) on both sides of the code in order to distinguish it from the rest of the sentence.  
For example:  
Here, you would want to use `git push` command.

When typing multiple lines of code, place 3 backticks in the line above where the code begins, and another 3 backticks on the line after the code ends.
For example:  
```
def greet():  
    print("Hello, world!")  
```
In Markdown, this code block would be typed like this:  

\`\`\` 
def greet():  
    print("Hello, world!")  
\`\`\`

Keep note of the fact that the code sections will retain your spacing exactly as it was typed, while default Markdown will not. This is why the code example above has an indent, but my "behind the scenes" example in plain text does not.

Markdown also support syntax highlighting, letting you colorize code according to the coding language used. Use this by placing the language name after the three backticks at the start of the code block.  
For example:
```python  
def greet():  
    print("Hello, world!")  
```
\`\`\` python  
def greet():  
    print("Hello, world!")  
\`\`\`  

This can help to improve readability in large blocks of code.

# Horizontal Lines
To create a horizontal line, place three hyphens (\-) in an empty row.  
For example:  

---

In Markdown, this line looks like  

\-\-\-

The horizontal line will automatically highlight any text placed directly above it. To avoid this, create a new paragraph for the command.

# Tables
Markdown is able to create tables in grid form. The width and alignment are automatically adjusted for you.  

| Column A | Column B |
|----------|----------|
| Value 1  | Value 2  |

This table was created by placing vertical bars to create the sides of the columns, and repeated hypens to seperate the rows:
```
| Column A | Column B |  
|----------|----------|  
| Value 1  | Value 2  |
```

# Escaping Characters
Use a backslash to tell Markdown to treat the following character literally. 

For example:  
\*This is not italic\*
```
\*This is not italic\*
```

# Footnotes
To add a footnote, place \[^x] where the reference is relevant. Replace "x" with the number of the footnote when doing so.

Footnote practice.[^1]

[^1]: Footnote Practice

```
Here is a fact.[^1]

[^1]: Detailed explanation.
```

---

# Github Only Formatting

# Lists
Place a hyphen followed by two brackets with a space in between them "- [ ]" in order to create a check list. Place an x inside of the brackets to place a check in the box.
- [x] example
- [ ] example #2

# Emoji
Github supports emoji shortcodes, with a full list of emoji codes being available at the project gemoji (used internally by Github)  
To create an emoji, place a colon, followed by the emoji name, and then end the name with another colon.  
For example:  
😄  
```
:smile:
```
Github will show you a comprehensive, scrollable list of available emoji's as you type the name.

# Collapsible Sections  
Github support collapsible sections, letting you hide text blocks behind a short line.  
It looks like this:  
<details>
<summary>Click to expand</summary>

This is a collapsible section! 

</details>

```
<details>
<summary>Click to expand</summary>

This is a collapsible section! 

</details>
```
