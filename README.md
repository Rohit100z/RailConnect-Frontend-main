# 🚂 RailConnect Frontend

A modern, responsive React + Vite frontend for a comprehensive railway reservation system. This application provides users with an intuitive interface to browse trains, book tickets, manage reservations, and track waitlists, while offering administrators a powerful analytics dashboard.

![React](https://img.shields.io/badge/React-19-blue?style=flat-square&logo=react)
![Vite](https://img.shields.io/badge/Vite-7-9467FF?style=flat-square&logo=vite)
![Node](https://img.shields.io/badge/Node-18%2B-green?style=flat-square&logo=node.js)
![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square)

---

## ✨ Features

### 👤 Passenger Features
- **User Authentication** - Secure login and registration
- **Profile Management** - Update personal information and password
- **Train Browsing** - View available trains with real-time availability and pricing
- **Ticket Booking** - Easy-to-use booking flow with seat selection
- **Waitlist Management** - Track and manage waitlist positions
- **My Bookings** - View all bookings with detailed status information
- **Booking Cancellation** - Cancel bookings with one click

### 👨‍💼 Admin Features
- **Occupancy Analytics** - Real-time train occupancy insights
- **Booking Statistics** - Detailed breakdown of bookings by train and route
- **System Monitoring** - View overall platform metrics

---

## 🛠️ Tech Stack

- **Frontend Framework:** React 19 with Vite 7
- **Routing:** React Router v7
- **State Management:** Context API
- **UI Components:** React Icons
- **Mapping:** Leaflet
- **Code Quality:** ESLint
- **Package Manager:** npm

---

## 🚀 Quick Start

### Prerequisites
- Node.js 18 or higher
- npm 9 or higher
- Backend server running (see [RailConnect Backend](https://github.com/your-org/railconnect-backend))

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/your-username/railconnect-frontend.git
   cd railconnect-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   ```
   Update `.env` with your backend URL:
   ```env
   VITE_BACKEND_URL=http://localhost:5000
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

---

## 📝 Available Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Vite development server |
| `npm run build` | Create production build |
| `npm run preview` | Preview production build locally |
| `npm run lint` | Run ESLint to check code quality |

---

## 📂 Project Structure

```
src/
├── pages/               # Page components (Login, Home, MyBookings, Admin, etc.)
├── components/          # Reusable UI components
│   ├── Header.jsx
│   ├── CustomDropdown.jsx
│   ├── PopUp.jsx
│   ├── ProtectedRoute.jsx
│   └── AutoRedirect.jsx
├── assets/              # Static assets (images, icons)
├── GlobalContext.jsx    # Global state management
├── App.jsx              # Root application component
├── main.jsx             # Entry point
└── index.css            # Global styles
```

---

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the root directory with the following:

```env
# Backend API URL
VITE_BACKEND_URL=http://localhost:5000

# Optional: Frontend URL (for CORS)
VITE_FRONTEND_URL=http://localhost:5173
```

### CORS & Authentication

- Ensure the backend server allows requests from your frontend URL
- If using cookie-based authentication, verify CORS credentials are enabled
- Update backend CORS settings if running on different domains

---

## 🔐 Authentication

The application uses session-based authentication:
- User credentials are validated against the backend
- Session tokens are stored securely
- Protected routes require valid authentication
- Auto-redirect for unauthorized access

---

## 📱 Responsive Design

- Fully responsive layout optimized for mobile, tablet, and desktop
- CSS modules for component-scoped styling
- Flexible navigation with custom dropdown components

---

## 🎨 Component Overview

| Component | Purpose |
|-----------|---------|
| `Header` | Navigation bar with user info and logout |
| `CustomDropdown` | Reusable dropdown for filters and selections |
| `PopUp` | Modal dialogs for confirmations and alerts |
| `ProtectedRoute` | Route guard for authenticated pages |
| `AutoRedirect` | Automatic redirection based on auth status |

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📋 Prerequisites for Backend Integration

This frontend works with the **RailConnect Backend**. Ensure your backend has:

- User authentication endpoints (login, register, logout)
- Train data endpoints (list, search, filter)
- Booking endpoints (create, cancel, view)
- Admin endpoints (statistics, analytics)

---

## 🐛 Troubleshooting

**Issue:** CORS errors
- **Solution:** Check `VITE_BACKEND_URL` in `.env` matches your backend URL
- Verify backend CORS settings allow requests from your frontend URL

**Issue:** Authentication failures
- **Solution:** Ensure backend is running and accessible
- Check that credentials are correct
- Verify cookies/sessions are enabled if using cookie-based auth

**Issue:** Blank page or build errors
- **Solution:** Run `npm install` to ensure all dependencies are installed
- Clear `.vite` cache: `rm -rf node_modules/.vite` (or `rmdir node_modules\.vite` on Windows)
- Run `npm run build` to check for build errors

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 📞 Support

For issues, questions, or suggestions, please open an [GitHub Issue](https://github.com/your-username/railconnect-frontend/issues).

---

## 🙌 Acknowledgments

- Built with [React](https://react.dev)
- Powered by [Vite](https://vitejs.dev)
- Icons from [React Icons](https://react-icons.github.io/react-icons)

---

**Made with ❤️ for seamless railway bookings**
