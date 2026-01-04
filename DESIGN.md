# Personal PDF Reader - Design Document

## Overview
A mobile-first web application for reading PDFs with an e-reader experience, optimized for smartphone usage with customizable reading settings and progress tracking.

## Core Requirements
- PDF upload and text/structure extraction
- E-reader interface optimized for mobile
- Customizable reading experience (fonts, colors, sizes)
- Chapter/section navigation
- Reading progress tracking
- Future: inline images

## Recommended Architecture

### Tech Stack (Lightweight Approach)

#### Frontend
- **Framework**: React 18 + Vite
- **Styling**: TailwindCSS (mobile-first utilities)
- **State Management**: Zustand (lightweight, ~1KB)
- **PDF Display**: react-reader or custom reader component
- **UI Components**: Headless UI or shadcn/ui (accessible, customizable)
- **PWA**: Vite PWA plugin for offline reading capability

#### Backend
- **Runtime**: Node.js 20+
- **Framework**: Express.js (minimal API server)
- **PDF Processing**: pdf-parse or pdf-lib for text extraction
- **Structure Detection**: Custom heuristics + optional Gemini API for chapter detection

#### Database & Storage
- **Primary Database**: Supabase (PostgreSQL)
  - User authentication (built-in)
  - Document metadata
  - Reading progress
  - User preferences
- **File Storage**: Supabase Storage
  - Original PDFs
  - Extracted text/structure (JSON)

#### Hosting & Deployment
- **Application**: Google Cloud Run (serves both frontend and backend)
  - Express server serves built React app as static files
  - Same container handles API requests and serves frontend
  - Monorepo structure (frontend + backend in same repo)
- **CI/CD**: GitHub Actions
  - Build React app → Build Docker image → Deploy to Cloud Run

## Data Model

### Tables

```sql
-- Users (handled by Supabase Auth)

-- documents
CREATE TABLE documents (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  title TEXT NOT NULL,
  filename TEXT NOT NULL,
  file_path TEXT NOT NULL, -- Supabase storage path
  file_size INTEGER,
  upload_date TIMESTAMP DEFAULT NOW(),
  total_pages INTEGER,
  extraction_status TEXT DEFAULT 'pending', -- pending, processing, completed, failed
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- document_structure
CREATE TABLE document_structure (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
  content JSONB NOT NULL, -- structured text with chapters/sections
  toc JSONB, -- table of contents
  created_at TIMESTAMP DEFAULT NOW()
);

-- reading_progress
CREATE TABLE reading_progress (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  document_id UUID REFERENCES documents(id) ON DELETE CASCADE,
  position INTEGER NOT NULL, -- character or paragraph index
  progress_percentage DECIMAL(5,2),
  last_read TIMESTAMP DEFAULT NOW(),
  UNIQUE(user_id, document_id)
);

-- user_preferences
CREATE TABLE user_preferences (
  user_id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  font_family TEXT DEFAULT 'serif',
  font_size INTEGER DEFAULT 16,
  font_weight INTEGER DEFAULT 400,
  line_height DECIMAL(3,1) DEFAULT 1.6,
  background_color TEXT DEFAULT '#ffffff',
  text_color TEXT DEFAULT '#000000',
  theme TEXT DEFAULT 'light', -- light, dark, sepia
  created_at TIMESTAMP DEFAULT NOW(),
  updated_at TIMESTAMP DEFAULT NOW()
);

-- Indexes
CREATE INDEX idx_documents_user_id ON documents(user_id);
CREATE INDEX idx_reading_progress_user_id ON reading_progress(user_id);
CREATE INDEX idx_reading_progress_document_id ON reading_progress(document_id);
```

## Application Flow

### 1. PDF Upload & Processing

```
User uploads PDF
    ↓
Frontend uploads to Supabase Storage
    ↓
Frontend calls Backend API /api/process-pdf
    ↓
Backend downloads PDF from Supabase Storage
    ↓
Extract text + metadata using pdf-parse
    ↓
Detect structure (headings, chapters, paragraphs)
    - Option A: Heuristic detection (font sizes, formatting)
    - Option B: Use Gemini API for intelligent chapter detection
    ↓
Store structured content in document_structure table
    ↓
Update document status to 'completed'
    ↓
Frontend polls/subscribes for completion
    ↓
Display document in reader
```

### 2. Reading Experience

```
User opens document
    ↓
Fetch document_structure and reading_progress
    ↓
Render content with user's preferences
    ↓
Track scroll position
    ↓
Debounce and update reading_progress every 3-5 seconds
    ↓
User closes app
    ↓
Final progress update saved
```

### 3. Structure Detection Strategy

