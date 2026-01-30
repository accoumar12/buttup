# Bike Position Improvement App - Technical Specification

## 1. Project Overview

### 1.1 Purpose
A web application that helps road cyclists improve their bike positioning by analyzing uploaded videos and providing AI-powered feedback. The app balances performance optimization with comfort based on user preferences.

### 1.2 Target Audience
Road cyclists seeking to improve their positioning for better performance and/or comfort.

### 1.3 First Iteration Scope
- Video upload and automated quality checks
- AI-based body segmentation visualization
- Email collection for future feature release notifications
- Blurred placeholder for future position improvement suggestions

## 2. Architecture

### 2.1 Technology Stack

**Frontend:**
- React
- Hosting: TBD

**Backend:**
- Python with FastAPI
- Hosting: TBD

**AI/ML:**
- Video segmentation: YOLO-based tool (already available)
- Video checks: OpenAI Vision API (VLM)

**Storage:**
- Video storage: Cloud storage (AWS S3, Google Cloud Storage, or similar - TBD)
- Maximum file size: TBD
- Retention: Permanent storage

**Email:**
- Collected emails sent to: martin.accou@icloud.com
- No database required for email storage in first iteration

### 2.2 System Architecture
```
User Browser (React)
    ↓
FastAPI Backend
    ↓
├── OpenAI Vision API (video checks)
├── YOLO Segmentation Tool (body part tracking)
└── Cloud Storage (video persistence)
```

## 3. Application Pages

### 3.1 Home Page

**Purpose:** Landing page to showcase the app and drive conversions

**Layout:**
- Logo in top-left corner (acts as home button throughout app)
- Hero section with heading: "Find your best position in days. Try it for free!"
- "Get Started" link positioned at the end of the heading text
- Demo video showcasing app features below the heading
- Minimal, clean design

**User Flow:**
- User clicks "Get Started" → navigates to Check Page

### 3.2 Check Page

**Purpose:** Video upload and automated quality validation

**Layout:**
- Logo in top-left (home button)
- Video upload interface
- Comfort/Performance preference selector (appears after upload)
- Real-time check results display
- Error messages (if checks fail)

**Video Requirements:**
- Camera angle: Side view
- Duration: Minimum 5 seconds
- Subject: Cyclist in stationary position (on trainer preferred)
- Quality: Sufficient to identify body parts

**User Flow:**

1. User arrives on page
2. User uploads video file
3. System immediately displays comfort/performance preference selector
4. User selects preference:
   - "Full Comfort"
   - "Balanced"
   - "Full Performance"
5. Automated checks begin (using OpenAI Vision API)
6. Check results display in real-time on page
7. Two outcomes:
   - **All checks pass:** Auto-navigate to Main Page after brief delay
   - **One or more checks fail:** Display error messages explaining failures, allow user to upload new video

**Automated Checks (via OpenAI Vision API):**
- Correct camera angle (side view) verified
- Bike fully visible in frame
- Cyclist clearly visible
- Minimum duration met (5+ seconds)
- Proper lighting conditions
- Body parts identifiable for segmentation

**Technical Notes:**
- Checks should complete quickly (target: under 10 seconds)
- User remains on Check Page during processing
- Clear, actionable error messages for failed checks

### 3.3 Main Page

**Purpose:** Display video analysis results and collect emails for future release

**Layout:**
- Logo in top-left (home button)
- Split-screen layout:
  - **Left side:** Original video with AI segmentation overlay
  - **Right side:** Blurred video (placeholder for future suggestions)
- Both videos synchronized
- Animated bike mascot popup for email collection

**Segmented Body Parts:**
The AI overlay on the left video tracks and highlights:
1. Right ankle
2. Right knee
3. Right hip
4. Right elbow
5. Right shoulder
6. Right wrist

**Video Display:**
- Videos play simultaneously
- Standard video controls (play/pause, timeline scrubbing)
- Clear visual distinction between original+segmentation (left) and blurred placeholder (right)

**Email Collection Flow:**

1. User arrives on Main Page
2. Videos are displayed and begin playing
3. After a few seconds (TBD: exact timing), animated bike mascot appears from right side of screen
4. Mascot displays message asking if user wants to be notified when full version releases
5. Email input field presented
6. Two outcomes:
   - **User submits email:**
     - Email sent to martin.accou@icloud.com
     - Confirmation message displays
     - Mascot disappears
   - **User dismisses popup:**
     - Mascot disappears
     - User continues viewing results

**Technical Notes:**
- Email validation required (basic format check)
- No duplicate prevention needed (simple email forwarding)
- Mascot animation should be smooth and non-intrusive

## 4. Data Flow

### 4.1 Video Upload and Processing

```
1. User uploads video → Frontend
2. Frontend → Backend API endpoint
3. Backend stores video in cloud storage
4. Backend calls OpenAI Vision API for checks
5. If checks pass:
   a. Backend triggers YOLO segmentation
   b. Generate segmented video overlay
   c. Create blurred version of video
   d. Return video URLs to frontend
6. If checks fail:
   a. Return error details to frontend
   b. Frontend displays actionable error messages
```

### 4.2 Email Collection

```
1. User submits email → Frontend
2. Frontend → Backend API endpoint
3. Backend sends email to martin.accou@icloud.com with:
   - User's submitted email address
   - Timestamp
   - Associated video ID (for reference)
4. Backend returns success to frontend
5. Frontend displays confirmation message
```

