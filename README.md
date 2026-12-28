<h1 align="center">Flutter Story Reader</h1>

<p align="center">
  A full-featured manga &amp; comic reader mobile application built with <strong>Flutter</strong>, <strong>MVVM (Provider)</strong>, <strong>Firebase Authentication</strong>, and <strong>SQLite</strong>.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-3.x-02569B?style=flat-square&logo=flutter" alt="Flutter" />
  <img src="https://img.shields.io/badge/Dart-3.10%2B-0175C2?style=flat-square&logo=dart" alt="Dart" />
  <img src="https://img.shields.io/badge/Architecture-MVVM%20%2B%20Provider-purple?style=flat-square" alt="MVVM" />
  <img src="https://img.shields.io/badge/Auth-Firebase%20Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black" alt="Firebase Auth" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite" alt="SQLite" />
</p>

---

## Features

- **Authentication**: Sign up and sign in securely with Firebase Authentication.
- **Story Management**: Create, edit, and delete stories with cover art, genres, author info, and status.
- **Chapter Management**: Add and edit multi-image chapters with ordered image pages.
- **Smooth Reader Experience**: Dedicated chapter reading screen with intuitive chapter navigation.
- **Favorites &amp; Reading History**: Bookmark favorite stories and automatically track recently read chapters.
- **Comments**: Post and view reader comments on each story.
- **Light &amp; Dark Theme**: Toggle between Light Mode and Dark Mode with persistent preferences.
- **User Profile**: Customize display name and profile avatar.

## Architecture

The project follows the **MVVM (Model - View - ViewModel)** pattern powered by `Provider`:

```mermaid
flowchart TD
    Views["Views (Screens &amp; Reusable Widgets)"] -->|"Provider.of / Consumer"| ViewModels["ViewModels (AuthProvider, StoryProvider, ThemeProvider)"]
    ViewModels --> Services["Services (DatabaseHelper, FirebaseService)"]
    Services --> Models["Models (Story, Chapter, Comment, ReadingHistory)"]
```

## Project Structure

```text
lib/
├── main.dart                          # Application entry point & provider setup
├── firebase_options.dart              # Firebase configuration
├── models/                            # Data models
│   ├── story.dart                     # Story entity
│   ├── chapter.dart                   # Chapter & ChapterImage entities
│   ├── comment.dart                   # Comment entity
│   └── reading_history.dart           # ReadingHistory entity
├── services/                          # Business logic & persistence
│   ├── database_helper.dart           # SQLite CRUD operations
│   └── firebase_service.dart          # Firebase authentication & helpers
├── viewmodels/                        # State management (Provider)
│   ├── auth_provider.dart             # Login / registration state
│   ├── story_provider.dart            # Stories, chapters, favorites & comments
│   └── theme_provider.dart            # Light / Dark theme state
└── views/                             # UI screens & widgets
    ├── main_navigation.dart           # Main bottom navigation shell
    ├── auth_screen.dart               # Sign in / sign up screen
    ├── home_screen.dart               # Home feed & story catalog
    ├── my_stories_screen.dart         # Manage user-created stories
    ├── story_form_screen.dart         # Create / edit story form
    ├── story_detail_screen.dart       # Story details & chapter list
    ├── chapter_form_screen.dart       # Add new chapter form
    ├── chapter_edit_screen.dart       # Edit existing chapter
    ├── chapter_reading_screen.dart    # Manga / comic chapter reader
    ├── reading_history_screen.dart    # Reading history list
    ├── profile_screen.dart            # User profile & settings
    └── widgets/
        └── story_card.dart            # Reusable story card widget
```

## Database Schema (SQLite)

```sql
-- Stories table
stories(id, title, author, description, cover_image, status, genres, is_favorite, view_count, created_at)

-- Chapters table
chapters(id, story_id, chapter_number, title, created_at)

-- Chapter pages table
chapter_images(id, chapter_id, image_path, order_index)

-- Comments table
comments(id, story_id, username, avatar_path, content, created_at)

-- Reading history table
reading_history(id, story_id, chapter_id, read_at)
```

## Tech Stack &amp; Dependencies

| Package | Purpose |
|---|---|
| `provider` | State management (MVVM) |
| `sqflite` &amp; `path` | Local SQLite database |
| `firebase_core` &amp; `firebase_auth` | User authentication |
| `image_picker` | Pick cover/chapter/avatar images from gallery |
| `shared_preferences` | Local user settings &amp; theme persistence |
| `path_provider` | Local file system paths |
| `flutter_dotenv` | Environment variable management (`.env`) |
| `intl` | Date &amp; time formatting |

## Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/nhuonggvn/flutter-story-reader.git
   cd flutter-story-reader
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Configure Firebase**
   - Create a `.env` file with your Firebase configuration keys (see `lib/firebase_options.dart`).
   - Place `google-services.json` inside `android/app/`.

4. **Run the app**
   ```bash
   flutter run
   ```

## Screenshots

### Light Mode
<p>
  <img src="Pictures/Screenshot_1.jpg" width="180" alt="Light Screen 1" />
  <img src="Pictures/Screenshot_2.jpg" width="180" alt="Light Screen 2" />
  <img src="Pictures/Screenshot_3.jpg" width="180" alt="Light Screen 3" />
  <img src="Pictures/Screenshot_4.jpg" width="180" alt="Light Screen 4" />
  <img src="Pictures/Screenshot_5.jpg" width="180" alt="Light Screen 5" />
  <img src="Pictures/Screenshot_6.jpg" width="180" alt="Light Screen 6" />
  <img src="Pictures/Screenshot_7.jpg" width="180" alt="Light Screen 7" />
  <img src="Pictures/Screenshot_8.jpg" width="180" alt="Light Screen 8" />
  <img src="Pictures/Screenshot_9.jpg" width="180" alt="Light Screen 9" />
  <img src="Pictures/Screenshot_10.jpg" width="180" alt="Light Screen 10" />
  <img src="Pictures/Screenshot_11.jpg" width="180" alt="Light Screen 11" />
  <img src="Pictures/Screenshot_12.jpg" width="180" alt="Light Screen 12" />
</p>

### Dark Mode
<p>
  <img src="Pictures/Screenshot_1%20(2).jpg" width="180" alt="Dark Screen 1" />
  <img src="Pictures/Screenshot_2%20(2).jpg" width="180" alt="Dark Screen 2" />
  <img src="Pictures/Screenshot_3%20(2).jpg" width="180" alt="Dark Screen 3" />
  <img src="Pictures/Screenshot_4%20(2).jpg" width="180" alt="Dark Screen 4" />
  <img src="Pictures/Screenshot_5%20(2).jpg" width="180" alt="Dark Screen 5" />
  <img src="Pictures/Screenshot_6%20(2).jpg" width="180" alt="Dark Screen 6" />
  <img src="Pictures/Screenshot_7%20(2).jpg" width="180" alt="Dark Screen 7" />
  <img src="Pictures/Screenshot_8%20(2).jpg" width="180" alt="Dark Screen 8" />
  <img src="Pictures/Screenshot_9%20(2).jpg" width="180" alt="Dark Screen 9" />
</p>

## Author &amp; License

- Developed for educational and portfolio purposes by **Nguyễn Văn Hưởng (`nhuonggvn`) — 2026**.
- Please credit the author if you reuse or adapt this project.
