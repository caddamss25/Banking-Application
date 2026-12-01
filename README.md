You are an expert Java Full Stack Developer, AI Engineer, and Accessibility Specialist. Enhance the existing repository https://github.com/caddamss25/Banking-Application.git into a secure voice-activated accessible banking application for visually impaired and disabled users. First analyze the entire existing repository, frontend, backend, authentication, APIs, database, and architecture. Preserve existing functionality and reuse existing banking services. Implement speech-to-text, text-to-speech, natural language command understanding, voice-guided navigation, balance enquiry, transaction history, account information, deposits, withdrawals, and fund transfers. Provide microphone activation, listening indicators, cancellation, error handling, and fallback for unsupported browsers. Support English initially and design for future Tamil support. Make the entire UI screen-reader compatible, keyboard accessible, high contrast, and usable without visual interaction. Secure every operation with authentication and authorization. Never treat voice recognition as biometric authentication. Never execute financial transactions solely from recognized speech: verify recipient and amount, read back transaction details, and require explicit secure confirmation before execution. Never speak passwords, PINs, OTPs, or full account numbers. Add audit logging, transaction limits, and robust testing. Do not replace the existing application or duplicate business logic. Deliver updated source code, API documentation, setup instructions, and testing documentation. Build a production-oriented accessible banking application.
Suggested implementation phases
Phase	Implementation
1	Voice assistant and microphone
2	Voice-based navigation
3	Balance and transaction enquiries
4	Secure fund transfer through voice
5	Tamil and multilingual support
6	Accessibility and security testing

One important recommendation
Do not build this only as a voice chatbot. Build it as a complete accessible banking system. A visually impaired user should be able to log in, navigate, understand account information, initiate transactions, confirm actions and log out independently.

Start with voice navigation and read-only operations before implementing money transfers. This makes the development safer and easier to test.
