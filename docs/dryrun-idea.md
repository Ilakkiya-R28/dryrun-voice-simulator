\# DryRun – AI-Powered Real-World Conversation Simulator



Practice the pressure. Master the conversation.



Twilio Voice AI Hackathon – Track 2: Voice-First NPC



\## 1. Overall idea



DryRun is an AI-powered telephone conversation simulator that lets people practice difficult, high-pressure real-world conversations before facing them for real.



Users call a phone number and talk to a realistic AI character such as a strict HR manager, visa officer or landlord. No app download, typing or screen is needed. The whole session is a natural phone call.



The AI character listens, responds, interrupts, challenges answers and introduces unexpected situations based on what the caller says. After the call, the user receives personalized feedback by SMS.



\## 2. Problem statement



Many students, job seekers and individuals struggle with important conversations because they lack real-world practice:



\- Fear of speaking during interviews.

\- Difficulty answering unexpected questions.

\- Lack of confidence in salary negotiation.

\- Difficulty handling landlords or bank representatives.

\- Limited access to professional interview coaching.

\- Few chances to practice real-time conversations.



Traditional preparation focuses on memorizing answers rather than handling unpredictable situations. DryRun provides a safe place to practice through AI-powered phone calls.



\## 3. Solution: five stages



1\. Initiate a call: the user calls the DryRun number and picks a scenario.

2\. AI character interaction: the AI becomes the character, with its own personality, style and difficulty.

3\. Adaptive challenges: the AI analyzes answers and adds unexpected questions and objections. Difficulty changes with performance.

4\. Personalized feedback: after the call, an SMS scorecard gives performance, areas to improve and suggested responses.

5\. Improvement and retry: the user can retry weak moments, try other scenarios and track progress.



\## 4. Characters



\- A. Strict HR Manager (first priority): campus placement and job interview practice. Asks technical and HR questions, challenges weak answers, questions salary expectations, tests project explanation.

\- B. Visa Officer (future): questions travel purpose, challenges inconsistent answers, tests clarity.

\- C. Tough Landlord (future): rental negotiation, deposit-return disagreements.



\## 5. Key features



\- Real-time AI characters with distinct personalities.

\- Adaptive difficulty: easier or harder depending on performance.

\- Unexpected twists: unpredictable real-world challenges.

\- Voice behaviour analysis: pauses, speaking speed, interruptions, response clarity.

\- Multilingual (future): English, Tamil, Hindi and code-switching.

\- Personalized SMS coaching: scores, weaknesses, suggestions.

\- Weak-moment replay: retry the weakest question.

\- Progress memory: practice history and improvement.



\## 6. Technology



\- Telephone: Twilio Voice

\- Real-time voice: Twilio ConversationRelay

\- AI engine: LLM with persona prompts

\- SMS feedback: Twilio Messaging API

\- Backend: Python FastAPI

\- Database: SQLite first, PostgreSQL/Supabase later



\## 7. Architecture



Caller (ordinary phone) -> Twilio Voice + ConversationRelay -> DryRun backend (session management) -> Persona Engine, Challenge Engine, Evaluation Engine, Memory Engine -> Post-call SMS scorecard, retry, progress.



\## 8. Target users



\- College students preparing for campus placements.

\- Fresh graduates and job seekers.

\- Students preparing for visa interviews.

\- Senior school students (classes 10-12)

