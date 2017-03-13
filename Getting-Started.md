# Download
[Download Latest ![GitHub tag](https://img.shields.io/github/release/tumblenet/tumblenet-css.svg?style=flat-square)](https://github.com/tumblenet/tumblenet-css/releases/latest/)

[Other Versions](https://github.com/tumblenet/tumblenet-css/releases)

# Setup
## Project Structure
```
 MyWebsite/
  |--css/
  |  |--tumblenet.min.css
  |  |--normalize.css
  |
  |--fonts/
  |  |--roboto/
  |  |--Oswald/
  |
  |--js/
  |  |--tumblenet.js
  |
  |--index.html
```
## HTML Setup
```html
<!DOCTYPE html>
<html lang="en-GB">
   <head>
      <meta name="viewport" content="width=device-width, initial-scale=1.0">
  
      <!-- Stylesheets -->
      <link rel="stylesheet" href="/css/normalize.css">
      <link rel="stylesheet" href="/css/tumblenet.min.css">
   </head>

   <body>
      <header class="tn-header">
      </header>
      <main class="tn-main">
      </main>
      <footer class="tn-footer">
      </footer>

   </body>
</html>
```

### Header
Headers are useful to put at the top of websites and they usually contain a [Nav bar](navigation) for navigation.
```html
<header class="tn-header">
  <div class="tn-row tn-container">
    <h1 class="tn-col-1-3 tn-website-title">Website Title</h1>
    <nav class="tn-col-2-3">
      <!-- Navigation -->
    </nav>
  </div>
</header>
```

This is how to setup the header, you can also add [colors](colors) to personalise and you can use a [grid](grid) to neatly organise it. 
### Main
### Footer