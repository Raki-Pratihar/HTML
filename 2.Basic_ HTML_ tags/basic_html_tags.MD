# 2. Basic HTML Tags

`Tags:`
HTML tags are special keywords written inside angle brackets (< >) that tell the browser how to structure and display content on a webpage.

`Attributes:`
HTML attributes are special properties used inside HTML opening tags to provide additional information about an HTML element. They modify an element's behaviour, appearance, or functionality.
## `1` **Basic HTML Structure Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<!DOCTYPE html>` | Declares HTML5 document type. | `<!DOCTYPE html>` |
| `<html>` | Root element of HTML. | `<html>...</html>` |
| `<head>` | Contains webpage metadata. | `<head>...</head>` |
| `<title>` | Sets webpage title. | `<title>My Website</title>` |
| `<body>` | Contains visible webpage content. | `<body>...</body>` |
| `<meta>` | Defines webpage metadata. | `<meta charset="UTF-8">` |
| `<link>` | Connects external resources. | `<link rel="stylesheet" href="style.css">` |
| `<style>` | Adds internal CSS. | `<style>h1 { color: red; }</style>` |
| `<script>` | Adds JavaScript. | `<script src="script.js"></script>` |
| `<base>` | Defines the base URL. | `<base href="https://example.com/">` |

## `2` **Text Formatting Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<h1>` | Main heading. | `<h1>Heading</h1>` |
| `<h2>` | Second-level heading. | `<h2>Heading</h2>` |
| `<h3>` | Third-level heading. | `<h3>Heading</h3>` |
| `<h4>` | Fourth-level heading. | `<h4>Heading</h4>` |
| `<h5>` | Fifth-level heading. | `<h5>Heading</h5>` |
| `<h6>` | Sixth-level heading. | `<h6>Heading</h6>` |
| `<p>` | Defines a paragraph. | `<p>Hello World</p>` |
| `<br>` | Inserts a line break. | `Hello<br>World` |
| `<hr>` | Creates a thematic break. | `<hr>` |
| `<b>` | Makes text bold. | `<b>Bold Text</b>` |
| `<strong>` | Indicates important text. | `<strong>Important</strong>` |
| `<i>` | Displays italic text. | `<i>Italic Text</i>` |
| `<em>` | Emphasises text. | `<em>Emphasised Text</em>` |
| `<u>` | Underlines text. | `<u>Underlined Text</u>` |
| `<mark>` | Highlights text. | `<mark>Highlighted</mark>` |
| `<small>` | Displays smaller text. | `<small>Small Text</small>` |
| `<del>` | Represents deleted text. | `<del>Old Price</del>` |
| `<ins>` | Represents inserted text. | `<ins>New Text</ins>` |
| `<sub>` | Displays subscript. | `H<sub>2</sub>O` |
| `<sup>` | Displays superscript. | `X<sup>2</sup>` |
| `<pre>` | Displays preformatted text. | `<pre>Hello World</pre>` |
| `<code>` | Represents computer code. | `<code>console.log("Hi")</code>` |
| `<blockquote>` | Defines a block quotation. | `<blockquote>Quote here</blockquote>` |
| `<q>` | Defines a short quotation. | `<q>Hello</q>` |
| `<abbr>` | Defines an abbreviation. | `<abbr title="HyperText Markup Language">HTML</abbr>` |
| `<span>` | Inline container for content. | `<span>Hello</span>` |


## `3` **Link and Navigation Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<a>` | Creates a hyperlink. | `<a href="https://google.com">Google</a>` |
| `<nav>` | Defines navigation links. | `<nav><a href="/">Home</a></nav>` |


## ⭐ Important Anchor Attributes 

| Attribute | Description | Syntax |
|---|---|---|
| `href` | Specifies link destination. | `<a href="about.html">About</a>` |
| `target` | Specifies where to open the link. | `<a href="https://google.com" target="_blank">Google</a>` |
| `rel` | Defines relationship with linked resource. | `<a href="https://example.com" rel="noopener">Visit</a>` |
| `download` | Downloads the linked resource. | `<a href="file.pdf" download>Download</a>` |


