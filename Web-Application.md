# Leezencounter Web Application Documentation

## Overview

The Leezencounter Web Application is a comprehensive monitoring dashboard for bicycle storage facilities (Leezenboxes) in Münster, Germany. Built as part of a TinyAIoT university project, it combines computer vision, IoT sensors, and web technologies to track bicycle occupancy patterns in real-time.

## Project Context

This application is the frontend component of a larger IoT ecosystem that monitors Leezenbox bicycle facilities using:
- **Computer Vision**: YOLO object detection models for bicycle counting
- **Edge Computing**: ESP32 microcontrollers for local processing
- **LoRaWAN**: Low-power data transmission via The Things Network (TTN)
- **Web Dashboard**: Real-time visualization and data management

## Technology Stack

### Frontend
- **Framework**: Next.js 15.3.0 with App Router
- **Language**: TypeScript 5
- **Styling**: TailwindCSS 4 with shadcn/ui components
- **UI Components**: Radix UI primitives
- **State Management**: React 19 with Server Components
- **Charts**: Recharts for data visualization
- **Maps**: Leaflet with React-Leaflet
- **Icons**: Lucide React
- **Animations**: Framer Motion

### Backend & Database
- **Runtime**: Node.js with Next.js API Routes
- **Database**: PostgreSQL with pg driver
- **ORM**: Raw SQL queries with connection pooling
- **Validation**: Zod for type-safe data validation
- **Authentication**: None (demo application)

### Infrastructure
- **Deployment**: Vercel Platform
- **Cron Jobs**: Vercel Cron for automated tasks
- **Environment**: Server-side rendering with client hydration

## Architecture

### Application Structure

```
webapplication/
├── app/                          # Next.js App Router
│   ├── (frontend)/              # Frontend routes (grouped)
│   │   ├── dashboard/           # Main dashboard page
│   │   ├── leezenboxes/         # Leezenbox management
│   │   ├── map/                 # Interactive map view
│   │   ├── settings/            # Application settings
│   │   ├── layout.tsx           # Root layout with sidebar
│   │   └── page.tsx             # Homepage
│   └── api/                     # API routes
│       ├── leezenbox/           # Leezenbox CRUD operations
│       ├── ttn-data/            # TTN data endpoints
│       └── cron/                # Scheduled tasks
├── components/                   # Reusable UI components
├── actions/                     # Server actions for data fetching
├── database/                    # SQL schemas and migrations
├── lib/                         # Utility functions
├── hooks/                       # Custom React hooks
└── types.ts                     # TypeScript type definitions
```

### Data Flow

```
IoT Sensors (ESP32) → LoRaWAN → TTN → Webhook → API → PostgreSQL → Dashboard
```

1. **Data Collection**: ESP32 devices capture images and run YOLO inference
2. **Transmission**: Results sent via LoRaWAN to The Things Network
3. **Processing**: TTN webhooks deliver data to `/api/ttn-data` endpoint
4. **Storage**: Processed data stored in PostgreSQL with JSONB predictions
5. **Visualization**: Dashboard fetches and displays real-time occupancy data

## Database Schema

### Core Tables

#### `leezenbox` Table
Stores information about bicycle storage facilities:

```sql
- id: SERIAL PRIMARY KEY
- name: VARCHAR(255) NOT NULL
- ttn_location_key: VARCHAR(255) -- TTN device identifier
- address: VARCHAR(255)
- postcode: VARCHAR(50)
- city: VARCHAR(100)
- latitude: DECIMAL(10,8)
- longitude: DECIMAL(11,8)
- num_lockers_with_power: INTEGER
- capacity: INTEGER
- demo: BOOLEAN -- Flag for demo/mock data
- default_location: BOOLEAN
```

#### `ttn_data` Table
Stores sensor data from The Things Network:

```sql
- id: SERIAL PRIMARY KEY
- device_id: VARCHAR(255) NOT NULL
- received_at: TIMESTAMPTZ NOT NULL
- confidence_threshold: DECIMAL(3,2)
- location: VARCHAR(255)
- timestamp: TIMESTAMPTZ NOT NULL
- total_detected: INTEGER
- predictions: JSONB -- Bounding boxes and confidence scores
- created_at: TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
- updated_at: TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
```

