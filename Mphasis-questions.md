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

### 5. How to give styles to mobile devices with media queries