## 5. API Endpoints (Backend)

### 5.1 Video Upload
```
POST /api/videos/upload
Request: multipart/form-data with video file
Response: {
  "video_id": "string",
  "status": "processing"
}
```

### 5.2 Set Preference
```
POST /api/videos/{video_id}/preference
Request: {
  "preference": "full_comfort" | "balanced" | "full_performance"
}
Response: {
  "status": "checks_running"
}
```

### 5.3 Check Status
```
GET /api/videos/{video_id}/status
Response: {
  "status": "checking" | "check_passed" | "check_failed",
  "checks": [
    {
      "name": "camera_angle",
      "passed": true,
      "message": "Side view detected"
    },
    ...
  ],
  "segmented_video_url": "string" (if check_passed),
  "blurred_video_url": "string" (if check_passed)
}
```

### 5.4 Submit Email
```
POST /api/emails/submit
Request: {
  "email": "string",
  "video_id": "string"
}
Response: {
  "status": "success"
}
```

## 6. AI/ML Components

### 6.1 YOLO Segmentation
- Input: Uploaded video file
- Output: Video with overlay tracking 6 body parts (ankle, knee, hip, elbow, shoulder, wrist)
- Processing location: Backend
- Integration: Use existing YOLO-based tool

### 6.2 OpenAI Vision Checks
- Input: First few frames + random sample frames from video
- Output: Pass/fail for each check criterion
- Checks to implement:
  1. Side view camera angle
  2. Bike fully visible
  3. Cyclist clearly visible
  4. Adequate lighting
  5. Body parts identifiable
  6. Minimum duration (5s)
- Prompt engineering required to ensure consistent results

## 7. User Experience Considerations

### 7.1 Performance
- Video upload: Show progress indicator
- Check processing: Target under 10 seconds total
- Segmentation processing: Show loading state, target under 30 seconds
- Page load times: Under 2 seconds

### 7.2 Error Handling
- Failed checks: Clear, specific error messages
- Network errors: Graceful degradation, retry options
- Invalid file formats: Immediate validation on frontend
- File size limits: TBD, but enforce on both frontend and backend

### 7.3 Responsive Design
- Mobile-first approach for home page
- Check page: Mobile-friendly upload
- Main page: May require desktop/tablet for optimal dual-video experience (TBD)

## 8. Design System

### 8.1 Branding
- Logo: Bike icon
- Color scheme: TBD
- Typography: TBD
- Tone: Approachable, professional, performance-oriented

### 8.2 Animation
- Home page: Animated bike wheels when cursor moves over logo
- Main page: Bike mascot slides in from right
- Transitions: Smooth, professional

## 9. Future Considerations (Post-MVP)

### 9.1 Features Not in First Iteration
- Right side of main page: Actual position improvement suggestions (currently blurred)
- User accounts and history
- Multiple video uploads per user
- Comparison between uploads over time
- Export/download capabilities
- Social sharing

### 9.2 Scalability Considerations
- Video processing queue system
- CDN for video delivery
- Database for user management (future)
- Analytics integration

## 10. Development Phases

### Phase 1: Foundation
- Set up React frontend structure
- Set up FastAPI backend structure
- Implement home page
- Set up cloud storage integration

### Phase 2: Video Upload and Checks
- Implement check page UI
- Implement video upload endpoint
- Integrate OpenAI Vision API
- Implement automated checks
- Error handling and validation

### Phase 3: Video Processing
- Integrate YOLO segmentation tool
- Generate segmented video overlays
- Create blurred video versions
- Optimize processing pipeline

### Phase 4: Results Display
- Implement main page layout
- Synchronized dual-video player
- Implement bike mascot animation
- Email collection functionality

### Phase 5: Polish and Deploy
- Responsive design refinements
- Performance optimization
- Testing (unit, integration, E2E)
- Deployment setup
- Monitoring and logging

## 11. Open Questions / TBD

1. **Video Storage:**
   - Which cloud provider? (AWS S3, Google Cloud Storage, Azure Blob)
   - Maximum file size limit?
   - File format restrictions (MP4, MOV, AVI, etc.)?

2. **Hosting:**
   - Frontend hosting provider?
   - Backend hosting provider?
   - Domain name?

3. **Design:**
   - Color scheme and detailed brand guidelines
   - Exact timing for mascot popup (3s? 5s?)
   - Mobile experience for main page dual-video view

4. **Processing:**
   - Exact OpenAI model to use (gpt-4-vision, gpt-4o, etc.)
   - Processing timeout limits
   - Video quality/resolution requirements

5. **Email:**
   - Email sending mechanism (SMTP, SendGrid, etc.)
   - Email template/format for notifications to martin.accou@icloud.com

## 12. Success Metrics (First Iteration)

- Number of videos uploaded
- Number of videos that pass checks (success rate)
- Number of emails collected
- Average processing time
- User drop-off points in funnel

## 13. Security Considerations

- File upload validation (size, type, malicious content)
- Rate limiting on API endpoints
- Input sanitization for email addresses
- Secure storage of videos (access controls)
- HTTPS enforcement
- CORS configuration

## 14. Compliance

- Privacy policy (video storage, email collection)
- Terms of service
- GDPR considerations (if applicable)
- Cookie policy (if using analytics)
