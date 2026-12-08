---
sidebar_position: 1
title: Changelog
---

# ChangeLog

Welcome to the eLMS ChangeLog! This section documents all the important changes, updates, and improvements made to the eLMS platform.

## Version Compatibility Table

| Product Version | Flutter Version | Kotlin Version | AGP Version | distributionUrl (Gradle) | JDK Version |
|----------------|----------------|---------------|-------------|--------------------------|-------------|
| 2.0.0          | 3.47.9         | 2.3.21        | 9.1.0       | 9.3.1                    | 17          |
| 1.5.0          | 3.47.9         | 2.3.21        | 9.1.0       | 9.3.1                    | 17          |
| 1.4.0          | 3.47.5         | 2.3.21        | 8.11.1      | 9.1.0                    | 17          |
| 1.3.0          | 3.44.8         | 2.3.21        | 8.11.1      | 9.1.0                    | 17          |
| 1.2.0          | 3.44.6         | 2.3.21        | 8.11.1      | 9.1.0                    | 17          |

## Version History

<details open>
<summary>Version 2.0.0 (Updated on 08 Dec 2026)</summary>

- [Improved] Major update: code restructured across all three codebases for a cleaner architecture and easier future add-ons [Panel, App, Web]
- [Added] PayU and Cashfree payment gateway add-on support, with Module Management [Panel]
- [Added] Notification Settings: edit, translate, preview and test push and email per event [Panel]
- [Added] Admin notification bell, list and browser push [Panel]
- [Added] Device login limit, with the option to view and sign out a user's devices [Panel]
- [Added] Charge percentage setting for iOS in-app purchases [Panel]
- [Added] Specialisations in enrollments and tracking, with filters and a detail page [Panel]
- [Added] Tablet support with wide layouts and a side navigation bar [App]
- [Added] Screen reader support, RTL layout and system font size scaling [App]
- [Added] Notifications open the related page when clicked [Web]
- [Added] Quiz timer, assignment upload progress with Cancel, tab swiping and retry for lists that fail to load [App]
- [Improved] Stronger security across sign-in, payments and file storage, with a cleaner logout [Panel, App]
- [Improved] Faster app startup and more reliable wallet top-ups on slow connections [App]
- [Improved] Auto scroll in the home page slider [Web]
- [Fixed] Bug fixes and general improvements [Panel, Web, App]

</details>

<details>
<summary>Version 1.5.0 (Updated on 03 Nov 2026)</summary>

- [Added] Specialisations: bundle courses into an ordered learning path with its own certificate, exclusive resources and an optional discount [Panel, Web, App]
- [Added] Specialisation approvals, reports filter and revenue tracking [Panel]
- [Added] Instructors can create Specialisations and track learners and revenue [Web]
- [Added] Undo and redo in the certificate template builder [Panel, Web]
- [Added] Issued certificates list [Panel, Web]
- [Added] Quiz bulk upload via CSV [Web]
- [Improved] White logo in the dark theme [Web]
- [Fixed] Bug fixes and general improvements [App]

</details>

<details>
<summary>Version 1.4.0 (Updated on 01 Oct 2026)</summary>

- [Added] Amazon S3 cloud storage support [System]
- [Added] Cloudflare R2 cloud storage support [System]
- [Added] Video storage migration with per-video status, retry and resume [Panel]
- [Added] Platform-wide colour theming with a full palette generated from Admin Panel settings [Web, App, Panel]
- [Added] Dark theme with theme switcher [Web, Panel]
- [Added] Manage Preferences for theme, language and video resume [Web, App]
- [Improved] Admin Panel Sidebar UI [Panel]
- [Improved] Added server-side rendering for better SEO [Web]
- [Fixed] Bug fixes and general improvements [Web, App, Panel]

</details>

<details>
<summary>Version 1.3.0 (Updated on 24 Aug 2026)</summary>

- [Added] Custom Certificate Template Builder [Panels]
- [Added] Global Certificate Verification with public links and QR codes [Web]
- [Added] Co-instructors in instructor listings for team-based courses [Web, App]
- [Added] Admin Instructor Profile management [Panel, Web, App]
- [Added] Dynamic primary colour from Admin Panel settings [App]
- [Improved] Course creation and data handling flow [Panels]
- [Improved] Login, Settings, and Web Settings page UI [Panel]
- [Improved] Quiz attempts and results experience [Web, App]
- [Improved] Assignment submission details in course player [Web, App]
- [Improved] Migrated Android codebase from Java to Kotlin [App]
- [Improved] Overall performance and stability [Web, App, Panel]

</details>

<details>
<summary>Version 1.2.0 (Updated on 21 Jul 2026)</summary>

