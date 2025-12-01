# Quick Start Guide

This guide will help you get the School Management System frontend up and running quickly.

## Prerequisites Checklist

- [ ] Node.js 16+ installed
- [ ] npm or yarn installed
- [ ] Backend API is running on port 5000 (or configured port)
- [ ] MongoDB is running (for backend)

## Step-by-Step Setup

### 1. Navigate to Project Directory
```bash
cd school-management-frontend
```

### 2. Install Dependencies
```bash
npm install
```

This will install all required packages including:
- React & React DOM
- React Router
- Axios
- Tailwind CSS
- Framer Motion
- React Icons
- React Hot Toast

### 3. Configure Environment Variables

The `.env` file is already created with default values:
```env
VITE_API_BASE_URL=http://localhost:5000/api
```

**If your backend runs on a different port**, edit the `.env` file:
```bash
# For backend on port 8000
VITE_API_BASE_URL=http://localhost:8000/api

# For production
VITE_API_BASE_URL=https://your-api-domain.com/api
```

### 4. Start Development Server
```bash
npm run dev
```

The app will open at: **http://localhost:3000**

### 5. Create Your First User

Navigate to **http://localhost:3000/register** and create an account:

- **Name**: Admin User
- **Email**: admin@school.com
- **Password**: admin123
- **Role**: Admin

### 6. Login and Explore

1. Login with your credentials
2. You'll be redirected to the dashboard
3. Navigate through the sidebar to explore features

## Available Scripts

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run linter
npm run lint
```

## Common Issues & Solutions

### Issue: "Network Error" when making API calls

**Solution**: 
- Ensure backend is running on the configured port
- Check CORS is enabled on backend
- Verify `VITE_API_BASE_URL` in `.env` is correct

### Issue: Build fails

**Solution**:
```bash
# Clear cache and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: Styling not working

**Solution**:
```bash
# Ensure Tailwind is configured
npm run dev
# Hard refresh browser (Ctrl+Shift+R or Cmd+Shift+R)
```

### Issue: "Module not found" errors

**Solution**:
```bash
npm install
```

## Project Tour

### 1. Home Page (/)
- Marketing page with feature highlights
- Links to login/register
- Responsive hero section

### 2. Authentication (/login, /register)
- Login with email and password
- Register new users with role selection
- Form validation
- Password visibility toggle

### 3. Dashboard (/dashboard)
- Role-specific stats
- Quick links
- Recent activity
- Responsive cards

### 4. Students (/students)
- Full CRUD operations
- Search and filter
- Pagination
- Modal forms
- Role-based access

### 5. Other Modules
- Teachers, Classes, Subjects
- Exams, Grades, Attendance
- Fees, Reports, Profile

## Testing the Application

### Manual Testing Checklist

- [ ] Register a new user
- [ ] Login successfully
- [ ] View dashboard
- [ ] Create a new student
- [ ] Edit student details
- [ ] Delete a student
- [ ] Toggle dark/light theme
- [ ] Navigate through all pages
- [ ] Logout
- [ ] Access protected route without login (should redirect)

## Production Deployment

### Build the app
```bash
npm run build
```

### Preview production build locally
```bash
npm run preview
```

### Deploy to hosting

**Vercel:**
```bash
npm install -g vercel
vercel
```

**Netlify:**
```bash
npm install -g netlify-cli
netlify deploy --prod
```

**Environment Variables on Hosting:**
Remember to set `VITE_API_BASE_URL` in your hosting provider's environment variables.

## Next Steps

1. **Customize Branding**: Update colors in `tailwind.config.js`
2. **Add More Features**: Implement remaining placeholder pages
3. **Enhanced Forms**: Add more validation rules
4. **Data Visualization**: Add charts for analytics
5. **Real-time Updates**: Implement WebSocket for live data

## Getting Help

- Check `README.md` for detailed documentation
- Review `API_ENDPOINTS.md` for backend integration
- Open an issue on GitHub for bugs
- Consult React and Tailwind CSS documentation

## Development Tips

1. **Hot Reload**: Changes auto-refresh in development
2. **Component Structure**: Keep components small and reusable
3. **Tailwind Classes**: Use utility classes instead of custom CSS
4. **API Calls**: All API logic is in `src/services/`
5. **State Management**: Use Context API for global state
6. **Routing**: Protected routes automatically redirect if not authenticated

---

**Happy Coding! 🚀**

If you encounter any issues, please check the README.md file or open an issue.
