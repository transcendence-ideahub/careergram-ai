# Design Document: CareerGraph AI

## Overview

CareerGraph AI is an AI-powered platform that transforms academic curriculum into industry-aligned skill intelligence. The system employs a microservices-based architecture with specialized AI engines for curriculum analysis, skill mapping, gap detection, personalized learning, and responsible psychological support.

### Core Design Principles

1. **Modularity**: Independent, loosely-coupled services for each major function
2. **Scalability**: Horizontal scaling with stateless services and distributed data
3. **AI-First**: Machine learning and NLP at the core of every intelligence function
4. **Responsible AI**: Ethical guardrails, transparency, and human-in-the-loop for sensitive features
5. **Cloud-Agnostic**: Portable architecture deployable on any cloud provider
6. **API-Driven**: RESTful APIs enabling future integrations and mobile apps

### Technology Stack Recommendations

- **Backend**: Python (FastAPI/Flask) for AI services, Node.js (Express) for API gateway
- **AI/ML**: Sentence-BERT for embeddings, spaCy for NLP, scikit-learn for similarity
- **Database**: PostgreSQL for relational data, Neo4j for skill graph, Redis for caching
- **Storage**: S3-compatible object storage for syllabus documents
- **Frontend**: React.js with TypeScript for web application
- **Real-time**: WebSocket for study rooms and live updates
- **Deployment**: Docker containers, Kubernetes orchestration, serverless functions for AI tasks

## System Architecture Overview

CareerGraph AI follows a layered microservices architecture with clear separation between presentation, application logic, AI intelligence, and data persistence.


### High-Level Architecture Diagram

```
┌─────────────────────────────────────────────────────────────────────┐
│                          CLIENT LAYER                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐              │
│  │   Student    │  │   Recruiter  │  │    Admin     │              │
│  │   Web App    │  │   Dashboard  │  │    Panel     │              │
│  └──────────────┘  └──────────────┘  └──────────────┘              │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                       APPLICATION LAYER                              │
│  ┌──────────────────────────────────────────────────────────────┐  │
│  │                     API Gateway                               │  │
│  │         (Authentication, Rate Limiting, Routing)              │  │
│  └──────────────────────────────────────────────────────────────┘  │
│                              │                                       │
│  ┌───────────┬───────────┬──────────┬───────────┬──────────────┐  │
│  │  User     │  Roadmap  │ StudyGram│  Study    │  Recruiter   │  │
│  │  Service  │  Service  │  Service │  Room     │  Service     │  │
│  └───────────┴───────────┴──────────┴───────────┴──────────────┘  │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                    AI & INTELLIGENCE LAYER                           │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  Curriculum  │  │   Industry   │  │  Assessment  │             │
│  │ Intelligence │  │  Gap Mapping │  │  & Interview │             │
│  │    Engine    │  │    Engine    │  │    Engine    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │ Psychological│  │   Embedding  │  │   Ranking    │             │
│  │  Companion   │  │   & Matching │  │   Algorithm  │             │
│  │    Engine    │  │    Service   │  │    Service   │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         DATA LAYER                                   │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  PostgreSQL  │  │    Neo4j     │  │    Redis     │             │
│  │  (Relational)│  │ (Skill Graph)│  │   (Cache)    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
│  ┌──────────────┐  ┌──────────────┐                                │
│  │   S3 Object  │  │  Vector DB   │                                │
│  │   Storage    │  │  (Embeddings)│                                │
│  └──────────────┘  └──────────────┘                                │
└─────────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────────┐
│                      INTEGRATION LAYER                               │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐             │
│  │  YouTube API │  │  Email/SMS   │  │   Analytics  │             │
│  │  (StudyGram) │  │   Service    │  │   Service    │             │
│  └──────────────┘  └──────────────┘  └──────────────┘             │
└─────────────────────────────────────────────────────────────────────┘
```

## Layered Architecture Breakdown

### Client Layer

The client layer consists of three primary web applications built with React.js:

**Student Web Application**:
- Dashboard showing skill profile, roadmap progress, and alignment scores
- Syllabus upload interface with drag-and-drop support
- StudyGram feed with infinite scroll and content filtering
- Study room interface with real-time collaboration
- Assessment and interview modules with interactive UI
- Psychological companion chat interface with conversation history

**Recruiter Dashboard**:
- Candidate search with advanced filters (skills, confidence, education)
- Ranked candidate list with alignment scores and skill breakdowns
- Candidate profile viewer with learning trajectory visualization
- Saved candidate lists and notes
- Messaging interface for candidate outreach

**Admin Panel**:
- Skill taxonomy management with graph visualization
- Industry role configuration and requirement editing
- System analytics dashboards with usage metrics
- User management and access control
- Content moderation and quality assurance tools

### Application Layer

The application layer implements business logic through microservices coordinated by an API gateway.

**API Gateway**:
- Centralized entry point for all client requests
- JWT-based authentication and session management
- Role-based authorization enforcement
- Rate limiting (100 requests/minute per user)
- Request routing to appropriate microservices
- Response aggregation for complex queries
- Logging and monitoring integration

**User Service**:
- User registration, authentication, and profile management
- Role assignment (Student, Recruiter, Admin)
- Privacy settings and profile visibility control
- Password reset and account recovery
- Session management and token refresh

**Roadmap Service**:
- Personalized learning path generation
- Progress tracking and milestone management
- Roadmap updates based on skill completion
- Time estimation and scheduling recommendations
- Integration with assessment results for adaptive planning

**StudyGram Service**:
- Content recommendation engine
- YouTube API integration for video fetching
- Content ranking based on relevance and quality
- User interaction tracking (likes, saves, completions)
- Feed personalization based on learning patterns

**Study Room Service**:
- Room creation and invitation management
- Real-time WebSocket connections for collaboration
- Chat message handling and history storage
- Resource sharing and whiteboard functionality
- Session recording and analytics

**Recruiter Service**:
- Candidate search and filtering logic
- Saved search and candidate list management
- Messaging and communication features
- Recruiter analytics and insights
- Candidate engagement tracking


### AI & Intelligence Layer

The AI layer contains specialized engines implementing machine learning and natural language processing capabilities.

**Curriculum Intelligence Engine**:
- PDF parsing using PyPDF2 or pdfplumber
- Text extraction and preprocessing (tokenization, normalization)
- Named Entity Recognition (NER) for course names and topics
- Topic modeling using LDA or BERT-based approaches
- Skill extraction with confidence scoring
- Mapping to standardized skill taxonomy
- Semester sequencing and prerequisite detection

**Industry Gap Mapping Engine**:
- Job description parsing and skill extraction
- Skill normalization and standardization
- Student-to-role comparison using graph traversal
- Missing skill identification with priority ranking
- Low-confidence skill detection (threshold: 60)
- Gap categorization (critical, important, nice-to-have)
- Actionable recommendation generation

**Assessment & Interview Engine**:
- Question generation using template-based and AI approaches
- Difficulty calibration based on skill level
- Answer evaluation using NLP similarity and keyword matching
- Conversational interview flow with context awareness
- Performance scoring with detailed feedback
- Skill confidence update calculations
- Adaptive questioning based on responses

**Psychological Companion Engine**:
- Engagement pattern analysis using time-series data
- Burnout signal detection with multi-factor scoring
- Study rhythm identification using clustering
- Reflection prompt generation based on context
- Conversational AI using fine-tuned language models
- Crisis keyword detection with immediate escalation
- Supportive response generation with empathy modeling

**Embedding & Matching Service**:
- Sentence-BERT model for skill embedding generation
- Vector storage in specialized database (Pinecone, Weaviate, or Qdrant)
- Cosine similarity computation for skill matching
- Caching layer for frequently compared skills
- Batch processing for large-scale comparisons
- Similarity threshold configuration (default: 0.7)

**Ranking Algorithm Service**:
- Weighted scoring for candidate-role matching
- Multi-factor ranking (skill match, confidence, learning velocity)
- Tie-breaking logic for similar candidates
- Explainability features showing ranking factors
- Real-time score recalculation on profile updates
- A/B testing framework for algorithm improvements

### Data Layer

The data layer employs a polyglot persistence strategy with specialized databases for different data types.

**PostgreSQL (Relational Database)**:
- User accounts and authentication data
- Student profiles and educational background
- Recruiter accounts and company information
- Job roles and descriptions
- Assessment questions and results
- Study room metadata and chat history
- System configuration and settings

**Neo4j (Graph Database)**:
- Skill Knowledge Graph with nodes and relationships
- Skill metadata (name, category, difficulty, source)
- Relationship types (prerequisite, related, advanced, similar)
- Student skill profiles as subgraphs
- Graph traversal for gap analysis and recommendations
- Cypher queries for complex relationship patterns

**Redis (Cache)**:
- Session data and JWT tokens
- Frequently accessed skill embeddings
- Computed similarity scores
- API response caching
- Rate limiting counters
- Real-time study room state

**S3 Object Storage**:
- Uploaded syllabus documents (PDF, text)
- User profile images
- Assessment media (images, diagrams)
- System backups and archives
- Versioned storage with lifecycle policies

**Vector Database (Pinecone/Weaviate/Qdrant)**:
- Skill embeddings for similarity search
- Job description embeddings
- Fast nearest-neighbor queries
- Metadata filtering for targeted search
- Scalable to millions of vectors

### Integration Layer

The integration layer connects CareerGraph AI with external services and APIs.

**YouTube API Integration**:
- Video search based on skill keywords
- Metadata extraction (title, description, duration, views)
- Quality filtering (view count, like ratio, recency)
- Quota management (10,000 units/day free tier)
- Fallback to cached results when quota exceeded
- Content safety filtering

**Email/SMS Service**:
- Transactional emails (registration, password reset)
- Notification emails (milestone achievements, recruiter messages)
- SMS for critical alerts (crisis detection, account security)
- Template management for consistent messaging
- Delivery tracking and bounce handling

**Analytics Service**:
- Event tracking (user actions, feature usage)
- Funnel analysis (registration to active user)
- Cohort analysis (retention, engagement)
- A/B test result collection
- Performance monitoring (response times, error rates)
- Business intelligence dashboards

## Detailed Module Design

### Curriculum Intelligence Engine

**Architecture**:
```
Syllabus Upload → Document Parser → Text Extractor → NLP Processor → 
Skill Mapper → Graph Updater → Confirmation UI
```

**Components**:

1. **Document Parser**:
   - Accepts PDF, DOCX, TXT formats
   - Validates file size (max 10MB) and format
   - Extracts text using format-specific libraries
   - Handles multi-column layouts and tables
   - OCR fallback for scanned documents

2. **Text Extractor**:
   - Identifies document structure (headings, sections, lists)
   - Extracts course codes, names, and descriptions
   - Separates topics, subtopics, and learning objectives
   - Handles multiple languages (English, Hindi)
   - Cleans and normalizes text

3. **NLP Processor**:
   - Tokenization and sentence segmentation
   - Part-of-speech tagging
   - Named Entity Recognition for technical terms
   - Keyword extraction using TF-IDF and RAKE
   - Topic modeling for thematic grouping

4. **Skill Mapper**:
   - Matches extracted topics to skill taxonomy
   - Uses semantic similarity for fuzzy matching
   - Creates new skills when no match found (similarity < 0.5)
   - Assigns skill categories (technical, soft, domain)
   - Estimates initial confidence based on semester level

5. **Graph Updater**:
   - Adds skills to student's knowledge graph
   - Creates relationships between related skills
   - Updates skill metadata (source, semester, date)
   - Maintains graph consistency and integrity
   - Triggers downstream updates (roadmap, alignment)

**Algorithms**:

