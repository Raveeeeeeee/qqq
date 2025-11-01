# Facebook Messenger Attendance Bot

## Overview
A Facebook Messenger bot designed for group chat attendance tracking. The bot authenticates using appstate/cookies, automatically tracks group members, handles daily attendance with a check-in system, and allows admins to customize greeting messages.

## Current State
- Successfully imported from GitHub and configured for Replit
- Project initialized with Node.js 20
- Configured for Replit environment with proper .gitignore
- Dependencies installed and workflow configured
- **IMPORTANT**: Bot requires valid `appstate.json` with Facebook session cookies to run
- Bot is currently running and connected to Facebook Messenger

## Features
- **Authentication**: Login using appstate/cookies with session persistence
- **Auto-greeting**: Greets new members added to group chat (admin-customizable)
- **Attendance Tracking**: Daily attendance with automatic member detection and consecutive absence tracking
- **Live Attendance Sync**: Automatically removes users who left the group from attendance lists
- **Live Nickname Updates**: Attendance automatically updates when members change their nicknames
- **Check-in System**: Users say ".present" to mark attendance (✅)
- **Missed Attendance List**: View who missed attendance with consecutive days count
- **Targeted Absence Reset**: Admins can reset specific user's consecutive absences via @mention
- **Manual Attendance Reset**: Admins can manually reset attendance anytime
- **Duplicate Prevention**: Prevents multiple check-ins per day
- **Daily Reset**: Attendance resets automatically at midnight
- **Auto-kick System**: Automatically removes members after 3 consecutive days of absence
- **No Command Cooldown**: Commands can be executed instantly without delays
- **Ban System**: Admins can manually ban members with logging
- **Auto-Reinvite**: Unbanned users are automatically re-added to group with nickname restoration
- **Warning System**: Auto-warning on vulgar words (multi-word support) with admin controls
- **Message Caching System**: Automatically caches all messages and attachments for 1 minute to enable unsent message recovery
- **Unsent Message Recovery**: When users unsend messages, admins receive Y/N prompts (10-second timeout) to reveal cached content
- **Paginated Help**: Help menu displays 5 commands per page with role-based filtering
- **Per-Group-Chat Admin System**: Admin privileges are managed per group chat, not globally
- **Dynamic Admin Management**: Admins can add/remove other admins within their group chat
- **Persistent Storage**: Data persists across bot restarts

## Commands

### For All Users
- `.help [page]` - Show paginated help menu (5 commands per page)
- `.test` - Check if bot is working
- `.present` - Mark yourself as present for today
- `.attendance` - View today's attendance list with improved spacing
- `.attendancelist` - View list of members who missed attendance with consecutive days count
- `.warninglist` - View all user warnings
- `.banned` - View list of banned members with reasons, dates, and Ban IDs
- `.von` - Get Von's website link

### For Admins Only (Per Group Chat)
- `.attendancereset` - Manually reset attendance for the day
- `.resetatt` or `.resetatt @user` - Reset all or specific user's consecutive absence records
- `.attendanceexl @user` - Temporarily exclude user from attendance (records preserved)
- `.attendanceback @user` - Bring excluded user back to attendance (records restored)
- `.setgreeting [message]` or `.greetings [message]` - Set custom greeting for new members
- `.addwarning [word1, word2, ...]` - Add auto-warning keywords (comma-separated)
- `.removeword [word1, word2, ...]` - Remove warning keywords (comma-separated)
- `.warning @user [reason]` - Issue warning to user
- `.unwarning @user` - Remove one warning from user
- `.kick @user [reason]` - Kick user from group
- `.ban @mention [reason]` - Ban and remove a user from the group
- `.unban @mention` or `.unban [Ban ID]` - Unban user and auto-add back to group
- `.addmin @user` - Make user an admin in this group chat
- `.removeadmin @user` - Remove user as admin from this group chat
- `.shutdown` - Shutdown the bot

## Architecture
- **Runtime**: Node.js 20
- **Facebook API**: fca-unofficial library
- **Storage**: JSON files for persistence
  - `appstate.json` - Facebook session data
  - `data/greetings.json` - Custom greetings per group
  - `data/attendance.json` - Daily attendance records with consecutive absence tracking
  - `data/banned.json` - Banned members list with reasons and dates
  - `data/excluded.json` - Temporarily excluded members (hidden from attendance lists)
  - `data/admins.json` - Per-group-chat admin list with persistence
  - `data/warnings.json` - User warning records per group
  - `data/warningKeywords.json` - Auto-warning keywords per group

## Setup for Replit
1. The bot requires a valid `appstate.json` file with Facebook session cookies
2. See `HOW_TO_GET_APPSTATE.md` for instructions on obtaining cookies
3. The `.gitignore` file protects sensitive data from being committed
4. Run with `npm start` or use the Run button

