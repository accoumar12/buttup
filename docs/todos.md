# Bike Position App - Implementation Checklist

## Phase 0: Project Setup & Decisions

### Infrastructure Decisions
- [ ] Choose cloud storage provider (AWS S3, Google Cloud Storage, Azure Blob)
- [ ] Decide on maximum video file size limit
- [ ] Choose frontend hosting provider (Vercel, Netlify, etc.)
- [ ] Choose backend hosting provider (Railway, Render, AWS, etc.)
- [ ] Register domain name
- [ ] Choose specific OpenAI model (gpt-4o recommended)
- [ ] Set up email sending mechanism (SMTP, SendGrid, Mailgun)

### Design Decisions
- [ ] Finalize color scheme and brand guidelines
- [ ] Design bike logo/mascot
- [ ] Design bike mascot animation frames
- [ ] Decide exact timing for mascot popup (3s, 5s, etc.)
- [ ] Define responsive breakpoints for mobile/tablet/desktop

### Initial Setup
- [ ] Create GitHub repository
- [ ] Set up project structure (frontend and backend directories)
- [ ] Initialize React project with TypeScript
- [ ] Initialize FastAPI project with Python
- [ ] Set up development environment documentation
- [ ] Configure git pre-commit hooks (if applicable)

## Phase 1: Backend Foundation

### Project Structure
- [ ] Create FastAPI project structure
  - [ ] `main.py` - Application entry point
  - [ ] `api/` - API routes directory
  - [ ] `models/` - Pydantic models
  - [ ] `services/` - Business logic
  - [ ] `config.py` - Configuration management
  - [ ] `requirements.txt` or `pyproject.toml` with uv

### Core Backend Setup
- [ ] Set up FastAPI application with CORS
- [ ] Configure environment variables (.env setup)
- [ ] Implement health check endpoint (`GET /health`)
- [ ] Set up logging configuration
- [ ] Add request/response logging middleware
- [ ] Configure file upload size limits
- [ ] Test basic server startup

### Cloud Storage Integration
- [ ] Install cloud storage SDK (boto3 for AWS, google-cloud-storage, etc.)
- [ ] Configure cloud storage credentials
- [ ] Create storage service module
- [ ] Implement upload file to storage function
- [ ] Implement generate signed URL function
- [ ] Test storage operations with sample files

### Video Upload Endpoint
- [ ] Create video upload model (Pydantic)
- [ ] Implement `POST /api/videos/upload` endpoint
- [ ] Add file validation (type, size)
- [ ] Store video in cloud storage
- [ ] Generate unique video ID
- [ ] Return video ID and status to client
- [ ] Add error handling for upload failures
- [ ] Test with various video formats

### Video Metadata Storage
- [ ] Design in-memory data structure for video metadata (dict/class)
- [ ] Store video ID, upload timestamp, status
- [ ] Implement get video metadata function
- [ ] Implement update video metadata function

## Phase 2: OpenAI Vision Integration

### OpenAI Setup
- [ ] Install OpenAI Python SDK
- [ ] Configure OpenAI API key
- [ ] Create OpenAI service module
- [ ] Test basic OpenAI API connection

### Video Frame Extraction
- [ ] Install video processing library (opencv-python or ffmpeg-python)
- [ ] Implement extract frames from video function
- [ ] Extract first frame + 4-5 random frames
- [ ] Convert frames to base64 or temporary URLs
- [ ] Test frame extraction with sample videos

### Video Checks Implementation
- [ ] Design check result data model
- [ ] Write OpenAI prompt for video checks
  - [ ] Check 1: Side view camera angle
  - [ ] Check 2: Bike fully visible
  - [ ] Check 3: Cyclist clearly visible
  - [ ] Check 4: Adequate lighting
  - [ ] Check 5: Body parts identifiable
  - [ ] Check 6: Minimum duration (5s)
- [ ] Implement call to OpenAI Vision API
- [ ] Parse OpenAI response into check results
- [ ] Handle API errors and timeouts
- [ ] Test with various video scenarios (pass/fail cases)

### Preference and Check Endpoints
- [ ] Create preference model (Pydantic)
- [ ] Implement `POST /api/videos/{video_id}/preference` endpoint
- [ ] Validate preference value (full_comfort, balanced, full_performance)
- [ ] Store preference in video metadata
- [ ] Trigger video checks after preference set
- [ ] Implement `GET /api/videos/{video_id}/status` endpoint
- [ ] Return check status and results
- [ ] Test preference setting and status retrieval

### Background Processing
- [ ] Set up background task mechanism (asyncio, Celery, or similar)
- [ ] Move video checks to background processing
- [ ] Update video status during processing
- [ ] Handle processing errors gracefully
- [ ] Test concurrent video processing

