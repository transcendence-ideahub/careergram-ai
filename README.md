# CareerGraph AI

> An AI-powered Curriculum-to-Career Alignment Platform bridging the gap between academic learning and industry readiness

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

## Overview

CareerGraph AI is an intelligent platform that transforms traditional education by creating personalized learning pathways aligned with real-world industry demands. By analyzing academic curricula and mapping them to current job market requirements, the platform empowers students to bridge skill gaps and accelerate their career readiness.

## Problem Statement

The modern education system faces critical challenges:

- **Curriculum-Industry Disconnect**: Academic syllabi often lag behind rapidly evolving industry requirements
- **Skill Gap Crisis**: Graduates lack awareness of missing competencies required for their target roles
- **Generic Learning Paths**: One-size-fits-all education fails to address individual career aspirations
- **Information Overload**: Students struggle to find relevant, quality learning resources
- **Interview Unpreparedness**: Limited exposure to real-world assessment scenarios
- **Mental Health Concerns**: Academic pressure without adequate psychological support
- **Recruiter Inefficiency**: Companies spend excessive time filtering unqualified candidates

## Solution Overview

CareerGraph AI addresses these challenges through an integrated ecosystem of AI-powered tools:

1. **Intelligent Curriculum Analysis**: Automatically ingests and maps academic syllabi to industry skill requirements
2. **Gap Identification**: Identifies missing competencies by comparing curriculum with job market demands
3. **Personalized Roadmaps**: Generates custom learning paths tailored to individual career goals
4. **Curated Learning Feed**: AI-powered content discovery using YouTube API and advanced filtering
5. **Collaborative Learning**: Controlled study rooms for peer-to-peer knowledge sharing
6. **Assessment Simulation**: AI-driven mock interviews and technical assessments
7. **Smart Recruitment**: Prioritization engine helping recruiters identify qualified candidates
8. **Holistic Support**: AI companion providing academic guidance and psychological wellness support

## Key Features

### 🧠 Curriculum Intelligence Engine
- Automated syllabus ingestion from multiple formats (PDF, DOCX, images)
- Skill graph generation mapping topics to industry competencies
- Real-time curriculum analysis and competency extraction
- Integration with academic management systems

### 📊 Industry Gap Mapping Engine
- Job market analysis using live data from job portals and industry reports
- Skill demand forecasting and trend analysis
- Gap visualization with actionable insights
- Role-specific competency benchmarking

### 🎯 Personalized Learning Roadmap
- AI-generated learning paths based on career goals and current skill level
- Milestone tracking and progress monitoring
- Adaptive recommendations based on learning pace
- Integration with external learning platforms

### 📱 StudyGram
- AI-curated learning feed powered by YouTube API
- Content quality scoring and relevance ranking
- Topic-based filtering and recommendation engine
- Bookmark and progress tracking features

### 🏫 Controlled Study Rooms
- Virtual collaborative spaces for group learning
- Topic-based room creation and moderation
- Screen sharing and whiteboard capabilities
- Session recording and note-taking features

### 🎤 AI Assessment & Interview Engine
- Technical assessment generation aligned with job requirements
- AI-powered mock interviews with real-time feedback
- Behavioral and technical question simulation
- Performance analytics and improvement suggestions

### 🎯 Recruiter Smart Prioritization Engine
- Candidate-job matching algorithm
- Skill verification and competency scoring
- Automated candidate ranking and filtering
- Integration with ATS (Applicant Tracking Systems)

### 🤝 AI Academic & Psychological Support Companion
- 24/7 chatbot for academic queries and career guidance
- Mental health check-ins and wellness resources
- Stress management techniques and coping strategies
- Confidential support with crisis intervention protocols

## Architecture Summary

