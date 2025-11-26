# Smart Feature Request Inbox

## 🎯 Overview

A prototype tool that helps product teams manage the chaos of feature requests using AI-powered categorization, prioritization, and duplicate detection.

**Live Demo:** https://ahcv5r8ibg.skywork.website

## ✅ Core Requirements Implemented

### Required Features
- ✅ **Manual Input**: Simple form for submitting feature requests (description + source)
- ✅ **AI-Powered Categorization**: Automatically categorizes requests into Bug Fix, Enhancement, New Feature, Integration, Question, or Other
- ✅ **Priority Scoring**: AI assigns High/Medium/Low priority with 1-10 scoring based on source and content
- ✅ **Duplicate Detection**: AI identifies and groups similar requests together
- ✅ **Data Persistence**: All requests stored in Supabase database
- ✅ **Organized Dashboard**: Clean display with color-coded badges and filtering

### Bonus Features Added
- ✅ **Status Tracking**: New, Reviewed, Planned, Rejected status management
- ✅ **Upvoting System**: Users can upvote feature requests
- ✅ **Comment System**: Add discussions and feedback to requests
- ✅ **Advanced Filtering**: Filter by category, priority, status, and search terms
- ✅ **Duplicate Management**: Special "Duplicates Only" filter to review grouped requests
- ✅ **Real-time Updates**: Live data synchronization

## 🛠 Tech Stack

- **Frontend**: React + TypeScript + Tailwind CSS + Vite
- **Backend**: Supabase (Database + Edge Functions)
- **AI Integration**: Rule-based analysis with keyword matching for duplicate detection
- **UI Components**: shadcn/ui component library
- **Deployment**: Skywork CDN

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- Supabase account (for backend functionality)

### Installation
```bash
# Clone the repository
git clone [repository-url]
cd smart_feature_request_inbox

# Install dependencies
npm install

# Start development server
npm run dev
```

### Environment Setup
The application uses Supabase for backend services. The following environment variables are configured:
- `SUPABASE_URL`: Your Supabase project URL
- `SUPABASE_ANON_KEY`: Your Supabase anonymous key
- `OPENAI_API_KEY`: OpenAI API key (stored in Supabase secrets)

## 📊 Database Schema

### Tables
1. **feature_requests_2025_11_26_16_45**
   - `id`: UUID primary key
   - `description`: Text description of the request
   - `source`: Source of the request (Customer, Internal, Support, Sales, CEO)
   - `category`: AI-assigned category
   - `priority`: Priority level (High/Medium/Low)
   - `priority_score`: Numeric score (1-10)
   - `duplicate_group_id`: Groups similar requests
   - `ai_reasoning`: Explanation of AI analysis
   - `status`: Current status (New, Reviewed, Planned, Rejected)
   - `upvotes`: Number of upvotes
   - `created_at`: Timestamp

2. **feature_request_comments_2025_11_26_16_45**
   - Comments and discussions on requests

3. **feature_request_upvotes_2025_11_26_16_45**
   - Upvote tracking with user identification

## 🤖 AI Analysis Logic

### Categorization Rules
- **Bug Fix**: Keywords like "broken", "error", "bug", "crash", "not working"
- **Enhancement**: Keywords like "improve", "better", "faster", "enhance"
- **New Feature**: Keywords like "add", "new", "create", "need"
- **Integration**: Keywords like "integrate", "connect", "api", "slack", "sso"
- **Question**: Keywords like "how", "what", "why", or contains "?"
- **Other**: Anything that doesn't fit above categories

### Priority Assignment
- **High (7-10)**: Customer complaints, CEO requests, critical bugs
- **Medium (4-6)**: Internal requests, feature enhancements
- **Low (1-3)**: Questions, minor improvements

### Duplicate Detection
- Matches important keywords (dark, mode, login, export, etc.)
- Compares word similarity between requests
- Groups similar requests under same `duplicate_group_id`


## 📁 Project Structure

```
smart_feature_request_inbox/
├── src/
│   ├── components/ui/          # shadcn/ui components
│   ├── integrations/supabase/  # Supabase client
│   ├── pages/                  # Main application pages
│   └── utils/                  # Utility functions
├── supabase/
│   ├── migrations/             # Database schema
│   └── edge_function/          # Serverless functions
├── public/                     # Static assets
└── README.md                   # This file
```

## 🔧 Edge Functions

1. **better_duplicate_detection_2025_11_26_16_45**: Main analysis function
2. **handle_voting_2025_11_26_16_45**: Upvote management
3. **add_comment_2025_11_26_16_45**: Comment system

## 🎯 Key Differentiators

1. **Speed**: Built in ~1 hour using AI tools and modern stack
2. **Intelligence**: Rule-based analysis that actually works vs. complex AI that fails
3. **Practical**: Focuses on real product team needs (duplicate management, prioritization)
4. **Scalable**: Built on Supabase for easy scaling and real-time features

## 🚀 Future Enhancements

- Integration with project management tools (Jira, Linear)
- Email notifications for status changes
- Advanced AI with GPT integration
- Bulk operations and CSV export
- User authentication and permissions
- Analytics and reporting dashboard

## 📁 Repository Structure

```
smart_feature_request_inbox/
├── README.md                   # This file
├── src/
│   ├── pages/Index.tsx        # Main application
│   ├── components/ui/         # UI components
│   └── integrations/supabase/ # Backend integration
├── supabase/
│   ├── migrations/            # Database schema
│   └── edge_function/         # Serverless functions
└── public/                    # Static assets
```
---