### Indexes
- Device ID and timestamp for efficient queries
- Location-based filtering
- JSONB GIN index for prediction searches
- Composite unique constraint on device_id + timestamp

## API Endpoints

### Leezenbox Management
- `GET /api/leezenbox` - List all leezenboxes
- `GET /api/leezenbox/[id]` - Get specific leezenbox data
- `POST /api/leezenbox` - Create new leezenbox
- `DELETE /api/leezenbox/[id]` - Remove leezenbox

### TTN Data
- `GET /api/ttn-data` - Fetch sensor data with pagination
  - Query params: `limit`, `offset`, `device_id`, `location`
- `POST /api/ttn-data` - Receive TTN webhook data

### Automation
- `GET /api/cron` - Daily maintenance tasks (runs at 1 AM UTC)

## Key Features

### 1. Real-time Dashboard
- **Live Occupancy**: Current bicycle counts for all locations
- **Trend Analysis**: Historical data visualization with charts
- **Statistics Cards**: Key metrics with trend indicators
- **Interactive Charts**: Time-series data with Recharts

### 2. Interactive Map
- **Leaflet Integration**: Interactive map showing all Leezenbox locations
- **Location Markers**: Visual indicators with occupancy status
- **Geolocation**: Automatic positioning and navigation
- **Responsive Design**: Mobile-optimized map interface

### 3. Leezenbox Management
- **CRUD Operations**: Create, read, update, delete facilities
- **Individual Views**: Detailed pages for each location
- **Status Monitoring**: Real-time availability tracking
- **Historical Data**: Charts showing usage patterns over time

### 4. Data Processing
- **TTN Integration**: Webhook receiver for LoRaWAN data
- **YOLO Results**: Processing of computer vision predictions
- **Demo Mode**: Mock data generation for development/testing
- **Data Validation**: Type-safe processing with Zod schemas

## Component Architecture

### Layout System
- **Root Layout**: Sidebar navigation with theme support
- **App Sidebar**: Collapsible navigation with dynamic Leezenbox list
- **Breadcrumbs**: Contextual navigation showing current location
- **Theme Toggle**: Dark/light mode with system preference detection

### UI Components (shadcn/ui)
- **Cards**: Statistical displays and content containers
- **Charts**: Data visualization with Recharts integration
- **Forms**: Form handling with React Hook Form + Zod
- **Dialogs**: Modal interfaces for actions
- **Tables**: Data display with sorting and filtering
- **Maps**: Leaflet integration with custom markers

### Server Components
- **Data Fetching**: Server-side data loading with Next.js
- **Type Safety**: Full TypeScript coverage with strict types
- **Performance**: Optimized rendering with minimal client JavaScript

## Environment Configuration

### Required Environment Variables

```bash
DATABASE_URL=postgresql://user:password@host:port/database
NEXT_PUBLIC_APP_URL=https://your-domain.com
```

### Database Setup

1. **Create Database**: PostgreSQL instance with appropriate permissions
2. **Run Migrations**: Execute SQL files in `/database/` directory
3. **Seed Data**: Import initial Leezenbox locations
4. **TTN Setup**: Configure webhook endpoint for data ingestion

## Development Workflow

### Getting Started

```bash
# Install dependencies
npm install

# Set up environment variables
cp .env.example .env.local

# Run development server
npm run dev

# Build for production
npm run build

# Start production server
npm start
```

### Development Scripts

```json
{
  "dev": "next dev",           // Development server
  "build": "next build",       // Production build
  "start": "next start",       // Production server
  "lint": "next lint"          // Code linting
}
```

### Code Quality
- **ESLint**: Code linting with Next.js configuration
- **TypeScript**: Strict type checking enabled
- **Prettier**: Code formatting (configured in editor)

## Deployment

### Vercel Platform
The application is optimized for Vercel deployment:

- **Automatic Builds**: Git integration with preview deployments
- **Edge Functions**: API routes deployed as serverless functions
- **Cron Jobs**: Scheduled tasks via `vercel.json` configuration
- **Environment Variables**: Secure configuration management

