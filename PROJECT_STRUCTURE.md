# Complete Project Folder Structure

## Root Directory
```
.
├── backend/                          # Backend Python application
├── frontend/                         # Frontend React application
└── .DS_Store
```

---

## Backend Structure

```
backend/
├── api/                              # FastAPI REST API
│   ├── __pycache__/
│   ├── __init__.py
│   ├── .env                          # Environment variables
│   ├── .DS_Store
│   └── main.py                       # FastAPI application entry point
│
├── app/                              # Streamlit application
│   ├── __init__.py
│   └── streamlit_app.py              # Streamlit UI application
│
├── dataset/                          # Image datasets for Alzheimer's detection
│   ├── AugmentedAlzheimerDataset/    # Augmented training data
│   │   ├── MildDemented/             # 8,960 images
│   │   ├── ModerateDemented/         # 6,464 images
│   │   ├── NonDemented/              # Images of non-demented cases
│   │   └── VeryMildDemented/         # Images of very mild cases
│   │
│   ├── OriginalDataset/              # Original unaugmented data
│   │   ├── MildDemented/
│   │   ├── ModerateDemented/
│   │   ├── NonDemented/
│   │   └── VeryMildDemented/
│   │
│   ├── test/                         # Test dataset split
│   │   ├── MildDemented/
│   │   ├── ModerateDemented/
│   │   ├── NonDemented/
│   │   └── VeryMildDemented/
│   │
│   ├── train/                        # Training dataset split
│   │   ├── MildDemented/
│   │   ├── ModerateDemented/
│   │   ├── NonDemented/
│   │   └── VeryMildDemented/
│   │
│   ├── val/                          # Validation dataset split
│   │   ├── MildDemented/
│   │   ├── ModerateDemented/
│   │   ├── NonDemented/
│   │   └── VeryMildDemented/
│   │
│   └── .DS_Store
│
├── logs/                             # Training and evaluation logs
│   └── phase1/                       # Phase 1 training logs
│
├── models/                           # Model architecture definitions
│   ├── __pycache__/
│   ├── __init__.py
│   ├── build_model.py                # Model architecture builder
│   └── gradcam.py                    # Grad-CAM visualization implementation
│
├── preprocessing/                    # Data preprocessing utilities
│   ├── __pycache__/
│   ├── __init__.py
│   └── preprocess.py                 # Image preprocessing functions
│
├── saved_models/                     # Trained model artifacts
│   ├── eval/                         # Evaluation results
│   ├── plots/                        # Training/evaluation plots
│   ├── .gitkeep
│   ├── final_model.keras             # Final trained model
│   ├── history_phase1.json           # Phase 1 training history
│   └── history_phase2.json           # Phase 2 training history
│
├── training/                         # Training and evaluation scripts
│   ├── __pycache__/
│   ├── __init__.py
│   ├── evaluate.py                   # Model evaluation functions
│   └── train.py                      # Model training functions
│
├── utils/                            # Utility functions
│   ├── __pycache__/
│   ├── __init__.py
│   ├── data_loader.py                # Data loading utilities
│   └── metrics.py                    # Custom metrics and callbacks
│
├── .DS_Store
├── .gitignore                        # Git ignore rules
├── COMPLETE_MODEL_SOURCE_CODE.txt    # Complete model source code
├── COMPLETE_SOURCE_CODE.txt          # Complete project source code
├── dataset.zip                       # Compressed dataset
├── MAIN_CODE_CONDENSED.txt           # Condensed main code
├── organize_dataset.py               # Dataset organization script
├── Phase2_Technical_Report.md        # Phase 2 technical documentation
├── project_code.zip                  # Compressed project code
├── README.md                         # Backend documentation
├── requirements.txt                  # Python dependencies
└── run_project.sh                    # Project execution script
```

---

## Frontend Structure