## `4` **Image and Multimedia Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<img>` | Embeds an image. | `<img src="image.jpg" alt="Image">` |
| `<audio>` | Embeds audio. | `<audio controls src="audio.mp3"></audio>` |
| `<video>` | Embeds video. | `<video controls src="video.mp4"></video>` |
| `<source>` | Specifies media source. | `<source src="video.mp4" type="video/mp4">` |
| `<track>` | Adds subtitles or captions. | `<track src="subtitles.vtt" kind="subtitles">` |
| `<picture>` | Provides multiple image sources. | `<picture>...</picture>` |
| `<iframe>` | Embeds another webpage. | `<iframe src="https://example.com"></iframe>` |
| `<embed>` | Embeds external content. | `<embed src="file.pdf" type="application/pdf">` |
| `<object>` | Embeds external resources. | `<object data="file.pdf"></object>` |
| `<figure>` | Groups media content. | `<figure><img src="image.jpg" alt="Photo"></figure>` |
| `<figcaption>` | Adds a figure caption. | `<figcaption>Image Caption</figcaption>` |


## `5` **List Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<ul>` | Creates an unordered list. | `<ul><li>Apple</li></ul>` |
| `<ol>` | Creates an ordered list. | `<ol><li>Apple</li></ol>` |
| `<li>` | Defines a list item. | `<li>Apple</li>` |
| `<dl>` | Creates a description list. | `<dl>...</dl>` |
| `<dt>` | Defines a description term. | `<dt>HTML</dt>` |
| `<dd>` | Describes a term. | `<dd>Markup Language</dd>` |


## `6` **Table Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<table>` | Creates a table. | `<table>...</table>` |
| `<tr>` | Defines a table row. | `<tr>...</tr>` |
| `<th>` | Defines a header cell. | `<th>Name</th>` |
| `<td>` | Defines a data cell. | `<td>Rahul</td>` |
| `<thead>` | Groups table header content. | `<thead>...</thead>` |
| `<tbody>` | Groups table body content. | `<tbody>...</tbody>` |
| `<tfoot>` | Groups table footer content. | `<tfoot>...</tfoot>` |
| `<caption>` | Adds a table caption. | `<caption>Student Details</caption>` |
| `<col>` | Specifies column properties. | `<col span="2">` |
| `<colgroup>` | Groups table columns. | `<colgroup><col></colgroup>` |


## ⭐ Important Table Attributes

| Attribute | Description | Syntax |
|---|---|---|
| `colspan` | Merges columns. | `<td colspan="2">Total</td>` |
| `rowspan` | Merges rows. | `<td rowspan="2">John</td>` |

```html
<table border="1">

    <caption>Student Details</caption>

    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>Course</th>
        </tr>
    </thead>

    <tbody>
        <tr>
            <td>Rahul</td>
            <td>20</td>
            <td>Computer Science</td>
        </tr>
    </tbody>

</table>
```

## `7` **Form Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<form>` | Creates an HTML form. | `<form action="/submit">...</form>` |
| `<input>` | Creates an input field. | `<input type="text">` |
| `<label>` | Defines an input label. | `<label for="name">Name</label>` |
| `<textarea>` | Creates a multiline input. | `<textarea></textarea>` |
| `<button>` | Creates a clickable button. | `<button>Submit</button>` |
| `<select>` | Creates a dropdown list. | `<select>...</select>` |
| `<option>` | Defines a dropdown option. | `<option>India</option>` |
| `<optgroup>` | Groups dropdown options. | `<optgroup label="Countries">...</optgroup>` |
| `<fieldset>` | Groups related form elements. | `<fieldset>...</fieldset>` |
| `<legend>` | Defines a fieldset caption. | `<legend>Personal Details</legend>` |
| `<datalist>` | Provides input suggestions. | `<datalist id="cities">...</datalist>` |
| `<output>` | Displays calculation results. | `<output>100</output>` |
| `<progress>` | Displays task progress. | `<progress value="50" max="100"></progress>` |
| `<meter>` | Displays a measurement. | `<meter value="7" min="0" max="10"></meter>` |


