# Personal Blog Application

A modern, responsive blog application built with React and Vite, featuring a clean design and dynamic content management.

## 🌟 Features

### 📝 Content Management
- **Dynamic Blog Posts**: JSON-based content system with rich blog posts
- **Featured Posts**: Highlighted content on the homepage
- **Categories**: Organized content categorization
- **Search Functionality**: Real-time search across blog titles, excerpts, and categories
- **Pagination**: Efficient content browsing with paginated blog lists

### 🎨 User Interface
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Modern Layout**: Clean, professional design with card-based layouts
- **Interactive Elements**: Hover effects, transitions, and smooth animations
- **Sidebar Features**: Categories, recent posts, tags, and search
- **Dynamic Image Galleries**: Support for multiple images per blog post

### 📧 Contact System
- **Email Integration**: EmailJS integration for contact form submissions
- **Form Validation**: Built-in form validation and error handling
- **Responsive Contact Form**: Professional contact page with social links

### 🧭 Navigation
- **React Router**: Single-page application routing
- **Sticky Header**: Fixed navigation with mobile hamburger menu
- **Footer**: Complete footer with social links and newsletter signup

## 🚀 Tech Stack

### Frontend
- **React 19.1.0** - Modern React with hooks
- **React Router DOM 7.5.3** - Client-side routing
- **Vite 6.3.5** - Fast build tool and development server
- **Tailwind CSS 4.1.5** - Utility-first CSS framework

### Additional Libraries
- **EmailJS Browser 4.4.1** - Email service integration
- **ESLint** - Code linting and formatting

### Development Tools
- **Vite** - Build tool and dev server
- **ESLint** - Code quality and consistency
- **React Hooks** - Modern React patterns

## 📁 Project Structure

```
src/
├── components/
│   ├── blog/
│   │   ├── BlogCard.jsx       # Individual blog post card
│   │   ├── BlogList.jsx       # List of blog posts with pagination
│   │   └── FeaturedPost.jsx   # Featured post component
│   └── layout/
│       ├── Header.jsx         # Navigation header
│       ├── Footer.jsx         # Footer with links
│       └── Sidebar.jsx        # Sidebar with search and categories
├── pages/
│   ├── HomePage.jsx           # Main landing page
│   ├── BlogPage.jsx           # Individual blog post page
│   ├── AboutPage.jsx          # About page
│   └── ContactPage.jsx        # Contact form page
├── App.jsx                    # Main application component
└── main.jsx                   # Application entry point

public/
├── data/
│   └── blogs.json            # Blog content data
└── images/
    └── README.md             # Image documentation
```

## 🛠️ Installation & Setup

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation Steps

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd blog3
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure EmailJS (Optional)**
   - Sign up at [EmailJS](https://www.emailjs.com/)
   - Replace placeholder values in `src/pages/ContactPage.jsx`:
     ```javascript
     emailjs.init('YOUR_EMAILJS_PUBLIC_KEY')
     // ...
     'YOUR_SERVICE_ID',
     'YOUR_TEMPLATE_ID',
     ```

4. **Start development server**
   ```bash
   npm run dev
   ```

5. **Open in browser**
   - Navigate to `http://localhost:5173`

## 📋 Available Scripts

### Development
```bash
npm run dev          # Start development server
npm run preview      # Preview production build locally
```

### Production
```bash
npm run build        # Build for production
```

### Code Quality
```bash
npm run lint         # Run ESLint for code quality checks
```

## 📊 Data Management

### Blog Content Structure
Blog posts are stored in `public/data/blogs.json` with the following structure:

```json
{
  "id": 1,
  "slug": "unique-post-slug",
  "title": "Blog Post Title",
  "excerpt": "Brief description of the post",
  "featured": true,
  "date": "2024-03-15",
  "readTime": 8,
  "category": "Category Name",
  "coverImage": "https://example.com/image.jpg",
  "gallery": ["image1.jpg", "image2.jpg"],
  "content": [
    {
      "type": "paragraph",
      "text": "Paragraph content"
    },
    {
      "type": "image",
      "src": "image.jpg",
      "alt": "Alt text",
      "caption": "Image caption"
    },
    {
      "type": "quote",
      "text": "Quote text",
      "author": "Author Name"
    }
  ],
  "author": {
    "name": "Author Name",
    "role": "Author Role",
    "avatar": "avatar.jpg"
  }
}
```

### Content Types Supported
- **Paragraphs** - Regular text content
- **Images** - Images with captions and alt text
- **Quotes** - Formatted quotes with attribution
- **Image Galleries** - Multiple images per post

## 🎨 Design Features

### Visual Elements
- **Color Scheme**: Rose/Pink primary colors with slate grays
- **Typography**: Clean, readable fonts with proper hierarchy
- **Cards**: Consistent card-based design throughout
- **Animations**: Subtle hover effects and transitions

### Responsive Design
- **Mobile-First**: Optimized for mobile devices
- **Breakpoints**: Responsive design for all screen sizes
- **Touch-Friendly**: Mobile-optimized navigation and interactions

## 🔧 Customization

### Adding New Blog Posts
1. Edit `public/data/blogs.json`
2. Add new blog object with required fields
3. Include images in the gallery array
4. Content supports paragraphs, images, and quotes

### Styling Customization
- Modify Tailwind classes in components
- Update color scheme by changing Tailwind color classes
- Customize animations and transitions

### Adding New Pages
1. Create new component in `src/pages/`
2. Add route in `src/App.jsx`
3. Update navigation in `src/components/layout/Header.jsx`

## 🌐 Deployment

### Build for Production
```bash
npm run build
```

### Deployment Options
- **Vercel**: Recommended for React/Vite applications
- **Netlify**: Static site hosting with continuous deployment
- **GitHub Pages**: Free hosting for static sites
- **Traditional Hosting**: Upload `dist/` folder to web server

### Environment Variables
For production deployment, set up environment variables for:
- EmailJS configuration
- Any external API keys

## 🤝 Contributing

### Development Guidelines
1. Follow ESLint configuration for code style
2. Use functional components with hooks
3. Maintain responsive design patterns
4. Keep components modular and reusable

### Code Quality
- Run `npm run lint` before committing
- Follow consistent naming conventions
- Add comments for complex logic
- Test responsive design on multiple devices

## 📝 Content Guidelines

### Blog Post Best Practices
- Use descriptive titles and excerpts
- Include relevant categories and tags
- Optimize images for web performance
- Write engaging, readable content

### Image Requirements
- **Cover Images**: 800x600px recommended
- **Gallery Images**: 800x600px recommended
- **Avatars**: 150x150px recommended
- **Format**: JPG, PNG, or WebP

## 🔒 Current Configuration

### Placeholder Content
The application currently uses:
- **Author**: John Doe (placeholder name)
- **Images**: Picsum Photos placeholder service
- **Email**: Placeholder EmailJS configuration
- **Content**: Sample blog posts with generic topics

### Ready for Customization
- Replace placeholder content with your own
- Update author information throughout the application
- Configure EmailJS with your own service details
- Add your own images and content

## 📞 Support

For questions or issues:
1. Check the existing code structure and comments
2. Review the component props and data flow
3. Ensure all dependencies are properly installed
4. Verify EmailJS configuration for contact form functionality

---

**Note**: This is a template blog application with placeholder content. Customize the content, styling, and configuration to match your personal brand and requirements.