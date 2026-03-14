# careerReboot AI 🚀

**Empowering women to restart their careers with AI-driven guidance, skill development, and community support.**

careerReboot AI is a comprehensive career comeback platform designed specifically for women returning to work after career breaks. It combines personalized skill gap analysis, AI-driven career insights, interactive learning resources, and community networking to help women confidently re-enter the workforce.

## 🎯 Problem We Solve

Women returning to work face unique challenges:
- **Skill Gaps**: Industry has evolved; their skills may be outdated
- **Confidence Issues**: Imposter syndrome and self-doubt after time away
- **Lack of Guidance**: No personalized roadmap for their specific situation
- **Limited Mentorship**: Few resources specifically for career returners
- **Isolation**: No community of people with similar experiences

## ✨ Key Features

- **AI Career Insights** - Skill gap analysis, readiness scoring, and personalized recommendations
- **Personalized Learning Roadmap** - 3-month customized learning plan with progress tracking
- **Career Path Recommendations** - Multiple paths with match scores and skill breakdowns
- **Learning Resources Hub** - Curated resources, workshops, and skill-based filtering
- **Mentor Messaging** - Direct messaging with experienced mentors and AI guidance
- **Advanced Search** - Multi-category search across jobs, resources, and mentors
- **Progress Tracking** - Visual indicators, milestones, and task completion
- **Export Features** - Download roadmaps and career analysis as PDF
- **Community Network** - Connect with other career returners and share experiences
- **Guest Mode** - Explore all features without signup

## 🛠️ Tech Stack

- **Frontend**: React 18 + TypeScript
- **Styling**: Tailwind CSS + shadcn/ui
- **Build Tool**: Vite
- **State Management**: React Query
- **Animations**: Framer Motion
- **Routing**: React Router
- **Testing**: Vitest + Playwright
- **Linting**: ESLint

## 📋 Prerequisites

- Node.js 16+ or Bun
- npm or yarn package manager

## 🚀 Getting Started

### Installation

```bash
# Clone the repository
git clone https://github.com/yourusername/careerReboot-ai.git
cd career-comeback-ai-main

# Install dependencies
npm install
# or
bun install
```

### Development

```bash
# Start development server
npm run dev
# or
bun run dev
```

The app will be available at `http://localhost:8080`

### Build

```bash
# Build for production
npm run build
# or
bun run build
```

### Linting

```bash
# Check code quality
npm run lint
# or
bun run lint
```

## 📖 Usage

### Guest Mode
1. Visit the home page
2. Click "Try Demo" to explore with a demo profile
3. Access all features without creating an account

### Sign Up
1. Click "Sign Up" in the navbar
2. Enter email, name, and password
3. Complete your profile with career information
4. Start your personalized journey

### Create Your Learning Plan
1. Go to "Career Analysis" dashboard
2. View recommended career paths
3. Click "Explore Path" on your desired role
4. Complete your 3-month learning roadmap
5. Track progress as you complete tasks

### Connect with Mentors
1. Navigate to "Messages"
2. Click "New Message"
3. Select a mentor from the list
4. Start your conversation
5. Receive AI-powered guidance

### Export Your Progress
1. On Dashboard or Learning Roadmap
2. Click "Export" button
3. Choose format (PDF, JSON, CSV)
4. Download your report

## 🔐 Demo Credentials

```
Email: demo@example.com
Password: Demo123456
```

## 📁 Project Structure

```
src/
├── components/          # Reusable UI components
│   ├── ui/             # shadcn/ui components
│   ├── Navbar.tsx      # Navigation bar
│   ├── ChatWindow.tsx  # Messaging interface
│   └── ...
├── pages/              # Page components
│   ├── Dashboard.tsx   # Main dashboard
│   ├── Messaging.tsx   # Messaging page
│   ├── Search.tsx      # Search page
│   └── ...
├── lib/                # Utilities and helpers
│   ├── auth.ts         # Authentication
│   ├── messaging.ts    # Messaging system
│   ├── export.ts       # Export functionality
│   ├── progress.ts     # Progress tracking
│   └── ...
├── App.tsx             # Main app component
└── main.tsx            # Entry point
```

## 🔄 Data Persistence

All user data is stored in browser localStorage:
- User profiles
- Learning progress
- Saved resources
- Conversations
- Export history

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## 📝 Documentation

- [App Workflow](./APP_WORKFLOW.md) - Complete user journey
- [AI Features](./AI_FEATURES.md) - AI implementation details
- [Guest Mode Guide](./GUEST_MODE_GUIDE.md) - Guest mode features

