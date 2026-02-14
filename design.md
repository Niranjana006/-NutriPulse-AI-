# NutriPulse AI - System Design Document

## 1. Project Title
# NutriPulse AI  
### AI-Powered Nutrition Risk Detection & Personalized Intervention Platform (Offline-First)

---

## 2. System Overview
NutriPulse AI is a mobile-first and offline-first platform designed to support frontline health workers in detecting malnutrition risks early and delivering personalized nutrition interventions.

The system combines:
- Mobile data collection
- AI-based malnutrition risk prediction
- Localized nutrition recommendation engine
- Community risk profiling dashboards
- Offline storage and synchronization

The system is designed for real-world deployment in rural and semi-urban India, where internet connectivity is limited and decision-making needs to happen at the field level.

---

## 3. Architecture Overview
NutriPulse AI follows a modular architecture consisting of:

### 3.1 Client Layer (Mobile/PWA)
- Android App or Progressive Web App (PWA)
- Offline-first local database (SQLite/IndexedDB)
- Form-based field workflow UI
- Sync manager for internet recovery

### 3.2 Backend Layer (API Services)
- REST API server (Node.js / Django / Spring Boot)
- Authentication service (OTP + Role-based access)
- Data storage service
- AI prediction service integration
- Reporting and dashboard APIs

### 3.3 AI/ML Layer
- Risk prediction model (classification/regression)
- Explainable AI module
- Nutrition recommendation engine
- Continuous model improvement pipeline (future)

### 3.4 Data Layer
- Cloud database: PostgreSQL/MySQL
- Local database: SQLite (offline mode)
- Object storage: cloud storage for photos/reports

---

## 4. High-Level Architecture Diagram (Text Representation)

### Frontline Worker Flow
Mobile App (Offline)  
→ Local Storage (SQLite)  
→ Sync Engine (when internet available)  
→ Backend API  
→ Database  
→ AI Risk Model  
→ Nutrition Recommendation Engine  
→ Response back to Mobile App  
→ Dashboard + Alerts + Reports

---

## 5. Key Modules

## 5.1 Authentication Module
### Features
- Phone number login with OTP
- Role-based access (Worker/Admin)
- Offline access for last logged-in user session

### Outputs
- JWT token/session token
- User role assignment

---

## 5.2 Household Management Module
### Features
- Household registration
- Member listing
- Socioeconomic details
- Household risk aggregation

### Data Stored
- Household ID
- Address/village/ward
- Income category
- Food availability indicators
- Water/sanitation status

---

## 5.3 Individual Health Profile Module
### Features
- Member demographic details
- Measurement history
- Symptoms history
- Growth chart tracking (child-focused)

### Inputs
- Age, gender
- Height, weight
- MUAC
- Hemoglobin (optional)
- Pregnancy status (if applicable)

### Outputs
- Individual health timeline
- Risk score history

---

## 5.4 Field Visit Workflow Module
A guided workflow that minimizes manual work.

### Workflow Steps
1. Select household
2. Select individual
3. Enter measurements
4. Fill symptoms checklist
5. Upload optional photo
6. AI prediction generation
7. Intervention recommendation
8. Schedule follow-up
9. Mark visit complete
10. Save locally and sync later

---

## 5.5 AI Risk Prediction Module
### Purpose
Predict malnutrition vulnerability early, even before severe symptoms appear.

### Model Outputs
- Risk Score (0–100)
- Risk Level Category:
  - Low
  - Moderate
  - High
  - Critical

### Explainability Output
- Top contributing risk factors:
  - low BMI
  - low MUAC
  - low diet diversity
  - anemia symptoms
  - low household income
  - frequent illness history

### Possible ML Models
- Logistic Regression (baseline)
- Random Forest / XGBoost
- Neural Network (future upgrade)

---

## 5.6 Nutrition Recommendation Engine
### Purpose
Generate personalized nutrition plans that are:
- Affordable
- Locally sourced
- Culturally acceptable
- Seasonal (future enhancement)

### Recommendation Output Format
- Meal plan (Breakfast/Lunch/Dinner/Snacks)
- Alternative foods
- Estimated cost per day/week
- Protein, iron, vitamin-rich food highlights

### Example Recommendation Categories
- Child growth improvement plan
- Pregnancy nutrition plan
- Anemia-focused diet plan
- Lactating mother nutrition plan

---

## 5.7 Community Risk Profiling Module
### Purpose
Aggregate risk insights for community-level planning.

### Outputs
- Village/ward risk score
- High-risk household clusters
- Heatmap visualization
- Ranking of critical zones

### Benefits
- Helps admin allocate supplements/resources
- Supports targeted awareness campaigns

---

## 5.8 Alerts & Notification Module
### Alerts Types
- Critical malnutrition detected (SAM risk)
- Missed follow-up visits
- High-risk pregnancy alerts
- Anomaly detection (rapid weight drop)

### Delivery Methods
- In-app notifications
- SMS/USSD (future scope)

---

## 5.9 Reporting & Analytics Module
### Admin Dashboard Metrics
- Weekly/monthly malnutrition trends
- SAM/MAM case counts
- Household coverage rate
- Intervention completion rate
- Referral counts
- Improvement trend after interventions

### Reporting Output
- Dashboard charts
- Exportable PDF/Excel report (optional)

---

## 6. Offline-First Design Strategy
NutriPulse AI is designed for rural deployment where internet is unreliable.

