# 🌤️ React Weather App

A dynamic and responsive weather application built with **React** and the **OpenWeatherMap API**. Get real-time weather information for any city in the world with a clean and intuitive user interface.

## ✨ Features

- 🔍 **Search by City** - Find weather information for any city globally
- 🌡️ **Real-time Data** - Fetch current weather conditions using OpenWeatherMap API
- 📱 **Responsive Design** - Works seamlessly on desktop, tablet, and mobile devices
- 🎨 **Beautiful UI** - Clean and modern interface with CSS styling
- ⚡ **State Management** - Efficient state lifting for component communication
- 🔄 **Conditional Rendering** - Dynamic content based on data availability
- 💾 **Persistent Display** - View weather details with organized information boxes

## 🛠️ Technologies Used

- **React** - JavaScript library for building user interfaces
- **Vite** - Next generation frontend build tool
- **OpenWeatherMap API** - Real-time weather data provider
- **CSS3** - Modern styling and responsive layouts
- **JavaScript (ES6+)** - Modern JavaScript features

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- A free **OpenWeatherMap API Key** - [Get one here](https://openweathermap.org/api)

## 🚀 Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/DurgaSravanthiP/react-weather-app.git
   cd react-weather-app
   ```

2. **Install dependencies:**

   ```bash
   npm install
   ```

3. **Add your OpenWeatherMap API Key:**
   - Open the project and locate where the API is being used
   - Replace the placeholder with your actual API key from [OpenWeatherMap](https://openweathermap.org/api)

4. **Start the development server:**

   ```bash
   npm run dev
   ```

5. **Open your browser:**
   - Navigate to `http://localhost:5173` (or the port shown in your terminal)

## 📁 Project Structure

```
react-weather-app/
├── public/              # Static files
├── src/
│   ├── components/
│   │   ├── SearchBox.jsx       # Search input component
│   │   ├── InfoBox.jsx         # Weather info display component
│   │   └── WeatherApp.jsx      # Main app component
│   ├── App.jsx                 # Root component
│   ├── App.css                 # App styling
│   ├── SearchBox.css           # SearchBox styling
│   ├── InfoBox.css             # InfoBox styling
│   ├── index.css               # Global styles
│   ├── main.jsx                # Entry point
│   └── assets/                 # Images and assets
├── package.json                # Dependencies and scripts
├── vite.config.js              # Vite configuration
└── README.md                   # Project documentation
```

## 💡 How to Use

1. **Search for a City:**
   - Type a city name in the search box
   - Press Enter or click the search button

2. **View Weather Information:**
   - Current temperature
   - Weather conditions (sunny, cloudy, rainy, etc.)
   - Humidity levels
   - Wind speed
   - And more!

3. **Try Different Cities:**
   - Search for multiple cities to compare weather
   - Get instant updates for any location

## 🔑 Getting Your API Key

1. Visit [OpenWeatherMap](https://openweathermap.org/api)
2. Sign up for a free account
3. Generate an API key
4. Copy your API key
5. Add it to your project where the API call is made

## 📦 Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run lint` - Run ESLint for code quality

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a new branch (`git checkout -b feature/YourFeatureName`)
3. Make your changes
4. Commit your changes (`git commit -m 'Add some feature'`)
5. Push to the branch (`git push origin feature/YourFeatureName`)
6. Open a Pull Request

## 📝 License

This project is open source and available under the **MIT License**. Feel free to use it for your projects!

## 📧 Contact

For questions or suggestions, feel free to reach out:

- **GitHub:** [@DurgaSravanthiP](https://github.com/DurgaSravanthiP)
- **Repository:** [react-weather-app](https://github.com/DurgaSravanthiP/react-weather-app)

## 🙏 Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for the weather API
- [React Documentation](https://react.dev/) for guidance
- [Vite](https://vitejs.dev/) for the build tool

---

**Made with ❤️ by Durga Sravanthi P**
