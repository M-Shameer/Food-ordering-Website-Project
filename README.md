# Shakan Foods: Food Ordering Website

My first university project: a responsive, front-end only food ordering website built with
HTML, CSS, JavaScript and Bootstrap 5. No backend, so everything runs in the browser.

**Stack:** HTML5 · CSS3 · JavaScript · Bootstrap 5.3

## Page structure

```mermaid
flowchart LR
    N[Navbar] --> H[Home<br/>hero]
    N --> M[Menu<br/>dishes + prices]
    N --> FB[Feedback<br/>customer reviews]
    N --> AB[About]
    N --> O[Order<br/>order form]
    N --> OF[Special offers]
    N --> C[Contact<br/>contact form]
```

## Order form logic

```mermaid
flowchart TB
    A[Customer picks a dish<br/>and a quantity] --> B[calculateTotal<br/>price x quantity]
    B --> T[Total updates live]
    T --> S[Submit]
    S --> V{Form valid?<br/>name, phone, dish, quantity}
    V -- no --> E[Browser validation /<br/>'Please enter valid order details']
    V -- yes --> CF[Confirmation shows name, phone,<br/>dish, quantity and total]
    CF --> R[Reset clears the form<br/>and sets total to 0]
```

## Contact form logic

```mermaid
flowchart LR
    A[Visitor fills the contact form] --> B{Valid?}
    B -- no --> C[Browser shows the missing fields]
    B -- yes --> D[Success message appears]
    D --> E[Reset hides the message]
```

## Project structure

```
Food-ordering-Website-Project/
├── food ordering.html   # all sections of the site
├── food.css             # custom styles
├── food.js              # live total, order and contact form handling
└── pics/                # images
```

## How to run

Download the repo and open `food ordering.html` in a browser.

## Author

**Muhammad Shameer** · [GitHub](https://github.com/M-Shameer) · [LinkedIn](https://www.linkedin.com/in/muhammad-shameer-dev)
