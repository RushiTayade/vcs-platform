# Virtual Classroom System (VCS) — BRD-Aligned Codebase

> **BRD Reference:** VCS-BRD-2025-012 | Review Date: Dec 2025

---

## What Changed (BRD Gap Resolutions)

This refactor addresses all **Critical** and **High** gaps identified in the BRD
Analysis Report. Changes are cross-referenced to BRD sections throughout the code.

### ✅ Gap #1 — Video SDK (BRD 4.4)
- `classroom/models.py` → `LiveClass` now has `meeting_link` (external SDK URL),
  `recording_url` (S3 + CloudFront), `max_participants`, `whiteboard_version`, `is_recording`
- **Action required:** Sign contract with Agora.io / Daily.co / Zoom SDK and set
  `AGORA_APP_ID` / equivalent in environment variables

### ✅ Gap #2 — File/Media Storage (BRD 4.5)
- `settings.py` → `USE_S3=True` activates `django-storages` S3 backend
- `courses/models.py` → `StudyMaterial.file_url` stores S3 path (never binary)
- `assignments/models.py` → `Submission.file_url` + `Assignment.instructions_url`
- File size limits: PDF/Word/PPT ≤ 50 MB, Videos ≤ 500 MB (enforce in API layer)
- Pre-signed URL expiry: 15 minutes (BRD 5.2) — set via `AWS_QUERYSTRING_EXPIRE`

### ✅ Gap #3 — Acceptance Criteria (BRD 4.1–4.10)
- All model docstrings include the BRD acceptance criteria for their module
- See `exams/models.py`, `assignments/models.py`, `classroom/models.py`

### ✅ Gap #4 — Mobile Strategy
- Settings and architecture are API-first (DRF + JWT)
- Frontend is decoupled — supports React web or React Native mobile
- Set `CORS_ALLOWED_ORIGINS` for the React app domain

### ✅ Gap #5 — Notification Providers (BRD 4.9)
- `settings.py` → `EMAIL_HOST`, `SENDGRID_API_KEY`, `MSG91_AUTH_KEY` env vars
- `communications/models.py` → `Notification`, `Announcement`, `ChatMessage`

### ✅ Gap #6 — Multi-Tenancy (BRD Section 5.4)
- `users/models.py` → `Institution` model (root tenant entity)
- `users.User` → `institution` FK
- `courses.Course` → `institution` FK
- All dashboard queries filter by `request.user.institution`
- **Action required:** Add `institution` FK to all remaining tenant-owned models
  and enforce in every API query (row-level security)

### ✅ Gap #8 — Exam Integrity (BRD 4.8)
- `exams/models.py` → `Exam.enable_tab_switch_detection`, `enable_fullscreen_enforcement`
- `ExamAttempt.tab_switch_count` tracks switches for integrity reporting

### ✅ Gap #9 — DPDP Act Compliance (BRD 5.2)
- `users/models.py` → `User.consent_given_at` — tracks when user gave consent
- `authentication/serializers.py` → `consent` field required at registration
- `authentication/views.py` → `AuditLog` records all auth events with IP address
- `settings.py` → `SECURE_SSL_REDIRECT`, `SECURE_HSTS_*` for production HTTPS

### ✅ Gap #10 — Course Lifecycle (BRD 4.3)
- `courses/models.py` → `Course.status` = draft / active / archived
- `courses.Subject` model for structured syllabus with `is_completed` progress tracking

### ✅ Gap #11 — Session Security (BRD 4.1 / 5.2)
- JWT `ACCESS_TOKEN_LIFETIME` = 8 hours (students), `ROTATE_REFRESH_TOKENS` = True
- `users/models.py` → `User.two_factor_enabled` (optional, admin accounts)
- `users/models.py` → `OTPVerification` model for registration + password reset OTPs

### ✅ Gap #12 — Missing UI Screens (BRD 6.1)
- **Exam Results Screen** → `views.result_list` now uses `ExamAttempt` with published flag
- **Notification Centre** → `views.notification_list` — full list with read/unread state
- **Discussion Forum** → `communications/models.py` → `DiscussionThread` + `DiscussionReply`
- **Parent Portal** → `views.dashboard` handles `parent` role context
- **Forgot Password** → `users/models.py` → `OTPVerification` supports password_reset purpose

### ✅ Parent Role (BRD Section 3)
- `users/models.py` → `User.ROLE_CHOICES` now includes `("parent", "Parent")`
- `users/models.py` → `ParentStudentLink` with verified flag
- `authentication/views.py` → `dashboard`, `student_detail`, `result_list`, `attendance_list`
  all handle the parent role correctly

### ✅ Attendance Threshold (BRD 4.7 / Gap #13)
- `classroom/models.py` → `AttendanceLog.attendance_percentage()` and `is_attendance_credited()`
- Threshold = 70% session duration (configurable via `ATTENDANCE_THRESHOLD_PERCENT`)
- `views.py` → student and student_detail show `attendance_warning` flag

### ✅ Question Bank + Randomisation (BRD 4.8 / Gap #14)
- `exams/models.py` → `QuestionBank` model with `category` tagging
- `Exam.randomise_questions` flag
- `Answer.auto_grade_mcq()` with negative marking support

---

## Environment Variables Required

```env
# Django
DJANGO_SECRET_KEY=<strong-random-key>
DEBUG=False
ALLOWED_HOSTS=yourdomain.com
DB_NAME=VCS
DB_USER=postgres
DB_PASSWORD=<secure-password>
DB_HOST=localhost

# AWS S3 + CloudFront (BRD Gap #2)
USE_S3=True
AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_STORAGE_BUCKET_NAME=vcs-platform-files
AWS_S3_REGION_NAME=ap-south-1
AWS_CLOUDFRONT_DOMAIN=d1234abcd.cloudfront.net

# Email — SendGrid (BRD Gap #5)
SENDGRID_API_KEY=
DEFAULT_FROM_EMAIL=noreply@vcs-platform.com

# SMS — MSG91 (BRD Gap #5)
MSG91_AUTH_KEY=
MSG91_SENDER_ID=VCSAPP

# Redis (BRD 8.1)
REDIS_URL=redis://localhost:6379/0

# Sentry (BRD 8.1)
SENTRY_DSN=

# CORS — React frontend
CORS_ALLOWED_ORIGINS=https://app.vcs-platform.com
```

---

## Architecture Overview

```
┌─────────────────────────────────────────────────┐
│  React.js + TypeScript + Tailwind CSS (Frontend) │
└──────────────────┬──────────────────────────────┘
                   │ HTTPS / WSS
┌──────────────────▼──────────────────────────────┐
│  Django REST Framework (API Layer)               │
│  JWT Auth · RBAC · Throttling                   │
└───┬────────────┬────────────┬────────────────────┘
    │            │            │
┌───▼───┐  ┌────▼────┐  ┌────▼──────┐
│Postgres│  │  Redis  │  │  AWS S3   │
│ (Main) │  │(Cache/  │  │+ CloudFront│
│        │  │Sessions)│  │(Files/CDN)│
└───────┘  └─────────┘  └──────────┘
                              │
                    ┌─────────▼──────────┐
                    │  Firebase RT DB    │
                    │  (Chat/Presence)   │
                    └────────────────────┘
```

---

## Running Migrations

```bash
# After BRD refactor — reset migrations for clean schema
python manage.py makemigrations users courses classroom assignments exams communications
python manage.py migrate
python manage.py createsuperuser
```
