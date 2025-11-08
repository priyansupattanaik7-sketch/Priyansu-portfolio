# Portfolio Website

A modern, responsive portfolio website featuring a clean design with navigation, hero section, projects showcase, and a contact form with client-side validation.

## Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Mobile-Friendly Navigation**: Hamburger menu for mobile devices
- **Hero Section**: Eye-catching gradient hero section with call-to-action
- **Projects Section**: Showcase your work with project cards
- **Contact Form**: Fully validated contact form with real-time error messages
- **Smooth Animations**: Subtle animations and hover effects throughout

## File Structure

```
Priyansu portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript for navigation and form validation
└── README.md           # Project documentation
```

## Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **JavaScript (Vanilla)**: Form validation and mobile menu functionality
- **No Dependencies**: Pure HTML, CSS, and JavaScript - no frameworks or build tools required

## How to Run Locally

Since this is a static website with no dependencies, you can run it locally using several methods:

### Method 1: Direct File Opening (Simplest)

1. Navigate to the project folder
2. Double-click on `index.html` to open it in your default web browser
3. The website will load directly in your browser

**Note**: Some features (like smooth scrolling to anchors) may work better with a local server.

### Method 2: Using Python's Built-in Server

If you have Python installed:

1. Open a terminal/command prompt
2. Navigate to the project directory:
   ```bash
   cd "C:\Users\ASUS-PC\Priyansu portfolio"
   ```
3. Start a local server:

   **For Python 3:**
   ```bash
   python -m http.server 8000
   ```

   **For Python 2:**
   ```bash
   python -m SimpleHTTPServer 8000
   ```

4. Open your browser and visit:
   ```
   http://localhost:8000
   ```

### Method 3: Using Node.js http-server

If you have Node.js installed:

1. Install `http-server` globally (one-time setup):
   ```bash
   npm install -g http-server
   ```

2. Navigate to the project directory:
   ```bash
   cd "C:\Users\ASUS-PC\Priyansu portfolio"
   ```

3. Start the server:
   ```bash
   http-server -p 8000
   ```

4. Open your browser and visit:
   ```
   http://localhost:8000
   ```

### Method 4: Using VS Code Live Server Extension

If you're using Visual Studio Code:

1. Install the "Live Server" extension from the VS Code marketplace
2. Right-click on `index.html` in the file explorer
3. Select "Open with Live Server"
4. The website will automatically open in your browser with live reload

### Method 5: Using PHP Built-in Server

If you have PHP installed:

1. Open a terminal/command prompt
2. Navigate to the project directory:
   ```bash
   cd "C:\Users\ASUS-PC\Priyansu portfolio"
   ```
3. Start the server:
   ```bash
   php -S localhost:8000
   ```
4. Open your browser and visit:
   ```
   http://localhost:8000
   ```

## Browser Compatibility

This website is compatible with all modern browsers:
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Customization

### Updating Project Cards

Edit the project cards in `index.html` (lines 43-52):
```html
<div class="project-card">
    <h3>Your Project Title</h3>
    <p>Your project description here...</p>
    <a href="#" class="view-more-btn">View more</a>
</div>
```

### Changing Colors

Modify the color scheme in `styles.css`:
- Primary gradient: Lines 85-86 (hero section)
- Button colors: Line 194 (view more button), Line 219 (submit button)
- Accent colors: Various locations using `#3498db`, `#2c3e50`, etc.

### Updating Contact Form

The contact form validation logic is in `script.js`. The form currently shows a success message on submission. To connect it to a backend:

1. Replace the form submission handler in `script.js` (around line 100)
2. Add your API endpoint or form submission service

## Troubleshooting

### Form Not Working
- Ensure `script.js` is properly linked in `index.html`
- Check browser console for JavaScript errors
- Verify all form field IDs match between HTML and JavaScript

### Styles Not Loading
- Verify `styles.css` is in the same directory as `index.html`
- Check that the link tag in `index.html` points to `styles.css`
- Clear browser cache and reload

### Navigation Menu Not Working on Mobile
- Ensure `script.js` is loaded
- Check that the menu toggle button and nav links have correct IDs
- Test in browser's responsive design mode

## License

This project is open source and available for personal and commercial use.

## Contact

For questions or suggestions, feel free to reach out through the contact form on the website!

