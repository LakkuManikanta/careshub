# Cancer Awareness & Support Website

A modern, responsive web application built with **React** and **Tailwind CSS** to promote cancer awareness and provide support resources.

## 🌟 Features

- **Responsive Design**: Works seamlessly on desktop, tablet, and mobile devices
- **Modern UI**: Beautiful gradient backgrounds and smooth animations
- **Contact Form**: Client-side contact form with form validation (no backend required)
- **Real-time Quote API**: Fetches inspirational quotes from a public API
- **Navigation**: Fixed header with smooth scrolling
- **SEO-friendly**: Semantic HTML structure

## 📋 Components

1. **Header** - Navigation bar with brand logo
2. **Hero Section** - Eye-catching banner with call-to-action buttons
3. **Quote Section** - Daily inspirational quotes fetched from Quotable API
4. **Contact Form** - Simple contact form with name, email, and message fields
5. **Footer** - Footer with links and information

## 🛠️ Tech Stack

- **React** 19.2.0 - UI library
- **Vite** - Build tool and development server
- **Tailwind CSS** - Utility-first CSS framework
- **Quotable API** - For fetching inspirational quotes

## 📦 Installation

1. **Clone or navigate to the project directory:**
   ```bash
   cd d:\task
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```

## 🚀 Getting Started

### Development Server

Start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`

### Build for Production

Create an optimized production build:

```bash
npm run build
```

### Preview Production Build

Preview the production build locally:

```bash
npm run preview
```

## 📱 Responsive Breakpoints

The site uses Tailwind CSS responsive classes:
- **Mobile**: Default styles
- **Tablet (md)**: `md:` prefix (768px+)
- **Desktop (lg)**: `lg:` prefix (1024px+)

## 🎨 Color Scheme

- **Primary**: Cancer Pink (`#e63f85`)
- **Dark**: Dark Gray (`#1a1a1a`)
- **White**: Accent color for contrast

## 🔗 API Integration

### Quotable API
- **Endpoint**: `https://api.quotable.io/random`
- **Tags**: courage, hope, strength
- **Usage**: Fetches random inspirational quotes on page load and when user clicks "Get New Quote"

## 📝 Form Submission

The contact form currently stores data in React state and shows a success message. To add backend functionality:

1. Modify the `handleSubmit` function in `ContactForm.jsx`
2. Add your API endpoint or service (e.g., Firebase, Netlify Forms, etc.)

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📄 Project Structure

```
d:\task\
├── src/
│   ├── components/
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── QuoteSection.jsx
│   │   ├── ContactForm.jsx
│   │   └── Footer.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── public/
├── index.html
├── package.json
├── tailwind.config.js
├── postcss.config.js
├── vite.config.js
└── README.md
```

## 🚀 Deployment

### Recommended Platforms:
- **Vercel**: Zero-config deployment for Vite apps
- **Netlify**: Drag-and-drop deployment
- **GitHub Pages**: Free static hosting
- **AWS Amplify**: Scalable hosting

### Example Vercel Deployment:
```bash
npm install -g vercel
vercel
```

## 💡 Customization

### Change Brand Colors
Edit `tailwind.config.js`:
```javascript
colors: {
  'cancer-pink': '#your-color',
  'cancer-dark': '#your-color',
}
```

### Add More Content Sections
Create new components in `src/components/` and import them in `App.jsx`

### Connect Real Backend
Replace the `handleSubmit` function in `ContactForm.jsx` with your backend API call

## 📚 Resources

- [React Documentation](https://react.dev)
- [Vite Documentation](https://vitejs.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com)
- [Quotable API](https://quotable.io)

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest features
- Submit pull requests

## 📞 Support

For questions or support regarding cancer awareness and resources, please contact official cancer organizations:
- [National Cancer Institute](https://www.cancer.gov)
- [American Cancer Society](https://www.cancer.org)

## 📄 License

This project is open source and available under the MIT License.

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) (or [oxc](https://oxc.rs) when used in [rolldown-vite](https://vite.dev/guide/rolldown)) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