**Approach 1: Heuristic-based (Lightweight)**
- Analyze font sizes in PDF
- Detect heading patterns (large fonts, bold, all caps)
- Detect chapter keywords ("Chapter 1", "Section", etc.)
- Build hierarchy based on font size differences

**Approach 2: AI-enhanced (More Accurate)**
- Extract raw text with positioning
- Send chunks to Gemini API with prompt:
  ```
  Analyze this text and identify chapter/section headings.
  Return structured JSON with hierarchy.
  ```
- Fallback to heuristics if API fails

**Recommendation**: Start with Approach 1, add Approach 2 as optional enhancement

## Frontend Architecture

### Key Components

```
App
├── AuthProvider (Supabase auth)
├── ThemeProvider (user preferences)
├── Router
│   ├── /login
│   ├── /library (document list)
│   ├── /upload
│   ├── /read/:documentId (main reader)
│   └── /settings
```

### Reader Component Structure

```jsx
<ReaderView>
  <ReaderHeader>
    <BackButton />
    <DocumentTitle />
    <SettingsButton />
  </ReaderHeader>

  <ReaderContent style={userPreferences}>
    {chapters.map(chapter => (
      <Chapter>
        {chapter.paragraphs.map(p => <Paragraph />)}
      </Chapter>
    ))}
  </ReaderContent>

  <TableOfContents isOpen={showTOC}>
    {/* Chapter navigation */}
  </TableOfContents>

  <SettingsPanel isOpen={showSettings}>
    <FontControls />
    <ColorControls />
    <ThemeSelector />
  </SettingsPanel>

  <ProgressBar percentage={readingProgress} />
</ReaderView>
```

### Mobile UX Features

1. **Tap zones**: Left tap = previous page, Right tap = next page, Center tap = show/hide UI
2. **Swipe gestures**: Swipe left/right for navigation
3. **Bottom bar**: Quick access to TOC, settings, progress
4. **Auto-hide header**: Maximize reading space
5. **Dark mode**: Easy on eyes for night reading
6. **Font scaling**: Pinch to zoom or slider control

## API Endpoints

### Backend API

```
POST   /api/documents/process
  - Process uploaded PDF
  - Input: { documentId, fileUrl }
  - Output: { status, documentId }

GET    /api/documents/:id/structure
  - Get structured content
  - Output: { content, toc }

GET    /api/documents/:id/progress
  - Get reading progress
  - Output: { position, percentage }

PUT    /api/documents/:id/progress
  - Update reading progress
  - Input: { position, percentage }

GET    /api/preferences
  - Get user preferences
  - Output: { font, colors, theme }

PUT    /api/preferences
  - Update user preferences
  - Input: { font, colors, theme }
```

## PDF Structure Extraction Details

### Content JSON Structure

```json
{
  "documentId": "uuid",
  "title": "Book Title",
  "chapters": [
    {
      "id": "chapter-1",
      "title": "Introduction",
      "level": 1,
      "startPosition": 0,
      "content": [
        {
          "type": "heading",
          "level": 1,
          "text": "Introduction"
        },
        {
          "type": "paragraph",
          "text": "Lorem ipsum...",
          "position": 0
        },
        {
          "type": "heading",
          "level": 2,
          "text": "Background"
        },
        {
          "type": "paragraph",
          "text": "More content...",
          "position": 150
        }
      ]
    }
  ],
  "toc": [
    {
      "title": "Introduction",
      "position": 0,
      "children": [
        { "title": "Background", "position": 150 }
      ]
    }
  ]
}
```

## Implementation Phases

### Phase 1: MVP (Week 1-2)
- [ ] Set up Supabase project (database, auth, storage)
- [ ] Initialize React + Vite frontend
- [ ] Create basic Express backend
- [ ] Implement PDF upload to Supabase Storage
- [ ] Basic text extraction with pdf-parse
- [ ] Simple reader view with basic styling
- [ ] Reading progress tracking

### Phase 2: Reader Experience (Week 2-3)
- [ ] Customizable fonts, colors, sizes
- [ ] Theme presets (light, dark, sepia)
- [ ] Settings persistence
- [ ] Mobile-optimized UI with tap zones
- [ ] Progress bar and percentage

### Phase 3: Structure & Navigation (Week 3-4)
- [ ] Heuristic-based chapter detection
- [ ] Table of contents generation
- [ ] Chapter navigation
- [ ] Improved structure detection with Gemini API (optional)

### Phase 4: Polish & PWA (Week 4-5)
- [ ] PWA configuration for offline reading
- [ ] Loading states and error handling
- [ ] Document library management
- [ ] Search within document
- [ ] Create Dockerfile and deploy to Google Cloud Run

