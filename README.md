# Inkwell-Inspired Image Gallery

An interactive, 3D image gallery built with vanilla JavaScript, featuring smooth animations, parallax effects, and immersive user interactions. This project creates a circular gallery layout where users can explore images through hover effects and click interactions.

## 🎨 Features

### Core Functionality
- **Circular Gallery Layout**: 25 image cards arranged in a perfect circle with 275px radius
- **Interactive Parallax Effects**: Mouse movement creates dynamic 3D parallax effects
- **Hover Interactions**: Cards flip, scale, and move when hovered over
- **Preview Mode**: Click any card to trigger a dramatic zoom-in animation with title reveal
- **Responsive Design**: Adapts seamlessly to different screen sizes

### Animation & Effects
- **Smooth 3D Transforms**: Cards rotate in 3D space with perspective effects
- **GSAP Animations**: Professional-grade animations using GreenSock Animation Platform
- **Split Text Effects**: Dynamic text animations for titles
- **60fps Performance**: Optimized with requestAnimationFrame for smooth interactions

### User Experience
- **Keyboard Support**: Press Escape to exit preview mode
- **Mobile Optimized**: Touch-friendly interactions for mobile devices
- **Smooth Transitions**: Fluid animations between states
- **Intuitive Navigation**: Easy-to-understand interaction patterns

## 🛠️ Technology Stack

- **Frontend**: Vanilla JavaScript (ES6+)
- **Build Tool**: Vite
- **Animations**: GSAP (GreenSock Animation Platform)
- **Styling**: Pure CSS with modern features
- **Images**: JPEG format with optimized loading

## 📁 Project Structure

```
component-28/
├── index.html              # Main HTML file
├── script.js               # Core JavaScript functionality
├── styles.css              # Styling and layout
├── collection.js           # Image data and metadata
├── package.json            # Dependencies and scripts
├── public/                 # Image assets
│   ├── img1.jpeg
│   ├── img2.jpeg
│   └── ... (20 images total)
└── README.md               # This file
```

## 🚀 Installation & Setup

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Local Development

1. **Clone or download the project**
   ```bash
   # If using git
   git clone <repository-url>
   cd component-28
   
   # Or simply navigate to the project directory
   cd component-28
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Start development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

4. **Open in browser**
   - The development server will start on `http://localhost:5173`
   - Open this URL in your browser to view the application

### Build for Production

1. **Create production build**
   ```bash
   npm run build
   # or
   yarn build
   ```

2. **Preview production build**
   ```bash
   npm run preview
   # or
   yarn preview
   ```

## 🌐 Server Deployment

### Option 1: Static Hosting (Recommended)

This application can be deployed to any static hosting service:

#### Netlify
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `dist`
4. Deploy automatically on push

#### Vercel
1. Connect your repository to Vercel
2. Framework preset: Vite
3. Deploy automatically on push

#### GitHub Pages
1. Run `npm run build`
2. Upload the `dist` folder contents to your repository
3. Enable GitHub Pages in repository settings

### Option 2: Traditional Web Server

1. **Build the project**
   ```bash
   npm run build
   ```

2. **Upload files**
   - Upload the entire `dist` folder contents to your web server
   - Ensure the server is configured to serve static files

3. **Server configuration**
   ```nginx
   # Nginx example
   server {
       listen 80;
       server_name your-domain.com;
       root /path/to/dist;
       index index.html;
       
       location / {
           try_files $uri $uri/ /index.html;
       }
   }
   ```

### Option 3: Docker Deployment

Create a `Dockerfile`:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

FROM nginx:alpine
COPY --from=0 /app/dist /usr/share/nginx/html
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Build and run:
```bash
docker build -t inkwell-gallery .
docker run -p 80:80 inkwell-gallery
```

## 📱 Browser Compatibility

- **Modern Browsers**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Mobile**: iOS Safari 14+, Chrome Mobile 90+
- **Features Used**: ES6 modules, CSS transforms, requestAnimationFrame

## 🎯 Usage Guide

### Desktop Interactions
- **Hover**: Move mouse over cards to see flip and scale effects
- **Click**: Click any card to enter preview mode
- **Mouse Movement**: Move mouse to create parallax effects
- **Escape**: Press Escape key to exit preview mode

### Mobile Interactions
- **Tap**: Tap any card to enter preview mode
- **Tap Outside**: Tap outside the preview to exit
- **Responsive**: Automatically scales for mobile screens

## 🔧 Configuration

### Customization Options

Edit `script.js` to modify these settings:

```javascript
const config = {
  imageCount: 25,        // Number of cards in the circle
  radius: 275,           // Circle radius in pixels
  sensitivity: 500,      // Hover effect sensitivity
  effectFalloff: 250,    // Hover effect falloff distance
  cardMoveAmount: 50,    // Card movement amount on hover
  lerpFactor: 0.15,      // Animation smoothness (0-1)
  isMobile: window.innerWidth < 1000, // Mobile breakpoint
};
```

### Adding New Images

1. Add image files to the `public/` directory
2. Update `collection.js` with new image data:

```javascript
const collection = [
  { title: "Your Title", img: "/your-image.jpeg" },
  // ... existing images
];
```

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**
   - Ensure all images are in the `public/` directory
   - Check file paths in `collection.js`

2. **Animations not smooth**
   - Check browser compatibility
   - Ensure hardware acceleration is enabled

3. **Build errors**
   - Clear `node_modules` and reinstall: `rm -rf node_modules && npm install`
   - Check Node.js version compatibility

4. **Deployment issues**
   - Ensure all files in `dist/` are uploaded
   - Check server configuration for static file serving

## 📄 License

This project is licensed under the ISC License.

## 👨‍💻 Credits

- **Created by**: Codegrid
- **Experiment**: 454
- **Dependencies**: GSAP, Three.js, Vite

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For issues, questions, or contributions, please open an issue in the repository or contact the development team.

---

**Note**: This application requires modern browser features and may not work on older browsers. For the best experience, use the latest version of Chrome, Firefox, Safari, or Edge.
