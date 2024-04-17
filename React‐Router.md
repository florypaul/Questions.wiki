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