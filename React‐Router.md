Install react-router-dom

`import {BrowserRouter, Routes, Route} from "react-router-dom";`

 `<BrowserRouter>`
      `<Routes>`
      `<Route  element={<Layout/>}>`
          `<Route path="product" element={<Product/>}/>`
         `<Route path="product/:id" element={<ProductDetails/>}/>`
         `<Route path="category"  element={<CategoryNav/>}> // parent child`
          `<Route index element={<Category/>}/>`
           `<Route path="categorySub" element={<CategorySub/>}/>`
           `<Route path="cart" element={<Cart/>}/>`
        `</Route>`
         `</Route>`
      `</Routes>`
    `</BrowserRouter>`

`import { Link } from 'react-router-dom'`
`function Header(){`
    `return(`
        `<header>`
       `<nav>`
      `<Link to="/product">Product</Link>`
      `<Link to="/category">Category</Link>`
    `</nav>`
        `</header>`
    `)`
`}`

`export default Header`


`import Header from "./Header";`
`import { Outlet } from "react-router-dom"`
`function Layout(){`
    
    `return(`
        `<>`
        `<Header/>`
        `<Outlet />`
        `</>`
    `)`
`}`

`export default Layout;`


`import { Outlet, Link } from "react-router-dom"`

`function CategoryNav(){`
    `return(`
        `<>`
             `<nav>`
               `<Link to="/category">Category Dashboard </Link>`
            `<Link to="/category/categorySub">Sub </Link>`
            `<Link to="/category/cart">Cart </Link>`
        `</nav>`
        `<Outlet/>`
        `</>`
    `)`
`}`



**What is the primary reason to use a nested route?**

Nested routes are used in web applications to create a hierarchy of routes within a parent route. The primary reason to use nested routes is to organize and structure your application's UI components and content in a logical manner. This allows for better code organization, reusability, and modularity, especially in complex applications where different sections or pages may contain their own set of sub-pages or components.

**What is a "Layout Route"?**

A Layout Route refers to a route in a web application that is responsible for rendering the overall layout or structure of a page, including common elements such as headers, footers, navigation bars, and sidebars. Layout routes typically wrap around other routes or components, providing a consistent layout across multiple pages while allowing the content within the layout to change dynamically based on the current route or URL.

**What does the` <Outlet />` component do? When do you use it?**

The` <Outlet />` component is used in conjunction with nested routes in frameworks like React Router or Vue Router. It acts as a placeholder where child routes or components specified in the parent route will be rendered. You use the `<Outlet /> `component within the parent component's JSX to indicate where the child components should be rendered. Essentially, it allows you to define a layout or container component with nested routes, where the content of each nested route is dynamically inserted.

**What is an "Index Route"?**

An Index Route refers to the default route or landing page of a nested route hierarchy. In a nested routing setup, each parent route can have its own child routes, with one of these child routes designated as the index route. When users navigate to the parent route without specifying a specific child route in the URL, the content of the index route is displayed by default. This allows for the creation of default content or behavior for a particular section of the application.