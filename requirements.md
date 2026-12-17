# Requirements: AI Growth Technologies MVP

## 1. Goal
Ship one narrow product, a WhatsApp AI assistant for clinics in Hyderabad, and win 5-10 paying customers within 90 days. Use real revenue and feedback as evidence for a future seed raise of ₹50 lakh to ₹1 crore (no funding or returns are guaranteed).

## 2. Target customer
- Primary: small and mid-size clinics and diagnostic centres in Hyderabad
- Alternative niche to test: coaching institutes (admissions enquiries, fee reminders)
- Buyer: the clinic owner or manager

## 3. Problem
- Patients message on WhatsApp outside working hours and get no reply
- Staff spend hours answering the same questions on timings and fees
- Appointments are booked by phone or notebook, so bookings and leads are lost

## 4. Functional requirements
| ID | Requirement | Priority |
|---|---|---|
| F1 | Answer FAQs (timings, fees, location, services) from clinic-provided content | Must |
| F2 | Book appointments: collect name and slot, confirm to the patient | Must |
| F3 | Reply in Telugu, Hindi and English | Must |
| F4 | Capture every enquiry and booking as a lead | Must |
| F5 | Clinic dashboard: enquiries handled, bookings, lead list | Must |
| F6 | Appointment reminders on WhatsApp | Should |
| F7 | RAG over clinic documents with an LLM for open questions | Should |
| F8 | Handover to a human for urgent or unknown questions | Should |
| F9 | Subscription billing (Razorpay) | Later |

## 5. Non-functional requirements
- Responses in under 5 seconds
- Works on mobile browsers (dashboard) and on WhatsApp (assistant)
- Patient data stored securely and shared only with the clinic; follow India’s data protection rules (get legal advice before launch)
- The assistant never gives medical diagnosis. It shares clinic information and books appointments only.
- Low running cost: target under ₹15,000/month at pilot stage

## 6. Tech stack
- Frontend and dashboard: Next.js on Vercel
- Backend: Node.js; database PostgreSQL or MongoDB
- Messaging: WhatsApp Business Cloud API (confirm current pricing with Meta)
- AI: LLM API with RAG over each clinic’s documents
- Payments: Razorpay

## 7. Success metrics
- 20 owner interviews completed
- 3 free pilots running by week 6
- 5-10 paying customers by day 90
- Track: monthly recurring revenue, enquiries handled, bookings per clinic, churn, cost to serve, cost to acquire a customer

## 8. Assumptions (to be tested)
- Prices: Basic ₹999, Professional ₹4,999, Enterprise ₹19,999 per month
- Clinics will pay for time saved and bookings gained
- No customers, revenue or partnerships exist yet; none should be claimed to investors until real

## 9. Out of scope for the MVP
Multi-branch management, custom workflows, international expansion, mobile app
