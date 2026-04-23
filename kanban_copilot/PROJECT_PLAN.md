# Kanban Copilot - Project Execution Plan

## Overview
MVP Kanban-style Project Management web app built with Next.js, featuring a single board with drag-drop functionality, calendar integration, and JSON persistence.

## Phase 1: Project Setup & Infrastructure
**Goal:** Bootstrap Next.js project with proper structure, dependencies, and configuration

### Tasks
- [ ] Create Next.js app in `frontend` subdirectory
- [ ] Install dependencies: React, TypeScript, Tailwind CSS, dnd-kit (drag-drop), shadcn/ui (component library)
- [ ] Create project structure:
  - `frontend/src/components/` (Board, Column, Card, Calendar)
  - `frontend/src/types/` (TypeScript interfaces)
  - `frontend/src/hooks/` (custom hooks for state management)
  - `frontend/src/lib/` (utilities, JSON persistence)
  - `frontend/public/` (assets)
- [ ] Setup .gitignore with Node.js defaults
- [ ] Configure Tailwind CSS with custom color scheme
- [ ] Setup Jest and React Testing Library for unit tests

### Success Criteria
- Next.js dev server runs without errors
- All dependencies installed correctly
- Tailwind CSS colors match spec (Yellow: #ecad0a, Blue: #209dd7, Purple: #753991, Navy: #032147, Gray: #888888)
- Project structure is clean and scalable
- Unit test infrastructure ready

---

## Phase 2: Core Board & Column Components
**Goal:** Build the board layout with 5 columns that can be renamed

### Tasks
- [ ] Create `Board` component with state management (useState/Context)
- [ ] Create `Column` component with:
  - Column title display
  - Editable column name (inline edit)
  - Card container area
  - Add card button
- [ ] Create type definitions for Board, Column, Card
- [ ] Implement column rename functionality
- [ ] Create dummy data structure with 5 columns
- [ ] Build responsive layout (Tailwind CSS)
- [ ] Write unit tests for Board and Column components

### Success Criteria
- Board displays 5 columns with correct layout
- Column names are editable and update instantly
- Dummy data loads and displays properly
- All columns render with consistent styling
- Unit tests pass (min 80% coverage for components)
- Responsive design works on desktop/tablet/mobile

---

## Phase 3: Card Management (CRUD)
**Goal:** Implement card creation, reading, updating, and deletion

### Tasks
- [ ] Create `Card` component showing title and details
- [ ] Implement add card functionality per column
- [ ] Implement delete card functionality
- [ ] Create card editing (title/details update)
- [ ] Build modal/form for adding/editing cards
- [ ] Implement card display with truncated details preview
- [ ] Write unit tests for Card component and CRUD operations

### Success Criteria
- Cards can be added to any column
- Cards can be deleted with confirmation
- Cards can be edited (title and details)
- Add/edit form is user-friendly and validates input
- All CRUD operations update state correctly
- No console errors or warnings
- Unit tests pass for all CRUD functions

---

## Phase 4: Drag & Drop Interface
**Goal:** Implement smooth drag-drop between columns

### Tasks
- [ ] Setup dnd-kit library with sensors
- [ ] Implement drag handlers for cards
- [ ] Implement drop handlers for columns
- [ ] Add visual feedback during drag (opacity, shadow)
- [ ] Handle card reordering within columns
- [ ] Handle card movement between columns
- [ ] Add smooth animations using framer-motion or CSS transitions
- [ ] Write integration tests for drag-drop

### Success Criteria
- Cards drag smoothly without lag
- Visual feedback shows drop zones clearly
- Cards properly reorder within columns
- Cards successfully move between columns
- No data loss during drag operations
- Mobile-friendly touch drag support
- Integration tests pass for all drag-drop scenarios

---

## Phase 5: Calendar Feature
**Goal:** Add calendar with date navigation and task management

### Tasks
- [ ] Create `Calendar` component with date picker
- [ ] Implement date selection (today, tomorrow, other dates)
- [ ] Create separate task view for selected date
- [ ] Implement:
  - Today: can add/edit/delete tasks
  - Tomorrow: can add/edit/delete tasks
  - Past/Future dates: view-only mode showing that day's tasks
- [ ] Create Overall Backlog column showing all pending tasks from previous days
- [ ] Display current date indicator
- [ ] Write unit tests for calendar logic

### Success Criteria
- Calendar displays correctly with date picker
- Today and tomorrow allow full CRUD
- Past dates show read-only view
- Backlog displays all overdue tasks correctly
- Date navigation is intuitive
- Calendar state persists during session
- Unit tests cover all calendar scenarios

---

## Phase 6: Data Persistence (JSON)
**Goal:** Implement JSON file persistence for board state

### Tasks
- [ ] Create utility functions for JSON read/write
- [ ] Implement localStorage as primary persistence (fast, easy)
- [ ] Alternative: Create API endpoint for server-side JSON persistence
- [ ] Auto-save on state changes (debounced to avoid excessive writes)
- [ ] Implement load from persisted data on app startup
- [ ] Handle edge cases (corrupted data, missing files)
- [ ] Write unit tests for persistence logic

### Success Criteria
- Data persists across browser refreshes
- No data loss on app restart
- Auto-save works without blocking UI
- Error handling for corrupted/missing data
- Load time is <500ms
- Unit tests pass for all persistence scenarios

---

## Phase 7: Integration Testing
**Goal:** Comprehensive end-to-end testing with Playwright

### Tasks
- [ ] Setup Playwright test environment
- [ ] Write tests for:
  - Board loading with dummy data
  - Column rename functionality
  - Card CRUD operations
  - Drag-drop between columns
  - Calendar date navigation
  - Data persistence
  - Mobile responsiveness
- [ ] Test all user flows end-to-end
- [ ] Performance testing (load time, drag smoothness)
- [ ] Accessibility testing

### Success Criteria
- All Playwright tests pass
- Coverage of all user-facing features
- No broken flows or edge cases
- Performance meets standards (LCP <2.5s, drag FPS >30)
- Accessibility WCAG 2.1 Level A compliance
- Test suite runs in <2 minutes

---

## Phase 8: UI Polish & Refinement
**Goal:** Final visual refinement and user experience optimization

### Tasks
- [ ] Review color scheme implementation
- [ ] Refine spacing and typography
- [ ] Add micro-interactions (hover states, transitions)
- [ ] Optimize fonts and load times
- [ ] Mobile responsiveness polish
- [ ] Dark mode consideration (optional)
- [ ] Performance optimization (code splitting, lazy loading)
- [ ] Update README with setup instructions

### Success Criteria
- UI matches design spec perfectly
- All interactions are smooth and responsive
- Lighthouse score >90 for performance
- Zero accessibility warnings
- README is clear and minimal
- App is production-ready

---

## Success Criteria Summary

### Functional
- [x] Single board with 5 renameable columns
- [x] Card CRUD with title and details
- [x] Drag-drop between columns
- [x] Calendar with date navigation
- [x] Overall backlog column
- [x] JSON persistence
- [x] Dummy data on startup

### Quality
- [x] Unit test coverage >80%
- [x] Integration tests all pass
- [x] No console errors/warnings
- [x] Lighthouse >90
- [x] Mobile responsive
- [x] WCAG 2.1 Level A

### Code Quality
- [x] Clean, simple code (no over-engineering)
- [x] Proper TypeScript types
- [x] Idiomatic React patterns
- [x] Minimal dependencies
- [x] Well-documented

---

## Timeline Estimate
- Phase 1: 2 hours (setup)
- Phase 2: 3 hours (components)
- Phase 3: 2 hours (CRUD)
- Phase 4: 3 hours (drag-drop)
- Phase 5: 2 hours (calendar)
- Phase 6: 1.5 hours (persistence)
- Phase 7: 2 hours (testing)
- Phase 8: 1.5 hours (polish)

**Total: ~17 hours**

---

## Next Steps
1. Confirm plan with user
2. Execute Phase 1 (Setup)
3. Build iteratively through each phase
4. Test continuously throughout
5. Polish and deliver final MVP