```
┌─────────────────────────────────────────────────────────────┐
│                     Frontend Layer                          │
│  (React/Vue.js + Mobile Apps - React Native/Flutter)       │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                    API Gateway Layer                        │
│         (REST/GraphQL APIs + Authentication)                │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Core Services Layer                       │
├─────────────────────────────────────────────────────────────┤
│  • Curriculum Intelligence Service                          │
│  • Gap Analysis Service                                     │
│  • Recommendation Engine                                    │
│  • Content Curation Service (YouTube API Integration)      │
│  • Assessment Service                                       │
│  • Recruiter Matching Service                               │
│  • AI Companion Service (NLP/LLM Integration)              │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   AI/ML Layer                               │
├─────────────────────────────────────────────────────────────┤
│  • NLP Models (Curriculum Parsing, Skill Extraction)       │
│  • Recommendation Algorithms (Collaborative Filtering)      │
│  • LLM Integration (GPT-4, Claude, etc.)                   │
│  • Computer Vision (Document Processing)                    │
│  • Sentiment Analysis (Psychological Support)               │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│                   Data Layer                                │
├─────────────────────────────────────────────────────────────┤
│  • Primary Database (PostgreSQL/MongoDB)                    │
│  • Graph Database (Neo4j - Skill Graphs)                   │
│  • Cache Layer (Redis)                                      │
│  • Object Storage (AWS S3/Firebase Storage)                │
│  • Vector Database (Pinecone/Weaviate - Embeddings)       │
└─────────────────────────────────────────────────────────────┘
                            │
┌─────────────────────────────────────────────────────────────┐
│              External Integrations                          │
├─────────────────────────────────────────────────────────────┤
│  • YouTube Data API                                         │
│  • Job Portal APIs (LinkedIn, Indeed, Naukri)             │
│  • LMS Integrations (Moodle, Canvas)                       │
│  • Video Conferencing (Zoom, WebRTC)                       │
│  • Payment Gateways                                         │
└─────────────────────────────────────────────────────────────┘
```

## Technology Stack

### Frontend
- **Web**: React.js / Vue.js, TypeScript, Tailwind CSS
- **Mobile**: React Native / Flutter
- **State Management**: Redux / Zustand / Pinia
- **UI Components**: Material-UI / Ant Design / shadcn/ui

### Backend
- **Runtime**: Node.js / Python (FastAPI/Django)
- **API**: Express.js / NestJS / FastAPI
- **Authentication**: JWT, OAuth 2.0, Firebase Auth
- **Real-time**: Socket.io / WebSockets

### AI/ML
- **LLM Integration**: OpenAI GPT-4, Anthropic Claude, Google Gemini
- **NLP**: spaCy, Hugging Face Transformers
- **ML Framework**: TensorFlow, PyTorch, scikit-learn
- **Vector Search**: Pinecone, Weaviate, FAISS

### Database
- **Primary**: PostgreSQL / MongoDB
- **Graph**: Neo4j
- **Cache**: Redis
- **Search**: Elasticsearch / Algolia

### Infrastructure
- **Cloud**: AWS / Google Cloud / Azure
- **Containerization**: Docker, Kubernetes
- **CI/CD**: GitHub Actions, Jenkins
- **Monitoring**: Prometheus, Grafana, Sentry

### External APIs
- YouTube Data API v3
- LinkedIn API
- Job Portal APIs
- Video Conferencing SDKs

## Setup Instructions

### Prerequisites
- Node.js >= 18.x
- Python >= 3.9
- PostgreSQL >= 14.x
- Redis >= 6.x
- Docker (optional)

### Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/careergraph-ai.git
cd careergraph-ai
```

2. **Install dependencies**
```bash
# Frontend
cd frontend
npm install

# Backend
cd ../backend
npm install  # or pip install -r requirements.txt for Python
```

3. **Environment Configuration**
```bash
# Copy environment template
cp .env.example .env

# Configure the following variables:
# - Database credentials
# - API keys (OpenAI, YouTube, etc.)
# - Authentication secrets
# - External service endpoints
```

4. **Database Setup**
```bash
# Run migrations
npm run migrate  # or python manage.py migrate

