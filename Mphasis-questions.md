### 1. How do you measure viewport height in css
* **Pixels (px):** The most commonly used unit. 1px is equal to one device pixel.
height: 100px;
*** Percentage (%):** Relative to the height of the containing element.
height: 50%;
* **Viewport Height (vh):** Relative to the height of the viewport (the browser window).
height: 50vh;
* **Em (em):** Relative to the computed font-size of the element.
height: 2em;
* **Rem (rem):** Relative to the computed font-size of the root element.
height: 3rem;
* **Viewport Width (vw):** Relative to the width of the viewport (the browser window).
height: 20vw;
* **Inches (in), Centimeters (cm), Millimeters (mm), Points (pt), Picas (pc): Absolute length units**.
height: 5in; /* 5 inches */
height: 10cm; /* 10 centimeters */
height: 25mm; /* 25 millimeters */
height: 20pt; /* 20 points */
height: 3pc; /* 3 picas */

### 2. How do you check performance of a function 

`    we can use performance.now() to check the function performance `

    `const start = performance.now();`

    `// Perform some task that you want to measure the duration of`

    `const end = performance.now();`
    `const duration = end - start;`

    `console.log("Duration:", duration, "milliseconds");`

### 3. Perfect Number:
 A (positive integer) number is called a perfect number, if the sum of all of its factors, except the number itself, is equal to the number itself, then that number is called a perfect number.

// For example, all the factors of number 6 are: 1, 2, 3, and 6. But, we have to remove 6 from that list; so if you add 1 + 2 + 3; you get 6! So, 6 is a perfect number.

// Problem Statement: Write a program to find all perfect numbers between 1 and given number N.

// Interesting tidbits: Check out this interesting relationship between Perfect Numbers and Mersenne Primes:

// www.youtube.com/watch?v=T0xKHwQH-4I

### 4. ~, > and + css selectors

https://techbrij.com/css-selector-adjacent-child-sibling

###5. how to display html5 elements in older browser by passing elements
To display HTML5 elements in older browsers that may not recognize them natively, you can use a technique called "element passing" or "element shimming". This involves creating JavaScript or CSS fallbacks for HTML5 elements to ensure they are displayed and styled properly in older browsers.

Here's an example of how you can achieve this using JavaScript for a few common HTML5 elements:

 `     	<!DOCTYPE html>`

      	`<html lang="en">`

      	`<head>`
        	`<meta charset="UTF-8">`
        	`<title>HTML5 Element Shimming</title>`
        	`<script>`
          	`// JavaScript to create HTML5 element fallbacks for older browsers`
          	`document.createElement('header');`
          	`document.createElement('nav');`
          	`document.createElement('section');`

          	`document.createElement('article');`
         	 `document.createElement('aside');`
          	`document.createElement('footer');`
        	`</script>`
        	`<style>`
          	`/* CSS for HTML5 elements */`
         	 `header, nav, section, article, aside, footer {`
           	 `display: block;`
          	`}`
        	`</style>`
      	`</head>`
      	`<body>`
        	`<!-- HTML5 structure -->`
        	`<header>`
         	 `<h1>Main Header</h1>`
       	 `</header>`
        	`<nav>`
          	`<ul>`
           	 `<li><a href="#">Link 1</a></li>`
          	  `<li><a href="#">Link 2</a></li>`
            	`<li><a href="#">Link 3</a></li>`
         	 `</ul>`
        	`</nav>`
        	`<section>`
          	`<h2>Section Title</h2>`
        	  `<p>This is a section.</p>`
        	`</section>`
        	`<footer>`
          	`<p>Copyright &copy; 2024</p>`
        	`</footer>`
      	`</body>`
      	`</html>`



### 6. How to give styles to mobile devices without media queries
@supports (not (hover: hover)) {

  /* CSS rules here will only apply to devices without hover support */
  /* For example, touchscreens or devices with limited interaction */
  /* You can define styles like font-size, padding, etc., here */
  body {
    font-size: 16px;
    color: red
  }
}

While media queries are the most common and effective way to apply styles specifically for mobile devices, there are a few alternative approaches you can consider:

Viewport-relative units: Use viewport-relative units like vw (viewport width) and vh (viewport height) to make elements responsive to the size of the viewport. This can help create layouts that adjust dynamically to different screen sizes without the need for media queries.
CSS Grid and Flexbox: CSS Grid and Flexbox are powerful layout tools that provide a flexible and responsive way to arrange elements on the page. By using these layout models, you can create designs that adapt well to mobile screens without relying heavily on media queries.

Conditional CSS: Some server-side technologies allow you to conditionally include CSS based on factors like device type, screen size, or user agent. While this approach is less common and may require more complex setup, it can be useful in certain situations where media queries are not suitable.
JavaScript-based solutions: While not recommended for styling purposes due to performance considerations, JavaScript can be used to dynamically apply styles based on various factors such as screen size, device orientation, or user interactions. However, this approach should be used sparingly and only when other methods are not feasible.

Progressive Enhancement: Design your website with a **mobile-first approach**, focusing on delivering a solid experience for mobile users by default. Then, use CSS enhancements for larger screens rather than relying on media queries to strip away styles for smaller screens.
Conditional comments (for older IE versions): In older versions of Internet Explorer, conditional comments can be used to include specific CSS files or stylesheets based on the browser version or platform. While not directly related to mobile styling, it's an alternative approach for targeting specific browsers or devices.

These alternative approaches can be useful in certain scenarios, but media queries remain the standard and most widely supported method for creating responsive designs for mobile devices. It's generally recommended to use media queries whenever possible for styling based on screen size and device characteristics.