## `8` **Important Input Types**

| Input Type | Description | Syntax |
|---|---|---|
| `text` | Text input. | `<input type="text">` |
| `password` | Password input. | `<input type="password">` |
| `email` | Email input. | `<input type="email">` |
| `number` | Numeric input. | `<input type="number">` |
| `tel` | Telephone number. | `<input type="tel">` |
| `url` | Website URL. | `<input type="url">` |
| `date` | Date picker. | `<input type="date">` |
| `time` | Time picker. | `<input type="time">` |
| `datetime-local` | Local date and time. | `<input type="datetime-local">` |
| `checkbox` | Checkbox. | `<input type="checkbox">` |
| `radio` | Radio button. | `<input type="radio">` |
| `file` | File upload. | `<input type="file">` |
| `color` | Color picker. | `<input type="color">` |
| `range` | Range slider. | `<input type="range">` |
| `search` | Search field. | `<input type="search">` |
| `submit` | Form submission button. | `<input type="submit">` |
| `reset` | Resets form values. | `<input type="reset">` |
| `hidden` | Hidden input field. | `<input type="hidden">` |
| `image` | Image-based submit button. | `<input type="image" src="submit.png" alt="Submit">` |
| `month` | Month picker. | `<input type="month">` |
| `week` | Week picker. | `<input type="week">` |

## ⭐ Important Form Attributes

| Attribute | Description | Syntax |
|---|---|---|
| `action` | Specifies where form data is sent. | `<form action="/submit">` |
| `method` | Specifies HTTP request method. | `<form method="POST">` |
| `name` | Defines input name. | `<input name="username">` |
| `value` | Sets input value. | `<input value="Rahul">` |
| `placeholder` | Displays input hint. | `<input placeholder="Enter name">` |
| `required` | Makes input mandatory. | `<input required>` |
| `readonly` | Makes input non-editable. | `<input readonly>` |
| `disabled` | Disables an input. | `<input disabled>` |
| `min` | Sets minimum value. | `<input type="number" min="1">` |
| `max` | Sets maximum value. | `<input type="number" max="100">` |
| `maxlength` | Sets maximum character length. | `<input maxlength="20">` |
| `minlength` | Sets minimum character length. | `<input minlength="5">` |
| `checked` | Preselects checkbox or radio. | `<input type="checkbox" checked>` |
| `multiple` | Allows multiple selections. | `<input type="file" multiple>` |
| `autocomplete` | Enables autocomplete behaviour. | `<input autocomplete="on">` |


## `9` **Semantic HTML Tags**

Semantic HTML is important for accessibility, SEO and professional web development.

| Tag | Description | Syntax |
|---|---|---|
| `<header>` | Defines webpage or section header. | `<header>...</header>` |
| `<footer>` | Defines webpage or section footer. | `<footer>...</footer>` |
| `<main>` | Defines main content. | `<main>...</main>` |
| `<section>` | Defines a thematic section. | `<section>...</section>` |
| `<article>` | Defines independent content. | `<article>...</article>` |
| `<aside>` | Defines related sidebar content. | `<aside>...</aside>` |
| `<nav>` | Defines navigation section. | `<nav>...</nav>` |
| `<details>` | Creates expandable content. | `<details>...</details>` |
| `<summary>` | Defines expandable content heading. | `<summary>More Info</summary>` |
| `<time>` | Represents date or time. | `<time datetime="2026-12-08">8 Dec 2026</time>` |
| `<address>` | Defines contact information. | `<address>Contact: example@email.com</address>` |

