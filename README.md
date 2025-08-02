# BMad HMIS - Patient Registration System

A comprehensive, production-level patient registration system built with React, TypeScript, and Tailwind CSS, implementing the BMad Framework requirements for healthcare management.

## 🏥 Features

### Core Registration Features
- **Standard Registration Mode**: Complete patient registration with all required fields
- **Emergency Registration Mode**: Quick registration for urgent cases (<30 seconds)
- **Biometric Enrollment**: Fingerprint and facial recognition capture with quality assessment
- **PIN Code Auto-Population**: Automatic state/district lookup based on Indian postal codes
- **UHID Generation**: Unique Health ID with biometric hash checksum
- **Multi-language Support**: English, Hindi, Tamil, Bengali interface

### Validation & Compliance
- **Real-time Validation**: Comprehensive field validation with error messages
- **Blood Group Validation**: Rh-negative detection with visual indicators
- **Allergy Management**: Severity-based allergy tracking with alerts
- **Consent Management**: Digital consent capture with audit trails
- **Quality Assessment**: NFIQ 2.0 compliant biometric quality scoring

### User Experience
- **Progress Tracking**: Visual progress indicator with step navigation
- **Registration Timer**: Real-time tracking of registration duration
- **Responsive Design**: Mobile-friendly interface with adaptive layouts
- **Accessibility**: Keyboard navigation and screen reader support
- **Professional UI**: Clean, modern interface with healthcare-appropriate styling

## 🚀 Quick Start

### Prerequisites
- Node.js 16+ 
- npm or yarn

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bmad-hmis
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

## 📋 Registration Workflow

### Standard Mode (8 Steps)
1. **Personal Information**: Name, DOB, gender, contact details
2. **Demographics**: Religion, education, occupation, language
3. **Address**: Street, PIN code, state, district (auto-populated)
4. **Biometrics**: Fingerprint and facial capture with quality assessment
5. **Medical Information**: Blood group, allergies, conditions
6. **Insurance**: Policy details and documentation
7. **Family Information**: Family members and relationships
8. **Consent**: Digital consent capture and authorization

### Emergency Mode (4 Steps)
1. **Basic Info**: Essential personal information only
2. **Biometrics**: Quick fingerprint capture (reduced quality threshold)
3. **Medical**: Critical medical information
4. **Consent**: Emergency consent authorization

## 🏗️ Architecture

### Technology Stack
- **Frontend**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom components
- **Form Management**: React Hook Form with validation
- **Icons**: Lucide React
- **Notifications**: React Hot Toast
- **State Management**: React Hooks with Context

### Project Structure
```
src/
├── components/
│   ├── common/           # Reusable UI components
│   ├── sections/         # Form section components
│   └── PatientRegistration.tsx
├── types/
│   └── patient.ts        # TypeScript interfaces
├── utils/
│   ├── validation.ts     # Validation utilities
│   ├── pinCodeLookup.ts  # PIN code database
│   └── biometricUtils.ts # Biometric operations
└── App.tsx
```

## 🔧 Configuration

### PIN Code Database
The system includes a comprehensive Indian PIN code database with:
- 100+ major cities and districts
- Auto-population of state/district from PIN code
- Validation against Indian postal standards

### Biometric Quality Thresholds
- **Standard Mode**: 60% fingerprint, 70% facial quality
- **Emergency Mode**: 40% fingerprint, 50% facial quality
- **NFIQ 2.0 Compliance**: Industry-standard quality assessment

### Performance Benchmarks
- **Standard Registration**: <2 minutes
- **Emergency Registration**: <30 seconds
- **Biometric Search**: <2 seconds
- **System Response**: <1 second

## 🧪 Testing

### Manual Testing
1. **Standard Registration Flow**
   - Complete all 8 steps
   - Verify validation messages
   - Test PIN code auto-population
   - Simulate biometric capture

2. **Emergency Registration Flow**
   - Toggle emergency mode
   - Complete 4-step process
   - Verify reduced requirements
   - Test quality thresholds

3. **Validation Testing**
   - Test required field validation
   - Verify mobile number format
   - Test email validation
   - Check blood group validation

### Automated Testing
```bash
# Run tests
npm test

# Run tests with coverage
npm test -- --coverage
```

## 📱 Responsive Design

The application is fully responsive with:
- **Desktop**: Full-featured interface with sidebar navigation
- **Tablet**: Adaptive layout with optimized touch targets
- **Mobile**: Single-column layout with mobile-friendly controls

## 🔒 Security Features

- **Biometric Data Encryption**: Secure template storage
- **Audit Trails**: Complete activity logging
- **Consent Management**: Digital signature capture
- **Data Validation**: Input sanitization and validation
- **Session Management**: Secure user sessions

## 🌐 Internationalization

Support for multiple languages:
- **English**: Primary interface language
- **Hindi**: हिंदी interface
- **Tamil**: தமிழ் interface  
- **Bengali**: বাংলা interface

## 📊 Compliance

### Healthcare Standards
- **HIPAA Compliance**: Patient data protection
- **NFIQ 2.0**: Biometric quality standards
- **ICAO Compliance**: Facial recognition standards
- **STQC Certification**: Device compatibility

### Indian Healthcare
- **ABHA Integration**: Ayushman Bharat Health Account
- **NDHM Compliance**: National Digital Health Mission
- **PIN Code Standards**: Indian postal code validation

## 🚀 Deployment

### Production Build
```bash
npm run build
```

### Environment Variables
```env
REACT_APP_API_URL=your-api-endpoint
REACT_APP_HOSPITAL_CODE=HOSP
REACT_APP_ENVIRONMENT=production
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests for new functionality
5. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🆘 Support

For support and questions:
- Create an issue in the repository
- Contact the development team
- Check the documentation

## 🔄 Version History

- **v1.0.0**: Initial release with core registration features
- **v1.1.0**: Added biometric quality assessment
- **v1.2.0**: Implemented emergency mode
- **v1.3.0**: Added multi-language support

---

**Built with ❤️ for healthcare professionals**