# Seed initial data (optional)
npm run seed
```

5. **Start Development Servers**
```bash
# Backend
npm run dev  # or python manage.py runserver

# Frontend (in separate terminal)
cd frontend
npm run dev
```

6. **Access the Application**
- Frontend: `http://localhost:3000`
- Backend API: `http://localhost:8000`
- API Documentation: `http://localhost:8000/docs`

### Docker Setup (Alternative)

```bash
# Build and run with Docker Compose
docker-compose up --build

# Access at http://localhost:3000
```

## Configuration

### API Keys Required
- **OpenAI API Key**: For LLM-powered features
- **YouTube Data API Key**: For StudyGram content curation
- **Firebase**: For authentication and storage (optional)
- **Job Portal APIs**: For industry gap analysis (optional)

### Environment Variables
```env
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/careergraph
REDIS_URL=redis://localhost:6379

# AI Services
OPENAI_API_KEY=your_openai_key
ANTHROPIC_API_KEY=your_anthropic_key

# External APIs
YOUTUBE_API_KEY=your_youtube_key
LINKEDIN_CLIENT_ID=your_linkedin_id
LINKEDIN_CLIENT_SECRET=your_linkedin_secret

# Authentication
JWT_SECRET=your_jwt_secret
SESSION_SECRET=your_session_secret

# Application
NODE_ENV=development
PORT=8000
FRONTEND_URL=http://localhost:3000
```

## Usage

### For Students
1. Sign up and complete your profile
2. Upload your academic curriculum or connect your LMS
3. Select target career roles and industries
4. Review your personalized skill gap analysis
5. Follow your AI-generated learning roadmap
6. Engage with StudyGram for curated learning content
7. Join study rooms for collaborative learning
8. Practice with AI-powered mock interviews
9. Track progress and update goals

### For Educators
1. Upload course syllabi and learning outcomes
2. Monitor curriculum alignment with industry standards
3. Access gap analysis reports for program improvement
4. Track student progress and engagement
5. Integrate with existing LMS platforms

### For Recruiters
1. Create company profile and post job requirements
2. Define role-specific competency requirements
3. Access prioritized candidate recommendations
4. Review skill verification reports
5. Schedule interviews with qualified candidates

## Future Scope

### Planned Features
- **Blockchain Credentials**: Verifiable skill certificates and achievements
- **AR/VR Learning**: Immersive learning experiences for technical skills
- **Peer Mentorship Marketplace**: Connect students with industry professionals
- **Company Partnerships**: Direct internship and placement opportunities
- **Gamification**: Badges, leaderboards, and achievement systems
- **Multi-language Support**: Localization for global accessibility
- **Mobile-First Features**: Offline learning and push notifications
- **Advanced Analytics**: Predictive career success modeling
- **Integration Ecosystem**: Plugins for popular LMS and HR platforms

### Research Directions
- Explainable AI for transparent skill recommendations
- Federated learning for privacy-preserving analytics
- Multimodal learning assessment (video, audio, code analysis)
- Emotional intelligence evaluation in interviews
- Adaptive difficulty in assessments based on performance

## Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting pull requests.

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Standards
- Follow ESLint/Prettier configurations
- Write unit tests for new features
- Update documentation as needed
- Ensure all tests pass before submitting PR

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- OpenAI for GPT models
- YouTube Data API for content curation
- Open-source community for amazing tools and libraries
- Educational institutions partnering with us for pilot programs

## Contact

- **Website**: [https://careergraph.ai](https://careergraph.ai)
- **Email**: contact@careergraph.ai
- **Twitter**: [@CareerGraphAI](https://twitter.com/CareerGraphAI)
- **LinkedIn**: [CareerGraph AI](https://linkedin.com/company/careergraph-ai)

## Support

For support, email support@careergraph.ai or join our [Discord community](https://discord.gg/careergraph).

---

**Built with ❤️ by the CareerGraph AI Team**

*Empowering students to bridge the gap between education and career success*
