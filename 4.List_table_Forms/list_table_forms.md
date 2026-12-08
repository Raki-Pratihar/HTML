# 4. List Table And Form

## `1` **List**

In HTML, lists are used to display related items in a structured and organized manner. They help present information clearly and improve webpage readability.

HTML provides three main types of lists:
`i:` Ordered List (ol)
`ii:` Unordered List (ul)
`iii:` Description List (dl)

### 1️⃣ Ordered List
an ordered list displays items in specific sequence using number or letter.

`Syntax`
```html
<ol>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```
♦️ **Important Attributes of < ol>**
| Attribute | Description | Example |
|---|---|---|
| `type` | Specifies the numbering style | `type="A"` |
| `start` | Specifies the starting number | `start="5"` |
| `reversed` | Reverses the numbering order | `reversed` |

♦️ **Types of Ordered Lists**
| Type | Description | Example |
|---|---|---|
| `1` | Numbers | 1, 2, 3 |
| `A` | Uppercase letters | A, B, C |
| `a` | Lowercase letters | a, b, c |
| `I` | Uppercase Roman numbers | I, II, III |
| `i` | Lowercase Roman numbers | i, ii, iii |

```html
<ol type="A" start="2">
    <li>Frontend</li>
    <li>Backend</li>
    <li>Database</li>
</ol>
```

### 2️⃣ Unordered List

An unordered list displays items without any specific sequence. It uses bullet points instead of numbers.

`Syntax`
```html
<ul>
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```
♦️ **Bullet Styles**

The bullet appearance can be controlled using the CSS **list-style-type** property.
| Value | Description |
|---|---|
| `disc` | Filled circular bullets |
| `circle` | Hollow circular bullets |
| `square` | Square bullets |
| `none` | Removes bullet points |
```html
<ul style="list-style-type: square;">
    <li>React</li>
    <li>Node.js</li>
    <li>MongoDB</li>
</ul>
```

### 3️⃣ Description List

A description list is used to display terms along with their descriptions or definitions.

It contains two important tags:
* < dt> – Defines the term or name.
* < dd> – Provides the description of the term.

`Syntax:`
```html
<dl>
    <dt>HTML</dt>
    <dd>HTML stands for HyperText Markup Language.</dd>

    <dt>CSS</dt>
    <dd>CSS is used to style HTML elements.</dd>
</dl>
```
`Output:`

HTML <br>
HTML stands for HyperText Markup Language.

CSS <br>
CSS is used to style HTML elements.

### 4️⃣ Nested Lists
A nested list is a list placed inside another list. It is used to create hierarchical or multi-level information.
```html
<ul>
    <li>Frontend
        <ul>
            <li>HTML</li>
            <li>CSS</li>
            <li>JavaScript</li>
        </ul>
    </li>

    <li>Backend
        <ul>
            <li>Node.js</li>
            <li>Express.js</li>
        </ul>
    </li>
</ul>
```


## `2` ****




## `3` ****