```
frontend/
├── .git/                             # Git repository
│   ├── hooks/
│   ├── info/
│   ├── logs/
│   ├── objects/
│   ├── refs/
│   ├── COMMIT_EDITMSG
│   ├── config
│   ├── description
│   ├── FETCH_HEAD
│   ├── HEAD
│   ├── index
│   └── kilo
│
├── .vscode/                          # VS Code settings
│   └── settings.json
│
├── dist/                             # Production build output
│   ├── assets/                       # Compiled assets
│   ├── favicon.ico
│   ├── index.html
│   ├── placeholder.svg
│   └── robots.txt
│
├── node_modules/                     # NPM dependencies (300+ packages)
│   ├── @adobe/
│   ├── @babel/
│   ├── @radix-ui/                    # UI component primitives
│   ├── @supabase/                    # Supabase client
│   ├── @tanstack/                    # TanStack libraries
│   ├── @types/                       # TypeScript type definitions
│   ├── react/
│   ├── react-dom/
│   ├── react-router/
│   ├── react-router-dom/
│   ├── recharts/                     # Chart library
│   ├── tailwindcss/                  # Tailwind CSS
│   ├── typescript/
│   ├── vite/
│   ├── vitest/
│   └── [300+ other packages]
│
├── public/                           # Static public assets
│   ├── favicon.ico
│   ├── placeholder.svg
│   └── robots.txt
│
├── src/                              # Source code
│   ├── assets/                       # Static assets
│   │   └── hero-brain.png            # Hero image
│   │
│   ├── components/                   # React components
│   │   ├── ui/                       # UI component library (shadcn/ui)
│   │   │   ├── accordion.tsx
│   │   │   ├── alert-dialog.tsx
│   │   │   ├── alert.tsx
│   │   │   ├── aspect-ratio.tsx
│   │   │   ├── avatar.tsx
│   │   │   ├── badge.tsx
│   │   │   ├── breadcrumb.tsx
│   │   │   ├── button.tsx
│   │   │   ├── calendar.tsx
│   │   │   ├── card.tsx
│   │   │   ├── carousel.tsx
│   │   │   ├── chart.tsx
│   │   │   ├── checkbox.tsx
│   │   │   ├── collapsible.tsx
│   │   │   ├── command.tsx
│   │   │   ├── context-menu.tsx
│   │   │   ├── DarkVeil.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── drawer.tsx
│   │   │   ├── dropdown-menu.tsx
│   │   │   ├── form.tsx
│   │   │   ├── hover-card.tsx
│   │   │   ├── input-otp.tsx
│   │   │   ├── input.tsx
│   │   │   ├── label.tsx
│   │   │   ├── menubar.tsx
│   │   │   ├── navigation-menu.tsx
│   │   │   ├── pagination.tsx
│   │   │   ├── popover.tsx
│   │   │   ├── progress.tsx
│   │   │   ├── radio-group.tsx
│   │   │   ├── resizable.tsx
│   │   │   ├── scroll-area.tsx
│   │   │   ├── select.tsx
│   │   │   ├── separator.tsx
│   │   │   ├── sheet.tsx
│   │   │   ├── sidebar.tsx
│   │   │   ├── skeleton.tsx
│   │   │   ├── slider.tsx
│   │   │   ├── sonner.tsx
│   │   │   ├── switch.tsx
│   │   │   ├── table.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── textarea.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── toaster.tsx
│   │   │   ├── toggle-group.tsx
│   │   │   ├── toggle.tsx
│   │   │   ├── tooltip.tsx
│   │   │   └── use-toast.ts
│   │   │
│   │   ├── DarkVeil.css               # Dark veil styling
│   │   ├── DarkVeil.tsx               # Dark veil component
│   │   ├── Logo.tsx                   # Logo component
│   │   └── NavLink.tsx                # Navigation link component
│   │
│   ├── hooks/                         # Custom React hooks
│   │   ├── use-mobile.tsx             # Mobile detection hook
│   │   ├── use-toast.ts               # Toast notification hook
│   │   ├── useAuth.ts                 # Authentication hook
│   │   └── useScrollAnimation.ts      # Scroll animation hook
│   │
│   ├── lib/                           # Library configurations
│   │   ├── supabase.ts                # Supabase client setup
│   │   └── utils.ts                   # Utility functions
│   │
│   ├── pages/                         # Page components
│   │   ├── AboutAlzheimersPage.tsx    # About Alzheimer's page
│   │   ├── AuthPage.tsx               # Authentication page
│   │   ├── DashboardLayout.tsx        # Dashboard layout wrapper
│   │   ├── HomePage.tsx               # Home/landing page
│   │   ├── Index.tsx                  # Index/root page
│   │   ├── NotFound.tsx               # 404 page
│   │   ├── ProfilePage.tsx            # User profile page
│   │   ├── ReportsPage.tsx            # Analysis reports page
│   │   └── UploadAnalyzePage.tsx      # Image upload & analysis page
│   │
│   ├── test/                          # Test files
│   │   ├── example.test.ts            # Example test
│   │   └── setup.ts                   # Test setup configuration
│   │
│   ├── .DS_Store
│   ├── App.css                        # App-level styles
│   ├── App.tsx                        # Main App component
│   ├── index.css                      # Global styles
│   ├── main.tsx                       # Application entry point
│   └── vite-env.d.ts                  # Vite environment types
│
├── .DS_Store
├── .env                               # Environment variables
├── .gitignore                         # Git ignore rules
├── bun.lock                           # Bun lock file
├── bun.lockb                          # Bun binary lock file
├── components.json                    # shadcn/ui components config
├── eslint.config.js                   # ESLint configuration
├── index.html                         # HTML entry point
├── package-lock.json                  # NPM lock file
├── package.json                       # NPM dependencies & scripts
├── postcss.config.js                  # PostCSS configuration
├── README.md                          # Frontend documentation
├── tailwind.config.ts                 # Tailwind CSS configuration
├── tsconfig.app.json                  # TypeScript app config
├── tsconfig.json                      # TypeScript base config
├── tsconfig.node.json                 # TypeScript Node config
├── vite.config.ts                     # Vite build configuration
└── vitest.config.ts                   # Vitest test configuration
```

---

## Key Technologies

### Backend
- **Framework**: FastAPI (REST API), Streamlit (UI)
- **ML/DL**: TensorFlow/Keras
- **Image Processing**: OpenCV, PIL
- **Model**: CNN for Alzheimer's detection from MRI images
- **Visualization**: Grad-CAM for model interpretability

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite
- **Routing**: React Router DOM
- **UI Library**: shadcn/ui (Radix UI primitives)
- **Styling**: Tailwind CSS
- **State Management**: React hooks
- **Authentication**: Supabase
- **Charts**: Recharts
- **Testing**: Vitest
- **Animations**: Framer Motion

### Dataset
- **Categories**: 4 classes
  - NonDemented
  - VeryMildDemented
  - MildDemented
  - ModerateDemented
- **Splits**: Train, Validation, Test
- **Format**: JPG images (MRI scans)

---

## Project Purpose

This is an **Alzheimer's Disease Detection System** that uses deep learning to classify MRI brain scans into different stages of dementia. The system includes:

1. **Backend**: ML model training, evaluation, and inference API
2. **Frontend**: User-friendly web interface for uploading MRI scans and viewing analysis results
3. **Dataset**: Organized MRI images for training and testing the classification model
