Since this Technical Approach slide is for **WISER (your SIH26094 distress-prediction project)**, here's how I'd fill in both bullets based on what we've actually built into the prototype:

## Technologies to be used

**Frontend**
- React Native (or Flutter) for a single cross-platform Android/iOS app — the current HTML prototype maps directly to React Native components (screens, tab bar, modals)
- Chart/SVG rendering for the wellbeing meter and activity trackers

**Backend**
- Node.js + Express (or Python FastAPI) REST API to serve the app, handle auth, and route chat requests
- WebSocket/Socket.io for the live counsellor-chat feature

**AI/ML Layer**
- Python (scikit-learn / XGBoost) for the **distress risk-prediction model** — trained on check-in responses, activity-log patterns (sleep, exercise, meditation), and engagement signals to output the Normal/Moderate/High/Extreme tier
- NLP layer (transformer-based sentiment/risk classifier, e.g. fine-tuned BERT or an LLM API) to flag risk language inside the CBT-grounded AI companion chat
- Claude/OpenAI API (or a fine-tuned open-source LLM for offline/low-cost deployment) powering the CBT-based conversational support

**Database & Infra**
- PostgreSQL for structured user, check-in, and activity data; Firebase Firestore as a lighter-weight alternative for rapid prototyping
- Firebase Auth / OAuth2 for sign-in (with a guest mode for anonymous use — important for a stigma-sensitive app)
- AWS/GCP with Docker containers for deployment; Firebase Cloud Messaging for push notifications (non-intrusive, one-time nudges)

**Hardware**
- Standard smartphone — no special hardware required
- Optional future integration: wearable sensors (sleep tracker, heart-rate) to enrich the risk model with passive physiological data.