*Skill Extraction Algorithm*:
```
Input: Syllabus text T, Skill taxonomy S
Output: List of extracted skills E

1. Preprocess T: tokenize, remove stopwords, lemmatize
2. Extract noun phrases and technical terms using POS tagging
3. For each extracted term t:
   a. Generate embedding e_t using Sentence-BERT
   b. Compute similarity with all skills in S
   c. If max_similarity > 0.7:
      - Add matching skill to E with confidence = max_similarity
   d. Else if max_similarity > 0.5:
      - Flag for manual review
   e. Else:
      - Create new skill node with t as name
4. Group related skills by co-occurrence in same course
5. Return E with metadata (source course, semester, confidence)
```

### Skill Knowledge Graph Model

**Graph Schema**:

*Node Types*:
- **Skill**: Represents a competency or knowledge area
- **Course**: Represents an academic course
- **Topic**: Represents a specific subject within a course
- **Student**: Represents a learner's profile

*Skill Node Properties*:
```json
{
  "id": "uuid",
  "name": "Machine Learning",
  "category": "technical",
  "subcategory": "artificial_intelligence",
  "difficulty": "advanced",
  "description": "Algorithms and techniques for learning from data",
  "keywords": ["supervised learning", "neural networks", "classification"],
  "created_at": "timestamp",
  "updated_at": "timestamp"
}
```

*Relationship Types*:
- **PREREQUISITE**: Skill A must be learned before Skill B
- **RELATED**: Skills are thematically connected
- **ADVANCED_VERSION**: Skill B is more advanced than Skill A
- **SIMILAR**: Skills have semantic similarity > 0.8
- **PART_OF**: Skill belongs to a broader skill category
- **LEARNED_IN**: Skill taught in specific course
- **MASTERED_BY**: Student has achieved proficiency in skill

*Student Skill Edge Properties*:
```json
{
  "confidence_score": 75,
  "last_assessed": "timestamp",
  "source": "semester_3_syllabus",
  "assessment_count": 5,
  "learning_hours": 40,
  "last_practiced": "timestamp"
}
```

**Graph Operations**:

1. **Skill Addition**:
   - Create skill node with properties
   - Find similar skills using embedding similarity
   - Create SIMILAR edges for similarity > 0.8
   - Infer PREREQUISITE relationships from course sequences
   - Add to appropriate category hierarchy

2. **Gap Analysis Query**:
   ```cypher
   MATCH (student:Student {id: $student_id})-[r:MASTERED_BY]->(skill:Skill)
   MATCH (role:Role {id: $role_id})-[:REQUIRES]->(required:Skill)
   WHERE NOT (student)-[:MASTERED_BY]->(required)
   RETURN required, role.priority AS priority
   ORDER BY priority DESC
   ```

3. **Skill Path Finding**:
   ```cypher
   MATCH path = shortestPath(
     (current:Skill {id: $current_skill})-[:PREREQUISITE*]->(target:Skill {id: $target_skill})
   )
   RETURN path, length(path) AS steps
   ```

### Industry Role Intelligence & Embedding Logic

**Role Data Model**:
```json
{
  "role_id": "uuid",
  "title": "Machine Learning Engineer",
  "industry": "Technology",
  "experience_level": "mid",
  "required_skills": [
    {"skill_id": "uuid", "priority": "critical", "min_confidence": 80},
    {"skill_id": "uuid", "priority": "important", "min_confidence": 70},
    {"skill_id": "uuid", "priority": "nice_to_have", "min_confidence": 60}
  ],
  "description": "Full job description text",
  "embedding": [0.123, -0.456, ...],  // 768-dimensional vector
  "salary_range": {"min": 800000, "max": 1500000, "currency": "INR"},
  "companies": ["Google", "Microsoft", "Startup XYZ"]
}
```

**Job Description Parsing**:

1. **Skill Extraction from JD**:
   - Parse job description text
   - Identify skill mentions using NER and keyword matching
   - Extract experience requirements (years, level)
   - Identify required vs. preferred qualifications
   - Normalize skill names to taxonomy

2. **Priority Assignment**:
   - Critical: Mentioned in "required" or "must-have" sections
   - Important: Mentioned multiple times or in key responsibilities
   - Nice-to-have: Mentioned in "preferred" or "plus" sections

3. **Embedding Generation**:
   ```python
   def generate_role_embedding(job_description, required_skills):
       # Combine JD text with skill names
       combined_text = f"{job_description} {' '.join(required_skills)}"
       
       # Generate embedding using Sentence-BERT
       embedding = model.encode(combined_text, normalize_embeddings=True)
       
       return embedding
   ```

**Skill Matching Logic**:

```python
def match_student_to_role(student_skills, role_requirements, threshold=0.7):
    matches = []
    
    for req_skill in role_requirements:
        req_embedding = get_skill_embedding(req_skill['skill_id'])
        
        best_match = None
        best_similarity = 0
        
        for student_skill in student_skills:
            student_embedding = get_skill_embedding(student_skill['skill_id'])
            similarity = cosine_similarity(req_embedding, student_embedding)
            
            if similarity > best_similarity:
                best_similarity = similarity
                best_match = student_skill
        
        if best_similarity >= threshold:
            matches.append({
                'required_skill': req_skill,
                'student_skill': best_match,
                'similarity': best_similarity,
                'confidence_gap': req_skill['min_confidence'] - best_match['confidence']
            })
    
    return matches
```


### Gap Analysis Engine

**Gap Detection Algorithm**:

```python
def analyze_skill_gaps(student_id, target_role_id):
    # Fetch student skills with confidence scores
    student_skills = get_student_skills(student_id)
    student_skill_map = {s['skill_id']: s for s in student_skills}
    
    # Fetch role requirements
    role_requirements = get_role_requirements(target_role_id)
    
    gaps = {
        'missing_skills': [],
        'low_confidence_skills': [],
        'matched_skills': []
    }
    
    for req in role_requirements:
        req_skill_id = req['skill_id']
        min_confidence = req['min_confidence']
        priority = req['priority']
        
        # Check for exact match
        if req_skill_id in student_skill_map:
            student_skill = student_skill_map[req_skill_id]
            
            if student_skill['confidence'] >= min_confidence:
                gaps['matched_skills'].append({
                    'skill': req_skill_id,
                    'confidence': student_skill['confidence'],
                    'priority': priority
                })
            else:
                gaps['low_confidence_skills'].append({
                    'skill': req_skill_id,
                    'current_confidence': student_skill['confidence'],
                    'required_confidence': min_confidence,
                    'gap': min_confidence - student_skill['confidence'],
                    'priority': priority
                })
        else:
            # Check for similar skills
            similar_skills = find_similar_skills(req_skill_id, student_skills, threshold=0.7)
            
            if similar_skills:
                best_match = max(similar_skills, key=lambda x: x['similarity'])
                
                if best_match['confidence'] >= min_confidence * 0.8:  # 80% of required
                    gaps['matched_skills'].append({
                        'skill': req_skill_id,
                        'matched_via': best_match['skill_id'],
                        'similarity': best_match['similarity'],
                        'confidence': best_match['confidence'],
                        'priority': priority
                    })
                else:
                    gaps['low_confidence_skills'].append({
                        'skill': req_skill_id,
                        'similar_skill': best_match['skill_id'],
                        'current_confidence': best_match['confidence'],
                        'required_confidence': min_confidence,
                        'priority': priority
                    })
            else:
                gaps['missing_skills'].append({
                    'skill': req_skill_id,
                    'required_confidence': min_confidence,
                    'priority': priority
                })
    
    # Sort by priority
    priority_order = {'critical': 0, 'important': 1, 'nice_to_have': 2}
    for gap_type in gaps:
        gaps[gap_type].sort(key=lambda x: priority_order[x['priority']])
    
    return gaps
```

**Gap Prioritization**:

Gaps are prioritized using a weighted scoring system:

```
Gap Priority Score = (Priority Weight) × (Confidence Gap) × (Skill Frequency in Industry)

Where:
- Priority Weight: critical=3, important=2, nice_to_have=1
- Confidence Gap: (Required - Current) / 100
- Skill Frequency: How often skill appears in similar roles (0-1)
```

### Personalized Roadmap Engine

**Roadmap Generation Algorithm**:

```python
def generate_personalized_roadmap(student_id, target_role_id, timeline_weeks=12):
    # Analyze gaps
    gaps = analyze_skill_gaps(student_id, target_role_id)
    
    # Combine missing and low-confidence skills
    skills_to_learn = gaps['missing_skills'] + gaps['low_confidence_skills']
    
    # Build dependency graph
    dependency_graph = build_skill_dependency_graph(skills_to_learn)
    
    # Topological sort to respect prerequisites
    learning_sequence = topological_sort(dependency_graph)
    
    # Estimate time for each skill
    for skill in learning_sequence:
        skill['estimated_hours'] = estimate_learning_time(
            skill['skill_id'],
            skill.get('current_confidence', 0),
            skill['required_confidence']
        )
    
    # Distribute across timeline
    roadmap = distribute_skills_over_timeline(learning_sequence, timeline_weeks)
    
    # Add milestones
    roadmap = add_milestones(roadmap, gaps)
    
    # Generate learning resources
    for phase in roadmap:
        for skill in phase['skills']:
            skill['resources'] = fetch_learning_resources(skill['skill_id'])
    
    return roadmap
```

**Time Estimation Formula**:

```python
def estimate_learning_time(skill_id, current_confidence, target_confidence):
    """
    Estimates hours needed to reach target confidence from current level.
    
    Base formula: hours = difficulty_factor × confidence_gap × complexity_multiplier
    """
    skill_metadata = get_skill_metadata(skill_id)
    
    # Difficulty factor: beginner=10, intermediate=15, advanced=20 hours per 10 points
    difficulty_map = {'beginner': 10, 'intermediate': 15, 'advanced': 20}
    difficulty_factor = difficulty_map.get(skill_metadata['difficulty'], 15)
    
    # Confidence gap in tens
    confidence_gap = (target_confidence - current_confidence) / 10
    
    # Complexity multiplier based on prerequisites
    prerequisite_count = count_prerequisites(skill_id)
    complexity_multiplier = 1 + (prerequisite_count * 0.1)
    
    estimated_hours = difficulty_factor * confidence_gap * complexity_multiplier
    
    # Round to nearest 5 hours
    return round(estimated_hours / 5) * 5
```

**Roadmap Structure**:

```json
{
  "student_id": "uuid",
  "target_role_id": "uuid",
  "created_at": "timestamp",
  "timeline_weeks": 12,
  "total_estimated_hours": 240,
  "phases": [
    {
      "phase_number": 1,
      "title": "Foundation Skills",
      "weeks": [1, 2, 3],
      "skills": [
        {
          "skill_id": "uuid",
          "skill_name": "Python Programming",
          "current_confidence": 0,
          "target_confidence": 70,
          "estimated_hours": 30,
          "priority": "critical",
          "resources": [
            {"type": "video", "url": "...", "title": "...", "duration": "..."},
            {"type": "article", "url": "...", "title": "..."},
            {"type": "practice", "url": "...", "title": "..."}
          ],
          "assessment_id": "uuid"
        }
      ],
      "milestone": "Complete foundational programming skills"
    },
    {
      "phase_number": 2,
      "title": "Core Technical Skills",
      "weeks": [4, 5, 6, 7],
      "skills": [...],
      "milestone": "Build machine learning fundamentals"
    }
  ],
  "completion_percentage": 0,
  "last_updated": "timestamp"
}
```

### StudyGram Recommendation Engine

**Content Recommendation Algorithm**:

```python
def generate_studygram_feed(student_id, page=1, items_per_page=20):
    # Get student's current roadmap and active skills
    roadmap = get_active_roadmap(student_id)
    active_skills = get_current_phase_skills(roadmap)
    
    # Get student's learning preferences
    preferences = get_learning_preferences(student_id)
    interaction_history = get_interaction_history(student_id)
    
    # Fetch content for active skills
    content_pool = []
    
    for skill in active_skills:
        # Fetch from YouTube API
        videos = fetch_youtube_videos(
            query=skill['skill_name'],
            max_results=10,
            order='relevance'
        )
        
        # Score each video
        for video in videos:
            score = calculate_content_score(
                video,
                skill,
                preferences,
                interaction_history
            )
            content_pool.append({
                'content': video,
                'skill': skill,
                'score': score
            })
    
    # Add diversity - include some content from related skills
    related_skills = get_related_skills(active_skills)
    for skill in related_skills[:3]:
        videos = fetch_youtube_videos(skill['skill_name'], max_results=5)
        for video in videos:
            score = calculate_content_score(video, skill, preferences, interaction_history) * 0.7
            content_pool.append({'content': video, 'skill': skill, 'score': score})
    
    # Sort by score and paginate
    content_pool.sort(key=lambda x: x['score'], reverse=True)
    
    start_idx = (page - 1) * items_per_page
    end_idx = start_idx + items_per_page
    
    return content_pool[start_idx:end_idx]
```

**Content Scoring Formula**:

```python
def calculate_content_score(video, skill, preferences, history):
    """
    Multi-factor scoring for content relevance and quality.
    
    Score = (Relevance × 0.4) + (Quality × 0.3) + (Recency × 0.15) + 
            (Personalization × 0.15)
    """
    # Relevance: title/description match with skill
    relevance_score = calculate_text_similarity(
        video['title'] + ' ' + video['description'],
        skill['skill_name'] + ' ' + ' '.join(skill.get('keywords', []))
    )
    
    # Quality: views, likes, channel reputation
    quality_score = calculate_quality_score(
        views=video['view_count'],
        likes=video['like_count'],
        dislikes=video.get('dislike_count', 0),
        channel_subscribers=video['channel_subscribers']
    )
    
    # Recency: prefer newer content but not too new (needs validation)
    days_old = (datetime.now() - video['published_at']).days
    recency_score = calculate_recency_score(days_old)
    
    # Personalization: match with user preferences
    personalization_score = calculate_personalization_score(
        video,
        preferences,
        history
    )
    
    total_score = (
        relevance_score * 0.4 +
        quality_score * 0.3 +
        recency_score * 0.15 +
        personalization_score * 0.15
    )
    
    return total_score

def calculate_quality_score(views, likes, dislikes, channel_subscribers):
    """Normalize quality metrics to 0-1 scale."""
    # Like ratio
    total_reactions = likes + dislikes
    like_ratio = likes / total_reactions if total_reactions > 0 else 0.5
    
    # View score (logarithmic scale)
    view_score = min(math.log10(views + 1) / 7, 1.0)  # 10M views = 1.0
    
    # Channel authority
    channel_score = min(math.log10(channel_subscribers + 1) / 6, 1.0)  # 1M subs = 1.0
    
    return (like_ratio * 0.4 + view_score * 0.4 + channel_score * 0.2)

def calculate_recency_score(days_old):
    """Prefer content 30-365 days old (validated but recent)."""
    if days_old < 30:
        return 0.6  # Too new, might lack validation
    elif days_old <= 365:
        return 1.0  # Sweet spot
    elif days_old <= 730:
        return 0.8  # Still relevant
    else:
        return 0.5  # Older content, might be outdated
```

### Assessment & Interview Engine

**Assessment Generation**:

```python
def generate_micro_assessment(skill_id, difficulty_level, question_count=5):
    """
    Generates a short assessment for a specific skill.
    """
    skill_metadata = get_skill_metadata(skill_id)
    
    # Fetch question templates for skill category
    templates = get_question_templates(skill_metadata['category'], difficulty_level)
    
    questions = []
    
    # Mix question types
    question_types = ['multiple_choice', 'code_completion', 'short_answer']
    type_distribution = [3, 1, 1]  # 3 MCQ, 1 code, 1 short answer
    
    for q_type, count in zip(question_types, type_distribution):
        for _ in range(count):
            template = random.choice([t for t in templates if t['type'] == q_type])
            question = generate_question_from_template(template, skill_metadata)
            questions.append(question)
    
    return {
        'assessment_id': generate_uuid(),
        'skill_id': skill_id,
        'difficulty': difficulty_level,
        'questions': questions,
        'time_limit_minutes': question_count * 2,
        'passing_score': 70
    }

def evaluate_assessment(assessment_id, student_answers):
    """
    Evaluates student responses and updates confidence score.
    """
    assessment = get_assessment(assessment_id)
    questions = assessment['questions']
    
    total_score = 0
    detailed_results = []
    
    for question, answer in zip(questions, student_answers):
        if question['type'] == 'multiple_choice':
            is_correct = answer == question['correct_answer']
            score = question['points'] if is_correct else 0
        
        elif question['type'] == 'code_completion':
            score = evaluate_code_answer(answer, question['test_cases'])
        
        elif question['type'] == 'short_answer':
            score = evaluate_text_answer(answer, question['expected_keywords'])
        
        total_score += score
        detailed_results.append({
            'question_id': question['id'],
            'score': score,
            'max_score': question['points'],
            'feedback': generate_feedback(question, answer, score)
        })
    
    percentage_score = (total_score / sum(q['points'] for q in questions)) * 100
    
    # Update skill confidence
    update_skill_confidence(
        assessment['skill_id'],
        percentage_score,
        assessment['difficulty']
    )
    
    return {
        'total_score': total_score,
        'percentage': percentage_score,
        'passed': percentage_score >= assessment['passing_score'],
        'detailed_results': detailed_results
    }
```

**Mock Interview Engine**:

```python
def conduct_mock_interview(student_id, role_id, interview_type='technical'):
    """
    Conducts an AI-powered mock interview.
    """
    # Get role requirements and student profile
    role = get_role(role_id)
    student_skills = get_student_skills(student_id)
    
    # Generate interview plan
    interview_plan = generate_interview_plan(role, student_skills, interview_type)
    
    # Initialize conversation
    conversation_history = []
    current_question_idx = 0
    
    interview_session = {
        'session_id': generate_uuid(),
        'student_id': student_id,
        'role_id': role_id,
        'type': interview_type,
        'plan': interview_plan,
        'started_at': datetime.now(),
        'status': 'in_progress'
    }
    
    return interview_session

def process_interview_response(session_id, student_response):
    """
    Processes student response and generates next question or feedback.
    """
    session = get_interview_session(session_id)
    plan = session['plan']
    current_idx = session['current_question_idx']
    
    # Analyze response
    analysis = analyze_interview_response(
        student_response,
        plan['questions'][current_idx]
    )
    
    # Store response and analysis
    session['responses'].append({
        'question': plan['questions'][current_idx],
        'answer': student_response,
        'analysis': analysis
    })
    
    # Determine next action
    if current_idx + 1 < len(plan['questions']):
        # Generate follow-up or move to next question
        if analysis['needs_clarification']:
            next_question = generate_followup_question(
                plan['questions'][current_idx],
                student_response,
                analysis
            )
        else:
            session['current_question_idx'] += 1
            next_question = plan['questions'][session['current_question_idx']]
        
        return {
            'status': 'continue',
            'next_question': next_question
        }
    else:
        # Interview complete, generate feedback
        feedback = generate_interview_feedback(session)
        update_skills_from_interview(session['student_id'], feedback)
        
        session['status'] = 'completed'
        session['completed_at'] = datetime.now()
        session['feedback'] = feedback
        
        return {
            'status': 'completed',
            'feedback': feedback
        }

def analyze_interview_response(response, question):
    """
    Analyzes quality of interview response using NLP.
    """
    analysis = {
        'completeness': 0,
        'technical_accuracy': 0,
        'communication_quality': 0,
        'needs_clarification': False,
        'strengths': [],
        'improvements': []
    }
    
    # Check completeness
    expected_points = question.get('expected_points', [])
    covered_points = []
    for point in expected_points:
        if check_point_covered(response, point):
            covered_points.append(point)
    
    analysis['completeness'] = len(covered_points) / len(expected_points) if expected_points else 0.5
    
    # Check technical accuracy
    if question['type'] == 'technical':
        analysis['technical_accuracy'] = evaluate_technical_accuracy(
            response,
            question['correct_concepts']
        )
    
    # Evaluate communication
    analysis['communication_quality'] = evaluate_communication(response)
    
    # Determine if clarification needed
    if analysis['completeness'] < 0.5 or len(response.split()) < 20:
        analysis['needs_clarification'] = True
    
    return analysis
```


### Recruiter Matching & Weighted Ranking Algorithm

**Candidate Search and Filtering**:

```python
def search_candidates(recruiter_id, search_criteria):
    """
    Searches for candidates matching recruiter criteria.
    
    search_criteria = {
        'role_id': 'uuid',  # Optional: specific role
        'skills': ['Python', 'Machine Learning'],  # Required skills
        'min_confidence': 70,  # Minimum confidence threshold
        'education_level': 'bachelors',
        'availability': 'immediate',
        'location': 'Bangalore'
    }
    """
    # Build base query
    query = build_candidate_query(search_criteria)
    
    # Execute search
    candidates = execute_search(query)
    
    # Calculate alignment scores
    for candidate in candidates:
        if search_criteria.get('role_id'):
            candidate['alignment_score'] = calculate_role_alignment_score(
                candidate['student_id'],
                search_criteria['role_id']
            )
        else:
            # Calculate custom alignment based on specified skills
            candidate['alignment_score'] = calculate_custom_alignment_score(
                candidate['student_id'],
                search_criteria['skills'],
                search_criteria.get('min_confidence', 70)
            )
    
    # Rank candidates
    ranked_candidates = rank_candidates(candidates, search_criteria)
    
    return ranked_candidates
```

**Role Alignment Score Formula**:

```python
def calculate_role_alignment_score(student_id, role_id):
    """
    Calculates percentage match between student and role.
    
    Formula:
    Alignment Score = (Weighted Matched Skills / Total Weighted Required Skills) × 100
    
    Where each skill is weighted by priority:
    - Critical: weight = 3
    - Important: weight = 2
    - Nice-to-have: weight = 1
    
    Confidence adjustment:
    - Full credit if confidence >= required
    - Partial credit: (actual_confidence / required_confidence) if below required
    """
    role_requirements = get_role_requirements(role_id)
    student_skills = get_student_skills(student_id)
    
    priority_weights = {'critical': 3, 'important': 2, 'nice_to_have': 1}
    
    total_weighted_score = 0
    max_possible_score = 0
    
    skill_breakdown = []
    
    for req in role_requirements:
        weight = priority_weights[req['priority']]
        max_possible_score += weight
        
        # Find matching skill
        match = find_best_skill_match(req['skill_id'], student_skills)
        
        if match:
            # Calculate confidence adjustment
            if match['confidence'] >= req['min_confidence']:
                confidence_factor = 1.0
            else:
                confidence_factor = match['confidence'] / req['min_confidence']
            
            # Calculate similarity adjustment
            similarity_factor = match.get('similarity', 1.0)
            
            # Combined score for this skill
            skill_score = weight * confidence_factor * similarity_factor
            total_weighted_score += skill_score
            
            skill_breakdown.append({
                'skill': req['skill_id'],
                'matched': True,
                'confidence': match['confidence'],
                'required_confidence': req['min_confidence'],
                'similarity': match.get('similarity', 1.0),
                'contribution': skill_score
            })
        else:
            skill_breakdown.append({
                'skill': req['skill_id'],
                'matched': False,
                'contribution': 0
            })
    
    alignment_percentage = (total_weighted_score / max_possible_score) * 100
    
    return {
        'alignment_score': round(alignment_percentage, 2),
        'skill_breakdown': skill_breakdown,
        'matched_skills': len([s for s in skill_breakdown if s['matched']]),
        'total_required_skills': len(role_requirements)
    }
```

**Weighted Ranking Algorithm**:

