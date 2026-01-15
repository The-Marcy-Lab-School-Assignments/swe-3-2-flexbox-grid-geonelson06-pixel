# Short Response Questions

Answer the following questions in 2-4 sentences each. Be specific and use vocabulary from the lessons.

## Question 1: Flexbox Basics

What is the difference between a **flex container** and a **flex item**? How do you make an element a flex container?

**Your Answer:**
A flex container is the parent element that controls the layout of its children, while flex items are the direct children inside that container. The flex container determines how flex items are aligned, spaced, and sized. An element becomes a flex container by applying display: flex to it.

## Question 2: Main Axis vs Cross Axis

In Flexbox, what is the **main axis** and what is the **cross axis**? How do `justify-content` and `align-items` work with these axes?

**Your Answer:**
The main axis is the primary direction that flex items flow, which is horizontal by default, while the cross axis runs perpendicular to it. justify-content controls spacing and alignment along the main axis. align-items controls alignment along the cross axis.

## Question 3: Flexbox vs Grid

When would you use **Flexbox** vs **CSS Grid**? Give an example of a layout that would be better suited for each.

**Your Answer:**
Flexbox is best for one-dimensional layouts, such as aligning items in a row or column like a navigation bar. CSS Grid is better for two-dimensional layouts where both rows and columns matter, such as a product gallery or dashboard. Flexbox focuses on content flow, while Grid focuses on overall layout structure.

## Question 4: The `fr` Unit

What does the `fr` unit do in CSS Grid? Explain what `grid-template-columns: 1fr 2fr 1fr` would create.

**Your Answer:**
The fr unit represents a fraction of the available space in a grid container. grid-template-columns: 1fr 2fr 1fr creates three columns where the middle column is twice as wide as the first and last columns. The space is divided proportionally based on these fractions.

## Question 5: Media Queries

What is a **media query** and why are they important for **responsive web design**? Write an example of a media query that applies styles for screens 768px and wider.

**Your Answer:**
A media query allows CSS styles to change based on screen size or device characteristics. They are important for responsive web design because they help layouts adapt to different screen sizes.

## Question 6: Mobile-First Design

What does **mobile-first design** mean? What are the benefits of taking a mobile-first approach versus a desktop-first approach?

**Your Answer:**
Mobile-first design means designing and styling for small screens first, then adding enhancements for larger screens using media queries. This approach improves performance and ensures essential content is accessible on all devices. It also leads to cleaner, more scalable CSS compared to desktop-first design.