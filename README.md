# Crease 🏏

A stat tracker and AI coaching app for amateur cricket players.

## The Problem

Professional cricketers have access to detailed performance analytics through tools like Cricbuzz, ESPNcricinfo, and team-specific platforms. Amateur players in local leagues, club teams, and weekend cricket have none of this — they either don't track their stats at all or jot them down in a notebook with no way to analyze trends or improve.

Crease bridges that gap by giving amateur players a simple way to log matches, track progress over time, and receive AI-generated coaching feedback after every game.

## Features (Planned)

-  Log match stats (runs, balls faced, wickets, overs, venue, result)
-  Visualize performance trends with interactive charts
-  AI-generated post-match coaching reports powered by the Claude API
-  Team and player management
-  Secure user authentication with JWT
-  Responsive design — works on phones, tablets, and desktops

## Tech Stack

**Frontend**
- React (with Vite)
- Tailwind CSS for styling
- Recharts for data visualization

**Backend**
- Node.js + Express
- JWT for authentication

**Database**
- PostgreSQL (hosted on Neon)

**AI**
- Claude API (Anthropic) for performance analysis and coaching reports

**Hosting**
- Frontend: Vercel
- Backend: Render

## Project Status

🚧 In active development. Building this as a learning project to deepen my full-stack skills.

## Roadmap

- [ ] Backend setup with Express and PostgreSQL schema
- [ ] User authentication (JWT)
- [ ] Match logging endpoints (CRUD)
- [ ] React frontend with match logging form
- [ ] Progress charts with Recharts
- [ ] Claude API integration for AI coaching reports
- [ ] Deploy to Vercel + Render
- [ ] Add team management
- [ ] Email notifications via Resend

## Author

Built by [Abhinav](https://github.com/crasyabhi) as a portfolio project.

## License

MIT
