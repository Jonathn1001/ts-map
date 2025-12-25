# TypeScript Google Maps Address Locator

A modern web application that allows users to search for addresses and display them on an interactive Google Maps interface. Built with TypeScript, this project demonstrates modern web development practices including type safety, environment configuration, and API integration.

## ✨ Features

- **Address Search**: Enter any address to find its location
- **Interactive Maps**: Powered by Google Maps API with custom markers
- **Type Safety**: Full TypeScript implementation with proper type definitions
- **Modern Bundling**: Webpack configuration with development server
- **Environment Variables**: Secure API key management using dotenv
- **Responsive Design**: Clean, user-friendly interface

## 🛠️ Technologies Used

- **TypeScript** - Type-safe JavaScript development
- **Google Maps API** - Interactive mapping and geocoding services
- **Google Geocoding API** - Convert addresses to coordinates
- **Axios** - HTTP client for API requests
- **Webpack** - Module bundling and development server
- **dotenv-webpack** - Environment variable management
- **CSS3** - Modern styling and responsive design

## 🚀 Getting Started

### Prerequisites

- Node.js (v14 or higher)
- npm or yarn
- Google Maps API key with Geocoding and Maps JavaScript API enabled

### Installation

1. **Clone the repository**

   ```bash
   git clone <your-repo-url>
   cd ts-map
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Set up environment variables**
   Create a `.env` file in the root directory:

   ```env
   GOOGLE_API_KEY=your_google_maps_api_key_here
   ```

4. **Start the development server**

   ```bash
   npm start
   ```

5. **Open your browser**
   Navigate to `http://localhost:8081`

## 🎯 How to Use

1. Enter any address in the search input field
2. Click "SEARCH ADDRESS" or press Enter
3. The application will:
   - Geocode the address using Google's Geocoding API
   - Display the location on an interactive Google Map
   - Place a marker at the found location
   - Zoom to an appropriate level for viewing

## 🏗️ Project Structure

```
├── src/
│   ├── app.ts          # Main application logic
│   └── env.d.ts        # TypeScript environment declarations
├── dist/               # Webpack build output
├── index.html          # Main HTML template
├── app.css            # Application styles
├── webpack.config.js   # Webpack configuration
├── tsconfig.json      # TypeScript configuration
├── package.json       # Dependencies and scripts
└── .env              # Environment variables (not in git)
```

## 🔧 Configuration

### TypeScript Configuration

The project uses strict TypeScript settings for maximum type safety:

- Strict type checking enabled
- Modern ES modules support
- Full type definitions for Google Maps API

### Webpack Setup

- Development server with hot reloading
- TypeScript compilation with ts-loader
- Environment variable injection via dotenv-webpack
- Source mapping for debugging

### Environment Variables

Environment variables are managed securely:

- Local `.env` file for development
- Webpack plugin injects variables at build time
- TypeScript declarations for type safety

## 🔑 API Key Setup

1. Visit the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable the following APIs:
   - Maps JavaScript API
   - Geocoding API
4. Create credentials (API key)
5. Add the API key to your `.env` file

## 🚦 Available Scripts

- `npm start` - Start development server with hot reloading
- `npm run build` - Build for production
- `npm test` - Run tests (to be implemented)

## 🔒 Security Considerations

- API keys are managed through environment variables
- Client-side code should use API key restrictions in Google Cloud Console
- Consider implementing rate limiting for production use

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the ISC License - see the package.json file for details.

## 🙏 Acknowledgments

- Google Maps Platform for the mapping services
- TypeScript team for the excellent tooling
- Webpack community for the bundling solution