```python
def rank_candidates(candidates, search_criteria):
    """
    Ranks candidates using multi-factor weighted scoring.
    
    Ranking Score = (Alignment × 0.50) + (Learning Velocity × 0.20) + 
                    (Assessment Performance × 0.15) + (Recency × 0.10) + 
                    (Profile Completeness × 0.05)
    """
    for candidate in candidates:
        student_id = candidate['student_id']
        
        # Factor 1: Alignment Score (0-100)
        alignment = candidate['alignment_score']
        
        # Factor 2: Learning Velocity (skills completed per month)
        velocity = calculate_learning_velocity(student_id)
        velocity_score = min(velocity / 5, 1.0) * 100  # Normalize: 5 skills/month = 100
        
        # Factor 3: Assessment Performance (average score)
        assessment_avg = get_average_assessment_score(student_id)
        
        # Factor 4: Recency (days since last activity)
        days_since_active = get_days_since_last_activity(student_id)
        recency_score = calculate_recency_score(days_since_active)
        
        # Factor 5: Profile Completeness (0-100)
        completeness = calculate_profile_completeness(student_id)
        
        # Calculate weighted ranking score
        ranking_score = (
            alignment * 0.50 +
            velocity_score * 0.20 +
            assessment_avg * 0.15 +
            recency_score * 0.10 +
            completeness * 0.05
        )
        
        candidate['ranking_score'] = round(ranking_score, 2)
        candidate['ranking_factors'] = {
            'alignment': alignment,
            'learning_velocity': velocity_score,
            'assessment_performance': assessment_avg,
            'recency': recency_score,
            'profile_completeness': completeness
        }
    
    # Sort by ranking score
    candidates.sort(key=lambda x: x['ranking_score'], reverse=True)
    
    # Handle ties with secondary sorting
    candidates = break_ranking_ties(candidates)
    
    return candidates

def break_ranking_ties(candidates):
    """
    Breaks ties between candidates with similar scores.
    
    Tie-breaking order:
    1. Higher alignment score
    2. Higher learning velocity
    3. More recent activity
    4. Higher assessment performance
    """
    # Group candidates by ranking score (within 0.5 points)
    groups = []
    current_group = [candidates[0]]
    
    for i in range(1, len(candidates)):
        if abs(candidates[i]['ranking_score'] - current_group[0]['ranking_score']) <= 0.5:
            current_group.append(candidates[i])
        else:
            groups.append(current_group)
            current_group = [candidates[i]]
    groups.append(current_group)
    
    # Sort within each group using tie-breakers
    sorted_candidates = []
    for group in groups:
        group.sort(key=lambda x: (
            -x['ranking_factors']['alignment'],
            -x['ranking_factors']['learning_velocity'],
            -x['ranking_factors']['recency'],
            -x['ranking_factors']['assessment_performance']
        ))
        sorted_candidates.extend(group)
    
    return sorted_candidates

def calculate_learning_velocity(student_id, lookback_months=3):
    """
    Calculates skills completed per month over lookback period.
    """
    cutoff_date = datetime.now() - timedelta(days=lookback_months * 30)
    
    completed_skills = get_completed_skills_since(student_id, cutoff_date)
    
    velocity = len(completed_skills) / lookback_months
    
    return velocity

def calculate_recency_score(days_since_active):
    """
    Scores based on how recently student was active.
    
    - 0-7 days: 100
    - 8-30 days: 80
    - 31-90 days: 50
    - 90+ days: 20
    """
    if days_since_active <= 7:
        return 100
    elif days_since_active <= 30:
        return 80
    elif days_since_active <= 90:
        return 50
    else:
        return 20
```

### AI Academic & Psychological Companion Design Logic

**Companion Architecture**:

```
Student Interaction → Intent Classifier → Response Router → 
[Academic Support | Emotional Support | Crisis Detection] → 
Response Generator → Conversation Logger
```

**Engagement Monitoring System**:

```python
def monitor_student_engagement(student_id):
    """
    Tracks and analyzes student engagement patterns.
    """
    # Fetch recent activity data
    activity_data = get_student_activity(student_id, days=30)
    
    # Calculate baseline (first 2 weeks)
    baseline = calculate_engagement_baseline(student_id)
    
    # Current metrics
    current_metrics = {
        'login_frequency': calculate_login_frequency(activity_data),
        'session_duration_avg': calculate_avg_session_duration(activity_data),
        'completion_rate': calculate_completion_rate(activity_data),
        'assessment_participation': calculate_assessment_participation(activity_data),
        'study_room_participation': calculate_study_room_participation(activity_data)
    }
    
    # Compare to baseline
    engagement_changes = {}
    for metric, value in current_metrics.items():
        baseline_value = baseline.get(metric, value)
        if baseline_value > 0:
            change_percentage = ((value - baseline_value) / baseline_value) * 100
            engagement_changes[metric] = {
                'current': value,
                'baseline': baseline_value,
                'change_percentage': change_percentage
            }
    
    # Detect concerning patterns
    concerns = detect_engagement_concerns(engagement_changes)
    
    return {
        'current_metrics': current_metrics,
        'baseline_metrics': baseline,
        'changes': engagement_changes,
        'concerns': concerns,
        'overall_status': calculate_engagement_status(concerns)
    }

def detect_engagement_concerns(engagement_changes):
    """
    Identifies concerning engagement patterns.
    """
    concerns = []
    
    # Check for significant drops
    for metric, data in engagement_changes.items():
        if data['change_percentage'] < -30:  # 30% drop
            concerns.append({
                'type': 'significant_drop',
                'metric': metric,
                'severity': 'moderate' if data['change_percentage'] > -50 else 'high',
                'change': data['change_percentage']
            })
    
    # Check for prolonged inactivity
    if engagement_changes['login_frequency']['current'] < 2:  # Less than 2 logins/week
        concerns.append({
            'type': 'low_activity',
            'metric': 'login_frequency',
            'severity': 'moderate'
        })
    
    # Check for incomplete sessions
    if engagement_changes['completion_rate']['current'] < 0.3:  # Less than 30%
        concerns.append({
            'type': 'low_completion',
            'metric': 'completion_rate',
            'severity': 'moderate'
        })
    
    return concerns
```

**Burnout Detection Algorithm**:

```python
def detect_burnout_signals(student_id):
    """
    Multi-factor burnout risk assessment.
    
    Burnout signals:
    1. Declining engagement (30%+ drop)
    2. Incomplete learning sessions (>50% incomplete)
    3. Declining assessment scores (20%+ drop)
    4. Irregular study patterns (high variance)
    5. Reduced social interaction (study rooms)
    6. Negative sentiment in companion conversations
    """
    signals = {}
    
    # Signal 1: Engagement decline
    engagement = monitor_student_engagement(student_id)
    if engagement['concerns']:
        signals['engagement_decline'] = {
            'detected': True,
            'severity': max([c['severity'] for c in engagement['concerns']]),
            'details': engagement['concerns']
        }
    
    # Signal 2: Session completion
    recent_sessions = get_recent_sessions(student_id, days=14)
    incomplete_rate = sum(1 for s in recent_sessions if not s['completed']) / len(recent_sessions)
    if incomplete_rate > 0.5:
        signals['high_incomplete_rate'] = {
            'detected': True,
            'severity': 'moderate' if incomplete_rate < 0.7 else 'high',
            'rate': incomplete_rate
        }
    
    # Signal 3: Assessment performance decline
    assessment_trend = analyze_assessment_trend(student_id, lookback_weeks=4)
    if assessment_trend['decline_percentage'] > 20:
        signals['assessment_decline'] = {
            'detected': True,
            'severity': 'moderate',
            'decline': assessment_trend['decline_percentage']
        }
    
    # Signal 4: Study pattern irregularity
    study_pattern_variance = calculate_study_pattern_variance(student_id)
    if study_pattern_variance > 0.7:  # High variance (0-1 scale)
        signals['irregular_patterns'] = {
            'detected': True,
            'severity': 'low',
            'variance': study_pattern_variance
        }
    
    # Signal 5: Social withdrawal
    study_room_participation = get_study_room_participation(student_id, days=14)
    if study_room_participation['decline'] > 50:
        signals['social_withdrawal'] = {
            'detected': True,
            'severity': 'low',
            'decline': study_room_participation['decline']
        }
    
    # Signal 6: Sentiment analysis
    recent_conversations = get_companion_conversations(student_id, days=7)
    if recent_conversations:
        sentiment = analyze_conversation_sentiment(recent_conversations)
        if sentiment['average'] < -0.3:  # Negative sentiment (-1 to 1 scale)
            signals['negative_sentiment'] = {
                'detected': True,
                'severity': 'moderate',
                'sentiment_score': sentiment['average']
            }
    
    # Calculate overall burnout risk
    burnout_risk = calculate_burnout_risk_score(signals)
    
    return {
        'signals': signals,
        'risk_score': burnout_risk['score'],
        'risk_level': burnout_risk['level'],
        'recommended_actions': generate_burnout_interventions(signals, burnout_risk)
    }

def calculate_burnout_risk_score(signals):
    """
    Calculates overall burnout risk from detected signals.
    
    Risk Score = Σ(signal_weight × signal_severity)
    
    Weights:
    - engagement_decline: 0.30
    - high_incomplete_rate: 0.20
    - assessment_decline: 0.20
    - irregular_patterns: 0.10
    - social_withdrawal: 0.10
    - negative_sentiment: 0.10
    """
    weights = {
        'engagement_decline': 0.30,
        'high_incomplete_rate': 0.20,
        'assessment_decline': 0.20,
        'irregular_patterns': 0.10,
        'social_withdrawal': 0.10,
        'negative_sentiment': 0.10
    }
    
    severity_scores = {'low': 0.3, 'moderate': 0.6, 'high': 1.0}
    
    total_score = 0
    for signal_name, signal_data in signals.items():
        if signal_data.get('detected'):
            weight = weights.get(signal_name, 0)
            severity = severity_scores.get(signal_data['severity'], 0.5)
            total_score += weight * severity
    
    # Determine risk level
    if total_score < 0.3:
        risk_level = 'low'
    elif total_score < 0.6:
        risk_level = 'moderate'
    else:
        risk_level = 'high'
    
    return {
        'score': round(total_score, 2),
        'level': risk_level
    }
```

**Supportive Intervention System**:

