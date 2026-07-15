# Fast React Pizza Co. 🍕

**Architectural Focus:** This project was built specifically to master the absolute core fundamentals of React: **Functions, Objects, and Props**. Instead of hardcoding the HTML/JSX, the application relies on an array of JavaScript *objects* containing the menu data. This data is mapped and passed down as *props* to reusable *functional components*, demonstrating how to build scalable, data-driven user interfaces.

## 🚀 Features
* **Data-Driven UI:** The entire menu is dynamically rendered by mapping over an array of data objects, making it incredibly easy to add or remove items without touching the core UI code.
* **Component Reusability:** Uses modular functional components (like a reusable `<Pizza />` component) that accept specific props to display unique images, titles, ingredients, and prices.
* **Conditional Rendering:** Intelligently checks the passed-down props to see if a pizza is available. If it is unavailable, the component automatically applies a grayscale CSS class to the image and swaps the numerical price for a "SOLD OUT" badge.
* **Dynamic Time Logic:** Uses JavaScript functions to calculate the user's current local time against the restaurant's opening and closing hours, automatically updating the footer message and conditionally rendering the "Order" button.

## 🛠️ Built With
* React (Functional Components)
* JavaScript (ES6+ Objects, Array Methods, and Destructuring)
* Vanilla CSS

## 💻 Visual Walk-through

<p align="center">
<b>The Dynamic Menu:</b> <br/>
The main interface displaying the company header and the generated grid of pizza components, all populated by passing object data down as props.<br/>
<img src="assets/pizza_1.png" height="80%" width="80%" alt="Fast React Pizza Menu Top"/>
<br />
<br />
<b>Conditional Rendering in Action:</b> <br/>
Scrolling down reveals the "Pizza Salamino", which demonstrates conditional UI by greying out the image and displaying "SOLD OUT" based on its specific object properties. It also shows the dynamic footer logic.<br/>
<img src="assets/pizza_2.png" height="80%" width="80%" alt="Fast React Pizza Menu Bottom"/>
</p>
