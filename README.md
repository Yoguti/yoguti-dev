website/
|
|-- README.md                     # Project overview, setup instructions and architecture
|-- LICENSE                       # Open-source license
|
|-- site/                         # Entire GitHub Pages website (served statically)
|   |
|   |-- index.html                # Homepage / landing page
|   |
|   |-- about/                    # About me page
|   |   `-- index.html
|   |
|   |-- portfolio/                # Portfolio overview and featured work
|   |   `-- index.html
|   |
|   |-- resume/                   # Resume / CV page
|   |   `-- index.html
|   |
|   |-- projects/                 # Projects listing page
|   |   |
|   |   |-- index.html            # Lists every project
|   |   |
|   |   |-- snn/                  # SNN project page
|   |   |   `-- index.html
|   |   |
|   |   |-- fighting-game/        # Fighting game project page
|   |   |   `-- index.html
|   |   |
|   |   `-- soup/                 # Interactive worldbuilding application
|   |       |
|   |       |-- index.html        # Main Soup application page
|   |       |-- css/              # Soup-specific styling
|   |       |-- js/               # Application logic (map interaction, editor, GitHub API)
|   |       |-- images/           # UI images and static assets
|   |       `-- icons/            # Interface icons and buttons
|   |
|   `-- shared/                   # Assets shared by the entire website
|       |-- css/                  # Global website styles
|       |-- js/                   # Shared utility scripts
|       `-- fonts/                # Website fonts
|
|-- soup/                         # Everything related to the Soup worldbuilding project
|   |
|   |-- world/                    # The editable world data (acts as the database)
|   |   |
|   |   |-- map.png               # Static fantasy map artwork
|   |   |                           # The visual background; never edited by users
|   |   |
|   |   |-- regions.svg           # Transparent clickable region overlay
|   |   |                           # Defines region boundaries and click areas
|   |   |
|   |   |-- regions.json          # Global list of regions and their IDs
|   |   |                           # Links map regions to their content folders
|   |   |
|   |   |-- regions/              # One folder per predefined region
|   |   |   |
|   |   |   |-- empire/
|   |   |   |   |-- region.json   # Region metadata (owner, collaborators, settings)
|   |   |   |   |-- page.md       # Region lore/content written in Markdown
|   |   |   |   `-- images/       # Images used inside this region's page
|   |   |   |
|   |   |   |-- forest/
|   |   |   |   |-- region.json
|   |   |   |   |-- page.md
|   |   |   |   `-- images/
|   |   |   |
|   |   |   |-- mountains/
|   |   |   `-- ...
|   |   |
|   |   |-- shared-images/        # Images referenced by multiple regions
|   |   |
|   |   `-- assets/               # General world assets (icons, textures, overlays)
|   |
|   |-- schema/                   # File format definitions and validation schemas
|   |                               # Ensures region.json and world files stay consistent
|   |
|   |-- docs/                     # Technical documentation and contributor guides
|   |                               # Explains editing rules and project structure
|   |
|   `-- tools/                    # Offline utilities
|                                   # Validation scripts, import/export tools, converters
|
`-- .github/                      # GitHub-specific configuration
    |
    |-- workflows/                # GitHub Actions
    |                               # Deployment, validation, automated checks
    |
    |-- ISSUE_TEMPLATE/           # Templates for bug reports and feature requests
    |
    |-- PULL_REQUEST_TEMPLATE.md  # Template shown when contributors open Pull Requests
    |
    `-- CODEOWNERS                # Defines who reviews changes to specific files