```python
def generate_companion_response(student_id, user_message, conversation_context):
    """
    Generates appropriate companion response based on intent and context.
    """
    # Classify intent
    intent = classify_intent(user_message)
    
    # Check for crisis indicators
    crisis_detected = detect_crisis_language(user_message)
    
    if crisis_detected:
        return generate_crisis_response(crisis_detected)
    
    # Route to appropriate handler
    if intent == 'academic_help':
        return handle_academic_support(student_id, user_message, conversation_context)
    elif intent == 'emotional_support':
        return handle_emotional_support(student_id, user_message, conversation_context)
    elif intent == 'motivation':
        return handle_motivation_request(student_id, user_message, conversation_context)
    elif intent == 'progress_inquiry':
        return handle_progress_inquiry(student_id)
    elif intent == 'goal_setting':
        return handle_goal_setting(student_id, user_message)
    else:
        return handle_general_conversation(user_message, conversation_context)

def detect_crisis_language(message):
    """
    Detects crisis indicators in user message.
    
    Crisis keywords:
    - Self-harm: "hurt myself", "end it", "suicide", "kill myself"
    - Severe distress: "can't go on", "no point", "give up"
    - Immediate danger: "right now", "tonight", "today"
    """
    crisis_patterns = [
        r'\b(suicide|kill myself|end my life|hurt myself)\b',
        r'\b(can\'t go on|no point|want to die|give up on life)\b',
        r'\b(self harm|cut myself|overdose)\b'
    ]
    
    message_lower = message.lower()
    
    for pattern in crisis_patterns:
        if re.search(pattern, message_lower):
            return {
                'detected': True,
                'severity': 'critical',
                'pattern_matched': pattern
            }
    
    return {'detected': False}

def generate_crisis_response(crisis_info):
    """
    Generates immediate crisis response with helpline information.
    """
    response = {
        'message': (
            "I'm really concerned about what you've shared. Your safety is the most important thing right now. "
            "I'm not equipped to provide the help you need in this moment, but there are people who are.\n\n"
            "Please reach out to a professional immediately:\n\n"
            "**National Crisis Helplines (India):**\n"
            "- Vandrevala Foundation: 1860-2662-345 (24/7)\n"
            "- AASRA: 91-22-27546669 (24/7)\n"
            "- iCall: 022-25521111 (Mon-Sat, 8am-10pm)\n"
            "- Sneha India: 91-44-24640050 (24/7)\n\n"
            "If you're in immediate danger, please call emergency services (112) or go to the nearest hospital.\n\n"
            "You don't have to face this alone. These professionals are trained to help and want to support you."
        ),
        'type': 'crisis_intervention',
        'requires_acknowledgment': True,
        'disable_regular_features': True,
        'log_incident': True
    }
    
    return response

def handle_emotional_support(student_id, message, context):
    """
    Provides empathetic, non-clinical emotional support.
    """
    # Analyze sentiment and emotion
    emotion = analyze_emotion(message)
    
    # Get student's recent context
    recent_challenges = get_recent_challenges(student_id)
    burnout_status = detect_burnout_signals(student_id)
    
    # Generate empathetic response
    if emotion['primary'] in ['frustration', 'overwhelm']:
        response = generate_overwhelm_support(student_id, recent_challenges, burnout_status)
    elif emotion['primary'] in ['sadness', 'disappointment']:
        response = generate_encouragement(student_id, context)
    elif emotion['primary'] == 'anxiety':
        response = generate_anxiety_support(student_id)
    else:
        response = generate_general_support(message, context)
    
    # Add micro-goal suggestion if appropriate
    if burnout_status['risk_level'] in ['moderate', 'high']:
        micro_goal = suggest_micro_goal(student_id, burnout_status)
        response['micro_goal'] = micro_goal
    
    return response

def suggest_micro_goal(student_id, burnout_status):
    """
    Suggests small, achievable goal to build momentum.
    """
    # Get current roadmap
    roadmap = get_active_roadmap(student_id)
    current_skills = get_current_phase_skills(roadmap)
    
    # Find smallest incomplete task
    incomplete_tasks = get_incomplete_tasks(student_id)
    
    if incomplete_tasks:
        # Sort by estimated time
        incomplete_tasks.sort(key=lambda x: x['estimated_minutes'])
        
        # Suggest shortest task (under 30 minutes)
        shortest_task = incomplete_tasks[0]
        
        if shortest_task['estimated_minutes'] <= 30:
            return {
                'type': 'micro_goal',
                'task': shortest_task,
                'message': (
                    f"How about starting with something small? "
                    f"Try: '{shortest_task['title']}' - it should only take about "
                    f"{shortest_task['estimated_minutes']} minutes. "
                    f"Small wins can help build momentum."
                )
            }
    
    # Fallback: suggest reflection or break
    return {
        'type': 'self_care',
        'message': (
            "It might help to take a short break and do something you enjoy. "
            "When you're ready, we can tackle things one small step at a time."
        )
    }
```


## Data Model Design

### Core Data Entities

**User Entity**:
```sql
CREATE TABLE users (
    user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    password_hash VARCHAR(255) NOT NULL,
    role VARCHAR(20) NOT NULL CHECK (role IN ('student', 'recruiter', 'admin')),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_login TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    email_verified BOOLEAN DEFAULT FALSE
);
```

