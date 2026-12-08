# 1. Creating My First Website

## `1` **Basic boiler plate code**
The HTML Boilerplate is the basic structure of an HTML document. It provides the essential elements required to create a web page. Every HTML document starts with this standard structure.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Website</title>
</head>
<body>
    <h1>Hello World!</h1>
</body>
</html>
```

### 1️⃣ < !DOCTYPE html >
Declares that the document uses HTML5.
```html
<!DOCTYPE html>
```

### 2️⃣< html>
The root element of an HTML document.
```html
<html></html>
```

### 3️⃣< head>
Contains metadata and information about the webpage.
```html
<head></head>
```

### 4️⃣ meta charset="UTF-8"
Defines character encoding.Character Encoding is a system that converts characters (letters, numbers, and symbols) into bytes (binary data) so that computers can store, process, and display text correctly.UTF-8 supports almost all languages, symbols, numbers, and special characters, ensuring they display correctly in the browser.
```html
<meta charset="UTF-8">
```

### 5️⃣< meta name="viewport">
Makes the webpage responsive to different screen sizes.
```html
<meta name="viewport">
```

### 6️⃣< title>
Sets the title displayed in the browser tab.
```html
<title></title>
```

### 7️⃣< body>
Contains all the visible content of the webpage.
```html
<body></body>
```

## `2` **Live Preview extension**
Live Preview is a VS Code extension developed by Microsoft that allows you to preview your HTML website directly inside VS Code without opening a separate browser. 

`♦️ Features`
1. Real-time Preview: See your webpage while developing it.
2. Auto Refresh: Updates the preview when you save changes.
3. Internal Browser: Displays your website inside VS Code.
4. Local Server: Runs your project using a local development server.
5. Easy Debugging: Quickly switch between your code and its visual output.

⭐ note:custom Live Preview settings.

## `3` **First website Hallow world**
We start out HTML journey with "Hello World" code.

1. first of all we make a folder for our project named 'Hallo_HTML'
2. We will open the folder in vs code.
3. Inside the folder we create a file 'index.html'
4. the .html extension denote that it's a html file.
5. After that we type ! and press enter.
6. VS code will automatically generate the html boulder plate code.
8. What you write inside the body tag that will appear on the web page. so we will write **Hallo World** inside the body tag.
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello World</title>
</head>
<body>
    Hallow World
</body>
</html>
```
## `4` **lorem -->dummy word**
If we want to use dummy word in vs code we have to type **lorem** and vs code will automaticaly generate random dummy word.

`i` Enter lorem*10 to get 10 sentences. <br>
`ii` Enter lorem10 to get a sentence with 10 words.


## `5` **Inline CSS using style attribute**
Inline CSS means writing CSS directly inside an HTML element using style attribute 
```html
<tagname style="property: value;">Content</tagname>
```
## `6` **JavaScript inside HTML file using Script tag**
We can write JavaScript code directly inside the HTML file using style tag
```html
<script>
    // JavaScript code goes here
</script>
```
## `7` **Inspect any website**
You can inspect any website using Developer Tools in your web browser (Chrome, Edge, etc.).

`i. Method 1: Using Right-Click:`
1. Open the website in your browser.
2. Right-click anywhere on the webpage.
Select Inspect.
3. Select Inspect.
4. Developer Tools will open.
5. Select the Elements tab to inspect the HTML and CSS.

`i. Method 2: Using Keyboard Shortcuts:`
* Windows: Ctrl + Shift + I
* Directly inspect an element: Ctrl + Shift + C
* Mac: Cmd + Option + I

## `8` **How internet and website works**
The Internet is a global network that connects computers and servers worldwide. A website is a collection of web pages stored on a web server and accessed through the Internet.

1. **User Request:** You enter a website URL (e.g., www.google.com) in your browser.
2. **DNS:** DNS converts the domain name into the server's IP address.
3. **Server Request:** Your browser sends a request to the website's server through the Internet.
4. **Server Response:** The server sends the required website files (HTML, CSS, JavaScript, images, etc.).
5. **Rendering:** Your browser processes these files and displays the website on your screen.


## `9` **Frontend and backend**
This is an example of how frontend and backend works

Example: Logging into a website. <br>
1. **User:** Enters email and password.
2. **Frontend:** Collects the login information.
3. **API Request:** Sends the information to the backend.
4. **Backend:** Validates the credentials.
5. **Database:** Checks whether the user exists and the password matches.
6. **Backend:** Sends a response to the frontend.
7. **Frontend:** Displays a success or error message.


## `10` **Request and Response**
`Request:` A Request is a message sent by a client (browser/frontend) to a server asking for specific data or to perform a particular action. 

Example: When you enter your email and password and click the Login button, the frontend sends a login request to the backend.

`Response:` A Response is the message sent by the server back to the client after processing the request. It contains the requested data or the result of the operation.

Example: After verifying your login credentials, the backend sends a response indicating whether the login was successful or failed.
## `11` **Closing tag or paired tag & self-closing tag or unpaired tag**
In HTML, tags are mainly classified into two types based on whether they require a closing tag.

`i. Paired Tags:`
Paired tags have both an opening tag and a closing tag. The content is written between them.
```html
<tagname>Content</tagname>

<h1>Hello World</h1>
<p>This is a paragraph.</p>
<div>This is a division.</div>
<b>Bold Text</b>
```

`ii. unpaired Tags:`
Unpaired tags do not require a closing tag. They are also called void elements.
```html
<br>
<hr>
<img src="image.jpg" alt="Image">
<input type="text">
<meta charset="UTF-8">
<link rel="stylesheet" href="style.css">
```

## `12` **Comment in HTML**
An HTML comment is a piece of text written inside the HTML code that is ignored by the browser. It is used to explain code, add notes, or temporarily disable HTML elements.
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Website</title>
</head>
<body>

    <!-- This is a heading -->
    <h1>Hello World!</h1>

    <!-- This is a paragraph -->
    <p>Welcome to my website.</p>

</body>
</html>
```

## `13` **Case insensitivity of HTML**
HTML is case-insensitive, which means HTML tags and attribute names can be written in either uppercase or lowercase letters without changing their functionality.
```html
<h1>Hello World</h1>

<H1>Hello World</H1>

<h1>Hello World </H1>
```