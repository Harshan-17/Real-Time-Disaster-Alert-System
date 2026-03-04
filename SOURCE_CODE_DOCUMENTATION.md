# Real-Time Disaster Alert System - Complete Source Code

## Project Structure
```
src/
├── app/
│   ├── App.tsx                      # Main application entry
│   ├── routes.ts                    # React Router configuration
│   ├── contexts/
│   │   └── AuthContext.tsx          # Authentication context
│   ├── data/
│   │   └── mockData.ts              # Mock data for Indian regions
│   ├── components/
│   │   ├── Header.tsx               # Navigation header
│   │   └── MapComponent.tsx         # Interactive map component
│   └── pages/
│       ├── Home.tsx                 # Landing page
│       ├── Dashboard.tsx            # Live monitoring dashboard
│       ├── Alerts.tsx               # Alert management
│       ├── AIPredictor.tsx          # AI disaster predictor
│       ├── Admin.tsx                # Admin control panel
│       ├── About.tsx                # About & awareness page
│       ├── Login.tsx                # Login page
│       └── NotFound.tsx             # 404 page
```

---

## Core Files

### 1. App.tsx
```tsx
import { RouterProvider } from 'react-router';
import { AuthProvider } from './contexts/AuthContext';
import { router } from './routes';

export default function App() {
  return (
    <AuthProvider>
      <RouterProvider router={router} />
    </AuthProvider>
  );
}
```

### 2. routes.ts
```tsx
import { createBrowserRouter } from 'react-router';
import Home from './pages/Home';
import Dashboard from './pages/Dashboard';
import Alerts from './pages/Alerts';
import Admin from './pages/Admin';
import About from './pages/About';
import Login from './pages/Login';
import AIPredictor from './pages/AIPredictor';
import NotFound from './pages/NotFound';

export const router = createBrowserRouter([
  { path: '/', Component: Home },
  { path: '/dashboard', Component: Dashboard },
  { path: '/alerts', Component: Alerts },
  { path: '/ai-predictor', Component: AIPredictor },
  { path: '/admin', Component: Admin },
  { path: '/about', Component: About },
  { path: '/login', Component: Login },
  { path: '*', Component: NotFound },
]);
```

---

## Installation & Setup

### Prerequisites
- Node.js 18+ 
- pnpm, npm, or yarn

### Install Dependencies
```bash
npm install
# or
pnpm install
# or
yarn install
```

### Required Packages
```json
{
  "dependencies": {
    "react": "18.3.1",
    "react-dom": "18.3.1",
    "react-router": "7.13.0",
    "lucide-react": "0.487.0",
    "recharts": "2.15.2",
    "@radix-ui/react-*": "latest"
  }
}
```

### Run Development Server
```bash
npm run dev
# or
pnpm dev
```

---

## Features Overview

### 🏠 Landing Page (Home)
- Hero section with emergency access
- Live disaster risk map
- Current active alerts (7 alerts)
- Quick statistics dashboard
- Emergency contact button

### 📊 Live Dashboard
- Interactive map with risk zones
- Real-time alert feed
- Disaster type filters (Flood, Earthquake, Fire, Cyclone, Landslide)
- AI prediction charts (24-hour forecast)
- Weekly incident trends
- AI model accuracy metrics (94.5% overall)

### 🔔 Alert Management
- Location-based notifications
- SMS/Email/Push notification settings
- Alert history tracking
- Emergency contact list
- Safety tips

### 🧠 AI Predictor (NEW!)
- Interactive parameter inputs:
  - Temperature (0-50°C)
  - Humidity (0-100%)
  - Wind Speed (0-100 km/h)
  - Rainfall (0-50 mm/h)
  - Seismic Activity (0-10 magnitude)
- Real-time disaster predictions
- Multi-hazard risk profile (Radar chart)
- 24-hour risk timeline
- AI confidence scores (85-97%)
- Personalized recommendations

### 🛡️ Admin Panel
- Dataset upload system
- Emergency broadcast system
- AI model performance monitoring
- User statistics dashboard
- System status monitoring

### ℹ️ About & Awareness
- How the system works
- AI model explanation
- Safety guidelines for each disaster type
- Government resources & links
- Educational content

---

## Authentication

### Mock Login System
**User Access:**
- Email: any email without "admin"
- Password: any password

**Admin Access:**
- Email: admin@example.com
- Password: any password

### Google Sign-In
- Mock implementation included
- Simulates OAuth flow

---

## Data Structure

### Indian States Covered
1. Maharashtra (Mumbai, Pune, Nagpur, Thane, Nashik)
2. Kerala (Thiruvananthapuram, Kochi, Kozhikode, Thrissur, Kollam)
3. Tamil Nadu (Chennai, Coimbatore, Madurai, Tiruchirappalli, Salem)
4. Karnataka (Bengaluru, Mysuru, Mangaluru, Hubballi, Belagavi)
5. Gujarat (Ahmedabad, Surat, Vadodara, Rajkot, Bhavnagar)
6. Uttarakhand (Dehradun, Haridwar, Nainital, Almora, Tehri)
7. West Bengal (Kolkata, Howrah, Darjeeling, Siliguri, Durgapur)
8. Assam (Guwahati, Dibrugarh, Jorhat, Silchar, Nagaon)

### Disaster Types
- 🌊 Flood
- 🌍 Earthquake
- 🔥 Fire
- 🌀 Cyclone
- ⛰️ Landslide

### Active Alerts (7 Total)
1. **Kochi, Kerala** - Critical Flood
2. **Dehradun, Uttarakhand** - Medium Earthquake
3. **Visakhapatnam, Andhra Pradesh** - High Cyclone
4. **Bandipur Forest, Karnataka** - High Fire
5. **Darjeeling, West Bengal** - High Landslide
6. **Guwahati, Assam** - Critical Flood
7. **Mumbai, Maharashtra** - Medium Cyclone