### Offline Strategy
- Local DB stores:
  - households
  - individuals
  - measurements
  - visit logs
  - recommendations
- Sync engine queues pending records.
- On connectivity, data is pushed to backend.

### Sync Conflict Handling
- Last-write-wins strategy (hackathon implementation)
- Admin review for conflicting edits (future enhancement)

### Sync Status UI
- Synced / Pending / Failed
- Last sync timestamp
- Manual retry option

---

## 7. Data Flow Design

### 7.1 Data Collection Flow
Frontline Worker enters data  
→ Stored in SQLite locally  
→ AI model runs locally or via backend  
→ Risk score generated  
→ Recommendation engine generates plan  
→ Stored locally + displayed in UI

### 7.2 Sync Flow
Offline data queue  
→ Internet detected  
→ Sync manager uploads changes  
→ Backend validates + stores  
→ Backend returns updated dashboard metrics

---

## 8. Database Design (Logical Schema)

### 8.1 Tables / Entities
#### Users
- user_id (PK)
- name
- phone
- role (worker/admin)
- assigned_area

#### Households
- household_id (PK)
- village
- address
- income_category
- water_source
- sanitation_status

#### Members
- member_id (PK)
- household_id (FK)
- name
- age
- gender
- pregnancy_status

#### HealthRecords
- record_id (PK)
- member_id (FK)
- date
- height
- weight
- muac
- hemoglobin
- symptoms

#### RiskScores
- score_id (PK)
- member_id (FK)
- risk_score
- risk_level
- explainability_factors

#### Recommendations
- rec_id (PK)
- member_id (FK)
- diet_plan
- local_alternatives
- cost_estimate

#### Visits
- visit_id (PK)
- household_id (FK)
- worker_id (FK)
- date
- status (pending/completed)
- notes

#### Referrals
- referral_id (PK)
- member_id (FK)
- referred_to
- reason
- status

---

## 9. API Design (High-Level Endpoints)

### Authentication
- POST /auth/send-otp
- POST /auth/verify-otp

### Household
- POST /households
- GET /households
- GET /households/{id}

### Member
- POST /members
- GET /members/{id}

### Health Data
- POST /health-records
- GET /health-records/{member_id}

### AI Risk Scoring
- POST /predict-risk

### Recommendations
- POST /recommendations
- GET /recommendations/{member_id}

### Visits & Follow-ups
- POST /visits
- GET /visits
- PATCH /visits/{id}

### Reports (Admin)
- GET /reports/community-risk
- GET /reports/trends
- GET /reports/export

---

## 10. AI Model Workflow (Hackathon-Level)

### Step 1: Input Data
- Age
- Gender
- Weight
- Height
- MUAC
- Symptoms
- Household income category
- Past health history

### Step 2: Feature Engineering
- BMI calculation
- Growth deviation score
- Symptom severity score
- Diet diversity score

### Step 3: Prediction
Model outputs:
- Risk score (0–100)
- Risk category

### Step 4: Explainability
Generate top factors contributing to risk.

### Step 5: Recommendation Generation
Rule-based + ML hybrid approach:
- If anemia symptoms → iron-rich foods
- If low BMI → calorie dense foods
- If pregnancy → folic acid, calcium suggestions

---

## 11. UI / UX Screen Design (Summary)

### Worker App Screens
- Login (OTP)
- Dashboard
- Household list (search + filters)
- Household profile
- Individual profile
- Field visit workflow
- AI recommendation view
- Alerts
- Offline sync manager

### Admin Dashboard Screens
- Community heatmap risk view
- High-risk household ranking
- Trends and analytics
- Intervention success reports
- Export report section

---

## 12. Security & Privacy Design
### Security Features
- HTTPS secured API
- JWT token-based authentication
- Role-based access control
- Limited data exposure for frontline workers

### Privacy Practices
- Sensitive data encryption in storage (future scope)
- Minimal data collection principle
- Audit logs for admin actions (future enhancement)

---

## 13. Deployment Plan (Hackathon + Real-World Ready)

### Development Deployment
- Backend hosted on cloud (AWS/GCP/Azure/Render)
- Database on managed PostgreSQL
- Mobile app as PWA or Android APK

### Future Government Deployment
- District-wise deployment
- Integration with national health systems
- Multi-language support rollout

---

## 14. Monitoring & Evaluation
### Monitoring Metrics
- Daily active frontline workers
- Visit completion rate
- Follow-up adherence rate
- Improvement in weight/MUAC over time
- Risk category movement (High → Moderate → Low)

### Impact Evaluation
- Compare malnutrition cases before and after intervention
- Track success rate of personalized diet plans
- Identify villages with fastest improvement

---

## 15. Future Enhancements
- Integration with POSHAN tracker and ABHA ID
- Multi-language voice assistant for workers
- SMS nutrition plan delivery for households
- Advanced AI forecasting for community risk outbreaks
- IoT device integration for smart measurement tools
- Predictive resource planning for government supply chains
- Federated learning for privacy-preserving model training

---

## 16. Conclusion
NutriPulse AI provides an end-to-end solution for proactive malnutrition prevention by combining AI-based early risk prediction, localized nutrition recommendation, frontline decision intelligence, and offline-first reliability. The system is scalable, practical, and impactful for last-mile communities and supports India’s national nutrition mission goals effectively.