```html
<body>

    <header>
        <h1>My Website</h1>
    </header>

    <nav>
        <a href="/">Home</a>
        <a href="/about">About</a>
    </nav>

    <main>

        <section>
            <h2>About Us</h2>
            <p>Welcome to our website.</p>
        </section>

        <article>
            <h2>Latest Article</h2>
            <p>Article content here.</p>
        </article>

        <aside>
            Related information
        </aside>

    </main>

    <footer>
        Copyright 2026
    </footer>

</body>
```


## `10` **Interactive and Other HTML Tags**

| Tag | Description | Syntax |
|---|---|---|
| `<div>` | Block-level container. | `<div>Content</div>` |
| `<span>` | Inline container. | `<span>Content</span>` |
| `<dialog>` | Creates a dialog box. | `<dialog open>Hello</dialog>` |
| `<template>` | Stores HTML not rendered immediately. | `<template><p>Hello</p></template>` |
| `<canvas>` | Creates a drawing area. | `<canvas id="myCanvas"></canvas>` |
| `<svg>` | Creates scalable vector graphics. | `<svg>...</svg>` |
| `<noscript>` | Displays content when JavaScript is disabled. | `<noscript>Enable JavaScript</noscript>` |
| `<wbr>` | Defines a possible line-break position. | `Hello<wbr>World` |
| `<bdi>` | Isolates text direction. | `<bdi>Username</bdi>` |
| `<bdo>` | Overrides text direction. | `<bdo dir="rtl">Hello</bdo>` |


## `11` **Important HTML Global Attributes**

Global attributes can be used on most HTML elements.

| Attribute | Description | Syntax |
|---|---|---|
| `id` | Gives an element a unique identifier. | `<div id="header">` |
| `class` | Assigns a class to an element. | `<div class="container">` |
| `style` | Adds inline CSS. | `<p style="color:red;">Hello</p>` |
| `title` | Provides additional information. | `<p title="Information">Hello</p>` |
| `hidden` | Hides an element. | `<p hidden>Hidden Text</p>` |
| `lang` | Defines element language. | `<html lang="en">` |
| `dir` | Defines text direction. | `<p dir="rtl">Hello</p>` |
| `contenteditable` | Makes content editable. | `<p contenteditable="true">Edit me</p>` |
| `draggable` | Makes an element draggable. | `<p draggable="true">Drag me</p>` |
| `tabindex` | Controls keyboard focus order. | `<button tabindex="0">Click</button>` |
| `data-*` | Stores custom data attributes. | `<div data-user="101">` |
| `spellcheck` | Enables spell checking. | `<textarea spellcheck="true"></textarea>` |
| `translate` | Specifies translation behaviour. | `<p translate="no">BrandName</p>` |


## `12` **Void Elements (Tags Without Closing Tags)**

Void elements cannot have child elements and do not require closing tags.

| Tag | Description | Syntax |
|---|---|---|
| `<area>` | Defines an area inside an image map. | `<area shape="rect" coords="0,0,50,50" href="page.html" alt="Area">` |
| `<base>` | Defines base URL. | `<base href="https://example.com/">` |
| `<br>` | Line break. | `<br>` |
| `<col>` | Defines table column properties. | `<col span="2">` |
| `<embed>` | Embeds external content. | `<embed src="file.pdf">` |
| `<hr>` | Thematic break. | `<hr>` |
| `<img>` | Embeds image. | `<img src="image.jpg" alt="Photo">` |
| `<input>` | Input field. | `<input type="text">` |
| `<link>` | Links external resources. | `<link rel="stylesheet" href="style.css">` |
| `<meta>` | Metadata. | `<meta charset="UTF-8">` |
| `<param>` | Defines parameters for an object. | `<param name="autoplay" value="true">` |
| `<source>` | Media source. | `<source src="video.mp4">` |
| `<track>` | Media text track. | `<track src="subtitles.vtt">` |
| `<wbr>` | Possible line break. | `<wbr>` |

⭐ Note: < param> is obsolete in modern HTML and should generally be avoided.