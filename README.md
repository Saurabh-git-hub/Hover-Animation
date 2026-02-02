# Hover Animation 🎨

## Demo 🎬
![Project Demo](public\Hover-Animation.gif)
## Interactive Client Preview with Smooth Animations

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=white)


A stunning interactive showcase featuring smooth hover animations that reveal client logos with dynamic visual effects. This project demonstrates advanced animation techniques using GSAP to create a professional, engaging user experience.

- **[Live Demo](https://hover-animation-demo.vercel.app/)** - View the project in action
- **[GitHub Repository](https://github.com/Saurabh-git-hub/Hover-Animation)** - View source code

---

## ✨ Features

- **Interactive Hover Effects** - Smooth animations trigger on client name hover
- **Image Preview System** - Dynamic image loading and display with animations
- **Professional Design** - Clean, modern interface with custom typography
- **GSAP Animations** - Smooth, GPU-accelerated animations using GreenSock
- **Responsive Layout** - Optimized for all screen sizes and devices
- **Smooth Transitions** - Elegant clip-path animations for image reveals
- **Dynamic Scale Effects** - Images scale smoothly with easing functions
- **Event Handling** - Smart event management for seamless interactions
- **Custom Fonts** - Beautiful typography using DM Sans and DM Mono

---

## 🛠️ Technologies Used

| Technology | Version | Purpose |
|-----------|---------|---------|
| **HTML5** | - | Semantic markup structure |
| **CSS3** | - | Advanced styling and animations |
| **JavaScript (ES6+)** | - | Dynamic functionality and event handling |
| **GSAP** | 3.12.2+ | Professional-grade animation library |
| **Google Fonts** | - | DM Sans & DM Mono typography |

---

## 📦 Installation

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Basic knowledge of HTML, CSS, JavaScript
- Text editor or IDE

### Quick Start

1. **Clone the Repository**
   ```bash
   git clone https://github.com/Saurabh-git-hub/Hover-Animation.git
   cd Hover-Animation
   ```

2. **Install Dependencies (if using npm)**
   ```bash
   npm install
   ```

3. **Start Development Server**
   ```bash
   npm run dev
   ```
   Or simply open `index.html` in your browser

4. **Build for Production**
   ```bash
   npm run build
   ```

---

## 💡 Usage

1. Navigate to the project directory
2. Open `index.html` in your web browser
3. Hover over client names to see the animation effect
4. Images will appear in the preview section with smooth transitions
5. Move your mouse away to see the fade-out animation

### How to Customize

#### Add New Clients

Edit `index.html` and add a new client:
```html
<div class="client-name"><h1>Your Brand,</h1></div>
```

Then add the corresponding image as `img13.jpg` in the `public/` folder.

#### Modify Animation Timing

In `script.js`, adjust animation duration values:
```javascript
gsap.to(clientImgWrapper, {
  clipPath: "polygon(0% 0%, 100% 0%, 100% 100%, 0% 100%)",
  duration: 0.5,  // Change this value
  ease: "power2.out",
});
```

#### Change Styling

Modify `styles.css` to customize:
- Font sizes and weights
- Colors and backgrounds
- Spacing and layout
- Animation effects

---

## 📁 Project Structure

```
Hover-Animation/
├── index.html                  # Main HTML file
├── script.js                   # Animation logic with GSAP
├── styles.css                  # Styling and CSS
├── public/                     # Static assets
│   ├── img1.jpg               # Client logos (img1-img12)
│   ├── img2.jpg
│   ├── ...
│   └── img12.jpg
├── package.json               # Project metadata
├── README.md                  # Project documentation
└── .github/                   # GitHub configuration
```

---

## 🔧 How It Works

### Animation Flow

1. **Hover Detection** - Mouseover event listener on each client name
2. **Image Creation** - New DOM elements created dynamically
3. **Animation Sequence**:
   - **Clip Path Animation** - Image container reveals with 0.5s duration
   - **Opacity Transition** - Image fades in over 0.25s
   - **Scale Animation** - Image scales from 1.25 to 1 over 1.25s
4. **Hover Exit** - Mouseout triggers fade-out animation (0.5s)
5. **Cleanup** - Elements removed from DOM after animation

### Key Functions

**Client Hover Handler**
```javascript
clientNames.forEach((client, index) => {
  client.addEventListener("mouseover", () => {
    // Create and animate image
  });
});
```

**Mouse Out Handler**
```javascript
client.addEventListener("mouseout", (event) => {
  // Fade out and remove image
});
```

---

## 🎯 Customization Guide

### Modify Animation Easing

Replace `ease: "power2.out"` with other GSAP easing options:
- `"none"` - Linear
- `"power1.out"` - Light ease
- `"power2.out"` - Medium ease
- `"power3.out"` - Strong ease
- `"back.out"` - Bounce effect
- `"elastic.out"` - Spring effect

### Change Colors

Edit CSS variables in `styles.css`:
```css
body {
  background-color: #fff;  /* Change background */
}

h1 {
  color: #fff;  /* Change text color */
}
```

### Adjust Image Dimensions

Modify in `styles.css`:
```css
.client-img-wrapper {
  width: 400px;   /* Adjust width */
  height: 300px;  /* Adjust height */
}
```

### Update Typography

Change fonts in the Google Fonts import:
```css
@import url("https://fonts.googleapis.com/css2?family=YOUR_FONT");
```

---

## 🌐 Browser Support

| Browser | Support | Version |
|---------|---------|---------|
| Chrome | ✅ Full | Latest |
| Firefox | ✅ Full | Latest |
| Safari | ✅ Full | Latest |
| Edge | ✅ Full | Latest |
| Mobile Chrome | ✅ Full | Latest |
| Mobile Safari | ✅ Full | Latest |

---

## ⚡ Performance Optimization

- **GPU-Accelerated Animations** - GSAP uses transform & opacity for smooth performance
- **Event Delegation** - Efficient event handling with proper cleanup
- **Lazy Image Loading** - Images loaded only when needed
- **Optimized Assets** - Minimal dependencies for fast loading
- **No Build Tool Required** - Works with plain HTML, CSS, JS
- **CDN Delivery** - GSAP loaded from fast CDN

---

## 📝 Available Scripts

If using npm:

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

---

## 🎓 Learning Resources

- **[GSAP Documentation](https://greensock.com/docs/)** - Animation library docs
- **[MDN Web Docs](https://developer.mozilla.org/)** - Web API references
- **[CSS Tricks](https://css-tricks.com/)** - CSS tutorials and tips
- **[JavaScript Info](https://javascript.info/)** - JavaScript fundamentals

---

## 🐛 Troubleshooting

### Images Not Appearing
- Ensure image files are in the `public/` folder
- Check file naming follows pattern: `img1.jpg`, `img2.jpg`, etc.
- Verify image paths in browser console (F12)

### Animations Not Working
- Check that GSAP CDN link is loaded in HTML
- Verify browser console for JavaScript errors
- Ensure event listeners are properly attached

### Performance Issues
- Reduce animation duration values
- Check browser dev tools for bottlenecks
- Clear browser cache and reload

---

## 📄 License

This project is open source and available under the **MIT License**. Feel free to use, modify, and distribute this project for personal and commercial purposes.

```
MIT License

Copyright (c) 2024 Saurabh Chauhan

Permission is hereby granted, free of charge...
```

---

## 👨‍💻 Author

**Saurabh Chauhan**

<div align="center">

### Connect With Me

[![Portfolio](https://img.shields.io/badge/Portfolio-000?style=for-the-badge&logo=vercel&logoColor=white)](https://saurabh-s-w-e.vercel.app/)
[![GitHub](https://img.shields.io/badge/GitHub-000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Saurabh-git-hub)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/saurabhchauhan2000/)
[![Twitter](https://img.shields.io/badge/Twitter-1DA1F2?style=for-the-badge&logo=twitter&logoColor=white)](https://x.com/saurabh_10_12)

</div>

---

##  Acknowledgments

- **[GSAP (GreenSock)](https://greensock.com/)** - Professional animation library
- **[Google Fonts](https://fonts.google.com/)** - Beautiful typography
- **[GitHub](https://github.com/)** - Version control and hosting
- **Inspiration** - Modern web design and interactive experiences

---

<div align="center">

### Support This Project

⭐ **If you found this helpful, please give it a star!**

🍴 **Feel free to fork and contribute**

💬 **Share your feedback and suggestions**

---

**Made with ❤️ by Saurabh Chauhan**

*Keep coding, keep creating, keep learning!* 🚀

</div>
