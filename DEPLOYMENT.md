# Vercel Deployment Guide

## Prerequisites

1. **Database Setup**: You need a PostgreSQL database. You can use:
   - Vercel Postgres
   - Neon Database
   - Supabase
   - Any other PostgreSQL provider

2. **Vercel Account**: Make sure you have a Vercel account and the Vercel CLI installed.

## Deployment Steps

### 1. Environment Variables

Set up the following environment variables in your Vercel project:

```bash
DATABASE_URL=your_postgresql_connection_string
NODE_ENV=production
```

### 2. Deploy to Vercel

```bash
# Install Vercel CLI if you haven't already
npm i -g vercel

# Deploy
vercel

# For production
vercel --prod
```

### 3. Database Migration

After deployment, you may need to run database migrations:

```bash
# Set up your database URL
export DATABASE_URL=your_postgresql_connection_string

# Run migrations
npm run db:push
```

## Troubleshooting

### Common Issues

1. **Build Failures**: Make sure all dependencies are in `package.json`
2. **Database Connection**: Verify your `DATABASE_URL` is correct and accessible
3. **Port Issues**: The app is configured to work with Vercel's serverless environment

### Environment Variables in Vercel Dashboard

1. Go to your Vercel project dashboard
2. Navigate to Settings > Environment Variables
3. Add the required variables:
   - `DATABASE_URL`: Your PostgreSQL connection string
   - `NODE_ENV`: Set to `production`

## Project Structure

- `client/`: React frontend
- `server/`: Express.js backend
- `api/`: Vercel serverless functions
- `shared/`: Shared types and schemas
- `dist/`: Build output (generated)

## Build Process

1. Frontend is built using Vite
2. Backend is deployed as serverless functions
3. Static files are served from `dist/public`
4. API routes are handled by serverless functions
