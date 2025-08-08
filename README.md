# Callistus Notes

A modern note-taking application built with Next.js and deployed on Cloudflare infrastructure, featuring rich text editing, file attachments, categories, tags, and full-text search.

## Architecture

- **Frontend**: Next.js 15 with static export deployed on Cloudflare Pages
- **Backend**: Cloudflare Workers API with TypeScript
- **Database**: Cloudflare D1 (SQLite) with full-text search
- **Storage**: Cloudflare R2 for file attachments
- **Styling**: Tailwind CSS 4

## Features

- 📝 Rich text editor with formatting options
- 📁 Organize notes with categories
- 🏷️ Tag system for flexible organization
- 🔍 Full-text search across all notes
- 📎 File attachments with drag-and-drop upload
- 🌙 Dark/light mode support
- 📱 Responsive design
- 🗑️ Soft delete with restoration
- ⚡ Fast search and pagination

## Setup Instructions

### Prerequisites

- Node.js 18+ and npm
- Cloudflare account
- Wrangler CLI installed (`npm install -g wrangler`)

### 1. Clone and Install

```bash
git clone <your-repo-url>
cd cloudflare-notes
npm install
cd backend && npm install && cd ..
```

### 2. Cloudflare Configuration

#### Create D1 Database
```bash
cd backend
wrangler d1 create notes-db
```

#### Create R2 Bucket
```bash
wrangler r2 bucket create notes-attachments
```

#### Update Configuration Files

**backend/wrangler.toml**:
```toml
name = "callistus-notes-api"
main = "src/index.ts"
compatibility_date = "2024-01-15"
compatibility_flags = ["nodejs_compat"]
account_id = "your-cloudflare-account-id"

[[d1_databases]]
binding = "DB"
database_name = "notes-db"
database_id = "your-d1-database-id"

[[r2_buckets]]
binding = "BUCKET"
bucket_name = "notes-attachments"

[vars]
FRONTEND_URL = "https://your-frontend-url.pages.dev"
```

**wrangler.toml** (root):
```toml
name = "callistus-notes"
compatibility_date = "2024-01-15"
pages_build_output_dir = "out"
```

**.env.local**:
```env
NEXT_PUBLIC_API_URL=https://your-api-worker.your-subdomain.workers.dev
```

### 3. Database Setup

Run database migrations:
```bash
cd backend
wrangler d1 execute notes-db --file=../migrations/0001_initial_schema.sql
```

### 4. Deploy Backend

```bash
cd backend
wrangler deploy
```

### 5. Deploy Frontend

```bash
npm run build
wrangler pages deploy out --project-name=callistus-notes
```

## Development

### Local Development

**Backend:**
```bash
cd backend
wrangler dev --local
```

**Frontend:**
```bash
npm run dev
```

### Database Management

**Run migrations:**
```bash
cd backend
wrangler d1 execute notes-db --file=../migrations/0001_initial_schema.sql
```

**Query database:**
```bash
wrangler d1 execute notes-db --command="SELECT * FROM notes LIMIT 5"
```

## Project Structure

```
cloudflare-notes/
├── src/                    # Frontend source code
│   ├── components/         # React components
│   ├── app/               # Next.js app directory
│   └── styles/            # CSS styles
├── backend/               # Cloudflare Worker backend
│   ├── src/               # Worker source code
│   └── wrangler.toml      # Worker configuration
├── migrations/            # Database migrations
├── public/               # Static assets
└── out/                  # Build output (generated)
```

## API Endpoints

- `GET /api/notes` - List notes with pagination and search
- `POST /api/notes` - Create new note
- `GET /api/notes/:id` - Get single note
- `PUT /api/notes/:id` - Update note
- `DELETE /api/notes/:id` - Soft delete note
- `POST /api/notes/:id/restore` - Restore deleted note
- `GET /api/categories` - List categories
- `POST /api/attachments/:noteId` - Upload file
- `GET /api/attachments/:id` - Download/view file
- `DELETE /api/attachments/:id` - Delete file

## Configuration Variables

Replace these placeholder values in your configuration files:

- `your-cloudflare-account-id` - Your Cloudflare account ID
- `your-d1-database-id` - Database ID from `wrangler d1 create`
- `your-api-worker.your-subdomain.workers.dev` - Your deployed Worker URL
- `your-frontend-url.pages.dev` - Your deployed Pages URL

## Security Notes

- All sensitive configuration values have been sanitized
- Configure CORS settings in the Worker for your domain
- R2 bucket access is restricted through Worker API
- File uploads are limited to 10MB

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test locally
5. Submit a pull request

## License

MIT License - see LICENSE file for details