### Phase 5: Future Enhancements
- [ ] Inline image support
- [ ] Highlights and annotations
- [ ] Export notes
- [ ] Multi-language support
- [ ] Sharing/collaboration features

## Development Setup

### Prerequisites
```bash
- Node.js 20+
- npm or yarn
- Supabase account
- Google Cloud account (for deployment)
- Gemini API key (optional, for enhanced structure detection)
```

### Project Structure

```
personal-reader/
├── frontend/               # React + Vite app
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
├── backend/                # Express API server
│   ├── src/
│   │   ├── routes/
│   │   ├── services/
│   │   └── server.js
│   └── package.json
├── Dockerfile              # Multi-stage build
├── .dockerignore
├── package.json            # Root package.json for scripts
└── README.md
```

### Environment Variables

```env
# .env (used by both frontend build and backend runtime)
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key

# Backend-only variables
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_key
GEMINI_API_KEY=your_gemini_api_key (optional)
PORT=8080
NODE_ENV=production
```

## Estimated Costs

### Development (Free Tier)
- Supabase: Free tier (500MB database, 1GB storage)
- Google Cloud Run: Free tier (2M requests/month, 360k GB-seconds)

### Production (Low Usage ~1000 users)
- Supabase: ~$25/month (Pro plan)
- Google Cloud Run: ~$5-15/month (single service, minimal CPU/memory)
- Total: ~$30-40/month

**Note**: Monorepo deployment is simpler and cheaper than split frontend/backend

## Security Considerations

1. **Row Level Security (RLS)**: Enable on all Supabase tables
2. **File Upload**: Validate file types and size limits
3. **API Authentication**: Use Supabase JWT tokens
4. **CORS**: Configure properly for frontend domain
5. **Rate Limiting**: Implement on API endpoints
6. **Input Sanitization**: Prevent XSS in rendered content

## Performance Optimizations

1. **Lazy Loading**: Load chapters on demand for large documents
2. **Virtual Scrolling**: Render only visible paragraphs
3. **Caching**: Cache document structure in localStorage
4. **Image Optimization**: Compress images from PDFs (future)
5. **CDN**: Serve static assets via CDN
6. **Debouncing**: Debounce progress updates

## Alternative Simpler Architecture

If you want even more lightweight (no backend server):

### Client-Only Architecture
- Frontend: React + Vite
- PDF Processing: PDF.js (client-side)
- Storage: Supabase only (no custom backend)
- Processing: All done in browser
- Hosting: Google Cloud Storage as static site

**Pros**: Simpler deployment, lower costs (just static hosting)
**Cons**: Less reliable structure extraction, slower processing for large PDFs, no Gemini API integration

## Recommendation

**Go with the Full-Stack approach** (Express backend + React frontend):
- Better PDF structure extraction quality
- Can leverage Gemini API for intelligent chapter detection
- More control over processing pipeline
- Still very lightweight (single Cloud Run instance)
- Easy to add features later

The total stack is still minimal:
- Frontend: React + Vite + TailwindCSS (~100KB gzipped)
- Backend: Express + pdf-parse (~lightweight)
- Database: Supabase (managed)
- Hosting: Serverless (auto-scaling)

## Deployment Architecture

### Docker Multi-Stage Build

```dockerfile
# Stage 1: Build frontend
FROM node:20-alpine AS frontend-build
WORKDIR /app/frontend
COPY frontend/package*.json ./
RUN npm ci
COPY frontend/ ./
RUN npm run build

# Stage 2: Build backend and serve
FROM node:20-alpine
WORKDIR /app
COPY backend/package*.json ./
RUN npm ci --production
COPY backend/ ./

# Copy built frontend
COPY --from=frontend-build /app/frontend/dist ./public

EXPOSE 8080
CMD ["node", "src/server.js"]
```

### Express Server Setup

```javascript
// backend/src/server.js
const express = require('express');
const path = require('path');

const app = express();

// API routes
app.use('/api', require('./routes'));

// Serve static frontend files
app.use(express.static(path.join(__dirname, '../public')));

// All other routes serve index.html (SPA)
app.get('*', (req, res) => {
  res.sendFile(path.join(__dirname, '../public/index.html'));
});

const PORT = process.env.PORT || 8080;
app.listen(PORT, () => console.log(`Server running on port ${PORT}`));
```

## Next Steps

1. Set up Supabase project and configure database
2. Initialize monorepo structure with frontend and backend
3. Implement basic upload + extraction flow
4. Build mobile-optimized reader UI
5. Add customization features
6. Create Dockerfile and deploy to Google Cloud Run

Would you like me to proceed with implementation of this design?
