@media ___ give the screen type ___

The screen types are as follows:
1. @media screen - for all screens desktop and mobile devices
2. @media print - to give classes while printing a page
3. @media speech and 
4. @media all and  (all the above devices will be considered and @media only will default it to all) 
5. @media (orientation: landscape) and (orientation: portrait) and (max-width:500px)

examples 
so anything with less than 500px will get the below style

`    @media screen (max-width:500px){`
   `body{`
      `color: red`
    `}`
   `}`

@media print{
  body{
color:#000
}
}
// now here if body is at the last only the last style will be considered. It is reading from top to bottom and it's always going to be the bottom selector if the selectors have same specificity

body{
color: blue  
}