---

## AI Prediction Algorithm

### Risk Calculation Formula

**Flood Risk:**
```javascript
rainfall * 8 + humidity * 0.5 + (100 - temperature * 2)
```

**Earthquake Risk:**
```javascript
seismicActivity * 15 + randomFactor
```

**Fire Risk:**
```javascript
temperature * 2 + (100 - humidity) * 0.8 + windSpeed * 1.5
```

**Cyclone Risk:**
```javascript
windSpeed * 3 + humidity * 0.6 + rainfall * 5
```

**Landslide Risk:**
```javascript
rainfall * 7 + seismicActivity * 10 + humidity * 0.4
```

### Risk Levels
- **Low**: 0-30%
- **Medium**: 31-60%
- **High**: 61-80%
- **Critical**: 81-100%

---

## API Endpoints (Mock)

### Authentication
- `POST /api/auth/login` - Email/password login
- `POST /api/auth/google` - Google OAuth
- `POST /api/auth/logout` - Logout

### Alerts
- `GET /api/alerts` - Get all alerts
- `GET /api/alerts/:id` - Get specific alert
- `POST /api/alerts/subscribe` - Subscribe to alerts
- `GET /api/alerts/history` - Get alert history

### AI Predictions
- `POST /api/predict` - Generate disaster prediction
- `GET /api/predictions/history` - Get prediction history

### Admin
- `POST /api/admin/upload` - Upload dataset
- `POST /api/admin/broadcast` - Send emergency broadcast
- `GET /api/admin/stats` - Get system statistics

---

## Emergency Contacts

| Service | Number | Category |
|---------|--------|----------|
| NDRF | 011-26105763 | Emergency |
| Emergency Services | 112 | Emergency |
| Fire Services | 101 | Fire |
| Police | 100 | Police |
| Ambulance | 102 | Medical |
| Disaster Helpline | 1078 | Disaster |
| Women Helpline | 1091 | Emergency |
| Child Helpline | 1098 | Emergency |

---

## Technology Stack

### Frontend
- **React 18.3** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS v4** - Styling
- **React Router 7** - Navigation
- **Recharts** - Data visualization
- **Lucide React** - Icons
- **Radix UI** - Component primitives

### Backend (Mock)
- Mock authentication
- Mock database with Indian regional data
- Simulated API responses

### Deployment
- Vite build system
- Static site deployment ready
- CDN-friendly assets

---

## Key Features Implementation

### 1. Interactive Map
- Color-coded risk zones (Green/Yellow/Red)
- Clickable state markers
- Active disaster indicators
- Real-time updates

### 2. Real-Time Alerts
- WebSocket simulation for live updates
- Push notifications
- SMS/Email integration (mock)
- Location-based filtering

### 3. AI Predictions
- Machine learning simulation
- Environmental parameter analysis
- Multi-hazard assessment
- Confidence scoring

### 4. Admin Dashboard
- Dataset management
- Broadcast alerts
- Performance monitoring
- User analytics

---

## Customization Guide

### Adding New States
Edit `/src/app/data/mockData.ts`:
```typescript
export const indianStates: RegionData[] = [
  // Add new state here
  {
    state: 'New State',
    districts: ['District1', 'District2'],
    riskLevel: 'medium',
    activeAlerts: 0,
    population: 10000000,
    coordinates: { lat: 0.0, lng: 0.0 }
  }
];
```

### Adding New Disaster Types
1. Update type definition in mockData.ts
2. Add icon in component files
3. Update prediction algorithm
4. Add safety guidelines

### Changing Color Theme
Edit Tailwind configuration or update gradient colors in component files.

---

## Security Notes

⚠️ **This is a demo application with mock data:**
- Authentication is simulated (no real backend)
- No actual API calls are made
- Data is stored in browser memory only
- Not production-ready without real backend integration

### For Production:
1. Implement real authentication (OAuth, JWT)
2. Connect to actual database (PostgreSQL, MongoDB)
3. Integrate weather APIs (IMD, OpenWeather)
4. Set up WebSocket for real-time updates
5. Implement proper security measures
6. Add data encryption
7. Set up monitoring & logging

---

## Future Enhancements

### Planned Features
- [ ] Mobile app (React Native)
- [ ] SMS integration with Twilio
- [ ] WhatsApp notifications
- [ ] Offline mode with PWA
- [ ] Multi-language support
- [ ] Voice alerts
- [ ] AR disaster visualization
- [ ] Community reporting system
- [ ] Integration with NDRF/IMD APIs

---

## Contributing

To contribute to this project:
1. Fork the repository
2. Create feature branch
3. Make changes
4. Test thoroughly
5. Submit pull request

---

## License

MIT License - Free for educational and commercial use

---

## Support & Documentation

For questions or issues:
- Demo credentials provided in login page
- All features accessible without backend
- Mock data simulates real scenarios
- Educational purposes only

---

## Acknowledgments

Built with:
- React & TypeScript
- Tailwind CSS
- Recharts for visualizations
- Lucide for icons
- Mock data based on Indian disaster patterns

**Note:** This is a demonstration system. For production use, integrate with real APIs and implement proper backend infrastructure.

---

## Quick Start Commands

```bash
# Install dependencies
npm install

# Run development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Demo Access

**Website:** Open http://localhost:5173 after running dev server

**User Login:** Any email (e.g., user@example.com)
**Admin Login:** admin@example.com

---

**Built for disaster preparedness and public safety education. 🚨**
