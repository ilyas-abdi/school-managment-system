# School Management System - Frontend

A comprehensive, modern React-based frontend for managing school operations including students, teachers, classes, exams, grades, attendance, and fees.

## 🚀 Features

### Core Functionality
- **Authentication System**: Secure login and registration with JWT token-based authentication
- **Role-Based Access Control**: Different access levels for Admin, Teacher, Student, and Parent roles
- **Student Management**: Full CRUD operations for student records
- **Teacher Management**: Manage teacher profiles and assignments
- **Class Management**: Organize classes, sections, and subjects
- **Exam & Grade Management**: Create exams and manage student grades
- **Attendance Tracking**: Monitor and report student attendance
- **Fee Management**: Track student fees and payment status
- **Dashboard**: Role-specific dashboards with key metrics and insights

### UI/UX Features
- **Responsive Design**: Mobile-first approach, works seamlessly on all devices
- **Dark/Light Theme**: Toggle between themes with localStorage persistence
- **Accessibility**: ARIA labels, keyboard navigation, semantic HTML, proper color contrast
- **Smooth Animations**: Subtle transitions using Framer Motion
- **Toast Notifications**: Real-time feedback for user actions
- **Loading States**: Skeleton screens and spinners for better UX
- **Error Handling**: Graceful error messages and retry mechanisms
- **Empty States**: Helpful messages when no data is available

## 🛠️ Tech Stack

- **Framework**: React 18 with Vite
- **Styling**: Tailwind CSS
- **Routing**: React Router v6
- **State Management**: React Context API
- **HTTP Client**: Axios
- **Animations**: Framer Motion
- **Icons**: React Icons (Feather Icons)
- **Notifications**: React Hot Toast
- **Form Handling**: Native React (controlled components)

## 📋 Prerequisites

- Node.js >= 16.x
- npm or yarn package manager
- Backend API running on `http://localhost:5000` (or configure via environment variables)

## 🔧 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd school-management-frontend
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables**
   
   Create a `.env` file in the root directory:
   ```env
   VITE_API_BASE_URL=http://localhost:5000/api
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

   The application will open at `http://localhost:3000`

## 📦 Build for Production

```bash
npm run build
```

The optimized build will be created in the `dist` directory.

## 🧪 Preview Production Build

