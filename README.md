ONE ABILITY - AI (VOICE PAY)

ACCESSIBLE PAYMENTS THROUGH VOICE

PROJECT OVERVIEW:

OneAbility – AI Voice Pay is an AI-assisted, voice-first mobile payment application designed to make digital financial services more accessible, particularly for blind and visually impaired users.
The application supports English, Tamil, and Tanglish voice commands, allowing users to initiate payment requests, manage contacts, access transaction history, check balances, and navigate application features through natural language interactions.
It combines speech recognition, natural language processing, voice responses, accessible interface design, and payment confirmation workflows to simplify digital transactions.

PROBLEM STATEMENT:

Traditional digital payment applications depend heavily on visual interfaces, manual navigation, and on-screen input. These interactions can create accessibility challenges for blind and low-vision users.
OneAbility addresses this challenge through voice-based navigation, spoken feedback, multilingual interaction, and guided transaction confirmation.

PROJECT OBJECTIVES:

Improve accessibility in digital payment applications.
Enable voice-based financial interactions.
Support blind and visually impaired users.
Reduce dependence on visual navigation.
Provide multilingual voice interaction.
Enable guided payment confirmation and cancellation.
Simplify contact management and transaction tracking.
Promote inclusive digital financial experiences.

TARGET USERS:

Blind and visually impaired individuals.
Elderly users.
Users with limited digital literacy.
Tamil-speaking users.
Individuals who prefer voice-based interaction.

KEY FEATURES:

AI-assisted voice command processing.
English, Tamil, and Tanglish language support.
Speech-to-text and text-to-speech functionality.
Hands-free application navigation.
Voice-based payment requests.
Recipient identification and contact disambiguation.
Transaction confirmation and cancellation.
UPI payment application handoff.
Razorpay test-mode payment integration.
Demo wallet and balance enquiries.
Transaction history with spoken feedback.
Simulated bill payments and mobile recharges.
Guided demo KYC workflow.
Supabase authentication and per-user data storage configuration.
TalkBack and VoiceOver accessibility support.
High-contrast interface and large touch targets.
Haptic feedback for supported interactions.

PROJECT MODULES

MODULE 1 – USER AUTHENTICATION

Email and password authentication using Supabase Auth when configured.
User registration and login.
Individual user data management.
Demo mode for local testing.

MODULE 2 – VOICE RECOGNITION

Capture spoken user commands.
Convert speech into text using Whisper through the Groq API.
Support English, Tamil, and Tanglish.
Handle silence and voice interaction termination.

MODULE 3 – AI VOICE ASSISTANT

Interpret natural language commands using a large language model.
Provide rule-based fallback processing.
Identify transaction amounts, recipients and requested actions.
Deliver spoken responses and clarification questions.

MODULE 4 – VOICE NAVIGATION

Navigate application screens using voice commands.
Open contacts, bills and transaction history.
Provide spoken descriptions of supported screen content.
Support repeat, help and stop-listening commands.

MODULE 5 – CONTACT MANAGEMENT

Manage payment recipient information.
Identify contacts from spoken names.
Handle multiple contacts with similar names.
Request clarification before proceeding with a transaction.

MODULE 6 – PAYMENT PROCESSING

Prepare payment requests using voice commands.
Confirm recipient and transaction amount.
Support payment confirmation and cancellation.
Provide simulated payment processing for demonstration.

MODULE 7 – UPI PAYMENT INTEGRATION

Open supported UPI payment applications using prefilled payment information.
Support Google Pay, PhonePe and Paytm handoff.
Allow users to authorize transactions within their selected payment application.
Keep UPI PIN entry outside VoicePay.

MODULE 8 – RAZORPAY PAYMENT GATEWAY

Support Razorpay checkout in test mode.
Prepare and verify supported gateway payment requests.
Use payment signature verification.
Provide a demo gateway when test credentials are not configured.

MODULE 9 – WALLET & BALANCE MANAGEMENT

Display the demonstration wallet balance.
Provide voice-based balance enquiries.
Update simulated transaction information.
Communicate balance information through spoken responses.

MODULE 10 – TRANSACTION HISTORY

Display recorded transaction details.
Support voice-based history enquiries.
Read transaction information aloud.
Help users review their payment activity.

MODULE 11 – BILL PAYMENT & RECHARGE

Demonstrate electricity bill payment workflows.
Support simulated mobile recharge and DTH payment workflows.
Demonstrate gas booking interactions.
Provide guided confirmation before processing simulated payments.

MODULE 12 – KYC VERIFICATION

Provide a guided voice-based KYC demonstration.
Validate supported identity information formats.
Demonstrate OTP verification workflows.
Clearly distinguish simulated verification from official identity verification.

MODULE 13 – ACCESSIBILITY

Voice-first navigation and interaction.
TalkBack and VoiceOver compatibility.
High-contrast visual interface.
Accessible control labels.
Large touch targets and haptic feedback.
Reduced dependence on visual information.

MODULE 14 – USER DATA MANAGEMENT

Support Supabase authentication and individual user data.
Maintain application state using configured data storage.
Support local JSON-based storage for demonstration.
Provide configuration options for backend deployment.

TECHNOLOGY STACK 

MOBILE APPLICATION 

React Native: Mobile application development.

Expo: Mobile development and testing environment.

TypeScript: Application development and type safety.

Expo Go: Mobile application testing.

Text-to-Speech: Spoken responses and accessibility feedback.

Backend

Node.js: Backend runtime environment.

TypeScript: Server-side application development.

REST API: Communication between the mobile application and backend.

JSON-Based Storage: Local demonstration data persistence.

ARTIFICIAL INTELLIGENCE

Groq API: AI model and speech recognition integration.

Whisper: Speech-to-text conversion.

Large Language Model: Natural language intent understanding.

Rule-Based Parser: Fallback command processing and validation.

Natural Language Processing: Multilingual user command interpretation.

DATABASE & AUTHENTICATION 

Supabase: Backend data services.

Supabase Auth: User authentication.

PostgreSQL: Database services through Supabase.

Supabase Edge Functions: Deployed backend configuration.

PAYMENT INTEGRATION 

Razorpay: Payment gateway integration in test mode.

UPI Deep Linking: Handoff to supported UPI payment applications.

HMAC Signature Verification: Supported payment response verification.

DEVELOPMENT & DEPLOYMENT 

Git & GitHub: Version control and source code management.

Expo EAS Build: Android application build support.

Android Studio: Local Android APK build support.

Docker: Backend containerization.

Render: Supported backend deployment configuration.

Supabase: Alternative deployed backend and authentication services.

SUPPORTED LANGUAGES

English

Tamil

Tanglish (Tamil expressed using English words or characters)

SYSTEM WORKFLOW:

The user speaks a command.
Speech recognition converts the command into text.
The AI assistant identifies the user's intent.
The system extracts relevant transaction details.
The assistant requests clarification if information is incomplete.
The user reviews and confirms the requested action.
The application initiates a demo payment, test gateway checkout, or external UPI handoff.
The application communicates the available result through voice feedback.
Transaction information is recorded according to the supported workflow.

ACCESSIBILITY DESIGN

OneAbility follows an accessibility-focused design approach.
Voice-first interaction.
Dark, high-contrast interface.
Large and accessible touch controls.
Screen reader support.
Spoken screen descriptions.
Spoken transaction feedback.
Haptic feedback.
Reduced visual dependence.
Multilingual communication.
Explicit transaction confirmation.

PURPOSE : College Mini Project 