## Phase 3: YOLO Segmentation Integration

### YOLO Setup
- [ ] Document YOLO tool requirements and setup
- [ ] Install YOLO dependencies
- [ ] Test YOLO tool with sample video
- [ ] Verify output format (annotated video)

### Segmentation Service
- [ ] Create segmentation service module
- [ ] Implement function to call YOLO tool
- [ ] Configure body parts to track (ankle, knee, hip, elbow, shoulder, wrist)
- [ ] Save segmented video to temporary location
- [ ] Upload segmented video to cloud storage
- [ ] Generate signed URL for segmented video
- [ ] Test segmentation with sample videos

### Blurred Video Generation
- [ ] Install video processing tools (ffmpeg, opencv)
- [ ] Implement blur filter application
- [ ] Process original video with blur effect
- [ ] Save blurred video to temporary location
- [ ] Upload blurred video to cloud storage
- [ ] Generate signed URL for blurred video
- [ ] Test blur generation

### Video Processing Pipeline
- [ ] Integrate segmentation into check pass flow
- [ ] Trigger segmentation after checks pass
- [ ] Trigger blur generation after checks pass
- [ ] Update video metadata with processed video URLs
- [ ] Add processing status tracking (processing, completed, failed)
- [ ] Implement cleanup of temporary files
- [ ] Test complete pipeline end-to-end

## Phase 4: Email Collection

### Email Endpoint
- [ ] Create email submission model (Pydantic)
- [ ] Validate email format
- [ ] Implement `POST /api/emails/submit` endpoint
- [ ] Store email with video ID and timestamp

### Email Sending
- [ ] Configure email service (SMTP, SendGrid, etc.)
- [ ] Create email template for notifications
- [ ] Implement send email function
- [ ] Send email to martin.accou@icloud.com
- [ ] Include user email, video ID, and timestamp in notification
- [ ] Handle email sending errors
- [ ] Test email delivery

## Phase 5: Frontend Foundation

### React Project Setup
- [ ] Initialize React project with TypeScript
- [ ] Set up project structure
  - [ ] `src/pages/` - Page components
  - [ ] `src/components/` - Reusable components
  - [ ] `src/services/` - API client
  - [ ] `src/hooks/` - Custom hooks
  - [ ] `src/types/` - TypeScript types
  - [ ] `src/assets/` - Images, logos, etc.
- [ ] Install React Router for navigation
- [ ] Configure TypeScript strict mode
- [ ] Set up CSS/styling solution (CSS modules, Tailwind, styled-components)

### API Client Setup
- [ ] Install axios or fetch wrapper
- [ ] Create API client service
- [ ] Configure base URL (environment variable)
- [ ] Implement error handling wrapper
- [ ] Create TypeScript types for API responses
- [ ] Implement upload video function
- [ ] Implement set preference function
- [ ] Implement get video status function
- [ ] Implement submit email function

### Routing Setup
- [ ] Set up React Router
- [ ] Create route for home page (`/`)
- [ ] Create route for check page (`/check`)
- [ ] Create route for main page (`/main/:videoId`)
- [ ] Test navigation between routes

### Shared Components
- [ ] Create Logo component
- [ ] Implement logo animation (spinning wheels on hover)
- [ ] Make logo clickable (navigate to home)
- [ ] Create loading spinner component
- [ ] Create error message component
- [ ] Create button component

## Phase 6: Home Page

### Layout and Design
- [ ] Create HomePage component
- [ ] Add logo in top-left corner
- [ ] Create hero section with heading
- [ ] Add "Find your best position in days. Try it for free!" heading
- [ ] Style "Get Started" link at end of text
- [ ] Implement responsive layout
- [ ] Test on mobile, tablet, desktop

### Demo Video Section
- [ ] Create VideoPlayer component (if needed)
- [ ] Add placeholder for demo video
- [ ] Implement video controls
- [ ] Ensure video is responsive
- [ ] Add video (once available)

### Navigation
- [ ] Wire up "Get Started" link to navigate to check page
- [ ] Test navigation flow

## Phase 7: Check Page - Upload UI

### Page Layout
- [ ] Create CheckPage component
- [ ] Add logo in top-left (home button)
- [ ] Create video upload area
- [ ] Style upload dropzone
- [ ] Add drag-and-drop support
- [ ] Add file browse button
- [ ] Display selected file name
- [ ] Implement responsive layout

### File Upload
- [ ] Create useVideoUpload custom hook
- [ ] Implement file validation (frontend)
  - [ ] Check file type (video formats)
  - [ ] Check file size (against limit)
