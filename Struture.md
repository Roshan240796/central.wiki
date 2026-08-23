project-root/
│
├── backend/                # Spring Boot backend
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/com/example/app/   # Java source code
│   │   │   │   ├── controller/         # REST controllers
│   │   │   │   ├── service/            # Business logic
│   │   │   │   ├── repository/         # Database access
│   │   │   │   └── model/              # Entity classes
│   │   │   └── resources/
│   │   │       ├── application.properties # Config (DB, server port, etc.)
│   │   │       └── static/             # Static files (if needed)
│   └── pom.xml                         # Maven build file
│
├── frontend/               # Flutter frontend
│   ├── lib/
│   │   ├── main.dart       # Entry point
│   │   ├── screens/        # UI screens
│   │   ├── widgets/        # Reusable components
│   │   └── services/       # API calls (http client)
│   ├── pubspec.yaml        # Flutter dependencies
│   └── android/ios/        # Native platform folders
│
├── docs/                   # Documentation, notes, setup checklist
│   └── SETUP_CHECKLIST.md
│
└── README.md               # Project overview