## Recent Changes (Latest Updates)
- 2025-11-01: **MAJOR UPDATE**: Implemented message caching system with 1-minute auto-deletion for unsent message recovery
- 2025-11-01: **MAJOR UPDATE**: Unsent messages now prompt admins with Y/N choice (10-second timeout) to reveal cached content
- 2025-11-01: **MAJOR UPDATE**: Admin system refactored to per-group-chat instead of global (stored in data/admins.json)
- 2025-11-01: Updated `.addmin` and `.removeadmin` to work per-group-chat (any admin can manage admins in their group)
- 2025-11-01: Added `.removeword` command to remove warning keywords (comma-separated, admin-only)
- 2025-11-01: Updated all admin permission checks to use per-group-chat system
- 2025-11-01: Implemented live attendance sync - automatically removes departed members from attendance lists
- 2025-11-01: Added protection for recently re-added users to prevent immediate removal after unban
- 2025-11-01: Updated `.resetatt` to accept @mention for targeted absence reset
- 2025-11-01: Fixed `.help` pagination to correctly calculate pages based on user's role and available commands
- 2025-11-01: Enhanced `.addwarning` to accept comma-separated keywords (e.g., `.addwarning word1, word2, word3`)
- 2025-11-01: Implemented `.addmin` and `.removeadmin` commands (super admin only - UID: 100092567839096)
- 2025-11-01: Added dynamic admin list with persistence via `data/admins.json`
- 2025-11-01: Added unsent message detection with admin notification (Facebook API limitation prevents content retrieval)
- 2025-11-01: Improved `.unban` to automatically re-add users to group with nickname restoration
- 2025-11-01: Added error messages: "walang ganyan bonak" for invalid commands, "no spaces .command" for spaced commands
- 2025-10-31: Added `.von` command that displays hyperlink to https://von.x10.mx
- 2025-10-31: Added `.attendanceexl` and `.attendanceback` commands for temporary exclusion from attendance
- 2025-10-31: Excluded members are hidden from attendance and absence lists while preserving their records
- 2025-10-31: Configured deployment for 24/7 operation (Reserved VM)
- 2025-10-31: Removed "Total missed" from `.attendancelist` output
- 2025-10-31: Added `.resetatt` command for admins to reset consecutive absence records
- 2025-10-31: Updated `.attendancelist` to use 💔 symbols instead of text for consecutive absences
- 2025-10-31: Removed ❌ indicator from `.attendancelist` for cleaner display
- 2025-10-31: Successfully imported project from GitHub to Replit
- 2025-10-31: Created .gitignore to protect sensitive data (appstate.json, data files, node_modules)
- 2025-10-31: Installed all Node.js dependencies (@dongdev/fca-unofficial)
- 2025-10-31: Configured workflow for console output (bot running successfully)
- 2025-10-31: Cleaned up hardcoded warning keywords from source code
- 2025-10-31: Bot successfully authenticated with Facebook (User ID: 61572200383571)

## Previous Development History
- 2025-10-31: Added `.attendancelist` command to view missed attendance with consecutive days count
- 2025-10-31: Added `.attendancereset` command for admins to manually reset attendance
- 2025-10-31: Implemented live nickname updates - attendance now reflects nickname changes in real-time
- 2025-10-31: Attendance now resets consecutive absences when user marks present
- 2025-10-31: Removed command cooldown for instant command execution
- 2025-10-31: Fixed FCA-UNO warning by removing unsupported `logLevel` option
- 2025-10-31: Configured for Replit environment with proper .gitignore
- 2025-10-31: Workflow configured for console output (bot runs successfully)
- 2025-10-31: Added .unban command with unique Ban ID system for easy unbanning
- 2025-10-31: Implemented auto-kick for banned users attempting to rejoin groups
- 2025-10-31: Added unique 6-character Ban IDs to track banned members
- 2025-10-31: Implemented auto-kick system for 3 consecutive days absence with ban logging
- 2025-10-31: Added command cooldown (3 seconds) to prevent spam
- 2025-10-31: Added .ban command for admin-controlled member removal
- 2025-10-31: Added .banned command to view banned members list
- 2025-10-31: Fixed critical bug preventing bot from tracking itself for attendance
- 2025-10-31: Improved attendance display with spacing between member names
- 2025-10-31: Added .greetings alias for .setgreeting command
- 2025-10-31: Fixed message sending to work properly with Facebook API
- 2025-10-31: Added forceLogin option and modern userAgent for better Facebook compatibility
- 2025-10-31: Implemented comprehensive error handling for session expiration (Error 1357004)
- 2025-10-31: Created detailed HOW_TO_GET_APPSTATE.md guide for obtaining fresh cookies
- 2025-10-31: Added periodic appstate refresh (every 60 minutes) and save on shutdown
- 2025-10-31: Project initialization and core bot functionality implemented

## Security Features
- Bot excludes itself from attendance tracking to prevent self-removal
- Admin-only commands (.ban, .setgreeting, .greetings) with permission verification
- Command cooldown prevents spam and abuse
- Detailed logging of all ban actions with reasons and admin names
