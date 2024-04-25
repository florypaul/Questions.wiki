1. var id = document.getElementById("giveid");

2. var parent = **_Array.from_**(document.getElementsByClassName("green")); // because this gives an array of elements

`       parent.forEach((item)=>{
  item.style.color="blue"
})`

3. const p = document.getElementByTagName("p");

4. const id = document.querySelector('#id') // give css id selector  will select only one element, it gets the first one it finds
   const el = document.querySelector('.classname')

5. const parent = document.querSelectorAll(".classname")  // will select all the elements with the class name 

`       parent.forEach((item)=>{
  item.style.color="blue"
})`

6. const parent = child.parentElement // this will give parent of the given child 

7. const grandparent = parent.parentElement // this will give above parents parent element

8. how to skip parent and find grand parent from child  - by using closest(), it will find the element upward (not downward like querySelector)
const grandparent = child.closest('.grandparentclass');

9. select sibling of child
const sibling = child.nextElementSibling

10. select previous sibling of child
const prevSibling = child.previousElementSibling