**Student Profile Entity**:
```sql
CREATE TABLE student_profiles (
    student_id UUID PRIMARY KEY REFERENCES users(user_id),
    full_name VARCHAR(255) NOT NULL,
    current_semester INTEGER,
    degree_program VARCHAR(100),
    university VARCHAR(255),
    graduation_year INTEGER,
    location VARCHAR(100),
    profile_visibility VARCHAR(20) DEFAULT 'public' CHECK (profile_visibility IN ('public', 'private', 'selective')),
    bio TEXT,
    profile_image_url VARCHAR(500),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Syllabus Document Entity**:
```sql
CREATE TABLE syllabus_documents (
    document_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES student_profiles(student_id),
    semester INTEGER NOT NULL,
    file_name VARCHAR(255) NOT NULL,
    file_url VARCHAR(500) NOT NULL,
    file_size_bytes INTEGER,
    upload_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    processing_status VARCHAR(20) DEFAULT 'pending' CHECK (processing_status IN ('pending', 'processing', 'completed', 'failed')),
    processed_at TIMESTAMP,
    extraction_data JSONB
);
```

**Skill Entity** (PostgreSQL for metadata, Neo4j for graph):
```sql
CREATE TABLE skills (
    skill_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name VARCHAR(255) UNIQUE NOT NULL,
    category VARCHAR(50) NOT NULL,
    subcategory VARCHAR(50),
    difficulty VARCHAR(20) CHECK (difficulty IN ('beginner', 'intermediate', 'advanced')),
    description TEXT,
    keywords TEXT[],
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Student Skill Entity**:
```sql
CREATE TABLE student_skills (
    student_skill_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES student_profiles(student_id),
    skill_id UUID REFERENCES skills(skill_id),
    confidence_score INTEGER CHECK (confidence_score >= 0 AND confidence_score <= 100),
    source VARCHAR(50) NOT NULL,  -- 'syllabus', 'assessment', 'self_reported'
    source_semester INTEGER,
    acquired_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_assessed TIMESTAMP,
    assessment_count INTEGER DEFAULT 0,
    learning_hours INTEGER DEFAULT 0,
    last_practiced TIMESTAMP,
    UNIQUE(student_id, skill_id)
);
```

**Job Role Entity**:
```sql
CREATE TABLE job_roles (
    role_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title VARCHAR(255) NOT NULL,
    industry VARCHAR(100),
    experience_level VARCHAR(20) CHECK (experience_level IN ('entry', 'mid', 'senior')),
    description TEXT,
    salary_min INTEGER,
    salary_max INTEGER,
    currency VARCHAR(3) DEFAULT 'INR',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Role Skill Requirement Entity**:
```sql
CREATE TABLE role_skill_requirements (
    requirement_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    role_id UUID REFERENCES job_roles(role_id),
    skill_id UUID REFERENCES skills(skill_id),
    priority VARCHAR(20) NOT NULL CHECK (priority IN ('critical', 'important', 'nice_to_have')),
    min_confidence INTEGER DEFAULT 70,
    UNIQUE(role_id, skill_id)
);
```

**Learning Roadmap Entity**:
```sql
CREATE TABLE learning_roadmaps (
    roadmap_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES student_profiles(student_id),
    target_role_id UUID REFERENCES job_roles(role_id),
    timeline_weeks INTEGER NOT NULL,
    total_estimated_hours INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completion_percentage INTEGER DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);
```

**Roadmap Phase Entity**:
```sql
CREATE TABLE roadmap_phases (
    phase_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    roadmap_id UUID REFERENCES learning_roadmaps(roadmap_id),
    phase_number INTEGER NOT NULL,
    title VARCHAR(255) NOT NULL,
    start_week INTEGER NOT NULL,
    end_week INTEGER NOT NULL,
    milestone TEXT,
    is_completed BOOLEAN DEFAULT FALSE,
    completed_at TIMESTAMP
);
```

**Roadmap Skill Entity**:
```sql
CREATE TABLE roadmap_skills (
    roadmap_skill_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    phase_id UUID REFERENCES roadmap_phases(phase_id),
    skill_id UUID REFERENCES skills(skill_id),
    current_confidence INTEGER DEFAULT 0,
    target_confidence INTEGER NOT NULL,
    estimated_hours INTEGER NOT NULL,
    priority VARCHAR(20),
    is_completed BOOLEAN DEFAULT FALSE,
    completed_at TIMESTAMP
);
```

**Assessment Entity**:
```sql
CREATE TABLE assessments (
    assessment_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    skill_id UUID REFERENCES skills(skill_id),
    difficulty VARCHAR(20) NOT NULL,
    question_count INTEGER NOT NULL,
    time_limit_minutes INTEGER,
    passing_score INTEGER DEFAULT 70,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Assessment Attempt Entity**:
```sql
CREATE TABLE assessment_attempts (
    attempt_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    assessment_id UUID REFERENCES assessments(assessment_id),
    student_id UUID REFERENCES student_profiles(student_id),
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    completed_at TIMESTAMP,
    score_percentage INTEGER,
    passed BOOLEAN,
    detailed_results JSONB
);
```

**Study Room Entity**:
```sql
CREATE TABLE study_rooms (
    room_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    creator_id UUID REFERENCES student_profiles(student_id),
    room_name VARCHAR(255) NOT NULL,
    description TEXT,
    skill_focus UUID REFERENCES skills(skill_id),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    is_active BOOLEAN DEFAULT TRUE,
    max_participants INTEGER DEFAULT 10
);
```

**Study Room Participant Entity**:
```sql
CREATE TABLE study_room_participants (
    participant_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    room_id UUID REFERENCES study_rooms(room_id),
    student_id UUID REFERENCES student_profiles(student_id),
    joined_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    left_at TIMESTAMP,
    total_duration_minutes INTEGER DEFAULT 0,
    UNIQUE(room_id, student_id)
);
```

**Companion Conversation Entity**:
```sql
CREATE TABLE companion_conversations (
    conversation_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES student_profiles(student_id),
    started_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    last_message_at TIMESTAMP,
    message_count INTEGER DEFAULT 0,
    sentiment_average DECIMAL(3,2),  -- -1.0 to 1.0
    crisis_detected BOOLEAN DEFAULT FALSE
);
```

**Companion Message Entity**:
```sql
CREATE TABLE companion_messages (
    message_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    conversation_id UUID REFERENCES companion_conversations(conversation_id),
    sender VARCHAR(20) NOT NULL CHECK (sender IN ('student', 'companion')),
    message_text TEXT NOT NULL,
    timestamp TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    intent VARCHAR(50),
    sentiment DECIMAL(3,2),
    crisis_keywords BOOLEAN DEFAULT FALSE
);
```

**Engagement Metrics Entity**:
```sql
CREATE TABLE engagement_metrics (
    metric_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    student_id UUID REFERENCES student_profiles(student_id),
    date DATE NOT NULL,
    login_count INTEGER DEFAULT 0,
    session_duration_minutes INTEGER DEFAULT 0,
    activities_completed INTEGER DEFAULT 0,
    assessments_taken INTEGER DEFAULT 0,
    study_room_minutes INTEGER DEFAULT 0,
    companion_interactions INTEGER DEFAULT 0,
    UNIQUE(student_id, date)
);
```

### Skill Confidence Scoring Formula

**Initial Confidence Assignment**:
```python
def initialize_skill_confidence(skill_id, source, semester=None, grade=None):
    """
    Assigns initial confidence score when skill is first added.
    
    For syllabus-based skills:
    - Semester 1-2: 40 (foundational)
    - Semester 3-4: 50 (intermediate)
    - Semester 5-6: 60 (advanced)
    - Semester 7-8: 70 (specialized)
    
    Grade adjustment:
    - A/A+: +10
    - B+/B: +5
    - C+/C: +0
    - Below C: -5
    """
    base_confidence = 0
    
    if source == 'syllabus' and semester:
        if semester <= 2:
            base_confidence = 40
        elif semester <= 4:
            base_confidence = 50
        elif semester <= 6:
            base_confidence = 60
        else:
            base_confidence = 70
        
        # Apply grade adjustment
        if grade:
            grade_adjustments = {
                'A+': 10, 'A': 10,
                'B+': 5, 'B': 5,
                'C+': 0, 'C': 0,
                'D': -5, 'F': -5
            }
            base_confidence += grade_adjustments.get(grade, 0)
    
    elif source == 'self_reported':
        base_confidence = 50  # Neutral starting point
    
    # Ensure within bounds
    return max(0, min(100, base_confidence))
```

**Confidence Update from Assessment**:
```python
def update_confidence_from_assessment(current_confidence, assessment_score, assessment_difficulty):
    """
    Updates confidence score based on assessment performance.
    
    Formula:
    new_confidence = (current_confidence × 0.7) + (assessment_score × 0.3) × difficulty_weight
    
    Difficulty weights:
    - beginner: 0.8
    - intermediate: 1.0
    - advanced: 1.2
    """
    difficulty_weights = {
        'beginner': 0.8,
        'intermediate': 1.0,
        'advanced': 1.2
    }
    
    weight = difficulty_weights.get(assessment_difficulty, 1.0)
    
    # Weighted average with more weight on current confidence (stability)
    new_confidence = (current_confidence * 0.7) + (assessment_score * 0.3 * weight)
    
    # Ensure within bounds
    return max(0, min(100, round(new_confidence)))
```

**Confidence Decay Over Time**:
```python
def apply_confidence_decay(skill_id, student_id):
    """
    Applies monthly decay to skills not actively practiced.
    
    Decay rate: 2% per month
    Minimum confidence: 20 (knowledge doesn't completely disappear)
    """
    skill_data = get_student_skill(student_id, skill_id)
    
    current_confidence = skill_data['confidence_score']
    last_practiced = skill_data['last_practiced']
    
    # Calculate months since last practice
    months_inactive = (datetime.now() - last_practiced).days / 30
    
    if months_inactive >= 1:
        # Apply decay
        decay_amount = current_confidence * 0.02 * int(months_inactive)
        new_confidence = current_confidence - decay_amount
        
        # Floor at 20
        new_confidence = max(20, new_confidence)
        
        return round(new_confidence)
    
    return current_confidence
```

### Role Alignment Score Formula

**Detailed Calculation**:
```python
def calculate_detailed_alignment(student_id, role_id):
    """
    Comprehensive alignment calculation with breakdown.
    
    Components:
    1. Skill Match Score (0-100)
    2. Confidence Adequacy Score (0-100)
    3. Skill Coverage Score (0-100)
    
    Final Alignment = (Skill Match × 0.5) + (Confidence × 0.3) + (Coverage × 0.2)
    """
    role_requirements = get_role_requirements(role_id)
    student_skills = get_student_skills(student_id)
    
    # Component 1: Skill Match Score
    matched_skills = 0
    total_weighted_requirements = 0
    matched_weighted_skills = 0
    
    priority_weights = {'critical': 3, 'important': 2, 'nice_to_have': 1}
    
    for req in role_requirements:
        weight = priority_weights[req['priority']]
        total_weighted_requirements += weight
        
        match = find_best_skill_match(req['skill_id'], student_skills, threshold=0.7)
        if match:
            matched_skills += 1
            matched_weighted_skills += weight * match.get('similarity', 1.0)
    
    skill_match_score = (matched_weighted_skills / total_weighted_requirements) * 100
    
    # Component 2: Confidence Adequacy Score
    confidence_scores = []
    for req in role_requirements:
        match = find_best_skill_match(req['skill_id'], student_skills)
        if match:
            if match['confidence'] >= req['min_confidence']:
                confidence_scores.append(100)
            else:
                # Partial credit
                confidence_scores.append((match['confidence'] / req['min_confidence']) * 100)
        else:
            confidence_scores.append(0)
    
    confidence_adequacy_score = sum(confidence_scores) / len(confidence_scores) if confidence_scores else 0
    
    # Component 3: Skill Coverage Score
    coverage_score = (matched_skills / len(role_requirements)) * 100
    
    # Final weighted alignment
    final_alignment = (
        skill_match_score * 0.5 +
        confidence_adequacy_score * 0.3 +
        coverage_score * 0.2
    )
    
    return {
        'overall_alignment': round(final_alignment, 2),
        'skill_match_score': round(skill_match_score, 2),
        'confidence_adequacy_score': round(confidence_adequacy_score, 2),
        'coverage_score': round(coverage_score, 2),
        'matched_skills_count': matched_skills,
        'total_required_skills': len(role_requirements),
        'breakdown_by_priority': calculate_priority_breakdown(role_requirements, student_skills)
    }
```

### Engagement Metrics Model

**Daily Engagement Calculation**:
```python
def calculate_daily_engagement(student_id, date):
    """
    Aggregates daily engagement metrics.
    """
    activities = get_student_activities(student_id, date)
    
    metrics = {
        'login_count': count_logins(activities),
        'session_duration_minutes': sum_session_durations(activities),
        'activities_completed': count_completed_activities(activities),
        'assessments_taken': count_assessments(activities),
        'study_room_minutes': sum_study_room_time(activities),
        'companion_interactions': count_companion_messages(activities)
    }
    
    # Calculate engagement score (0-100)
    engagement_score = calculate_engagement_score(metrics)
    metrics['engagement_score'] = engagement_score
    
    return metrics

def calculate_engagement_score(metrics):
    """
    Composite engagement score from daily metrics.
    
    Score = (Login × 10) + (Session Minutes / 6) + (Activities × 5) + 
            (Assessments × 10) + (Study Room Minutes / 3) + (Companion × 2)
    
    Capped at 100.
    """
    score = (
        min(metrics['login_count'], 3) * 10 +
        min(metrics['session_duration_minutes'] / 6, 20) +
        min(metrics['activities_completed'], 5) * 5 +
        min(metrics['assessments_taken'], 3) * 10 +
        min(metrics['study_room_minutes'] / 3, 10) +
        min(metrics['companion_interactions'], 5) * 2
    )
    
    return min(100, round(score))
```

## Algorithm Design

### Cosine Similarity for Skill Matching

```python
import numpy as np
from numpy.linalg import norm

def cosine_similarity(embedding_a, embedding_b):
    """
    Computes cosine similarity between two embedding vectors.
    
    Formula: similarity = (A · B) / (||A|| × ||B||)
    
    Returns: float between -1 and 1 (typically 0 to 1 for embeddings)
    """
    dot_product = np.dot(embedding_a, embedding_b)
    magnitude_a = norm(embedding_a)
    magnitude_b = norm(embedding_b)
    
    if magnitude_a == 0 or magnitude_b == 0:
        return 0.0
    
    similarity = dot_product / (magnitude_a * magnitude_b)
    
    return float(similarity)

def find_similar_skills(target_skill_id, candidate_skills, threshold=0.7):
    """
    Finds skills similar to target above threshold.
    """
    target_embedding = get_skill_embedding(target_skill_id)
    
    similar_skills = []
    
    for skill in candidate_skills:
        skill_embedding = get_skill_embedding(skill['skill_id'])
        similarity = cosine_similarity(target_embedding, skill_embedding)
        
        if similarity >= threshold:
            similar_skills.append({
                'skill_id': skill['skill_id'],
                'skill_name': skill['name'],
                'similarity': round(similarity, 3),
                'confidence': skill.get('confidence_score', 0)
            })
    
    # Sort by similarity
    similar_skills.sort(key=lambda x: x['similarity'], reverse=True)
    
    return similar_skills
```

### Topological Sort for Skill Dependencies

```python
def topological_sort(skill_dependency_graph):
    """
    Orders skills respecting prerequisite relationships.
    
    Uses Kahn's algorithm for topological sorting.
    """
    # Build adjacency list and in-degree count
    adj_list = {}
    in_degree = {}
    
    for skill in skill_dependency_graph:
        skill_id = skill['skill_id']
        adj_list[skill_id] = skill.get('prerequisites', [])
        in_degree[skill_id] = 0
    
    # Calculate in-degrees
    for skill_id, prerequisites in adj_list.items():
        for prereq in prerequisites:
            in_degree[skill_id] += 1
    
    # Queue of skills with no prerequisites
    queue = [skill_id for skill_id, degree in in_degree.items() if degree == 0]
    sorted_skills = []
    
    while queue:
        # Remove skill with no prerequisites
        current = queue.pop(0)
        sorted_skills.append(current)
        
        # Reduce in-degree for dependent skills
        for skill_id, prerequisites in adj_list.items():
            if current in prerequisites:
                in_degree[skill_id] -= 1
                if in_degree[skill_id] == 0:
                    queue.append(skill_id)
    
    # Check for cycles
    if len(sorted_skills) != len(skill_dependency_graph):
        raise ValueError("Circular dependency detected in skill graph")
    
    return sorted_skills
```

### Burnout Detection Heuristic

```python
def detect_burnout_heuristic(engagement_history, assessment_history, sentiment_history):
    """
    Multi-signal burnout detection using heuristic rules.
    
    Returns: {
        'burnout_detected': bool,
        'confidence': float (0-1),
        'contributing_factors': list
    }
    """
    factors = []
    factor_weights = []
    
    # Factor 1: Engagement trend (30% weight)
    engagement_trend = calculate_trend(engagement_history)
    if engagement_trend['slope'] < -0.3:  # Declining
        factors.append('declining_engagement')
        factor_weights.append(0.30)
    
    # Factor 2: Assessment performance (25% weight)
    assessment_trend = calculate_trend(assessment_history)
    if assessment_trend['slope'] < -0.2:
        factors.append('declining_performance')
        factor_weights.append(0.25)
    
    # Factor 3: Session completion rate (20% weight)
    recent_sessions = engagement_history[-14:]  # Last 2 weeks
    completion_rate = sum(s['completion_rate'] for s in recent_sessions) / len(recent_sessions)
    if completion_rate < 0.4:
        factors.append('low_completion_rate')
        factor_weights.append(0.20)
    
    # Factor 4: Sentiment (15% weight)
    if sentiment_history:
        avg_sentiment = sum(sentiment_history[-7:]) / len(sentiment_history[-7:])
        if avg_sentiment < -0.2:
            factors.append('negative_sentiment')
            factor_weights.append(0.15)
    
    # Factor 5: Activity variance (10% weight)
    activity_variance = calculate_variance([e['activities_completed'] for e in engagement_history])
    if activity_variance > 0.7:
        factors.append('irregular_activity')
        factor_weights.append(0.10)
    
    # Calculate confidence
    burnout_confidence = sum(factor_weights) if factors else 0
    
    return {
        'burnout_detected': burnout_confidence >= 0.5,
        'confidence': round(burnout_confidence, 2),
        'contributing_factors': factors,
        'recommendation': generate_burnout_recommendation(factors, burnout_confidence)
    }
```


## Scalability Considerations

### Horizontal Scaling Strategy

**Application Layer**:
- Stateless microservices deployed in containers
- Load balancer distributing requests across multiple instances
- Auto-scaling based on CPU/memory utilization and request queue depth
- Session data stored in Redis (not in application memory)

**AI Processing Layer**:
- Asynchronous job queue for heavy computations (embedding generation, NLP processing)
- Worker pool scaling independently from API servers
- GPU-enabled instances for ML model inference
- Batch processing for non-real-time operations

**Data Layer**:
- PostgreSQL read replicas for query distribution
- Neo4j clustering for graph database high availability
- Redis cluster for distributed caching
- Sharding strategy for user data (by user_id hash)

### Performance Optimization

**Caching Strategy**:
- L1 Cache: In-memory application cache (5-minute TTL)
- L2 Cache: Redis distributed cache (1-hour TTL)
- L3 Cache: CDN for static assets (24-hour TTL)

**Database Optimization**:
- Indexed columns: user_id, skill_id, role_id, student_id, created_at
- Materialized views for complex aggregations (engagement metrics, alignment scores)
- Query optimization with EXPLAIN ANALYZE
- Connection pooling (max 100 connections per service)

**API Optimization**:
- GraphQL for flexible client queries (reduce over-fetching)
- Pagination for large result sets (max 50 items per page)
- Compression (gzip) for API responses
- Rate limiting per user and per endpoint

### Data Volume Estimates

**Year 1 Projections**:
- Users: 10,000 students, 500 recruiters
- Syllabi: 40,000 documents (4 per student average)
- Skills: 5,000 unique skills
- Assessments: 100,000 attempts
- Study rooms: 5,000 sessions
- Companion messages: 500,000 messages

**Storage Requirements**:
- PostgreSQL: ~50 GB
- Neo4j: ~20 GB
- S3 Objects: ~200 GB (syllabi)
- Redis: ~5 GB
- Vector DB: ~10 GB

## Security & Privacy Considerations

### Authentication & Authorization

**Authentication**:
- JWT tokens with 24-hour expiration
- Refresh tokens with 30-day expiration
- Token rotation on refresh
- Secure token storage (httpOnly cookies)
- Multi-factor authentication (optional, recommended for recruiters)

**Authorization**:
- Role-based access control (RBAC)
- Resource-level permissions (students can only access own data)
- API endpoint protection with middleware
- Admin actions require elevated privileges

### Data Protection

**Encryption**:
- TLS 1.3 for all network communication
- AES-256 encryption for data at rest
- Encrypted database connections
- Secure key management (AWS KMS or equivalent)

**Privacy Controls**:
- Student profile visibility settings (public/private/selective)
- Opt-out options for tracking features
- Data minimization (collect only necessary data)
- Anonymization for analytics and research

**Compliance**:
- GDPR compliance (right to access, right to deletion)
- Data retention policies (7 years for educational records)
- Privacy policy and terms of service
- Cookie consent management

### Vulnerability Protection

**Input Validation**:
- Sanitize all user inputs
- File upload validation (type, size, content)
- SQL injection prevention (parameterized queries)
- XSS protection (content security policy)

**Rate Limiting**:
- API: 100 requests/minute per user
- Authentication: 5 attempts per 15 minutes
- File upload: 10 files per hour
- Companion chat: 50 messages per hour

**Monitoring & Logging**:
- Security event logging (failed logins, permission denials)
- Anomaly detection (unusual access patterns)
- Audit trails for sensitive operations
- Incident response procedures

## Deployment Architecture

### Cloud-Agnostic Design

**Containerization**:
- Docker containers for all services
- Docker Compose for local development
- Kubernetes for production orchestration
- Helm charts for deployment configuration

**Infrastructure as Code**:
- Terraform for cloud resource provisioning
- Environment-specific configurations (dev, staging, prod)
- Secrets management (HashiCorp Vault or cloud-native)

### AWS Deployment (Reference Implementation)

**Compute**:
- ECS Fargate for containerized services (serverless containers)
- Lambda for event-driven functions (syllabus processing triggers)
- EC2 for GPU-intensive ML workloads (optional)

**Storage**:
- RDS PostgreSQL (Multi-AZ for high availability)
- S3 for object storage (syllabus documents)
- ElastiCache Redis for caching
- EBS volumes for persistent data

**Networking**:
- VPC with public and private subnets
- Application Load Balancer for traffic distribution
- CloudFront CDN for static content
- Route 53 for DNS management

**AI/ML Services**:
- SageMaker for model hosting (optional)
- Comprehend for NLP (alternative to self-hosted)
- Textract for document parsing (alternative to PyPDF2)

**Monitoring**:
- CloudWatch for logs and metrics
- X-Ray for distributed tracing
- SNS for alerting
- CloudTrail for audit logging

### CI/CD Pipeline

**Build Pipeline**:
1. Code commit to Git repository
2. Automated tests (unit, integration, property-based)
3. Docker image build
4. Security scanning (Snyk, Trivy)
5. Push to container registry

**Deployment Pipeline**:
1. Deploy to dev environment (automatic)
2. Run smoke tests
3. Deploy to staging (automatic)
4. Run full test suite
5. Deploy to production (manual approval)
6. Health checks and rollback capability

## Future Enhancements

### Phase 2 Features

**Advanced AI Capabilities**:
- Custom skill embedding models trained on educational data
- Automated question generation using GPT-based models
- Voice-based mock interviews with speech analysis
- Personalized learning style adaptation

**Enhanced Collaboration**:
- Peer mentoring matching system
- Group project formation based on complementary skills
- Live coding sessions in study rooms
- Collaborative problem-solving challenges

**Recruiter Features**:
- AI-powered candidate screening automation
- Interview scheduling integration
- Candidate pipeline management
- Hiring analytics and insights

**Institutional Integration**:
- LMS integration (Moodle, Canvas)
- University transcript import
- Official certification issuance
- Employer partnership programs

### Phase 3 Features

**Marketplace**:
- Premium learning content marketplace
- Expert mentor booking system
- Certification programs
- Corporate training packages

**Mobile Applications**:
- Native iOS and Android apps
- Offline learning support
- Push notifications for milestones
- Mobile-optimized assessments

**Advanced Analytics**:
- Predictive career path modeling
- Salary prediction based on skill profile
- Industry trend analysis
- Skill demand forecasting

**Gamification**:
- Achievement badges and leaderboards
- Skill challenges and competitions
- Streak tracking for consistency
- Reward system for engagement

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Syllabus Processing Properties

**Property 1: Valid file acceptance**
*For any* valid PDF or text file within size limits, uploading it should result in successful storage and processing initiation.
**Validates: Requirements 1.1, 1.5**

**Property 2: File validation enforcement**
*For any* file upload attempt, if the file format is invalid or size exceeds limits, the system should reject it with a descriptive error.
**Validates: Requirements 1.3, 1.4**

**Property 3: Semester association integrity**
*For any* set of uploaded syllabi with semester labels, each document should be correctly associated with its specified semester in the student's profile.
**Validates: Requirements 1.2**

### Skill Extraction and Mapping Properties

**Property 4: Topic to skill mapping completeness**
*For any* extracted topic from a syllabus, at least one skill mapping should exist in the knowledge graph (either matched or newly created).
**Validates: Requirements 2.2, 2.3**

**Property 5: Skill node metadata completeness**
*For any* skill node in the knowledge graph, all required metadata fields (name, category, difficulty, source) should be present and valid.
**Validates: Requirements 3.2**

**Property 6: Skill relationship creation**
*For any* newly added skill, if similar skills exist (similarity >= 0.8), relationship edges should be created between them.
**Validates: Requirements 3.3**

**Property 7: Graph referential integrity**
*For any* skill relationship edge in the graph, both the source and target skill nodes should exist and be valid.
**Validates: Requirements 3.5**

### Embedding and Similarity Properties

**Property 8: Embedding generation**
*For any* skill added to the knowledge graph, a valid embedding vector should be generated and stored.
**Validates: Requirements 5.1**

**Property 9: Cosine similarity correctness**
*For any* two skill embeddings A and B, the computed cosine similarity should equal (A·B)/(||A||×||B||) and be in range [-1, 1].
**Validates: Requirements 5.2**

**Property 10: Similarity threshold enforcement**
*For any* skill comparison, only skills with similarity >= 0.7 should be considered as matches.
**Validates: Requirements 5.4**

**Property 11: Similarity caching**
*For any* skill pair that has been compared, subsequent comparisons should return cached results without recomputation.
**Validates: Requirements 5.5**

### Gap Analysis Properties

**Property 12: Missing skill detection**
*For any* role requirement not present in a student's skill profile (considering similarity matching), it should be identified as a missing skill in gap analysis.
**Validates: Requirements 6.2**

**Property 13: Low-confidence skill detection**
*For any* student skill with confidence < 60 that matches a role requirement, it should be flagged as a low-depth skill.
**Validates: Requirements 6.3**

**Property 14: Gap priority inheritance**
*For any* identified skill gap, its priority category should match the priority of the corresponding role requirement.
**Validates: Requirements 6.4**

### Roadmap Generation Properties

**Property 15: Gap coverage in roadmap**
*For any* generated learning roadmap, all identified skill gaps (missing and low-confidence) should be included in the roadmap phases.
**Validates: Requirements 7.1**

**Property 16: Prerequisite ordering**
*For any* two skills in a roadmap where skill A is a prerequisite for skill B, skill A should appear before skill B in the learning sequence.
**Validates: Requirements 7.2**

**Property 17: Time estimation presence**
*For any* skill in a generated roadmap, an estimated learning time should be calculated and included.
**Validates: Requirements 7.3**

**Property 18: Roadmap dynamic updates**
*For any* completed learning activity, the roadmap should be updated and remaining path recalculated.
**Validates: Requirements 7.4**

**Property 19: Milestone inclusion**
*For any* generated roadmap, at least one milestone should be defined for progress tracking.
**Validates: Requirements 7.5**

### StudyGram Properties

**Property 20: Personalized feed relevance**
*For any* student accessing StudyGram, the returned content should be related to skills in their active roadmap.
**Validates: Requirements 8.1**

**Property 21: Content ranking order**
*For any* set of recommended resources, they should be ordered by the content scoring formula (relevance × 0.4 + quality × 0.3 + recency × 0.15 + personalization × 0.15).
**Validates: Requirements 8.3**

**Property 22: Engagement-based adaptation**
*For any* student interaction with content (like, save, complete), future recommendations should reflect updated engagement patterns.
**Validates: Requirements 8.5**

### Study Room Properties

**Property 23: Unique room identifiers**
*For any* created study room, a unique room ID should be generated that doesn't conflict with existing rooms.
**Validates: Requirements 9.1**

**Property 24: Invite-based access control**
*For any* study room with invite-only access, only students on the participant list should be able to join.
**Validates: Requirements 9.2**

**Property 25: Session metric tracking**
*For any* active study room session, duration and participant engagement metrics should be continuously tracked.
**Validates: Requirements 9.4**

**Property 26: Session data persistence**
*For any* study room session that ends, a session summary should be saved to all participants' records.
**Validates: Requirements 9.5**

### Assessment Properties

**Property 27: Assessment generation trigger**
*For any* completed learning activity, a micro-diagnostic assessment should be generated for the associated skill.
**Validates: Requirements 10.1**

**Property 28: Assessment scoring**
*For any* completed assessment, a performance score should be calculated based on correct answers and question weights.
**Validates: Requirements 10.3**

**Property 29: Confidence update from assessment**
*For any* completed assessment, the student's skill confidence score should be updated using the formula: new_confidence = (current × 0.7) + (assessment_score × 0.3 × difficulty_weight).
**Validates: Requirements 10.4**

### Interview Properties

**Property 30: Interview confidence updates**
*For any* completed mock interview, relevant skill confidence scores should be updated based on performance analysis.
**Validates: Requirements 11.5**

### Confidence Scoring Properties

**Property 31: Confidence score bounds**
*For any* student skill, the confidence score should always be in the range [0, 100].
**Validates: Requirements 12.1**

**Property 32: Confidence initialization**
*For any* skill from completed coursework, initial confidence should be calculated using the semester-based formula with grade adjustments.
**Validates: Requirements 12.2**

**Property 33: Confidence update formula**
*For any* assessment or interview completion, confidence updates should apply the weighted formula correctly.
**Validates: Requirements 12.3**

**Property 34: Confidence decay**
*For any* skill not practiced for N months, confidence should decrease by 2% × N, with a minimum floor of 20.
**Validates: Requirements 12.4**

**Property 35: Confidence category mapping**
*For any* confidence score, it should map to the correct category: [0-40) = beginner, [40-70) = intermediate, [70-90) = advanced, [90-100] = expert.
**Validates: Requirements 12.5**

### Recruiter Matching Properties

**Property 36: Candidate search results**
*For any* recruiter search with job requirements, a ranked list of matching candidates should be returned.
**Validates: Requirements 13.3**

**Property 37: Candidate data completeness**
*For any* candidate in search results, the record should include alignment score, key skills, and confidence levels.
**Validates: Requirements 13.4**

**Property 38: Ranking algorithm application**
*For any* set of candidates, they should be ranked using the weighted formula: (Alignment × 0.50) + (Velocity × 0.20) + (Assessment × 0.15) + (Recency × 0.10) + (Completeness × 0.05).
**Validates: Requirements 14.1**

**Property 39: Alignment score calculation**
*For any* student-role pair, the alignment score should be calculated as (weighted matched skills / total weighted requirements) × 100.
**Validates: Requirements 14.2**

**Property 40: Priority weighting**
*For any* role requirement, critical skills should have weight 3, important skills weight 2, and nice-to-have skills weight 1 in alignment calculations.
**Validates: Requirements 14.3**

**Property 41: Tie-breaking logic**
*For any* two candidates with ranking scores within 0.5 points, they should be ordered by alignment score, then learning velocity, then recency, then assessment performance.
**Validates: Requirements 14.4**

**Property 42: Ranking transparency**
*For any* ranked candidate, the result should include a breakdown of all scoring factors used in ranking.
**Validates: Requirements 14.5**

### Dynamic Update Properties

**Property 43: Immediate graph updates**
*For any* skill completion, the student's knowledge graph should be updated immediately (within 1 second).
**Validates: Requirements 15.1**

**Property 44: Cascading alignment recalculation**
*For any* skill update in a student profile, alignment scores for all target roles should be recalculated.
**Validates: Requirements 15.2**

**Property 45: Threshold notification**
*For any* alignment score improvement that crosses a 10% threshold (e.g., 65% to 75%), a notification should be generated.
**Validates: Requirements 15.3**

**Property 46: Data freshness**
*For any* recruiter viewing a candidate profile, the displayed data should reflect all updates made within the last 5 seconds.
**Validates: Requirements 15.4**

**Property 47: Skill progression history**
*For any* skill in a student profile, a history of confidence score changes should be maintained with timestamps.
**Validates: Requirements 15.5**

### Engagement Monitoring Properties

**Property 48: Engagement metric tracking**
*For any* student activity (login, session, completion), corresponding engagement metrics should be recorded.
**Validates: Requirements 16.1**

**Property 49: Baseline establishment**
*For any* student after 14 days of usage, an engagement baseline should be calculated from their activity patterns.
**Validates: Requirements 16.2**

**Property 50: Deviation detection**
*For any* student with established baseline, if engagement metrics drop by 30%+ over one week, a disengagement flag should be raised.
**Validates: Requirements 16.3**

**Property 51: Velocity monitoring**
*For any* student, learning velocity (skills completed per month) should be tracked and sudden drops detected.
**Validates: Requirements 16.4**

### Burnout Detection Properties

**Property 52: Burnout signal detection**
*For any* student exhibiting prolonged inactivity (7+ days), high incomplete session rate (>50%), or declining assessment scores (20%+ drop), corresponding burnout signals should be detected.
**Validates: Requirements 17.1**

**Property 53: Burnout risk scoring**
*For any* student with detected burnout signals, a risk score should be calculated using the weighted formula: Σ(signal_weight × signal_severity).
**Validates: Requirements 17.2**

**Property 54: Intervention triggering**
*For any* student with burnout risk score >= 0.6 (moderate threshold), supportive interventions should be initiated.
**Validates: Requirements 17.3**

### Psychological Support Properties

**Property 55: Milestone reflection prompts**
*For any* student reaching a significant milestone or experiencing a challenging period, a reflection prompt should be generated.
**Validates: Requirements 18.3**

**Property 56: Opt-out respect**
*For any* student who opts out of rhythm tracking, no tracking data should be collected or analyzed for that feature.
**Validates: Requirements 18.5**

**Property 57: Micro-goal suggestion**
*For any* student showing signs of being overwhelmed (burnout risk >= 0.5), micro-goals achievable within one session should be suggested.
**Validates: Requirements 19.1**

**Property 58: Conversation context persistence**
*For any* student's companion conversations, context should be maintained across sessions (previous topics, concerns, progress).
**Validates: Requirements 19.5**

### Crisis Detection Properties

**Property 59: Crisis keyword detection**
*For any* student message containing crisis keywords (suicide, self-harm, severe distress), the system should immediately detect and flag it.
**Validates: Requirements 20.1**

**Property 60: Crisis response**
*For any* detected crisis indicator, helpline contact information should be displayed immediately and prominently.
**Validates: Requirements 20.2**

**Property 61: Crisis incident logging**
*For any* crisis detection event, an incident log should be created (without conversation details) for safety monitoring.
**Validates: Requirements 20.5**

### Authentication and Authorization Properties

**Property 62: Password validation**
*For any* registration attempt, passwords not meeting requirements (min 8 chars, mixed case, numbers) should be rejected.
**Validates: Requirements 21.1**

**Property 63: Role-based access**
*For any* API endpoint with role restrictions, users without the required role should receive authorization errors.
**Validates: Requirements 21.3**

**Property 64: Account lockout**
*For any* user account with 5 consecutive failed login attempts, the account should be temporarily locked and require password reset.
**Validates: Requirements 21.4**

### Privacy and Security Properties

**Property 65: Profile visibility enforcement**
*For any* student profile set to private, recruiters should not be able to view or access the profile data.
**Validates: Requirements 22.2**

**Property 66: Data deletion compliance**
*For any* account deletion request, all personal data should be removed from the system within 30 days.
**Validates: Requirements 22.3**

### Performance Properties

**Property 67: Response time compliance**
*For any* common operation (login, dashboard load, roadmap view), 95% of requests should complete within 2 seconds.
**Validates: Requirements 23.1**

**Property 68: Processing time limits**
*For any* syllabus document up to 50 pages, extraction should complete within 30 seconds.
**Validates: Requirements 23.3**

### Admin Operations Properties

**Property 69: Role update cascading**
*For any* admin update to job role requirements, alignment scores for all students with that target role should be recalculated.
**Validates: Requirements 24.3**

**Property 70: Audit logging**
*For any* configuration change made by an admin, a log entry should be created with admin identity, timestamp, and change details.
**Validates: Requirements 24.5**

## Error Handling

### Error Categories

**Client Errors (4xx)**:
- 400 Bad Request: Invalid input data, malformed requests
- 401 Unauthorized: Missing or invalid authentication
- 403 Forbidden: Insufficient permissions
- 404 Not Found: Resource doesn't exist
- 409 Conflict: Resource state conflict (e.g., duplicate email)
- 422 Unprocessable Entity: Validation errors
- 429 Too Many Requests: Rate limit exceeded

**Server Errors (5xx)**:
- 500 Internal Server Error: Unexpected server errors
- 502 Bad Gateway: Upstream service failure
- 503 Service Unavailable: Temporary service outage
- 504 Gateway Timeout: Upstream service timeout

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_FILE_FORMAT",
    "message": "The uploaded file must be in PDF or TXT format",
    "details": {
      "field": "syllabus_file",
      "received_format": "docx",
      "allowed_formats": ["pdf", "txt"]
    },
    "timestamp": "2024-01-15T10:30:00Z",
    "request_id": "req_abc123"
  }
}
```

### Graceful Degradation

**External Service Failures**:
- YouTube API unavailable: Serve cached content, show "limited content" message
- Email service down: Queue emails for retry, log for manual follow-up
- Vector DB unavailable: Fall back to cached similarity scores

**Partial Failures**:
- Some skills fail to extract: Process available skills, flag document for review
- Embedding generation fails: Use fallback keyword matching
- Assessment generation fails: Offer manual skill confirmation

### Retry Logic

**Transient Failures**:
- Network timeouts: Retry 3 times with exponential backoff (1s, 2s, 4s)
- Database deadlocks: Retry transaction up to 5 times
- Rate limit errors: Wait and retry after rate limit window

**Idempotency**:
- Use idempotency keys for critical operations (payments, data mutations)
- Duplicate request detection within 5-minute window
- Safe retry for GET requests (no side effects)

## Testing Strategy

### Unit Testing

**Coverage Targets**:
- Overall code coverage: 80% minimum
- Critical paths (authentication, scoring, gap analysis): 95% minimum
- Utility functions and algorithms: 100%

**Test Focus Areas**:
- Individual function correctness
- Edge cases (empty inputs, boundary values, null handling)
- Error conditions and exception handling
- Algorithm implementations (cosine similarity, topological sort, scoring formulas)

**Testing Tools**:
- Python: pytest, unittest
- JavaScript/TypeScript: Jest, Mocha
- Mocking: unittest.mock, Jest mocks
- Coverage: coverage.py, Istanbul

### Property-Based Testing

**Property Test Configuration**:
- Minimum 100 iterations per property test
- Use hypothesis (Python) or fast-check (JavaScript)
- Each test tagged with: **Feature: careergraph-ai, Property {number}: {property_text}**

**Property Test Focus**:
- All 70 correctness properties defined in design
- Input generation strategies for complex types (skills, roles, students)
- Shrinking to find minimal failing examples
- Stateful testing for workflows (roadmap generation, gap analysis)

**Example Property Test**:
```python
from hypothesis import given, strategies as st
import pytest

