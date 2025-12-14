# ResumeBuilder Pro 🚀

A professional, modern, and fully-featured automatic resume generator with beautiful UI/UX. Create world-class resumes in minutes and download them as PDF with just one click!

![ResumeBuilder Pro](https://img.shields.io/badge/Resume-Builder-blue) ![Version](https://img.shields.io/badge/version-1.0.0-green) ![License](https://img.shields.io/badge/license-MIT-blue)

## ✨ Features

### 🎨 **Multiple Professional Templates**
- **Professional** - Classic, business-focused layout perfect for corporate roles
- **Modern** - Eye-catching sidebar design for tech and creative industries
- **Creative** - Bold, colorful design for designers and creative professionals
- **Minimal** - Clean, simple layout for any profession

### 📝 **Comprehensive Resume Sections**
- ✅ Personal Information (Name, Contact, Social Links)
- ✅ Professional Summary/Objective
- ✅ Work Experience (Multiple positions)
- ✅ Education (Multiple degrees)
- ✅ Skills (Comma-separated list)
- ✅ Projects (With links and descriptions)
- ✅ Certifications (With credential IDs)
- ✅ Languages (With proficiency levels)

### 🚀 **Advanced Features**
- **Real-time Preview** - See changes instantly as you type
- **One-Click PDF Download** - Export your resume as PDF instantly using jsPDF + html2canvas
- **Responsive Design** - Works perfectly on desktop, tablet, and mobile devices
- **Zoom Controls** - Zoom in/out on the preview for better visibility
- **Auto-save** - Automatically saves your work every 30 seconds to browser storage
- **Local Storage** - Save and load resumes from browser storage (offline support)
- **Form Validation** - Required fields ensure complete information
- **Dynamic Sections** - Add/remove multiple experiences, education entries, etc.
- **Template Switching** - Switch between templates without losing data

### 💾 **Data Persistence**
- **Browser Local Storage** - Auto-save and manual save functionality
- **Table API Integration** - Save resumes to database for long-term storage
- **JSON Export/Import** - Export resume data as JSON for backup

## 🎯 Use Cases

- Job seekers creating professional resumes
- Career counselors helping clients
- University career centers
- Freelancers maintaining multiple resume versions
- HR professionals formatting candidate resumes
- Anyone needing a quick, professional resume

## 🛠️ Technology Stack

### Frontend
- **HTML5** - Semantic markup
- **CSS3** - Modern styling with CSS Grid and Flexbox
- **Vanilla JavaScript** - No framework dependencies
- **Google Fonts** - Inter & Playfair Display
- **Font Awesome 6** - Professional icons

### Libraries (CDN)
- **jsPDF** (v2.5.1) - PDF generation
- **html2canvas** (v1.4.1) - HTML to canvas conversion for PDF

### Data Storage
- **RESTful Table API** - Backend data persistence
- **Browser LocalStorage** - Offline/client-side storage

## 📂 Project Structure

```
resume-builder-pro/
├── index.html              # Main HTML file
├── css/
│   └── style.css          # Comprehensive styling
├── js/
│   ├── main.js            # Core functionality, form handling, PDF generation
│   └── storage.js         # Data persistence (Table API & LocalStorage)
└── README.md              # Project documentation
```

## 🚀 Getting Started

### Installation

1. **Clone or download the project**
   ```bash
   git clone <repository-url>
   cd resume-builder-pro
   ```

2. **Open in browser**
   - Simply open `index.html` in any modern web browser
   - Or use a local development server:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js (with http-server)
   npx http-server
   ```

3. **Start building your resume!**
   - Fill in your information
   - Choose a template
   - Preview in real-time
   - Download as PDF

### No Build Process Required! ✅
This is a static website with no dependencies or build steps. Just open and use!

## 📖 How to Use

### Basic Usage

1. **Choose Your Template**
   - Select from Professional, Modern, Creative, or Minimal templates
   - Switch templates anytime to see different styles

2. **Fill in Your Information**
   - **Personal Info**: Name, job title, contact details, social links
   - **Summary**: Brief professional summary (2-4 sentences)
   - **Experience**: Add multiple work experiences with descriptions
   - **Education**: Add your educational background
   - **Skills**: List your skills (comma-separated)
   - **Projects**: Showcase your projects with links
   - **Certifications**: List professional certifications
   - **Languages**: List languages with proficiency levels

3. **Preview Your Resume**
   - See real-time preview on the right panel
   - Use zoom controls to adjust view
   - Click "Update Preview" to refresh if needed

4. **Download as PDF**
   - Click the green "Download PDF" button
   - Your resume will be generated and downloaded automatically
   - File name format: `YourName_Resume.pdf`

### Advanced Features

#### Adding Multiple Entries
- Click "+ Add Experience" to add more work positions
- Click "+ Add Education" for multiple degrees
- Click "+ Add Certification" for certifications
- Click "+ Add Project" for projects
- Use the trash icon to remove entries

#### Saving Your Work
- **Auto-save**: Automatic save every 30 seconds to browser storage
- **Manual Save**: Click "Save Locally" button
- **Database Save**: Use `saveResumeToDatabase()` function in console

#### Loading Saved Resumes
- **From Local Storage**: Use `loadResumeFromLocalStorage()` function
- **From Database**: Use `loadResumeById(resumeId)` function
- Auto-save recovery prompt on page load if available

#### Exporting/Importing Data
```javascript
// Export resume data as JSON
exportResumeAsJSON();

// Import from JSON file
// Use file input: <input type="file" onchange="importResumeFromJSON(this.files[0])">
```

## 🎨 Customization

### Changing Colors
Edit CSS variables in `css/style.css`:
```css
:root {
    --primary: #4F46E5;        /* Main brand color */
    --secondary: #10B981;      /* Success/accent color */
    --dark: #1F2937;          /* Text color */
    /* ... more variables */
}
```

### Adding New Templates
1. Create template CSS in `css/style.css`:
   ```css
   .template-yourname {
       /* Your styles */
   }
   ```

2. Add template option in HTML:
   ```html
   <label class="template-option">
       <input type="radio" name="template" value="yourname">
       <div class="template-card">
           <i class="fas fa-icon"></i>
           <span>Your Template</span>
       </div>
   </label>
   ```

3. Create generator function in `js/main.js`:
   ```javascript
   function generateYournameTemplate(data) {
       // Generate HTML for your template
   }
   ```

## 💻 API Reference

### Table API Endpoints

The application can interact with a RESTful Table API for data persistence:

#### Get All Resumes
```javascript
GET tables/resumes?page=1&limit=10&sort=-last_modified
Response: {data: [], total: number, page: number, limit: number}
```

#### Get Single Resume
```javascript
GET tables/resumes/{resume_id}
Response: {id, full_name, job_title, email, resume_data, ...}
```

#### Create Resume
```javascript
POST tables/resumes
Body: {full_name, job_title, email, phone, template_type, resume_data}
Response: {id, created_at, updated_at, ...}
```

#### Update Resume
```javascript
PUT tables/resumes/{resume_id}
Body: {full_name, job_title, email, phone, template_type, resume_data}
Response: {id, updated_at, ...}
```

#### Delete Resume
```javascript
DELETE tables/resumes/{resume_id}
Response: 204 No Content
```

### JavaScript Functions

#### Core Functions (main.js)
```javascript
updatePreview()                    // Update resume preview
collectFormData()                  // Collect all form data into object
downloadPDF()                      // Generate and download PDF
clearForm()                        // Clear all form data
addExperience()                    // Add new experience entry
addEducation()                     // Add new education entry
addCertification()                 // Add new certification entry
addProject()                       // Add new project entry
zoomIn() / zoomOut()              // Zoom controls
```

#### Storage Functions (storage.js)
```javascript
// Database Operations
saveResumeToDatabase()                    // Save to database
loadAllResumes(page, limit)              // Load all resumes
loadResumeById(resumeId)                 // Load specific resume
updateResume(resumeId)                   // Update resume
deleteResume(resumeId)                   // Delete resume
searchResumes(query)                     // Search resumes

// Local Storage
saveResumeToLocalStorage(name)           // Save to browser
loadResumeFromLocalStorage(name)         // Load from browser
enableAutoSave()                         // Enable auto-save
disableAutoSave()                        // Disable auto-save

// Import/Export
exportResumeAsJSON()                     // Export as JSON file
importResumeFromJSON(file)              // Import from JSON file

// Utility
populateFormWithResumeData(resume)      // Populate form from data
clearAllDynamicItems()                   // Clear dynamic sections
```

## 📊 Database Schema

### Table: `resumes`

| Field         | Type      | Description                              |
|---------------|-----------|------------------------------------------|
| id            | text      | Unique identifier (UUID)                 |
| full_name     | text      | Full name of resume owner                |
| job_title     | text      | Professional title                       |
| email         | text      | Email address                            |
| phone         | text      | Phone number                             |
| template_type | text      | Template name (professional/modern/etc)  |
| resume_data   | rich_text | Complete resume data in JSON format      |
| last_modified | datetime  | Last modification timestamp              |
| created_at    | datetime  | Creation timestamp (auto-generated)      |
| updated_at    | datetime  | Update timestamp (auto-generated)        |

## 🌟 Currently Completed Features

✅ **UI/UX Design**
- Beautiful, modern interface with professional styling
- Responsive layout for all screen sizes
- Smooth animations and transitions
- Intuitive form layout with clear sections

✅ **Form Functionality**
- All major resume sections implemented
- Dynamic add/remove for multiple entries
- Form validation for required fields
- Real-time preview updates
- Current job checkbox functionality

✅ **Template System**
- 4 professional templates (Professional, Modern, Creative, Minimal)
- Easy template switching
- Consistent data across templates
- Print-friendly designs

✅ **PDF Generation**
- One-click PDF download
- High-quality output using html2canvas + jsPDF
- Proper A4 page formatting
- Automatic filename generation

✅ **Data Persistence**
- Table API schema created
- Database CRUD operations implemented
- Browser LocalStorage support
- Auto-save every 30 seconds
- JSON export/import functionality

✅ **Additional Features**
- Zoom controls for preview
- Clear form functionality
- Sample data structure
- Comprehensive error handling

## 🚧 Features Not Yet Implemented

The following features can be added in future versions:

### Backend Features
- ❌ User authentication and accounts
- ❌ Multiple resume management dashboard
- ❌ Resume analytics (views, downloads)
- ❌ Resume sharing via unique URLs
- ❌ Cloud storage integration

### Advanced Features
- ❌ Cover letter generator
- ❌ LinkedIn profile import
- ❌ ATS (Applicant Tracking System) optimization checker
- ❌ Grammar and spell checker
- ❌ Multiple language support (i18n)
- ❌ Email resume directly to employers
- ❌ Resume versioning/history
- ❌ Collaborative editing

### UI Enhancements
- ❌ Drag-and-drop section reordering
- ❌ Custom color picker for templates
- ❌ Font selection options
- ❌ Image/photo upload for profile picture
- ❌ Rich text editor for descriptions
- ❌ Preview on multiple devices simultaneously

### Export Options
- ❌ Export to Word (.docx)
- ❌ Export to HTML
- ❌ Export to plain text
- ❌ Print directly without download

## 🎯 Recommended Next Steps

### For Users
1. **Fill in your information** and create your first resume
2. **Try different templates** to find your favorite style
3. **Download your resume** as PDF
4. **Save your work** using the "Save Locally" button
5. **Customize** the colors or content to match your brand

### For Developers
1. **Add user authentication** for personal accounts
2. **Create a dashboard** for managing multiple resumes
3. **Implement advanced search** for saved resumes
4. **Add more templates** for variety
5. **Integrate with LinkedIn API** for profile import
6. **Add image upload** for profile photos
7. **Create admin panel** for template management
8. **Implement analytics** dashboard
9. **Add email functionality** to send resumes
10. **Create mobile app** version (React Native, Flutter)

### For Designers
1. Design additional professional templates
2. Create industry-specific resume layouts
3. Design a modern dashboard interface
4. Create marketing materials and landing page
5. Design mobile-optimized layouts

## 🔧 Browser Compatibility

- ✅ Chrome 90+ (Recommended)
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Opera 76+

**Note**: PDF generation requires modern browser support for canvas and blob APIs.

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above (Full two-column layout)
- **Tablet**: 768px - 1199px (Single column, scaled preview)
- **Mobile**: Below 768px (Optimized mobile layout)

## 🐛 Known Issues

- None currently reported! 🎉

## 💡 Tips & Best Practices

### For Best Results
1. **Be Concise**: Keep descriptions clear and bullet-pointed
2. **Use Action Verbs**: Start bullet points with strong verbs (Led, Developed, Increased)
3. **Quantify Achievements**: Include numbers and percentages when possible
4. **Customize**: Tailor your resume for each job application
5. **Proofread**: Check for spelling and grammar errors
6. **Keep Updated**: Regularly update your resume with new skills and experiences

### PDF Generation Tips
1. Ensure preview looks good before downloading
2. Check that all information is visible
3. Use zoom controls if needed
4. Download may take a few seconds for complex resumes

### Data Management
1. Save frequently using "Save Locally" button
2. Export JSON backup of important resumes
3. Use descriptive names when saving multiple versions
4. Clear browser cache carefully (you may lose auto-saved data)

## 📄 License

MIT License - Feel free to use this project for personal or commercial purposes.

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📞 Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Contact via email
- Check the FAQ section

## 🙏 Acknowledgments

- **Font Awesome** for the beautiful icons
- **Google Fonts** for the typography
- **jsPDF** for PDF generation
- **html2canvas** for HTML to canvas conversion

## 📈 Version History

### v1.0.0 (Current)
- Initial release
- 4 professional templates
- Complete resume sections
- PDF download functionality
- Data persistence (LocalStorage + Table API)
- Auto-save feature
- Responsive design
- Real-time preview

---

## 🚀 Quick Start Example

```javascript
// Example: Programmatically create and download a resume

// 1. Fill form data
document.getElementById('fullName').value = 'John Doe';
document.getElementById('jobTitle').value = 'Senior Software Engineer';
document.getElementById('email').value = 'john@example.com';
// ... fill other fields

// 2. Update preview
updatePreview();

// 3. Download PDF
downloadPDF();
```

---

**Made with ❤️ for job seekers worldwide**

**Start Building Your Dream Resume Today! 🎯**