- [Added] Live Classes with external meeting links [Web, App, Panel]
- [Added] Quiz enhancements with images, LaTeX, and multi-answer support [Web, App, Panel]
- [Added] Comment flagging with configurable report reasons and 1-hour edit/delete support [Web, App, Panel]
- [Added] Course Discussion management in the Admin Panel [Panel]
- [Added] Audience-based push notifications [Panel]
- [Added] Optimised language APIs with local caching and update detection [Web, App, Panel]
- [Added] Co-Instructor profiles and course search support [Web, App]
- [Added] Instructor request notification [Panel]
- [Improved] Country-wise phone number validation [App]
- [Improved] Overall performance, stability, and user experience across the platform [Web, App, Panel]

</details>

<details>
<summary>Version 1.1.2 (Updated on 09 Jun 2026)</summary>

- [Added] Explore tab for all courses and instructors [App]
- [Added] Automatic duration detection for uploaded and YouTube videos [Web, App, Panel]
- [Added] Recent Activity page [Panel]
- [Added] SMTP Email Configuration settings page [Panel]
- [Added] Quick access to Cart from course details after adding a course [App]
- [Added] Contact message reply option via SMTP email configuration [Panel]
- [Added] System color updates from Admin Panel settings [Panel, Web]
- [Added] Dynamic weekly average watch hours configuration in Admin Panel settings [Panel]
- [Added] Screen recording prevention for sensitive screens
- [Improved] Moved Store Credit Settings into it's separate page [Panel]
- [Improved] Server-side loading states across web pages for better user experience [Web]
- [Improved] Become Instructor form experience [Web]
- [Improved] User authentication flow [Web, App]
- [Improved] Single Instructor mode [Web, Panel]
- [Improved] Admin Panel dashboard and overall UI consistency [Panel]
- [Improved] Custom Roles management UI [Panel]
- [Improved] Staff creation workflow with password setup during account creation [Panel]
- [Improved] Category reordering experience [Panel]
- [Improved] Course creation and curriculum management UI [Panel]
- [Improved] Promo code management flow [Panel]
- [Improved] System Settings, HLS Management, and Help Desk interfaces [Panel]
- [Improved] Home screen loading animations and shimmer effects [App]
- [Improved] Video player experience and minimized player behavior [App]
- [Improved] Android full-screen experience by hiding the system navigation bar [App]
- [Improved] Consistent date formatting across the platform [Web, App, Panel]
- [Fixed] Default language issue on initial web render [Web]
- [Fixed] RTL layout issues [Panel]
- [Fixed] Missing image placeholder handling for broken or unavailable images [Web, App, Panel]

</details>

<details>
<summary>Version 1.1.1 (Updated on 22 Apr 2026)</summary>

- [Added] Chunk video uploading for large file size support
- [Added] PayPal Payment Gateway
- [Improved] Rearranged admin panel sidebar for better accessibility
- [Improved] Course duration and filtering logic based on weekly active hours
- [Improved] Web login flow and course detail UI/UX
- [Fixed] Issues with document access and bookmarking in app
- [Fixed] Inconsistencies in course details and instructor information across App and Web
- [Fixed] Wishlist sorting and missing course resources in app
- [Fixed] App Video player layout issues after full-screen
- [Fixed] Profile update and password change issues in app

</details>

<details>
<summary>Version 1.1.0 (Updated on 02 Apr 2026)</summary>

- [Added] iOS in-app purchases with non-withdrawable store credits
- [Added] Dual wallet system for credits and earnings
- [Added] Refund holding system with pending clearance tracking
- [Added] Instructor role switching between Individual and Team
- [Added] Course-level access control for team members
- [Added] Refund dispute workflow with instructor feedback
- [Added] Integrated crash analytics to enhance app stability
- [Improved] UI consistency and overall user experience
- [Improved] General performance improvements and optimizations

</details>

<details>
<summary>Version 1.0.2 (Updated on 30 Jan 2026)</summary>

- [Added] Implemented HLS-based video streaming for enhanced video security
- [Added] Country-wise tax calculation system
- [Added] Billing details form in the checkout flow
- [Added] Country selection option during user registration
- [Improved] Updated and improved authentication-related UI

</details>

<details>
<summary>Version 1.0.1 (Updated on 16 Dec 2025)</summary>

- [Added] Refund request system with request tracking
- [Added] User wallet module
- [Added] Enabled course and certificate purchases using wallet balance
- [Added] Wallet withdrawal functionality
- [Fixed] Resolved reported issues and improved system stability
- [Improved] Minor bug fixes and general improvements

</details>
