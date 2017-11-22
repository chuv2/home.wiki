Git Wiki's syntax is slightly different from regular MDWiki syntax.

## Lists (see below for code)

1. Item 1

    a. Item 2: Must have an extra line break in between 1 and a. Must have four spaces before 'a'. Must be labelled 'a', not '1' or 'i'.

    b. Item 3

      1. Item 4: Must have a total of six spaces before '1'. Must be labelled '1', not 'a' or 'i', even though it shows as 'i'.
      2. Item 5

          1. Item 6: Must have a total of ten spaces before '1'. NOT EIGHT - don't be silly, why use consistent factors? Labeling this either 'a' or '1' will display as 'a'. Labeling this 'i' will display as i.
          2. Item 7

              1. Item 8: Must have a total of 14 spaces before 'i'. Labeling this either 'a' or '1' will display as 'a'. Labeling this 'i' will display as i. Using 'a' or 'i' will not indent the paragraph after the bullet point. Only using '1' will correctly show the text as indented after the bullet point.

              2. Item 9: As you can see, the key to nesting is to continue adding spaces before your bullet point until it works the way you want ... :(. As you can see, the number of spaces is inconsistent. Sometimes it is in increments of 2; sometimes it is in increments of 4.

    c. Item 6

2. Item 7

#### :exclamation: Code :exclamation: :
```
1. Item 1

    a. Item 2: Must have an extra line break in between 1 and a. Must have four spaces before 'a'. Must be labelled 'a', not '1' or 'i'.

    b. Item 3

      1. Item 4: Must have a total of six spaces before '1'. Must be labelled '1', not 'a' or 'i', even though it shows as 'i'.
      2. Item 5

          1. Item 6: Must have a total of ten spaces before '1'. NOT EIGHT - don't be silly, why use consistent factors? Labeling this either 'a' or '1' will display as 'a'. Labeling this 'i' will display as i.
          2. Item 7

              1. Item 8: Must have a total of 14 spaces before 'i'. Labeling this either 'a' or '1' will display as 'a'. Labeling this 'i' will display as i. Using 'a' or 'i' will not indent the paragraph after the bullet point. Only using '1' will correctly show the text as indented after the bullet point.

              2. Item 9: As you can see, the key to nesting is to continue adding spaces before your bullet point until it works the way you want ... :(. As you can see, the number of spaces is inconsistent. Sometimes it is in increments of 2; sometimes it is in increments of 4.

    c. Item 6

2. Item 7
```

#### Code blocks in ordered lists:

For some reason, if you use a code block in between ordered list items, you must indent each line of the code block the same amount as the ordered list item. Otherwise, the rest of your page will be code blocked:

1. List item 0

    a. List item 1

    ```
    code block line 1
    code block line 2
    ```

    b. List item 2

    ```
    code block line 1
    code block line 2
    ```

    c.	List item 3

#### :exclamation: Code :exclamation: :
```
1. List item 0

    a. List item 1

    ```
    code block line 1
    code block line 2
    ```

    b. List item 2

    ```
    code block line 1
    code block line 2
    ```

    c.	List item 3
```

## Other Git Wiki vs MDWiki differences:
* Git Wiki is case-specific.
* Git Wiki requires a space after the pound sign for headings: `## Title`
* Git Wiki sometimes requires an extra carriage return where MDWiki does not.

## General MDWiki syntax (see below for code):
# H1
## H2
### H3
#### H4 ... and so on

**bold**

*italics*

~~strikethrough~~

_*bold and italics*_

There is no way to underline text.

> Quote block

To write `inline code` text

```
Code block
   with any formatting
```

[Link Text](https://pages.github.com/)

Emojis: :koala::hamster: [Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet/)

Images:

![alt text](gitwikiimage.jpg)


Tables:
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.

#### :exclamation: Code :exclamation: :
```
# H1
## H2
### H3
#### H4 ... and so on

**bold**

*italics*

~~strikethrough~~

_*bold and italics*_

There is no way to underline text.

> Quote block

To write `inline code` text

(Use triple backticks:)``` 
Code block
   with any formatting
(Use triple backticks:)``` 

[Link Text](https://pages.github.com/)

Emojis: 

:koala::hamster: [Emoji Cheat Sheet](https://www.webpagefx.com/tools/emoji-cheat-sheet/)

Images:

![alt text](gitwikiimage.jpg)

Tables:
Colons can be used to align columns.

| Tables        | Are           | Cool  |
| ------------- |:-------------:| -----:|
| col 3 is      | right-aligned | $1600 |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |

There must be at least 3 dashes separating each header cell.
```