- [ ] Display validation errors
- [ ] Implement upload progress indicator
- [ ] Call API to upload video
- [ ] Store video ID in state
- [ ] Handle upload errors
- [ ] Test with various file types and sizes

## Phase 8: Check Page - Preference and Checks

### Preference Selector
- [ ] Create PreferenceSelector component
- [ ] Add three options (Full Comfort, Balanced, Full Performance)
- [ ] Style as radio buttons or toggle group
- [ ] Show after video upload completes
- [ ] Handle preference selection
- [ ] Call API to set preference
- [ ] Disable selector after submission

### Check Status Display
- [ ] Create CheckStatus component
- [ ] Poll video status endpoint
- [ ] Display "Running checks..." loading state
- [ ] Display real-time check results
  - [ ] Show each check with pass/fail icon
  - [ ] Show check message
- [ ] Stop polling when checks complete

### Results Handling
- [ ] Handle all checks passed
  - [ ] Show success message
  - [ ] Auto-navigate to main page after delay (2-3s)
- [ ] Handle one or more checks failed
  - [ ] Display specific error messages
  - [ ] Keep upload area visible
  - [ ] Allow user to upload new video
  - [ ] Reset state for new upload

### Testing
- [ ] Test with videos that pass all checks
- [ ] Test with videos that fail specific checks
- [ ] Test error handling and recovery

## Phase 9: Main Page - Video Display

### Page Layout
- [ ] Create MainPage component
- [ ] Add logo in top-left (home button)
- [ ] Create split-screen layout
- [ ] Style left and right sections (50/50 split)
- [ ] Make responsive (stack on mobile if needed)

### Fetch Video Data
- [ ] Get video ID from route params
- [ ] Fetch video status on page load
- [ ] Retrieve segmented video URL
- [ ] Retrieve blurred video URL
- [ ] Handle loading state
- [ ] Handle errors (video not found, not processed)

### Video Players
- [ ] Create SynchronizedVideoPlayer component
- [ ] Display segmented video on left
- [ ] Display blurred video on right
- [ ] Implement video controls
  - [ ] Play/pause (synchronized)
  - [ ] Timeline scrubbing (synchronized)
  - [ ] Volume control
- [ ] Ensure videos start at same time
- [ ] Keep videos synchronized during playback
- [ ] Test synchronization accuracy

### Video Labels
- [ ] Add label "Original + Segmentation" to left video
- [ ] Add label "Position Suggestions (Coming Soon)" to right video
- [ ] Style labels clearly

## Phase 10: Main Page - Email Collection

### Mascot Animation
- [ ] Create BikeMascot component
- [ ] Implement slide-in animation from right
- [ ] Trigger animation after delay (based on decided timing)
- [ ] Create mascot graphic/SVG (if not using logo)
- [ ] Test animation smoothness

### Email Popup
- [ ] Add message: "Want to be notified when full version releases?"
- [ ] Create email input field
- [ ] Add submit button
- [ ] Add close/dismiss button
- [ ] Style popup attractively
- [ ] Make responsive

### Email Submission
- [ ] Validate email format (frontend)
- [ ] Call API to submit email with video ID
- [ ] Show confirmation message on success
- [ ] Animate mascot disappearing
- [ ] Handle submission errors
- [ ] Test email submission flow

### Dismissal
- [ ] Handle close button click
- [ ] Animate mascot disappearing
- [ ] Ensure popup doesn't reappear

## Phase 11: Polish and Error Handling

### Error Handling
- [ ] Add global error boundary
- [ ] Handle network errors gracefully
- [ ] Add retry logic for failed requests
- [ ] Show user-friendly error messages
- [ ] Handle API timeout scenarios
- [ ] Test offline behavior

### Loading States
- [ ] Ensure all async operations show loading indicators
- [ ] Add skeleton screens where appropriate
- [ ] Test all loading states

### Validation and UX
- [ ] Add form validation feedback
- [ ] Ensure all buttons have proper disabled states
- [ ] Add tooltips where helpful
- [ ] Ensure keyboard navigation works
- [ ] Test tab order on all pages

### Responsive Design
- [ ] Test all pages on mobile devices
- [ ] Test all pages on tablets
- [ ] Test all pages on desktop
- [ ] Fix any layout issues
- [ ] Ensure touch targets are adequate size (mobile)

### Performance
- [ ] Optimize video loading (lazy loading, preloading)
- [ ] Optimize image assets
- [ ] Check bundle size
- [ ] Implement code splitting if needed
- [ ] Test page load times

## Phase 12: Testing

