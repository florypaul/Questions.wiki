1. **Static** - Position is set to **static** by default. It makes all the elements simply follow the html flow

2. **Relative** - also works as static but it will allow us to change the top, let, right and bottom of the element and the child element will **overflow** the parent element/ overflow the document flow causing overlap on other elements, _so we never use top,let,right,bottom on relative positioned element_

3. **Absolute** - The document complete ignores the absolutely positioned elements from the html flow. this is used when you want to stick something at a specified position and don't want anything else to move, example is search input having search autocomplete positioned absolute. It can be aligned using top, left, bottom and right

4. **Fixed** - fixed also works like absolute but completely ignores the relative parent. It positions to the document of the html page and sticks there and does not change it's position on scroll, give height to check it. It can be aligned using top, left, bottom and right

5. **Sticky** - Sticky position is a combination of both relative and fixed position. It will appear as given in the original html flow but when you scroll the page and as soon as the element hits the top of the page, it will act as fixed positioned element
