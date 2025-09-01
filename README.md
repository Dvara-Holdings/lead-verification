# Lead Generation Video KYC Platform

A simple HTML/CSS/JavaScript application for lead generation with video KYC (Know Your Customer) functionality.

## Features

### Page 1: Login
- Clean, modern login interface
- Role-based authentication (Manager/Customer)
- Responsive design for all devices
- Automatic navigation based on user role

### Page 2: Meeting Creation (Manager Dashboard)
- Create new video meetings with customers
- Schedule meetings with date and time
- Select meeting purpose (KYC, Document Verification, etc.)
- View recent meetings with status indicators
- Responsive grid layout

### Page 3: Video Call Interface
- Professional video call interface
- Real-time call timer
- Video controls (mute, camera, screen share, chat)
- KYC form sidebar for document verification
- Responsive design for mobile devices

## File Structure

```
├── index.html          # Login page
├── meeting-creation.html  # Meeting creation dashboard
├── video-call.html     # Video call interface
├── styles.css          # All styling
└── README.md           # This file
```

## How to Use

1. **Start with Login Page**: Open `index.html` in your web browser
2. **Manager Flow**: 
   - Select "Manager" role and login
   - Create new meetings on the dashboard
   - Click "Create Meeting" to schedule a session
3. **Customer Flow**:
   - Select "Customer" role and login
   - Join the video call interface
   - Use the chat button to open KYC form

## Features Included

### Login Page
- Email and password fields
- Role selection dropdown
- Modern gradient background
- Form validation

### Meeting Creation
- Customer information form
- Meeting scheduling
- Purpose selection
- Recent meetings list
- Status indicators (Active, Scheduled, Completed)

### Video Call Interface
- Video grid layout
- Call controls (mute, video, screen share, chat)
- Real-time timer
- KYC form sidebar
- Document upload areas
- End call functionality

## Design Features

- **Modern UI**: Clean, professional design with gradients and shadows
- **Responsive**: Works on desktop, tablet, and mobile devices
- **Interactive**: Hover effects, transitions, and animations
- **Accessible**: Proper form labels and semantic HTML
- **Professional**: Business-appropriate color scheme and typography

## Browser Compatibility

- Chrome (recommended)
- Firefox
- Safari
- Edge

## Notes

This is a mockup/UI prototype. In a real implementation, you would need to:
- Add backend integration for authentication
- Implement actual video calling (WebRTC, Twilio, etc.)
- Add file upload functionality
- Include proper security measures
- Add database storage for meetings and KYC data

## Getting Started

Simply open `index.html` in your web browser to start using the application!