### Backend Testing
- [ ] Write unit tests for storage service
- [ ] Write unit tests for OpenAI service
- [ ] Write unit tests for segmentation service
- [ ] Write unit tests for email service
- [ ] Write integration tests for API endpoints
- [ ] Test error scenarios
- [ ] Test with various video formats and sizes

### Frontend Testing
- [ ] Write unit tests for API client
- [ ] Write component tests for key components
- [ ] Write integration tests for user flows
- [ ] Test all navigation paths
- [ ] Test form submissions and validations

### End-to-End Testing
- [ ] Test complete happy path flow
- [ ] Test video upload with passing checks
- [ ] Test video upload with failing checks
- [ ] Test email submission
- [ ] Test navigation throughout app
- [ ] Test error recovery

### Manual Testing
- [ ] Test on different browsers (Chrome, Firefox, Safari, Edge)
- [ ] Test on different devices (mobile, tablet, desktop)
- [ ] Test with slow network conditions
- [ ] Test with large video files
- [ ] Verify all animations work smoothly

## Phase 13: Documentation

### Code Documentation
- [ ] Add type hints to all Python functions
- [ ] Document complex algorithms
- [ ] Add TODO comments where needed (with issue numbers)
- [ ] Ensure code follows style guide

### API Documentation
- [ ] Document all API endpoints
- [ ] Add request/response examples
- [ ] Document error codes and messages
- [ ] Consider adding OpenAPI/Swagger docs

### Deployment Documentation
- [ ] Document environment variables needed
- [ ] Document cloud storage setup
- [ ] Document OpenAI API setup
- [ ] Create deployment guide for backend
- [ ] Create deployment guide for frontend
- [ ] Document monitoring setup

### User Documentation
- [ ] Create privacy policy
- [ ] Create terms of service
- [ ] Document video requirements for users
- [ ] Create FAQ if needed

## Phase 14: Deployment Preparation

### Backend Deployment
- [ ] Set up production environment
- [ ] Configure environment variables
- [ ] Set up cloud storage (production bucket)
- [ ] Configure OpenAI API key
- [ ] Set up email service
- [ ] Configure CORS for production domain
- [ ] Set up logging and monitoring
- [ ] Set up error tracking (Sentry, etc.)

### Frontend Deployment
- [ ] Set up production hosting
- [ ] Configure environment variables (API URL)
- [ ] Set up custom domain (if applicable)
- [ ] Configure SSL/HTTPS
- [ ] Set up CDN if needed
- [ ] Configure analytics if needed

### Database/Storage
- [ ] Set up production cloud storage bucket
- [ ] Configure access permissions
- [ ] Set up backup strategy (if applicable)
- [ ] Configure lifecycle policies for storage

### Security
- [ ] Enable HTTPS on all endpoints
- [ ] Configure CORS properly
- [ ] Set up rate limiting
- [ ] Enable security headers
- [ ] Scan for vulnerabilities
- [ ] Review API key security

## Phase 15: Launch

### Pre-Launch Checks
- [ ] Verify all features work in production
- [ ] Test complete user flow in production
- [ ] Check all links and navigation
- [ ] Verify email delivery works
- [ ] Test video upload and processing pipeline
- [ ] Check performance and loading times
- [ ] Verify error handling works

### Launch
- [ ] Deploy backend to production
- [ ] Deploy frontend to production
- [ ] Verify DNS settings
- [ ] Announce launch (if applicable)
- [ ] Monitor for errors and issues

### Post-Launch
- [ ] Monitor server logs
- [ ] Monitor error tracking
- [ ] Monitor video processing success rate
- [ ] Collect user feedback
- [ ] Track success metrics
  - [ ] Videos uploaded
  - [ ] Check pass rate
  - [ ] Emails collected
  - [ ] Average processing time

## Phase 16: Iteration and Improvements

### Monitoring and Analytics
- [ ] Set up application monitoring
- [ ] Track key metrics
- [ ] Monitor API performance
- [ ] Monitor video processing times
- [ ] Review error logs regularly

### Optimization
- [ ] Optimize slow API endpoints
- [ ] Optimize video processing if needed
- [ ] Reduce costs where possible
- [ ] Improve error messages based on feedback

### Bug Fixes
- [ ] Fix any bugs discovered post-launch
- [ ] Address user-reported issues
- [ ] Improve edge case handling

### Future Features Preparation
- [ ] Document ideas for position suggestions (right video)
- [ ] Consider user accounts system
- [ ] Plan for video history feature
- [ ] Consider comparison features

---

## Notes

- Check off items as you complete them
- Add sub-items if you need to break down tasks further
- Update this document as requirements change
- Move completed sections to a "Done" section if desired
- Link to specific issues or PRs where relevant