### Production Considerations
- **Database Connection Pooling**: Efficient PostgreSQL connections
- **Error Handling**: Comprehensive error boundaries and logging
- **Performance**: Optimized bundle sizes and server-side rendering
- **Security**: Input validation and SQL injection prevention

## Data Models

### TypeScript Interfaces

```typescript
interface Leezenbox {
  id: number;
  name: string;
  ttn_location_key: string;
  address: string;
  postcode: string;
  city: string;
  latitude: number;
  longitude: number;
  num_lockers_with_power: number;
  capacity: number;
  demo: boolean;
  default_location: boolean;
}

interface TTNDataRecord {
  id: number;
  device_id: string;
  received_at: string;
  confidence_threshold: number;
  location: string;
  timestamp: string;
  total_detected: number;
  predictions: TTNPrediction[];
  created_at: string;
  updated_at: string;
}

interface TTNPrediction {
  bbox: [number, number, number, number]; // [x1, y1, x2, y2]
  confidence?: number;
}
```

## Integration Points

### The Things Network (TTN)
- **Webhook Endpoint**: `/api/ttn-data` receives LoRaWAN payloads
- **Data Processing**: Automatic parsing and validation of sensor data
- **Device Management**: Multiple devices supported with unique identifiers

### Computer Vision Pipeline
- **YOLO Models**: Object detection results from ESP32 devices
- **Bounding Boxes**: Spatial coordinates for detected bicycles
- **Confidence Scores**: Filtering based on detection reliability

## Performance Optimizations

### Frontend
- **Server Components**: Reduced client-side JavaScript
- **Image Optimization**: Next.js automatic image optimization
- **Code Splitting**: Dynamic imports for large components
- **Caching**: Strategic use of React Server Components caching

### Backend
- **Connection Pooling**: Efficient database connections
- **Query Optimization**: Indexed database queries
- **JSON Processing**: Optimized JSONB operations in PostgreSQL

## Security Considerations

### Data Protection
- **Input Validation**: Zod schemas for all user inputs
- **SQL Injection Prevention**: Parameterized queries
- **CORS Configuration**: Controlled cross-origin requests

### Privacy
- **No Personal Data**: Only bicycle counts, no individual tracking
- **Local Processing**: Computer vision runs on edge devices
- **Minimal Data Retention**: Configurable data purging

## Monitoring & Maintenance

### Automated Tasks
- **Daily Cron Job**: Database maintenance and cleanup
- **Health Checks**: API endpoint monitoring
- **Error Logging**: Comprehensive error tracking

### Analytics
- **Usage Patterns**: Dashboard for occupancy trends
- **System Health**: Performance monitoring
- **Data Quality**: Validation of incoming sensor data

## Future Enhancements

### Planned Features
- **User Authentication**: Role-based access control
- **Advanced Analytics**: Machine learning for usage prediction
- **Mobile App**: React Native companion application
- **Alert System**: Notifications for maintenance needs

### Technical Improvements
- **Real-time Updates**: WebSocket integration for live data
- **Offline Support**: Progressive Web App capabilities
- **Multi-tenant**: Support for multiple organizations

## Contributing

### Development Setup
1. Fork the repository
2. Create feature branch
3. Follow TypeScript and ESLint configurations
4. Submit pull request with tests

### Code Standards
- **TypeScript**: Strict type checking required
- **Component Structure**: Consistent file organization
- **Documentation**: Inline comments for complex logic
- **Testing**: Unit tests for critical functions

## Support

### Technical Issues
- **GitHub Issues**: Bug reports and feature requests
- **Documentation**: This file and inline code comments
- **Community**: University project collaboration

### Contact
- **Project Team**: Master's students at University of Münster
- **Course**: TinyAIoT Applications
- **Institution**: University of Münster, Germany

---

*This documentation covers the complete web application architecture for the Leezencounter project. For questions about the broader IoT system including hardware and ML components, refer to the respective documentation in the `model-deployment/` and `model-training/` directories.*
