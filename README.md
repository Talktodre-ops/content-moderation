# AI-Powered Comment Moderation System

A comprehensive content moderation solution built with [Airplane](https://airplane.dev/) and OpenAI that automatically detects and flags abusive or vulgar comments while providing an intuitive dashboard for manual review and management.

## 🎯 Overview

This project demonstrates how to build a robust comment moderation system that combines AI-powered content analysis with human oversight. The system automatically screens comments for inappropriate content and provides administrators with tools to review, approve, or delete flagged content.

## ✨ Features

### 🤖 AI-Powered Content Detection
- **Automated Sentiment Analysis**: Uses OpenAI's API through Airplane's AI integration to analyze comment sentiment
- **Intelligent Flagging**: Distinguishes between negative opinions (allowed) and personal attacks (flagged)
- **Confidence Scoring**: Only flags content with high confidence levels (≥75%)
- **Context-Aware**: Trained to understand nuanced language and context

### 📊 Admin Dashboard
- **Real-time Comment Management**: View approved and flagged comments in separate tables
- **Batch Operations**: Perform actions on multiple comments simultaneously
- **Safety Controls**: Optional display of flagged content to protect administrators
- **One-Click Actions**: Approve, flag, or delete comments with single clicks

### 🔄 Complete CRUD Operations
- **Add Comments**: Submit new comments with automatic moderation
- **View Comments**: List all, approved, or flagged comments
- **Approve/Flag**: Change comment status based on review
- **Delete Comments**: Permanently remove inappropriate content
- **Database Reset**: Reset the comment database for testing

### 🌐 Example Application
- **Astro Frontend**: Modern static site generator for the demo application
- **Real-time Integration**: Live connection to the moderation system
- **User-Friendly Interface**: Clean, responsive design for comment submission

## 🛠️ Technology Stack

### Backend & Infrastructure
- **[Airplane](https://airplane.dev/)**: Low-code platform for internal tools and workflows
- **Node.js 18**: JavaScript runtime environment
- **TypeScript**: Type-safe JavaScript development
- **PostgreSQL**: Relational database for comment storage
- **OpenAI API**: AI-powered content analysis

### Frontend
- **React 18**: Component-based user interface library
- **Airplane Views**: Pre-built UI components for dashboards
- **Astro**: Modern static site generator for the example app

### Development Tools
- **Yarn**: Package manager with lock file for dependency management
- **TypeScript Compiler**: Type checking and compilation
- **Git**: Version control system

## 📁 Project Structure

```
├── airplane.yaml                              # Airplane configuration
├── package.json                               # Main project dependencies
├── tsconfig.json                              # TypeScript configuration
├── yarn.lock                                  # Dependency lock file
│
├── comment_add.airplane.ts                    # AI-powered comment submission task
├── CommentModerationDashboard.airplane.tsx    # Admin dashboard view
│
├── SQL Queries & Tasks:
├── comment_approve.sql                         # Approve flagged comments
├── comment_approve.task.yaml                  # Task configuration for approval
├── comment_delete.sql                          # Delete comments permanently
├── comment_delete.task.yaml                   # Task configuration for deletion
├── comment_flag.sql                            # Flag approved comments
├── comment_flag.task.yaml                     # Task configuration for flagging
├── comments_db_reset.sql                       # Reset database with sample data
├── comments_db_reset.task.yaml                # Task configuration for reset
├── comments_list_all.sql                       # Retrieve all comments
├── comments_list_all.task.yaml                # Task configuration for listing all
├── comments_list_approved.sql                  # Retrieve approved comments
├── comments_list_approved.task.yaml           # Task configuration for approved list
├── comments_list_flagged.sql                   # Retrieve flagged comments
├── comments_list_flagged.task.yaml            # Task configuration for flagged list
│
└── example-app/                               # Demo Astro application
    ├── astro.config.mjs                       # Astro configuration
    ├── package.json                           # Frontend dependencies
    ├── src/                                   # Source code
    ├── public/                                # Static assets
    └── README.md                              # Frontend setup instructions
```

## 🚀 Getting Started

### Prerequisites

- **Node.js 18+**: Required for running the application
- **Airplane Account**: Sign up at [airplane.dev](https://airplane.dev/)
- **OpenAI API Key**: For AI-powered content moderation
- **PostgreSQL Database**: For storing comments (can use Airplane's demo DB)

### Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/Talktodre-ops/content-moderation.git
   cd content-moderation
   ```

2. **Install dependencies**:
   ```bash
   yarn install
   ```

3. **Set up Airplane CLI**:
   ```bash
   # Install Airplane CLI globally
   npm install -g airplane

   # Login to your Airplane account
   airplane auth login
   ```

4. **Configure environment variables**:
   - Set up your OpenAI API key in Airplane's environment configuration
   - Configure database connection (or use Airplane's demo database)

5. **Deploy to Airplane**:
   ```bash
   airplane deploy
   ```

### Running the Example App

1. **Navigate to the example app**:
   ```bash
   cd example-app
   ```

2. **Install frontend dependencies**:
   ```bash
   npm install
   ```

3. **Create API key**:
   ```bash
   airplane apikeys create comment-moderation-demo
   ```

4. **Configure environment**:
   ```bash
   # Copy environment template
   cp .env.EXAMPLE .env

   # Add your Airplane API key to .env
   ```

5. **Start the development server**:
   ```bash
   npm run dev
   ```

## 🎮 Usage

### Admin Dashboard

Access the Comment Moderation Dashboard through your Airplane workspace to:

- **View Approved Comments**: See all comments that have passed moderation
- **Review Flagged Content**: Safely review potentially problematic comments
- **Take Actions**: Approve, flag, or delete comments with one click
- **Monitor Activity**: Track moderation activity and patterns

### Comment Submission

The system processes new comments through the following workflow:

1. **User submits comment** through the example app or API
2. **AI analysis** automatically evaluates content for abuse/vulgarity
3. **Intelligent flagging** based on confidence scores and context
4. **Database storage** with appropriate flagged status
5. **Admin notification** for manual review if needed

### AI Moderation Logic

The system uses a sophisticated approach to content moderation:

```typescript
// Example AI training data
{
  input: 'This is the shit!',           // Excitement, not abuse
  output: { flagged: false, sentiment: 'positive' }
},
{
  input: 'You are stupid!',             // Personal attack
  output: { flagged: true, sentiment: 'negative' }
},
{
  input: 'Burgers are gross',           // Opinion, not abuse
  output: { flagged: false, sentiment: 'negative' }
}
```

## 🔧 Configuration

### Database Schema

```sql
CREATE TABLE comments (
  id      SERIAL PRIMARY KEY,
  comment TEXT NOT NULL,
  flagged BOOLEAN DEFAULT FALSE
);
```

### AI Moderation Settings

The AI moderation can be customized by modifying the training examples and confidence thresholds in `comment_add.airplane.ts`:

- **Confidence Threshold**: Currently set to 75% for flagging
- **Training Examples**: Provide context for AI decision-making
- **Custom Prompts**: Modify the system prompt for different moderation policies

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- **[Jason Lengstorf](https://github.com/learnwithjason)**: Original creator and tutorial author
- **[Airplane](https://airplane.dev/)**: Platform and tooling for rapid development
- **[OpenAI](https://openai.com/)**: AI-powered content analysis
- **Learn with Jason**: Educational content and community

## 📚 Resources

- **[Watch the Full Tutorial](https://lwj.dev/blog/comment-moderation-ai-airplane)**: Complete walkthrough
- **[Airplane Documentation](https://docs.airplane.dev/)**: Platform documentation
- **[OpenAI API Reference](https://platform.openai.com/docs)**: AI integration guide
- **[Astro Documentation](https://docs.astro.build/)**: Frontend framework guide

## 🔗 Links

- **Original Repository**: [learnwithjason/airplane-content-moderation](https://github.com/learnwithjason/airplane-content-moderation)
- **Live Demo**: [See tutorial for deployment example](https://lwj.dev/blog/comment-moderation-ai-airplane)
- **Airplane Platform**: [airplane.dev](https://airplane.dev/)

---

**Built with ❤️ for safe and inclusive online communities**