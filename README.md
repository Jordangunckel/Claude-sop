# SOP Builder - Valley Ridge Group

A professional, mobile-responsive SOP (Standard Operating Procedure) configuration web application built for Valley Ridge Group. This app allows roofing company clients to configure how Valley Ridge will handle their services.

## Overview

The SOP Builder is a one-page application that guides clients through configuring their service preferences across five main sections:
- **Company Information** - Basic company details and communication preferences
- **Leads** - Lead follow-up, cold call outreach configuration
- **Presale** - Adjuster coordination, scope/supplement follow-up, measurements, estimates
- **Production** - Material orders, permit pulling
- **Post-Sale** - Financial worksheets, invoices, payment follow-up, warranties, reviews, referrals, thank you gifts

## Key Features

### ✨ Smart Conditional Logic
- Yes/No toggles reveal/hide relevant service options
- Automatic/Manual workflow selection with appropriate UI
- "Other" or "Custom" fields show text inputs for additional details
- Recommended options clearly labeled with "(Recommended)" badge

### 🔒 Validation & Agreement Handling
- Required agreement checkboxes for manual workflow selections
- Form validation before save prevents incomplete configurations
- Clear error messages for unmet requirements

### 💾 Data Management
- All form data saved in local React state (no backend required)
- JSON preview of complete configuration after save
- Copy-to-clipboard functionality
- Download configuration as JSON file

### 🎨 Professional Design
- Forest green / slate / white color palette
- Clean card-based layout with visual hierarchy
- Mobile-responsive grid system (responsive up to large screens)
- Smooth fade-in animations for conditional content
- Tailwind CSS with custom utility classes

### 📋 Service Organization
- Each service in its own card for clarity
- Section cards group related services
- Helper text and descriptions throughout
- Consistent input styling and behavior

## Tech Stack

- **Framework**: Next.js 14 (App Router)
- **Language**: TypeScript
- **Styling**: Tailwind CSS 3
- **State Management**: React Hooks (useState)
- **Package Manager**: npm

## Project Structure

```
valley-ridge-sop-builder/
├── app/
│   ├── components/
│   │   ├── sections/
│   │   │   ├── CompanyInfoSection.tsx
│   │   │   ├── LeadsSection.tsx
│   │   │   ├── PresaleSection.tsx
│   │   │   ├── ProductionSection.tsx
│   │   │   └── PostSaleSection.tsx
│   │   ├── ServiceCard.tsx
│   │   ├── ManualTaskNotice.tsx
│   │   ├── SOPPreview.tsx
│   │   └── SOPBuilder.tsx
│   ├── types/
│   │   └── index.ts (TypeScript interfaces)
│   ├── globals.css (Tailwind + custom styles)
│   ├── layout.tsx (Root layout)
│   └── page.tsx (Home page)
├── package.json
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
├── next.config.js
└── .env.local (optional - for future API keys)
```

## Installation & Setup

### Prerequisites
- Node.js 18+ and npm installed
- Git (optional, for version control)

### Steps

1. **Create project directory**
   ```bash
   mkdir valley-ridge-sop-builder
   cd valley-ridge-sop-builder
   ```

2. **Copy all files**
   - Copy all the files from this project into your directory
   - Ensure file structure matches above

3. **Install dependencies**
   ```bash
   npm install
   ```

4. **Run development server**
   ```bash
   npm run dev
   ```
   - Open [http://localhost:3000](http://localhost:3000) in your browser
   - App will hot-reload as you edit files

## Development

### Running the dev server
```bash
npm run dev
```

### Building for production
```bash
npm run build
npm start
```

### Linting
```bash
npm run lint
```

## Features in Detail

### Company Information Section
- Text inputs for company name, contact, emergency contact
- Dropdowns for communication method, CRM, customer type, project type
- Conditional "Other" text input for CRM selection

### Leads Section

**Lead Follow-Up**
- Enable/disable toggle
- Automatic (with CRM status trigger) or manual workflow
- Custom frequency selector with "Other" option
- Lost lead follow-up sub-service with own configuration

**Insurance Cold Call Outreach**
- Warning box about $300/lead billing
- Target area description input (map support ready via Google Maps API key)
- Assignment method: Valley Ridge or manual
- Assignment logic selector with custom option

### Presale Section

**Multiple Services** (Adjuster Appointment, Scope Follow-Up, Supplement Follow-Up, Measurements, Estimates)
- Reusable automatic/manual selector component
- CRM status trigger input for automatic workflows
- Manual task agreement notice and checkbox
- Service-specific options (reminders, providers, delivery methods)

### Production Section

**Material Orders**
- Automatic/manual workflow selection
- Post-order action (draft, approval, submit)
- Supplier selection with custom option

**Pulling Permits**
- Automatic (on CRM status) or manual workflow
- Specific manual agreement notice for permits

### Post-Sale Section

**7 Services**
- Financial Worksheets, C.O.C. & Invoices, Final Payment Follow-Up
- Warranties, Review Requests, Referral Requests, Thank You Gifts
- Each with appropriate toggles and options

### SOP Preview Panel
- Appears after successful save
- Displays complete JSON configuration
- Shows summary statistics (services active per section)
- Copy-to-clipboard button
- JSON download functionality

## Conditional Rendering Examples

All conditional rendering is clearly commented in the code:

```tsx
{/* Conditional rendering: Show follow-up method selection if Yes is selected */}
{value.leadFollowUp.enabled && (
  <div className="animate-fade-in space-y-4 p-4 bg-forest-50 rounded-lg border border-forest-200">
    {/* ... */}
  </div>
)}
```

## Validation Logic

Manual workflow agreements are validated before save:

```tsx
if (leadsData.leadFollowUp.enabled && leadsData.leadFollowUp.method === 'manual' && !leadsData.leadFollowUp.manualAgreement) {
  errors.push('Lead Follow-Up: You must agree to manual task submission terms')
}
```

## Future Enhancements

Potential additions (not included in current build):
- Google Maps integration for insurance cold call targeting
- Backend API integration for data persistence
- User authentication
- Database storage
- CRM system integration
- File uploads
- Template management
- Audit logs

## Deployment

### Vercel (Recommended for Next.js)
1. Push code to GitHub
2. Connect repository to Vercel
3. Deploy automatically on push

### Other Hosting Options
- Netlify
- AWS Amplify
- Docker containerization
- Self-hosted Node.js server

## Styling & Colors

### Color Palette
- **Forest Green**: Primary actions and accents (#388d79 and variations)
- **Slate**: Text, secondary elements, borders
- **White**: Backgrounds and cards

### CSS Custom Classes
- `.section-card` - Main section containers
- `.service-card` - Individual service cards
- `.input-field` - Form inputs
- `.button-primary` - Main CTA buttons
- `.button-secondary` - Secondary actions
- `.label-text` - Form labels
- `.helper-text` - Helper/description text
- `.warning-box` - Alert/warning boxes
- `.animate-fade-in` - Smooth entrance animations

## Accessibility
- Semantic HTML structure
- Proper label associations with inputs
- Radio button and checkbox grouping
- Focus states on form elements
- High color contrast ratios

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance
- Client-side only (no network requests needed)
- Fast form submissions with instant feedback
- Optimized Tailwind CSS with PurgeCSS
- Minimal JavaScript bundle

## License
© 2024 Valley Ridge Group. All rights reserved.

## Support
For questions or issues, contact Valley Ridge Group directly.
