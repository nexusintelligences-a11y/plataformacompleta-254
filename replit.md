# ExecutiveAI Pro - Business Management SaaS Platform

## Project Overview

ExecutiveAI Pro is a comprehensive business management SaaS platform featuring:
- Executive Dashboard with real-time metrics
- Google Calendar integration
- Biometric authentication (fingerprint/face)
- Workspace with Notion-style editor, databases, and kanban boards
- Pluggy Banking integration (200+ Brazilian banks)
- File management with OCR via N8N
- PWA with push notifications
- WhatsApp Business via Evolution API
- Premium dark theme UI with glassmorphism

## Tech Stack

**Frontend:**
- React 18 + TypeScript + Vite
- Tailwind CSS + Radix UI + Shadcn/ui
- TanStack React Query
- Wouter for routing

**Backend:**
- Express.js + TypeScript
- PostgreSQL + Drizzle ORM
- JWT + Session authentication
- Multi-tenant support

**Integrations (optional):**
- Supabase (configured ✅)
- Pluggy.ai, Google Calendar, Evolution API (WhatsApp)
- N8N, Sentry, Resend

## Current Status

**Environment Setup:** ✅ Complete
- Node.js modules installed
- Database schema synchronized
- All required secrets configured
- Development server running on port 5000

**Database:** PostgreSQL (Replit-provided)
- 12 Supabase tables connected and verified
- Default labels seeded
- Multi-tenant ready

**Secrets Configured:**
- ✅ DATABASE_URL (auto-configured by Replit)
- ✅ SESSION_SECRET (auto-configured)
- ✅ JWT_SECRET (user-provided)
- ✅ REACT_APP_SUPABASE_URL (user-provided)
- ✅ REACT_APP_SUPABASE_ANON_KEY (user-provided)

## Running the Project

### Development
```bash
npm run dev
```
Server runs on port 5000 with integrated Vite + Express

### Production Build
```bash
npm run build
npm start
```

### Database Operations
```bash
npm run db:push          # Sync schema
npm run db:push --force  # Force reset (use with caution)
```

## Default Login Credentials

**Email:** admin@example.com  
**Password:** Check server logs on first startup (auto-generated)

Note: For production, set CLIENT_LOGIN_PASSWORD_HASH in Replit Secrets

## Project Structure

```
├── src/                    # React frontend
│   ├── platforms/          # Desktop/Mobile views
│   ├── components/         # UI components
│   └── hooks/              # React Query hooks
├── server/                 # Express backend
│   ├── routes/             # API endpoints
│   ├── lib/                # Utilities & services
│   ├── middleware/         # Auth & rate limiting
│   └── index.ts            # Entry point
├── shared/                 # Shared TypeScript types
│   └── db-schema.ts        # Drizzle schema
└── public/                 # Static assets
```

## Key Features Status

✅ **Working:**
- User authentication (multi-tenant disabled in open mode)
- Supabase integration (12 tables connected)
- Database operations
- Background job queues
- File uploads
- PWA capabilities
- Biometric authentication support

⚠️ **Needs Configuration:**
- Multi-tenant authentication (requires Supabase Owner config)
- Email sending (Resend not configured)
- Error monitoring (Sentry not configured)
- Redis caching (using in-memory fallback)
- WhatsApp, Google Calendar, Pluggy (optional integrations)

## Deployment Configuration

**Type:** VM (persistent server)
- Build: `npm run build`
- Run: `npm start`
- Port: 5000

The application is configured for Replit deployment. Click "Deploy" when ready to publish.

## Important Notes

### Security
- Change JWT_SECRET and SESSION_SECRET for production
- Set strong CLIENT_LOGIN_PASSWORD_HASH
- Never commit secrets to repository
- Rate limiting enabled (5 requests/15min for auth endpoints)

### Performance
- Code splitting enabled
- Background job queues for async operations
- Limit monitoring for free tier services
- Caching strategies implemented

### Development Workflow
1. Make changes to code
2. Vite hot-reloads frontend automatically
3. Backend changes require workflow restart
4. Database changes: `npm run db:push`

## Recent Changes (2025-11-10)

### Fresh GitHub Import - Replit Setup Complete
- ✅ Imported fresh clone from GitHub
- ✅ Installed all npm dependencies (883 packages)
- ✅ Configured environment secrets (JWT_SECRET, Supabase URL & Key)
- ✅ Synchronized database schema with `npm run db:push`
- ✅ Created 7 default WhatsApp labels
- ✅ Set up development workflow on port 5000
- ✅ Configured deployment settings (VM with build)
- ✅ Verified application startup with all 12 Supabase tables connected
- ✅ Created .gitignore file for Node.js project

### Workspace UI Improvements
- ✅ Separated "Mover para Quadro" into dedicated button
- ✅ Created MoveToBoardDialog component for better UX
- ✅ Simplified ExportOptionsDialog (only download functionality)
- ✅ Improved font contrast across dialogs (better accessibility)
- ✅ Enhanced menu organization in PageOptionsMenu

### WhatsApp Label Automation System
- ✅ **Automatic Label Synchronization**: All WhatsApp contacts now display automatic labels based on their form submission status
- ✅ **Smart 3-Tier Matching Algorithm**:
  1. **Exact Match** (formStatus + qualificationStatus) - e.g., "completed" + "rejected" → "Reprovado formulário"
  2. **Partial Match** (formStatus only) - e.g., "sent" + null → "Formulário enviado"
  3. **Default Fallback** - New contacts without submissions → "Contato inicial"
- ✅ **Enhanced API Endpoints**:
  - `GET /api/leads/whatsapp-status` - Returns all leads with automatic labels
  - `POST /api/leads/status/batch` - Batch endpoint for multiple leads with labels
  - `POST /api/whatsapp-complete/sync-submissions` - Manual sync from Supabase form_submissions
- ✅ **Real-time Label Updates**: Frontend automatically displays labels without manual intervention
- ✅ **Supabase Integration**: Automatic synchronization with form_submissions table every 2 minutes

**Technical Implementation:**
- Labels stored in `whatsapp_labels` table with 7 default states
- Matching logic prevents generic labels from overriding specific ones
- All labels include color coding (HSL) for visual consistency
- Backend automatically assigns labels during lead queries
- Frontend uses `FormStatusBadge` component for display

## Next Steps

Optional enhancements:
1. Configure additional integrations via UI at `/configuracoes`
2. Set up production secrets for deployment
3. Configure email service (Resend)
4. Enable Redis for production caching
5. Set up Sentry for error monitoring
6. Configure WhatsApp Business API
7. Set up Google Calendar sync

## Resources

- **Documentation:** See DOCUMENTATION.md for complete technical docs
- **Export Guide:** See GUIA_EXPORT_OTIMIZADO.md for optimized GitHub export
- **API Endpoints:** Check README.md for API reference
- **Supabase Tables:** See SUPABASE_TABLES_MAPPING.md

## Support

Default test login: daviemericko@gmail.com / 123456  
Database issues: `npm run db:push --force`  
Port conflicts: Check workflow logs
