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


## `2` **Tables**
In HTML, tables are used to organize and display data in a structured format using rows and columns.

Tables are particularly useful for displaying information such as student records, employee details, product prices, marksheets, and schedules.

### 1️⃣ Structure of an HTML Table
HTML provides several tags to create and organize a table.

| Tag | Full Form / Meaning | Description |
|---|---|---|
| `<table>` | Table | Creates an HTML table. |
| `<tr>` | Table Row | Defines a row in a table. |
| `<th>` | Table Header | Defines a header cell. |
| `<td>` | Table Data | Defines a data cell. |
| `<caption>` | Table Caption | Adds a title or caption to the table. |
```html
<table>
    <tr>
        <th>Name</th>
        <th>Age</th>
        <th>City</th>
    </tr>

    <tr>
        <td>Rahul</td>
        <td>20</td>
        <td>Kolkata</td>
    </tr>

    <tr>
        <td>Amit</td>
        <td>21</td>
        <td>Delhi</td>
    </tr>
</table>
```

### 2️⃣ Table Sections
HTML provides three important tags to divide a table into different sections.
| Tag | Full Form | Description |
|---|---|---|
| `<thead>` | Table Head | Groups the header content of a table. |
| `<tbody>` | Table Body | Groups the main data of a table. |
| `<tfoot>` | Table Footer | Groups footer or summary information. |

```html
<table>
    <thead>
        <tr>
            <th>Product</th>
            <th>Price</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Laptop</td>
            <td>50000</td>
        </tr>

        <tr>
            <td>Keyboard</td>
            <td>1000</td>
        </tr>
    </tbody>

    <tfoot>
        <tr>
            <td>Total</td>
            <td>51000</td>
        </tr>
    </tfoot>
</table>
```

### 3️⃣ Table Attributes
Some important HTML attributes are used to control how table cells behave.

| Attribute | Description | Example |
|---|---|---|
| `colspan` | Makes a cell span multiple columns. | `colspan="2"` |
| `rowspan` | Makes a cell span multiple rows. | `rowspan="2"` |


## `3` **Forms**






