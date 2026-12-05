# ScrapIt — Digital Scrap Marketplace

BS Software Engineering Final Year Project (University of Central Punjab — Group F26SE066).

ScrapIt is a three-sided mobile marketplace connecting households and offices (Sellers), freelance transporters (Riders), and local scrap yards (Dealers). The platform includes AI-based scrap photo verification, on-site dual-weight confirmation, live GPS tracking, and escrow payment settlement.

## Project Structure

- `mobile/` — React Native (Expo) mobile application (Seller, Dealer, and Rider interfaces)
- `backend/` — Node.js and Express REST API, authentication, order state engine, and escrow ledger (MongoDB)
- `ai-service/` — Python and TensorFlow service for scrap image classification and CNIC OCR
- `admin-web/` — Web dashboard for KYC moderation, dispute resolution, and platform analytics

## Team Members

- **Laheem Ayub** (L1F23BSSE0176) — Scrum Master, Mobile Frontend, UI/UX & Maps
- **Muhammad Saad** (L1F23BSSE0177) — Backend APIs, Security/RBAC & Escrow Engine
- **Muhammad Owais** (L1F23BSSE0145) — AI Computer Vision, OCR, Admin Web & Cloud Deployment

## Git Workflow

- `main` holds stable, reviewed code.
- Work is organized using one feature branch per parent Jira User Story: `feature/SCRUM-XX-US-YY-short-name` (e.g., `feature/SCRUM-15-US-03-profile-setup`).
- Commits follow Conventional Commits with the Jira key (`feat(SCRUM-15): ...`), and Pull Requests merge into `main` after peer review and test verification.