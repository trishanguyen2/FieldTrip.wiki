This page outlines features that are currently under development, considered for future implementation, or were blocked due to technical constraints. These reflect both sponsor requests and internal team ideas to expand or improve the Field Trip application.

---

## Blocked: Click and Drag Hotspot Placement
**Status:** Blocked  
**Reason:**  
While the click-and-drag animation and UX functionality were successfully implemented, technical limitations within the `PhotosphereViewer` library prevent retrieving pitch/yaw coordinates outside of a direct click event inside the viewer element. Additionally, the viewer itself cannot be programmatically updated with external click-and-drag actions.

**Impact:**  
There is currently no viable way to hook up a custom click-and-drag system to interact with the internal coordinate system of the 3D viewer without rewriting the library itself.

The latest version of this feature can be viewed on this branch: https://github.com/trishanguyen2/FieldTrip/tree/Dan-Hotspot-Branch

---

## Upcoming / Wishlist Features

### Gamification and Achievement System
- Create unlockable rewards for actions like visiting every scene, viewing all hotspots in a photosphere, scoring 100% on all quizzes, and completing a quiz under a time limit. 
- Leaderboard that shows rank of students by overall score. 
- Experience points for actions like viewing content and completing quizzes
- Session recap shown after completing a VFE (Including scenes visited, score summary, missed hotspots) 

### Custom Themes
Support different themes for different education levels. 

### Multi-User Collaboration
Allow multiple users to edit the same VFE simultaneously and interact with each other in a shared environment. 
### Quiz Hotspot
Support an internal scoring system for quiz hotspots, saving user answers to evaluate performance.

### Hotspot Sidebar Enhancements
Support filtering by content type (e.g., show only videos)

### Multi-Hotspot Creation Mode
Batch create multiple hotspots at once within a single photosphere with simplified setup options.

### Default Scene
Support a way for creators to set a photosphere as the default. This will help guide the learning experience and ensures consistency across classroom use. 

## Known Issues

### Back Button Navigation Bug
When a user navigates to a new page (i.e. Demo or Create VFE), the application loads the environment at /viewer/:vfeID/:photosphereID or /editor/:vfeID/:photosphereID. If the user clicks the browser back button before the page fully loads, they become trapped in the VFE route and are unable to return to the landing page. 

This is caused by the race condition between the initial route load and the automatic redirect to the default photosphere and impacts users who try to navigate back too quickly. 

To address this issue, a loading guard should be added to App.tsx to block rendering until the VFE is ready and some type of block to prevent navigation during loading. 

