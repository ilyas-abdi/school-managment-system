# Backend API Endpoints Reference

This document lists all backend endpoints discovered and their usage in the frontend application.

## Base URL
```
http://localhost:5000/api
```

## Authentication

### POST /auth/login
Login with email and password.

**Request:**
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "_id": "userId",
  "name": "User Name",
  "email": "user@example.com",
  "role": "admin|teacher|student|parent",
  "token": "jwt-token"
}
```

### POST /auth/register
Register a new user.

**Request:**
```json
{
  "name": "User Name",
  "email": "user@example.com",
  "password": "password123",
  "role": "admin|teacher|student|parent"
}
```

**Response:**
```json
{
  "_id": "userId",
  "name": "User Name",
  "email": "user@example.com",
  "role": "admin",
  "token": "jwt-token"
}
```

## Students

### GET /students
Get all students (Admin & Teacher only).

**Headers:** `Authorization: Bearer {token}`

**Response:**
```json
[
  {
    "_id": "studentId",
    "name": "Student Name",
    "email": "student@example.com",
    "className": "Grade 10A",
    "parentName": "Parent Name",
    "parentPhone": "+1234567890",
    "address": "Student Address",
    "dob": "2005-01-01T00:00:00.000Z",
    "attendance": [],
    "createdBy": "userId",
    "createdAt": "2024-01-01T00:00:00.000Z",
    "updatedAt": "2024-01-01T00:00:00.000Z"
  }
]
```

### GET /students/:id
Get student by ID.

**Headers:** `Authorization: Bearer {token}`

### POST /students
Create new student (Admin only).

**Headers:** `Authorization: Bearer {token}`

**Request:**
```json
{
  "name": "Student Name",
  "email": "student@example.com",
  "className": "Grade 10A",
  "parentName": "Parent Name",
  "parentPhone": "+1234567890",
  "address": "123 Main St",
  "dob": "2005-01-01"
}
```

### PUT /students/:id
Update student (Admin only).

**Headers:** `Authorization: Bearer {token}`

### DELETE /students/:id
Delete student (Admin only).

**Headers:** `Authorization: Bearer {token}`

## Teachers

### GET /teachers
Get all teachers (Admin only).

**Headers:** `Authorization: Bearer {token}`

**Response:**
```json
[
  {
    "_id": "teacherId",
    "name": "Teacher Name",
    "email": "teacher@example.com",
    "subject": "Mathematics",
    "phone": "+1234567890",
    "address": "Teacher Address",
    "salary": 50000,
    "hireDate": "2020-01-01T00:00:00.000Z",
    "createdBy": "userId"
  }
]
```

### GET /teachers/:id
Get teacher by ID (Admin & Teacher).

### POST /teachers
Create new teacher (Admin only).

### PUT /teachers/:id
Update teacher (Admin & Teacher).

### DELETE /teachers/:id
Delete teacher (Admin only).

## Classes

### GET /classes
Get all classes (Admin & Teacher).

**Headers:** `Authorization: Bearer {token}`

**Response:**
```json
[
  {
    "_id": "classId",
    "name": "Grade 8A",
    "grade": "Grade 8",
    "section": "Section A",
    "teacher": "teacherId",
    "students": ["studentId1", "studentId2"],
    "subjects": ["Math", "Science"]
  }
]
```

### GET /classes/:id
Get class by ID.

### POST /classes
Create new class (Admin only).

### PUT /classes/:id
Update class (Admin only).

### DELETE /classes/:id
Delete class (Admin only).

## Grades

### POST /grades
Add grade (Admin & Teacher).

**Request:**
```json
{
  "exam": "examId",
  "student": "studentId",
  "marksObtained": 85,
  "grade": "A",
  "remarks": "Excellent"
}
```

### GET /grades/student/:studentId
Get grades by student (Admin, Teacher, Student, Parent).

### GET /grades/exam/:examId
Get grades by exam (Admin & Teacher).

## Exams

### POST /exams
Create exam (Admin & Teacher).

**Request:**
```json
{
  "name": "Midterm Exam",
  "subject": "subjectId",
  "classId": "classId",
  "date": "2024-06-15",
  "maxMarks": 100
}
```

### GET /exams/:classId
Get exams by class (Admin, Teacher, Student).

## Attendance

### GET /attendance/student/:studentId/report
Get monthly attendance report (Admin & Teacher).

### GET /attendance/student/:studentId/subject/:subjectId
Get subject-wise attendance (Admin & Teacher).

### GET /attendance/summary
Get class attendance summary (Admin & Teacher).

### GET /attendance/student/:studentId/report/pdf
Export attendance report as PDF (Admin & Teacher).

## Fees

### POST /fees
Create fee record (Admin only).

**Request:**
```json
{
  "student": "studentId",
  "term": "Term 1",
  "amount": 5000,
  "dueDate": "2024-03-31",
  "status": "pending|paid|partial"
}
```

### GET /fees/student/:studentId
Get student fees (Authenticated users).

### GET /fees/pending
Get pending fees (Admin only).

## Subjects

### GET /subjects
Get all subjects (Admin, Teacher, Student).

### POST /subjects
Create subject (Admin only).

**Request:**
```json
{
  "name": "Mathematics",
  "code": "MATH101",
  "description": "Advanced Mathematics"
}
```

### PUT /subjects/:id/assign-teacher
Assign teacher to subject (Admin only).

**Request:**
```json
{
  "teacherId": "teacherId"
}
```

### PUT /subjects/:id/assign-class
Assign subject to class (Admin & Teacher).

**Request:**
```json
{
  "classId": "classId"
}
```

## Payroll

### POST /payroll
Create payroll record (Admin only).

**Request:**
```json
{
  "staff": "teacherId",
  "month": "January 2024",
  "amount": 5000,
  "deductions": 500,
  "netAmount": 4500
}
```

### GET /payroll/staff/:staffId
Get staff payroll (Authenticated users).

### GET /payroll
Get payroll by month (Admin only).

**Query Parameters:**
- `month` - Filter by month (optional)

## Authentication Headers

All protected endpoints require the following header:
```
Authorization: Bearer {jwt-token}
```

## Error Responses

### 400 Bad Request
```json
{
  "message": "Validation error message"
}
```

### 401 Unauthorized
```json
{
  "message": "Not authorized, no token" | "Not authorized, token failed"
}
```

### 403 Forbidden
```json
{
  "message": "Access denied"
}
```

### 404 Not Found
```json
{
  "message": "Resource not found"
}
```

### 500 Internal Server Error
```json
{
  "message": "Server error message"
}
```

## Notes

1. **Token Expiration**: Tokens expire after 30 days
2. **Pagination**: Most endpoints don't currently support pagination
3. **Filtering**: Limited filtering capabilities available
4. **File Uploads**: No file upload endpoints currently available
5. **Relationships**: Some referenced data may not be populated in responses
