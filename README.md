# Bank Statement Converter

A full-stack web application that converts bank statements to Excel format with user authentication and file management.

## Features

- **User Authentication**: Secure login and registration system
- **File Upload**: Upload bank statement files for conversion
- **File Conversion**: Convert bank statements to Excel format
- **Admin Dashboard**: Administrative interface for user and file management
- **Responsive Design**: Built with Tailwind CSS for mobile-friendly interface

## Tech Stack

### Frontend
- React.js
- Vite
- Tailwind CSS
- React Router

### Backend
- Node.js
- Express.js
- JWT Authentication
- File handling and conversion

## Project Structure

```
├── frontend/          # React frontend application
│   ├── src/
│   │   ├── components/    # Reusable UI components
│   │   ├── pages/         # Application pages
│   │   ├── services/      # API service functions
│   │   ├── context/       # React context providers
│   │   └── hooks/         # Custom React hooks
│   └── public/        # Static assets
└── backend/           # Node.js backend API
    ├── models/        # Data models
    ├── middleware/    # Express middleware
    └── uploads/       # File upload directory
```

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd bank-statement-converter
```

2. Install backend dependencies:
```bash
cd backend
npm install
```

3. Install frontend dependencies:
```bash
cd ../frontend
npm install
```

### Running the Application

1. Start the backend server:
```bash
cd backend
npm start
```

2. Start the frontend development server:
```bash
cd frontend
npm run dev
```

The application will be available at `http://localhost:5173` (frontend) and the API at `http://localhost:3000` (backend).

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the LICENSE file for details.
