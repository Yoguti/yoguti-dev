website/
│
├── README.md                     // Project overview, setup instructions and architecture
├── LICENSE                       // Open-source license
│
├── site/                         // Entire GitHub Pages website (served statically)
│   │
│   ├── index.html                // Homepage / landing page
│   │
│   ├── about/                    // About me page
│   │   └── index.html
│   │
│   ├── portfolio/                // Portfolio overview and featured work
│   │   └── index.html
│   │
│   ├── resume/                   // Resume / CV page
│   │   └── index.html
│   │
│   ├── projects/                 // Projects listing page
│   │   │
│   │   ├── index.html            // Lists every project
│   │   │
│   │   ├── snn/                  // SNN project page
│   │   │   └── index.html
│   │   │
│   │   ├── fighting-game/        // Fighting game project page
│   │   │   └── index.html
│   │   │
│   │   └── soup/                 // Interactive worldbuilding application
│   │       │
│   │       ├── index.html        // Main application page
│   │       ├── css/              // Styles specific to Soup
│   │       ├── js/               // Frontend logic (map, editor, GitHub API, UI...)
│   │       ├── images/           // UI graphics and static assets
│   │       └── icons/            // Toolbar and interface icons
│   │
│   └── shared/                   // Assets shared by the entire website
│       ├── css/                  // Global styles
│       ├── js/                   // Shared utility scripts
│       └── fonts/                // Website fonts
│
├── soup/                         // Everything related to the Soup project
│   │
│   ├── world/                    // The editable world (the "database")
│   │   │
│   │   ├── map.json              // Global map configuration and list of all regions
│   │   │
│   │   ├── maps/                 // Background maps (political, terrain, climate...)
│   │   │
│   │   ├── regions/              // One folder per region
│   │   │   │
│   │   │   ├── empire/
│   │   │   │   ├── region.json   // Metadata (owner, collaborators, polygon, colors...)
│   │   │   │   ├── page.md       // Region lore written in Markdown
│   │   │   │   └── images/       // Images belonging only to this region
│   │   │   │
│   │   │   ├── forest/
│   │   │   ├── mountains/
│   │   │   └── ...
│   │   │
│   │   ├── shared-images/        // Images used by multiple regions
│   │   │
│   │   └── assets/               // Miscellaneous world assets (overlays, textures, icons...)
│   │
│   ├── schema/                   // JSON schemas and file format specifications
│   │
│   ├── docs/                     // Technical documentation and design notes
│   │
│   └── tools/                    // Offline scripts for validation, conversion and maintenance
│
└── .github/                      // GitHub-specific configuration
    ├── workflows/                // GitHub Actions (deploy website, validate world...)
    ├── ISSUE_TEMPLATE/           // Templates for bug reports and feature requests
    ├── PULL_REQUEST_TEMPLATE.md  // Template shown when contributors open Pull Requests
    └── CODEOWNERS                // Defines who reviews changes to files/directories