@given(
    confidence=st.integers(min_value=0, max_value=100),
    assessment_score=st.integers(min_value=0, max_value=100),
    difficulty=st.sampled_from(['beginner', 'intermediate', 'advanced'])
)
def test_confidence_update_bounds(confidence, assessment_score, difficulty):
    """
    Feature: careergraph-ai, Property 33: Confidence update formula
    
    For any confidence score, assessment score, and difficulty level,
    the updated confidence should remain in bounds [0, 100].
    """
    new_confidence = update_confidence_from_assessment(
        confidence, assessment_score, difficulty
    )
    
    assert 0 <= new_confidence <= 100
    
    # Additional property: update should be weighted average
    difficulty_weights = {'beginner': 0.8, 'intermediate': 1.0, 'advanced': 1.2}
    weight = difficulty_weights[difficulty]
    expected = (confidence * 0.7) + (assessment_score * 0.3 * weight)
    expected = max(0, min(100, round(expected)))
    
    assert new_confidence == expected
```

### Integration Testing

**Test Scenarios**:
- End-to-end workflows (syllabus upload → skill extraction → gap analysis → roadmap)
- Service-to-service communication (API gateway → microservices)
- Database operations (CRUD, transactions, constraints)
- External API integration (YouTube API, email service)

**Test Environment**:
- Docker Compose for local integration tests
- Test databases with seed data
- Mock external services (WireMock, nock)
- Isolated test environments per test suite

### End-to-End Testing

**User Journeys**:
- Student onboarding: Register → Upload syllabus → View skills → Set target role → Get roadmap
- Recruiter workflow: Register → Search candidates → View profiles → Contact candidates
- Learning journey: Follow roadmap → Complete activities → Take assessments → Update skills
- Psychological support: Engage with companion → Receive support → Crisis detection

**Testing Tools**:
- Selenium/Playwright for browser automation
- API testing with Postman/Newman
- Performance testing with k6 or Locust
- Accessibility testing with axe-core

### Performance Testing

**Load Testing**:
- Simulate 1000 concurrent users
- Test critical endpoints (login, search, roadmap generation)
- Measure response times, throughput, error rates
- Identify bottlenecks and resource constraints

**Stress Testing**:
- Push system beyond normal capacity
- Identify breaking points
- Test auto-scaling behavior
- Verify graceful degradation

**Benchmarks**:
- API response time: p95 < 2 seconds
- Syllabus processing: < 30 seconds for 50 pages
- Database queries: < 100ms for simple queries, < 500ms for complex
- Embedding similarity: < 50ms for cached, < 200ms for uncached
