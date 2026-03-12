<div align="center">
  <img src="https://raw.githubusercontent.com/adithyayanamalamanda/AgriLink/main/docs/banner.png" alt="AgriLink Banner" width="100%" style="border-radius: 12px;" />
</div>

<h1 align="center">🌾 AgriLink</h1>

<p align="center">
  <strong>A modern, AI-powered agricultural marketplace connecting farmers with lands, equipment, workforce, and logistics.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/Vite-7-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind" />
  <img src="https://img.shields.io/badge/Status-Active-success?style=flat-square" alt="Status" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="License" /></a>
</p>

<p align="center">
  <a href="#-about-agrilink">About</a> •
  <a href="#-key-features">Features</a> •
  <a href="#-getting-started">Getting Started</a> •
  <a href="#-architecture--tech-stack">Architecture</a> •
  <a href="#-contributing">Contributing</a>
</p>

---

## 📖 About AgriLink

**AgriLink** is a comprehensive agriculture marketplace application built to streamline operations for modern farmers. In many regions, the agricultural supply chain is fragmented, making it difficult for farmers to easily access land for lease, rent heavy machinery, hire skilled labor, or book reliable transport for their harvest.

AgriLink bridges this gap by providing a unified, user-friendly platform. Beyond just a marketplace, AgriLink integrates real-time environmental data—such as hyper-local weather forecasts and live crop market prices—along with an AI advisor to help farmers make informed, data-driven decisions.

## ✨ Key Features

- **🌐 Comprehensive Marketplace**:
  - **Land Leasing**: Browse and lease verified agricultural land with detailed soil and geographic data.
  - **Equipment Rental**: Easily rent modern farming machinery (tractors, harvesters, drones) on demand.
  - **Skilled Labor**: Connect with verified, skilled agricultural workers for specific seasonal tasks.
  - **Transport & Logistics**: Book reliable transport services to get your harvest to the market efficiently.
- **🤖 AI Weather & Crop Advisor**: Uses geolocation to fetch real-time weather data and generates actionable, AI-driven farming advice (e.g., "Heavy rain likely — avoid spraying pesticides today").
- **📈 Live Market Intelligence**: View up-to-date mandi prices and market trends for major crops across different states.
- **🌍 Localization**: Seamless toggling between English and regional languages (e.g., Telugu) to ensure accessibility for all users.
- **🎙️ Voice Assistant**: Integrated voice capabilities for hands-free navigation and queries while in the field.
- **🎨 Premium User Experience**: A highly polished, responsive interface utilizing glassmorphism, fluid animations, and a modern design system.

---

## 🚀 Getting Started

Follow these instructions to get a copy of the project up and running on your local machine for development and testing purposes.

### Prerequisites

Ensure you have the following installed on your local machine:
- **Node.js** (v18.0.0 or higher recommended)
- **npm** (v9.0.0 or higher) OR **yarn**
- **Git**

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/adithyayanamalamanda/AgriLink.git
   cd AgriLink
   ```

2. **Install dependencies:**
   ```bash
   npm install
   ```
   *(Note: This project uses Vite, so installation is typically very fast.)*

3. **Start the development server:**
   ```bash
   npm run dev
   ```

4. **View the application:**
   Open your browser and navigate to the URL provided in your terminal (usually `http://localhost:5173`).

---

## 🏗 Architecture & Tech Stack

AgriLink is built on a modern, high-performance web stack to ensure speed, scalability, and an excellent developer experience.

### Frontend
- **Framework**: [React 19](https://react.dev/)
- **Build Tool**: [Vite 7](https://vitejs.dev/) - For lightning-fast Hot Module Replacement (HMR) and optimized unbundled builds.
- **Styling**: [Tailwind CSS 4](https://tailwindcss.com/) - Utility-first CSS for rapid, consistent UI development.
- **Routing**: [React Router v7](https://reactrouter.com/) - Client-side routing.
- **Animations**: [Framer Motion](https://www.framer.com/motion/) - For complex, physics-based page transitions and component animations.
- **Icons**: [Lucide React](https://lucide.dev/) - Beautiful, consistent icon set.
- **Components**: [Radix UI](https://www.radix-ui.com/) - Unstyled, accessible component primitives.
- **Data Visualization**: [Recharts](https://recharts.org/) - For dashboard analytics and charts.

### External APIs & Integrations
- **Open-Meteo API**: Fetches real-time, hyper-local weather forecasts without requiring API keys.
- **Nominatim (OpenStreetMap)**: Provides reverse geocoding to translate physical coordinates into readable location names.

---

## 📁 Repository Structure

```text
AgriLink/
├── public/                 # Static assets (favicons, etc.)
├── src/
│   ├── api/                # API client configuration and backend integrations
│   ├── assets/             # Images, fonts, and other local assets
│   ├── components/         # Reusable UI components (buttons, cards, modals)
│   ├── i18n/               # Internationalization (language dictionaries and context)
│   ├── lib/                # Utility functions and helpers
│   ├── pages/              # Primary route components (Home, Lands, Dashboard, etc.)
│   ├── App.jsx             # Root application component and routing setup
│   ├── index.css           # Global stylesheet and Tailwind directives
│   └── main.jsx            # Application entry point
├── package.json            # Project metadata and dependencies
├── tailwind.config.js      # Tailwind CSS configuration
└── vite.config.js          # Vite configuration
```

---

## 🤝 Contributing

We welcome contributions to AgriLink! Whether it's reporting a bug, suggesting a feature, or writing code, your help is appreciated.

1. **Fork the Project**
2. **Create your Feature Branch** (`git checkout -b feature/AmazingFeature`)
3. **Commit your Changes** (`git commit -m 'Add some AmazingFeature'`)
4. **Push to the Branch** (`git push origin feature/AmazingFeature`)
5. **Open a Pull Request**

Please ensure your code adheres to the existing style and includes appropriate tests where applicable.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for more information.

---

<div align="center">
  <p>Built to empower the future of agriculture.</p>
</div>
