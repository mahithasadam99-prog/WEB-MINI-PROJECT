# PageTurners – Online Book Store

PageTurners is a simple, reader-friendly online bookstore website interface built with **HTML5** and **CSS3**. It allows visitors to explore featured books, browse book categories, and view basic information about the bookstore.

> **Project type:** Frontend web development mini-project  
> **Current version:** Static website (HTML and CSS only)

## Features

- **Home section:** Introduces PageTurners with a welcome message and bookstore image.
- **Navigation bar:** Links to Home, Books, Categories, About, and Contact sections.
- **Featured books:** Displays six sample books with cover images, titles, authors, and prices.
- **Book categories:** Includes Fiction, Science, Technology, History, Self-Help, and Literature.
- **About section:** Explains the purpose of the bookstore interface.
- **Contact section:** Displays sample email, phone, and address details.
- **Responsive layout:** Uses CSS media queries to adapt the layout for tablet and mobile screens.
- **Hover effects:** Adds visual feedback to navigation links and book/category cards.

## Technologies Used

- **HTML5** – page structure and content.
- **CSS3** – styling, layout, transitions, hover effects, and responsive design.
- **CSS Flexbox** – alignment of navigation, hero content, and contact items.
- **CSS Grid** – layout of featured books and categories.

## Project Structure

```text
PageTurners/
├── index.html
└── images/
    ├── bookstore-interior.jpg
    ├── book-alchemist.jpg
    ├── book-atomic-habits.jpg
    ├── book-brief-history-time.jpg
    ├── book-clean-code.jpg
    ├── book-sapiens.jpg
    └── book-wings-of-fire.jpg
```

The image filenames shown above are the paths referenced in the HTML source. Make sure the image files are placed inside the `images` folder and that their names match the source code.

## How to Run the Project

1. Download or clone this project to your computer.
2. Open the project folder in Visual Studio Code or another code editor.
3. Check that the `images` folder contains the image files referenced by `index.html`.
4. Open `index.html` in a web browser.

No backend server, database, package installation, or build command is required for the current static version.

## Website Sections

| Section | Description |
|---|---|
| Home | Welcome message, introduction, and bookstore image |
| Books | Six featured book cards with authors and prices |
| Categories | Six book categories with short descriptions |
| About | Information about the PageTurners interface |
| Contact | Sample contact information |
| Footer | Repeated navigation links and project note |

## Responsive Design

The website includes two CSS breakpoints:

- **At 900px and below:** The featured-book and category grids display two columns, and the hero content changes to a vertical layout.
- **At 600px and below:** The navigation links can wrap, and the featured-book and category grids display one column.

## Current Limitations

This project is currently a static frontend interface. The following features are **not implemented**:

- Functional Add to Cart behaviour.
- Book search, filtering, or sorting.
- User registration and login.
- Backend/API integration.
- Database storage.
- Order placement and order tracking.
- Online payment processing.

The contact information and book prices in the source are sample demonstration content.

## Future Enhancements

- Add JavaScript-based book search, filtering, and sorting.
- Implement a working shopping cart and price calculation.
- Add user registration and login.
- Build a backend using Node.js/Express or Python with Django/FastAPI.
- Connect a database such as MySQL or MongoDB.
- Add checkout and secure payment integration.
- Create an administrator dashboard for managing books.
- Add reviews, ratings, and a wishlist.

## Learning Outcomes

By developing this project, a student can practise:

- Creating semantic page structure with HTML5.
- Styling webpages with CSS3.
- Building layouts with Flexbox and CSS Grid.
- Using hover effects and CSS transitions.
- Applying media queries for responsive design.
- Organizing a small frontend project and its image assets.

## Author

**Name:** [Your Name]  
**Roll Number:** [Your Roll Number]  
**Department:** [Your Department]  
**Institution:** [Your College Name]

## License

This project was created for educational and academic mini-project purposes. Add a license file if you intend to distribute or reuse the project publicly.
