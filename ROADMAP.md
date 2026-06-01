# 🛣️ Astra Roadmap - Development Progress

Last Updated: June 1, 2026

## Priority Levels
- 🔴 **Critical** - Core functionality required for usability
- 🟡 **High** - Important features that enhance user experience
- 🟢 **Medium** - Nice-to-have features
- 🔵 **Low** - Polish and optimization

## Feature Status Overview

### ✅ Completed Features
- [x] Authentication with Bluesky/AT Protocol
- [x] Credential storage (secure)
- [x] Timeline display with avatars
- [x] Text post rendering
- [x] Single image display
- [x] Image groups (gallery)
- [x] Embedded link previews
- [x] View replies/threads
- [x] Pinned feeds (sidebar)

### 🔄 In Progress / To Do

## 🔴 Critical Priority

### Timeline Features
- [ ] **Full Screen Image Viewer** `🔴 HIGH`
  - View images in fullscreen mode
  - Navigation between images in a post
  - Zoom/pan controls
  - Status: Not started
  - Complexity: Medium
  - Related Issue: [Open Issue]

- [ ] **Create a Post** `🔴 HIGH`
  - Text composition
  - Image attachment
  - Quote posts
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

- [ ] **Video Support** `🔴 HIGH`
  - Timeline video playback
  - Video preview thumbnails
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

- [ ] **Interaction Features** `🔴 HIGH`
  - Like button and counter
  - Submit like action
  - Repost button and counter
  - Submit repost action
  - Status: Not started
  - Complexity: Medium
  - Related Issue: [Open Issue]

## 🟡 High Priority

- [ ] **Feed Management** `🟡 HIGH`
  - Manage all available feeds
  - Add/remove feeds from sidebar
  - Search feeds
  - Status: Partially done (pinned feeds work)
  - Complexity: Medium
  - Related Issue: [Open Issue]

- [ ] **Searching** `🟡 HIGH`
  - Search posts
  - Search users
  - Search hashtags
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

- [ ] **Notifications** `🟡 HIGH`
  - Push notifications
  - In-app notification center
  - Notification types: likes, reposts, replies, follows
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

## 🟢 Medium Priority

- [ ] **Direct Messages** `🟢 MEDIUM`
  - View conversations
  - Send messages
  - Message notifications
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

- [ ] **Quote Posts** `🟢 MEDIUM`
  - Display quote posts in timeline
  - Create quote posts
  - Navigate to quoted post
  - Status: Not started
  - Complexity: Medium
  - Related Issue: [Open Issue]

- [ ] **Profile Pages** `🟢 MEDIUM`
  - View user profiles
  - Follow/unfollow users
  - View user posts
  - View user likes
  - Status: Not started
  - Complexity: High
  - Related Issue: [Open Issue]

## 🔵 Low Priority

- [ ] **Translations** `🔵 LOW`
  - Multi-language support
  - i18n framework
  - Status: Not started
  - Complexity: Medium

- [ ] **Change Provider** `🔵 LOW`
  - Switch between AT Protocol providers
  - Custom provider configuration
  - Status: Not started
  - Complexity: Low

- [ ] **UI Polish** `🔵 LOW`
  - Dark/Light theme toggle
  - Accessibility improvements
  - Performance optimization
  - Status: Not started
  - Complexity: Medium

## Development Setup

### Prerequisites
```bash
- .NET SDK 8.0
- Blueprint Compiler
- GTK4 development libraries
- libadwaita
```

### Build and Run
```bash
cd Astra
dotnet run --project Astra/Astra.Gtk
```

### Create Feature Branch
```bash
git checkout -b feature/feature-name
```

## Next Steps
1. Start with **Full Screen Image Viewer** (critical, medium complexity)
2. Move to **Like/Repost interactions** (critical, enables engagement)
3. Then tackle **Create a Post** (critical, high complexity)
4. Focus on **Video Support** (critical, high complexity)

---

For detailed issues and discussions, see the [open issues](https://github.com/caetano-m/Astra/issues).
