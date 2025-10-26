
```markdown
/src
│
├── /Controllers
│   ├── HomeController.cs
│   └── (custom controllers for API endpoints if needed)
│
├── /Models
│   ├── /ViewModels
│   │   ├── HomeViewModel.cs
│   │   └── BlockViewModel.cs
│   ├── /Generated
│   │   └── (auto-generated models by Umbraco ModelsBuilder)
│   └── CustomModels.cs
│
├── /Services
│   ├── EmailService.cs
│   └── (any business logic or data interaction layer)
│
├── /Repositories
│   ├── BookingRepository.cs
│   └── (optional if you separate database logic)
│
├── /Mappers
│   └── BlockMapper.cs
│
├── /Views
│   ├── /Shared
│   │   ├── _Layout.cshtml
│   │   ├── _Header.cshtml
│   │   ├── _Footer.cshtml
│   │   └── _Scripts.cshtml
│   │
│   ├── /Partials
│   │   ├── /Blocks
│   │   │   ├── HeroBlock.cshtml
│   │   │   └── FooterBlock.cshtml
│   │   │
│   │   └── /Components
│   │       ├── Navigation.cshtml
│   │       ├── Breadcrumb.cshtml
│   │       └── LanguageSwitcher.cshtml
│   │
│   ├── /PageTemplates
│   │   ├── HomePage.cshtml
│   │   └── (one for each document type)
│   │
│   └── /Emails
│       └── ContactFormSubmission.cshtml
│
├── /wwwroot
│   ├── /css
│   ├── /js
│   ├── /images
│   └── /fonts
│
├── /App_Plugins
│   └── (for any custom property editors or third-party Umbraco packages)
│
├── /uSync
│   └── (auto-generated config for content types, data types, etc.)
│
└── Startup.cs / Program.cs / appsettings.json
```

