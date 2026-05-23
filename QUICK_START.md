# 🚀 Quick Start Guide

## Get Started in 5 Minutes

### Step 1: Install Dependencies
```bash
npm install
```

### Step 2: Run Development Server
```bash
npm run dev
```

### Step 3: Open in Browser
Navigate to **http://localhost:3000**

You should see the SOP Builder with:
- Forest green header
- Company Information section at the top
- Leads, Presale, Production, and Post-Sale sections
- Save SOP Preferences button

---

## How to Use the App

### 1. **Fill Company Information**
   - Company name, contact person, communication method
   - CRM selection, target customer, project type
   - Service area and business hours

### 2. **Configure Each Service Section**
   - **Enable or disable** each service with Yes/No toggle
   - **Choose workflow method** (Automatic or Manual)
   - **Fill in required fields** for your selection
   - Watch options appear/disappear based on your choices

### 3. **Review & Agree**
   - If selecting manual workflows, **check the agreement box**
   - Read all helper text and notices
   - Error messages will appear if validation fails

### 4. **Save Configuration**
   - Click **"Save SOP Preferences"** button
   - Error messages appear if required fields are missing
   - Fix errors and try again

### 5. **Review & Export**
   - After save, see the **SOP Preview** section
   - View your complete configuration as JSON
   - Copy to clipboard or download as file

---

## Testing the Conditional Logic

### Try These Actions:
1. **Enable Lead Follow-Up → Select Automatic**
   - See CRM Status Trigger and Frequency fields appear
   
2. **Select Lost Lead Follow-Up → Enable**
   - See frequency options appear nested below
   
3. **Insurance Cold Calls → Select Manual Assignment**
   - See assignee text input appear
   
4. **Presale Services → Select Automatic + Choose Manual Backup**
   - See warning box and agreement checkbox appear
   
5. **Estimates → Select Custom Delivery**
   - See custom frequency input appear

---

## File Organization

Key files you might want to edit:

- **`app/colors`** - Change Forest/Slate colors in `tailwind.config.ts`
- **Form content** - Edit section descriptions in component files
- **Validation rules** - Edit in `app/components/SOPBuilder.tsx`
- **Types/structure** - Define data shape in `app/types/index.ts`

---

## Common Tasks

### Change the Color Scheme
Edit `tailwind.config.ts`:
```ts
colors: {
  'forest': { ... },  // Change these hex values
  'slate': { ... }
}
```

### Add a New Service
1. Add to appropriate `Section` interface in `app/types/index.ts`
2. Create input in corresponding section component
3. Add validation in `SOPBuilder.tsx` if needed

### Modify Section Layout
Edit the component files in `app/components/sections/` - they use Tailwind CSS classes.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Port 3000 already in use | Run `npm run dev -- -p 3001` |
| Styles not updating | Restart dev server |
| Can't submit form | Check browser console for validation errors |
| Export not working | Browser may need to allow downloads |

---

## Next Steps

### For Production Deploy:
1. Run `npm run build`
2. Test with `npm start`
3. Deploy to Vercel, Netlify, or your server

### To Add Backend Later:
1. Create API routes in `app/api/`
2. Replace local state with fetch calls
3. Connect to database

### For Google Maps Integration:
1. Get API key from Google Cloud Console
2. Add to `.env.local` as `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY`
3. Update insurance cold calls section component

---

## Support

For detailed documentation, see **README.md**

For Valley Ridge Group specific questions, contact your project manager.

Happy building! 🏗️
