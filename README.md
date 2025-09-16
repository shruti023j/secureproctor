# secureproctor
This project is a video proctoring system designed for online interviews. It ensures fairness by monitoring the candidate in real time and detecting any suspicious behavior or unauthorized items. The system leverages computer vision and deep learning to analyze focus, face presence, and object detection during interviews.
Video Proctoring System Design Guidelines
Design Approach Documentation
Selected Approach: Design System Approach (Material Design) Justification: This is a utility-focused application where functionality, reliability, and professional credibility are paramount. The system needs to convey trust and technical competence to enterprise users while maintaining clarity during high-stakes interview scenarios.

Core Design Elements
A. Color Palette
Primary Colors:

Light Mode: 219 69% 34% (professional blue)
Dark Mode: 219 69% 45% (lighter blue for contrast)
Background Colors:

Light Mode: 0 0% 98% (near white)
Dark Mode: 220 13% 9% (deep charcoal)
Status Colors:

Success: 142 76% 36% (green for normal detection)
Warning: 38 92% 50% (amber for minor violations)
Error: 0 84% 60% (red for critical alerts)
B. Typography
Font Family: Inter (Google Fonts)

Primary: Inter 400, 500, 600
Monospace: 'Courier New' for timestamps and technical data
Hierarchy:

Headers: 600 weight, sizes 24px, 20px, 18px
Body: 400 weight, 14-16px
Technical data: 500 weight, 13px
C. Layout System
Spacing Units: Tailwind units of 2, 4, 6, and 8 (8px, 16px, 24px, 32px)

Component padding: p-4, p-6
Section margins: m-6, m-8
Element spacing: gap-4, space-y-4
D. Component Library
Core Interface Components:

Video Feed Container

Clean border with subtle shadow
Overlay indicators for detection status
Corner timestamp display
Recording indicator (red dot)
Detection Panel

Real-time status cards with color-coded backgrounds
Icon + text format for quick scanning
Collapsible detailed logs
Timestamp-based event list
Control Bar

Start/Stop recording controls
Settings access
Export report button
Connection status indicator
Alert System

Toast notifications for real-time events
Non-intrusive positioning (top-right)
Auto-dismiss after 5 seconds
Sound toggle option
Reporting Dashboard

Summary cards with key metrics
Timeline visualization of events
Integrity score display (large, prominent)
Export options (PDF/CSV)
Navigation:

Simple top navigation bar
Active interview mode with minimal distractions
Settings accessible via gear icon
Clear visual hierarchy for different modes
Forms:

Candidate information input
Interview session setup
Clean, Material Design-style inputs
Validation feedback with appropriate colors
Data Displays:

Event log table with sortable columns
Real-time status indicators
Progress bars for session duration
Metric cards for quick insights
E. Interaction Patterns
Professional Credibility:

Subtle hover states on interactive elements
Loading states for all async operations
Clear feedback for user actions
Consistent iconography throughout
Trust Indicators:

SSL/security badges
Clear data handling notifications
Professional terminology
Stable, predictable interface behavior
Accessibility:

High contrast ratios for all text
Keyboard navigation support
Screen reader compatible
Dark mode implementation across all components
Key Design Principles
Clarity Over Style: Information hierarchy prioritizes critical detection data
Professional Aesthetics: Clean, corporate-friendly visual language
Real-time Feedback: Immediate visual responses to detection events
Minimal Cognitive Load: Streamlined interface during active monitoring
Trust & Reliability: Visual cues that reinforce system accuracy and professionalism
Layout Strategy
Two-column layout: Main video feed (70%) + detection panel (30%)
Dashboard view: Grid-based reporting interface
Mobile responsive: Stack components vertically on smaller screens
Fixed header: Always-visible controls and status
This design approach ensures the proctoring system appears as a professional, enterprise-grade solution while maintaining the usability required for real-time monitoring scenarios.<img width="1853" height="855" alt="Screenshot 2025-09-16 162903" src="https://github.com/user-attachments/assets/f8bffdb4-df00-4af2-a214-0b149379d5c4" />
<img width="1910" height="880" alt="Screenshot 2025-09-16 162936" src="https://github.com/user-attachments/assets/83096d33-5f<img width="1894" height="865" alt="Screenshot 2025-09-16 162956" src="https://github.com/user-attachments/assets/e565293c-b109-4a97-a9d9-f1e7193e27e3" />
44-43a8-8c07-64368dfafa22" />
<img width="1903" height="900" alt="Screenshot 2025-09-16 163021" src="https://github.com/user-attachments/assets/648cf5d1-170a-40ee-a11b-5eeb688a7d76" />
<img width="1639" height="681" alt="Screenshot 2025-09-16 163050" src="https://github.com/user-attachments/assets/306228f4-27c6-4198-8b66-2f6367439ae8" />
<img width="1869" height="888" alt="Screenshot 2025-09-16 163631" src="https://github.com/user-attachments/assets/983cf143-896b-4ddd-a908-530b4b68c5ed" />