```bash
npm run preview
```

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── Button.jsx
│   ├── Card.jsx
│   ├── Input.jsx
│   ├── Modal.jsx
│   ├── Navbar.jsx
│   ├── Sidebar.jsx
│   ├── Pagination.jsx
│   ├── LoadingStates.jsx
│   ├── ProtectedRoute.jsx
│   └── DashboardLayout.jsx
├── context/            # React Context providers
│   ├── AuthContext.jsx
│   └── ThemeContext.jsx
├── pages/              # Page components
│   ├── Home.jsx
│   ├── Login.jsx
│   ├── Register.jsx
│   ├── Dashboard.jsx
│   ├── Students.jsx
│   └── index.js
├── services/           # API service layer
│   ├── api.js
│   └── index.js
├── App.jsx             # Main app component with routing
├── main.jsx            # Application entry point
└── index.css           # Global styles
```

## 🔐 Authentication

The application uses JWT token-based authentication:

- Tokens are stored in `localStorage`
- Axios interceptors automatically attach tokens to requests
- Protected routes redirect to login if unauthenticated
- Token expiration handled with automatic logout

## 🎨 Theme System

Toggle between light and dark themes:
- Theme preference persisted in `localStorage`
- Smooth transitions between themes
- System-wide dark mode support
- Accessible color contrast ratios

## 🌐 API Endpoints Used

### Authentication
- `POST /api/auth/login` - User login
- `POST /api/auth/register` - User registration

### Students
- `GET /api/students` - Get all students
- `GET /api/students/:id` - Get student by ID
- `POST /api/students` - Create new student
- `PUT /api/students/:id` - Update student
- `DELETE /api/students/:id` - Delete student

### Teachers
- `GET /api/teachers` - Get all teachers
- `GET /api/teachers/:id` - Get teacher by ID
- `POST /api/teachers` - Create new teacher
- `PUT /api/teachers/:id` - Update teacher
- `DELETE /api/teachers/:id` - Delete teacher

### Classes
- `GET /api/classes` - Get all classes
- `GET /api/classes/:id` - Get class by ID
- `POST /api/classes` - Create new class
- `PUT /api/classes/:id` - Update class
- `DELETE /api/classes/:id` - Delete class

### Grades
- `POST /api/grades` - Add grade
- `GET /api/grades/student/:studentId` - Get grades by student
- `GET /api/grades/exam/:examId` - Get grades by exam

### Exams
- `POST /api/exams` - Create exam
- `GET /api/exams/:classId` - Get exams by class

### Attendance
- `GET /api/attendance/student/:studentId/report` - Monthly attendance report
- `GET /api/attendance/student/:studentId/subject/:subjectId` - Subject-wise attendance
- `GET /api/attendance/summary` - Class attendance summary
- `GET /api/attendance/student/:studentId/report/pdf` - Export PDF report

### Fees
- `POST /api/fees` - Create fee record
- `GET /api/fees/student/:studentId` - Get student fees
- `GET /api/fees/pending` - Get pending fees

### Subjects
- `GET /api/subjects` - Get all subjects
- `POST /api/subjects` - Create subject
- `PUT /api/subjects/:id/assign-teacher` - Assign teacher to subject
- `PUT /api/subjects/:id/assign-class` - Assign subject to class

### Payroll
- `POST /api/payroll` - Create payroll record
- `GET /api/payroll/staff/:staffId` - Get staff payroll
- `GET /api/payroll` - Get payroll by month

## 🔒 Role-Based Access

| Feature | Admin | Teacher | Student | Parent |
|---------|-------|---------|---------|--------|
| Dashboard | ✅ | ✅ | ✅ | ✅ |
| Students | ✅ | ✅ (View) | ❌ | ❌ |
| Teachers | ✅ | ❌ | ❌ | ❌ |
| Classes | ✅ | ✅ | ❌ | ❌ |
| Subjects | ✅ | ✅ | ✅ (View) | ❌ |
| Exams | ✅ | ✅ | ✅ (View) | ❌ |
| Grades | ✅ | ✅ | ✅ (View) | ✅ (View) |
| Attendance | ✅ | ✅ | ❌ | ❌ |
| Fees | ✅ | ❌ | ✅ (View) | ✅ (View) |
| Reports | ✅ | ❌ | ❌ | ❌ |

## 🎯 Key Components

### Button
Flexible button component with multiple variants:
```jsx
<Button variant="primary" size="md" onClick={handleClick}>
  Click Me
</Button>
```

### Card
Container component for content sections:
```jsx
<Card hover>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content here</CardContent>
</Card>
```

### Input
Form input with label and error handling:
```jsx
<Input 
  label="Email" 
  type="email" 
  name="email" 
  value={email}
  onChange={handleChange}
  error={errors.email}
  required
/>
```

### Modal
Animated modal dialog:
```jsx
<Modal isOpen={showModal} onClose={handleClose} title="Modal Title">
  Modal content
</Modal>
```

## 🚧 Backend Gaps & Recommendations

1. **Missing Endpoints**:
   - User profile update endpoint (`PUT /api/auth/profile`)
   - Bulk operations (bulk delete, bulk update)
   - Search/filter endpoints for large datasets
   - File upload endpoints for avatars/documents

2. **Recommended Additions**:
   - Pagination support on all list endpoints
   - Advanced filtering and sorting capabilities
   - Email notifications for important events
   - Password reset functionality
   - Session management and token refresh

3. **Data Consistency**:
   - Some models use `ref` but relationships aren't always populated
   - Consistent error response format across all endpoints
   - Input validation on backend for all fields

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 Code Style

- Use functional components with hooks
- Follow ESLint configuration
- Use Tailwind utility classes for styling
- Keep components small and focused
- Write descriptive variable and function names

## 🐛 Known Issues

- Some placeholder pages need full implementation (Teachers, Classes, etc.)
- Profile edit functionality to be completed
- Advanced filtering not yet implemented
- Mobile sidebar needs touch gesture optimization

## 📄 License

This project is licensed under the MIT License.

## 🙏 Acknowledgments

- Built with React and Vite
- Styled with Tailwind CSS
- Icons from React Icons (Feather)
- Animations powered by Framer Motion

## 📧 Support

For support, please open an issue in the GitHub repository or contact the development team.

---

**Note**: Ensure the backend API is running before starting the frontend application. Update the `VITE_API_BASE_URL` in `.env` file if your backend runs on a different port or domain.
