# Hartford Insurance Application

A comprehensive Angular frontend application for managing insurance policies with full CRUD (Create, Read, Update, Delete) operations.

## Features

### ✨ Core Features
- **Policy Management**: Add, view, edit, and delete insurance policies
- **Form Validation**: Comprehensive client-side validation with error messages
- **Search Functionality**: Search policies by name, email, or policy number
- **Status Tracking**: Track policy status (Active, Inactive, Expired)
- **Data Persistence**: All data is saved to browser's localStorage
- **Responsive Design**: Mobile-friendly interface

### 📋 Policy Fields
- **Personal Information**: Full Name, Email Address, Phone Number
- **Policy Details**: Policy Number, Premium Amount, Coverage Type
- **Duration**: Start Date, End Date
- **Status**: Active/Inactive/Expired

### 🎯 CRUD Operations
- **Create**: Add new insurance policies with validation
- **Read**: View all policies in a formatted table with search
- **Update**: Edit existing policy information
- **Delete**: Remove policies with confirmation dialog

## Project Structure

```
insurance-app/
├── src/
│   ├── app/
│   │   ├── models/
│   │   │   └── insurance-policy.model.ts
│   │   ├── services/
│   │   │   └── insurance.service.ts
│   │   ├── components/
│   │   │   ├── policy-form/
│   │   │   │   ├── policy-form.component.ts
│   │   │   │   ├── policy-form.component.html
│   │   │   │   └── policy-form.component.css
│   │   │   └── policy-list/
│   │   │       ├── policy-list.component.ts
│   │   │       ├── policy-list.component.html
│   │   │       └── policy-list.component.css
│   │   ├── app.ts
│   │   ├── app.html
│   │   ├── app.css
│   │   └── app.routes.ts
│   └── main.ts
├── angular.json
├── package.json
└── README.md
```

## Installation & Setup

### Prerequisites
- Node.js (v18 or higher)
- Angular CLI (v17 or higher)

### Steps

1. **Navigate to project directory**
   ```bash
   cd insurance-app
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   ng serve
   ```

4. **Open in browser**
   ```
   http://localhost:4200
   ```

## Usage Guide

### Adding a New Policy

1. Click "Add Policy" button in the navigation bar or on the policies list
2. Fill in all required fields:
   - Name (minimum 3 characters)
   - Email (valid email format)
   - Phone Number (XXX-XXXX or 10 digits)
   - Policy Number (POL-XXX-XXXX format)
   - Premium Amount (minimum $100)
   - Coverage Type (select from dropdown)
   - Start and End Dates
   - Policy Status
3. Click "Create Policy" to save
4. You'll be redirected to the policies list

### Viewing Policies

1. Click "Manage Policies" in the navigation bar
2. View all policies in the formatted table
3. Use the search bar to find policies by name, email, or policy number
4. See summary statistics at the bottom (total count and premium value)

### Editing a Policy

1. On the policies list, click the ✏️ (edit) button for the desired policy
2. Update the necessary fields
3. Click "Update Policy" to save changes
4. Changes appear immediately in the list

### Deleting a Policy

1. On the policies list, click the 🗑️ (delete) button
2. Confirm the deletion in the popup dialog
3. Policy is removed from the list immediately

## Data Storage

- All policies are stored in browser's **localStorage**
- Data persists across browser sessions
- Mock data is loaded on first use
- Data is lost if browser cache is cleared

## Form Validation Rules

| Field | Rules |
|-------|-------|
| Name | Required, minimum 3 characters |
| Email | Required, valid email format |
| Phone | Required, XXX-XXXX or 10 digits |
| Policy # | Required, POL-XXX-XXXX format |
| Premium | Required, minimum $100 |
| Coverage | Required, select from list |
| Dates | Required, valid date format |
| Status | Required, select from list |

## Technologies Used

- **Angular 17**: Frontend framework
- **TypeScript**: Programming language
- **RxJS**: Reactive programming library
- **Standalone Components**: Modern Angular approach
- **Reactive Forms**: Form handling and validation
- **LocalStorage API**: Data persistence

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)

## Sample Data

The application comes with two pre-loaded sample policies:

1. **John Doe** - Comprehensive coverage, $1,200/year, Active
2. **Jane Smith** - Premium Plus coverage, $1,500/year, Active

## Styling

- Clean, modern UI with professional color scheme
- Responsive grid layout for mobile devices
- Hover effects and transitions for better UX
- Status-based row highlighting
- Color-coded status badges

## Future Enhancements

- Export policies to PDF
- Backup/import data functionality
- Advanced filtering and sorting
- Email notifications for policy expiration
- Integration with backend API
- Policy renewal reminders
- Claims management module

## Development Notes

- All components are standalone (no NgModules)
- Services use RxJS Observables for reactive updates
- Form validation uses Reactive Forms approach
- CSS is component-scoped for better organization
- Mobile-first responsive design approach

## Troubleshooting

### Port already in use
```bash
ng serve --port 4300
```

### Clear cache
```
Ctrl+Shift+Delete (Windows) or Cmd+Shift+Delete (Mac)
```

### Reset data
Clear localStorage in browser DevTools > Application > Local Storage > Delete all

## License

This project is provided as-is for learning purposes.

## Support

For issues or questions, refer to the Angular documentation:
- [Angular Documentation](https://angular.dev)
- [Angular Material](https://material.angular.io)
