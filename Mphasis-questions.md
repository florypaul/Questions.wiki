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

2. How do you check performance of a function 

`    we can use performance.now() to check the function performance `

    `const start = performance.now();`

    `// Perform some task that you want to measure the duration of`

    `const end = performance.now();`
    `const duration = end - start;`

    `console.log("Duration:", duration, "milliseconds");`
