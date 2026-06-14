Build a full-stack web application called:

"AI-Powered Health Insurance Recommendation Engine"

This application must be designed specifically for deployment on AWS using a cost-optimized, serverless architecture suitable for the AWS Free Tier.

---

# 🎯 GOAL

Create a decision intelligence platform that:
- Recommends best insurance products
- Optimizes coverage vs premium
- Provides explainable recommendations
- Runs with minimal AWS cost (close to zero)

---

# 🏗️ ARCHITECTURE (MANDATORY)

Use ONLY the following AWS services:

Frontend:
- React app hosted on Amazon S3 (static hosting)
- No server-based frontend hosting

Backend:
- AWS Lambda (single function handling all logic)
- API Gateway (single endpoint: POST /recommend)

Data:
- NO external database initially
- Use static JSON dataset inside Lambda
- (Optional: DynamoDB if needed, but avoid unless necessary)

DO NOT USE:
- EC2
- RDS
- Kubernetes / EKS
- ECS
- Load balancers
- NAT Gateway

---

# 👤 USER INPUT PARAMETERS

Collect via frontend form:

1. Basic:
   - Age
   - Gender
   - Location

2. Health:
   - Height, Weight (calculate BMI)
   - Pre-existing diseases

3. Lifestyle:
   - Smoking
   - Alcohol

4. Preferences:
   - Budget (optional)
   - Coverage (optional)

---

# 🧠 BACKEND LOGIC (LAMBDA)

Implement ALL logic inside ONE Lambda function.

---

## 1. Risk Profiling Engine

Classify users:
- Low / Medium / High Risk

Rules:
- High BMI → High risk
- Smoker → Increase risk
- Diseases → Increase risk

---

## 2. Insurance Dataset (STATIC JSON)

Define ~10 sample plans:

Example:
{
  "name": "Mediclaim",
  "premium": 12000,
  "coverage": 1000000,
  "room_rent": "cap",
  "waiting_period": 3,
  "features": {
    "maternity": true,
    "ncb": 50
  },
  "claim_ratio": 92
}

---

## 3. Premium Calculation Engine

Adjust dynamically:

premium = base_premium

if age > 40:
  premium *= 1.2

if smoker:
  premium *= 1.3

if disease:
  premium *= 1.25

---

## ⚖️ 4. SCORING ENGINE

score = 
  0.30 * coverage_score +
  0.30 * price_efficiency +
  0.20 * feature_score +
  0.10 * waiting_score +
  0.10 * insurer_score

Where:

- coverage_score = normalized coverage
- price_efficiency = coverage / premium
- feature_score = weighted features
- waiting_score = inverse of waiting period
- insurer_score = claim_ratio

---

## 🔥 5. OPTIMIZATION LOGIC

Apply Pareto Optimization:
- Remove plans that are worse in BOTH:
  - coverage
  - premium

Only return optimal plans

---

## 🤖 6. EXPLAINABILITY

For each recommendation generate reasoning:

Example:
- "This plan gives 2x coverage at only 20% higher premium"
- "No room rent cap reduces hidden costs"
- "Best suited for your health profile"

---

## 🔄 7. WHAT-IF SIMULATION

Support recalculation if user changes:
- coverage
- smoker status

---

## 🧩 8. BUNDLE RECOMMENDATION (ADVANCED)

Suggest:
- Base plan + Top-up plan

Example:
"₹10L base + ₹20L top-up is cheaper than ₹30L plan"

---

# 🌐 API DESIGN

Single endpoint:

POST /recommend

Input:
{
  user profile
}

Output:
{
  risk_profile: "Medium",
  top_plans: [...],
  explanation: [...],
  alternative_options: [...]
}

---

# 💻 FRONTEND (REACT)

Pages:

1. Multi-step form
2. Result dashboard:
   - Top 3 recommendations
   - Comparison table

UI Features:
- Highlight:
  - Best Value
  - Lowest Premium
  - Recommended
- Show risk profile
- Show explanations

---

# 💰 COST OPTIMIZATION RULES (STRICT)

- Use only ONE Lambda function
- Keep payload small
- Avoid multiple API calls
- Use static data (no DB calls)
- Do not call external APIs unless triggered manually
- Optimize for <1MB response size

---

# 🚀 DEPLOYMENT

- Frontend → S3 static hosting
- Backend → Lambda
- API Gateway → connect to Lambda

---

# 🏆 HACKATHON WINNING FEATURES

Ensure the app clearly demonstrates:
- Personalized recommendation
- Explainable AI
- Optimization logic
- Business value for insurers

---

# 🎯 FINAL EXPECTATION

The application should behave like:

"An AI insurance advisor, not a comparison tool"

It must:
- Personalize results
- Explain choices
- Optimize cost vs coverage
- Run almost free on AWS

---

Deliver:
- Working UI (React)
- Lambda function (Python or Node)
- API Gateway integration
- Ready-to-deploy architecture
