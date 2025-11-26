# [Project Name] - Full-Stack Specification

## 1. Project Overview

### Brief Description
[2-3 sentences describing what this full-stack application does]

### Target Outcome
[What will users be able to do with this application?]

### Key Technologies/Concepts
- **Frontend:** [e.g., React, Next.js, Vue]
- **Backend:** [e.g., Next.js API Routes, Express, FastAPI]
- **Styling:** [e.g., Tailwind CSS, styled-components]
- **Storage:** [e.g., File system, in-memory, database]
- **Key Concepts:** [e.g., Component composition, API integration, state management]

---

## 2. User Stories

### Must-Have Features
1. **As a** user, **I want** [frontend action], **so that** [benefit]
2. **As a** user, **I want** [data interaction], **so that** [benefit]
3. **As a** user, **I want** [visual feedback], **so that** [benefit]

### Nice-to-Have Features
1. **As a** user, **I want** [enhancement], **so that** [benefit]

---

## 3. Application Structure

### Pages/Routes
| Route | Component | Description | Access |
|-------|-----------|-------------|--------|
| `/` | Home | [What this page shows] | Public |
| `/[resource]` | [Resource] List | [What this page shows] | Public |
| `/[resource]/[id]` | [Resource] Detail | [What this page shows] | Public |

### Component Hierarchy
```
App
├── Layout
│   ├── Header
│   ├── Navigation
│   └── Footer
├── Page: Home
│   ├── HeroSection
│   └── [Component]
├── Page: [Resource] List
│   ├── [Resource]Card (repeated)
│   └── Pagination
└── Page: [Resource] Detail
    ├── [Resource]Header
    └── [Resource]Content
```

---

## 4. Frontend Specifications

### UI/UX Requirements

#### Layout
- **Header:**
  - Logo/title on the left
  - Navigation menu on the right
  - Sticky at top when scrolling
  - Background: [color/gradient]
  - Height: [specific height]

- **Main Content Area:**
  - Max width: [e.g., 1200px]
  - Centered on page
  - Padding: [specific padding]
  - Background: [color]

- **Footer:**
  - Links to [what?]
  - Copyright text
  - Background: [color]

#### Component 1: [Component Name]

**Purpose:** [What this component does]

**Props:**
```typescript
interface ComponentProps {
    prop1: string;          // Description
    prop2: number;          // Description
    prop3?: boolean;        // Optional - Description
    onAction?: () => void;  // Callback function
}
```

**Visual Design:**
```
┌─────────────────────────┐
│  [Title]          [Icon]│
│  [Subtitle]             │
│  ┌─────────────┐        │
│  │  [Content]  │        │
│  └─────────────┘        │
│  [Button]               │
└─────────────────────────┘
```

**Styling:**
- Border: [specific style]
- Border radius: [value]
- Padding: [value]
- Shadow: [value]
- Hover state: [description]
- Active state: [description]

**States:**
- Loading: Show [spinner/skeleton/message]
- Error: Show [error message with retry button]
- Empty: Show [empty state message]
- Success: Show [content]

**Example:**
```jsx
<ComponentName
    prop1="value"
    prop2={42}
    onAction={() => handleAction()}
/>
```

---

### Component 2: [Component Name]
[Follow same structure as Component 1]

---

### Styling System

**Color Palette:**
```css
Primary: #[hex]
Secondary: #[hex]
Background: #[hex]
Text: #[hex]
Error: #[hex]
Success: #[hex]
```

**Typography:**
```css
Heading 1: [font-family], [size], [weight]
Heading 2: [font-family], [size], [weight]
Body: [font-family], [size], [weight]
Small: [font-family], [size], [weight]
```

**Spacing Scale:**
```
xs: 4px
sm: 8px
md: 16px
lg: 24px
xl: 32px
2xl: 48px
```

**Responsive Breakpoints:**
```
mobile: < 640px
tablet: 640px - 1024px
desktop: > 1024px
```

---

## 5. Backend/API Specifications

### Data Storage

**Storage Type:** [In-memory / File system / Database]

**Data Location:** [e.g., `data/` folder, `storage.json` file]

### API Endpoints (if applicable)

#### Endpoint 1: Get All [Resources]
**Method:** GET
**Path:** `/api/[resources]`
**Response:**
```json
{
    "data": [
        { /* resource object */ }
    ]
}
```

#### Endpoint 2: Get Single [Resource]
**Method:** GET
**Path:** `/api/[resources]/[id]`
**Response:**
```json
{
    "data": { /* resource object */ }
}
```

[Add more endpoints as needed]

---

## 6. Data Models

### Model: [Model Name]
```typescript
interface ModelName {
    id: string;              // UUID, auto-generated
    field1: string;          // Description, constraints
    field2: number;          // Description, constraints
    field3: string[];        // Array of strings
    createdAt: string;       // ISO 8601 timestamp
    updatedAt?: string;      // Optional, ISO 8601
}
```

**Example Data:**
```json
{
    "id": "abc-123",
    "field1": "example value",
    "field2": 42,
    "field3": ["item1", "item2"],
    "createdAt": "2025-01-15T10:30:00Z"
}
```

---

## 7. User Flows

### Flow 1: [Action Name]
1. User lands on [page]
2. User sees [what they see]
3. User clicks [element]
4. System [what happens]
5. User sees [result]

**Success:** [What happens on success]
**Error:** [What happens on error]

---

## 8. Technical Specifications

### Tech Stack
- **Framework:** [Next.js 14+ / React 18+ / Vue 3+]
- **Language:** [TypeScript / JavaScript]
- **Styling:** [Tailwind CSS 3+ / CSS Modules]
- **State Management:** [React hooks / Zustand / Context API]
- **HTTP Client:** [fetch / axios]
- **Dev Tools:** [ESLint, Prettier]

### File Structure
```
project-folder/
├── app/                              # Next.js app directory
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Home page
│   ├── [resource]/
│   │   ├── page.tsx                  # List page
│   │   └── [id]/
│   │       └── page.tsx              # Detail page
│   └── api/
│       └── [resource]/
│           └── route.ts              # API route handlers
├── components/
│   ├── layout/
│   │   ├── Header.tsx
│   │   ├── Navigation.tsx
│   │   └── Footer.tsx
│   └── [resource]/
│       ├── [Resource]Card.tsx
│       └── [Resource]Detail.tsx
├── lib/
│   ├── data.ts                       # Data fetching functions
│   └── utils.ts                      # Helper functions
├── data/                             # Storage for file-based data
│   └── [resource].json
├── public/
│   └── images/
├── styles/
│   └── globals.css
├── package.json
├── tailwind.config.js
├── tsconfig.json
└── README.md
```

### Dependencies
```json
{
    "dependencies": {
        "next": "14.x",
        "react": "18.x",
        "react-dom": "18.x",
        "tailwindcss": "3.x"
    }
}
```

---

## 9. Feature Implementation Details

### Feature 1: [Feature Name]

**Frontend:**
- Component: `[ComponentName].tsx`
- Location: `components/[folder]`
- Props: [list props]
- State: [what state is managed]
- Effects: [what side effects occur]

**Backend:**
- API Route: `app/api/[route]/route.ts`
- Method: [GET/POST/etc.]
- Input: [what it receives]
- Processing: [what it does]
- Output: [what it returns]

**Data Flow:**
1. User interaction in component
2. Component calls API function
3. API route processes request
4. Data is fetched/modified
5. Response sent to component
6. Component updates UI

---

## 10. Non-Functional Requirements

### Performance
- Initial page load: < 2 seconds
- Subsequent navigation: < 500ms
- Image optimization: Use Next.js Image component
- Code splitting: Automatic with Next.js

### Accessibility
- Semantic HTML elements
- Alt text for all images
- Keyboard navigation support
- ARIA labels where needed
- Color contrast ratio >= 4.5:1

### Responsive Design
**Mobile (< 640px):**
- Single column layout
- Hamburger menu for navigation
- Touch-friendly button sizes (min 44x44px)

**Tablet (640px - 1024px):**
- Two column layout where appropriate
- Expanded navigation

**Desktop (> 1024px):**
- Multi-column layouts
- Full navigation visible
- Hover states for interactive elements

---

## 11. Success Criteria

### Visual Verification

#### Desktop View
- [ ] Header displays correctly with logo and navigation
- [ ] Main content is centered and properly spaced
- [ ] Components match design specifications
- [ ] Footer is at bottom of page

#### Mobile View
- [ ] Layout is single column
- [ ] Navigation collapses to menu
- [ ] All text is readable
- [ ] Buttons are touch-friendly

### Functional Verification

#### Test Case 1: [Scenario]
1. Navigate to [URL]
2. Verify [element] is visible
3. Click [element]
4. Verify [result]

#### Test Case 2: [Scenario]
[Follow same structure]

### Example Usage
```bash
# Start development server
npm install
npm run dev

# Open browser to http://localhost:3000
# You should see [description of what you should see]
```

---

## 12. AI Agent Guidance

### Implementation Order

1. **Step 1: Project Setup (5 min)**
   - Create Next.js project: `npx create-next-app@latest [project-name] --typescript --tailwind --app`
   - Answer prompts: TypeScript: Yes, ESLint: Yes, Tailwind: Yes, App Router: Yes
   - Create folder structure as specified

2. **Step 2: Layout & Global Styles (10 min)**
   - File: `app/layout.tsx`
   - Add metadata (title, description)
   - Import global styles
   - File: `styles/globals.css`
   - Add Tailwind directives
   - Add custom CSS variables for colors

3. **Step 3: Components - Layout (15 min)**
   - File: `components/layout/Header.tsx`
     - [Specific implementation details]
   - File: `components/layout/Navigation.tsx`
     - [Specific implementation details]
   - File: `components/layout/Footer.tsx`
     - [Specific implementation details]

4. **Step 4: Data Layer (15 min)**
   - File: `data/[resource].json`
     - Create sample data (5-10 items)
   - File: `lib/data.ts`
     - Function: `getAll[Resources]()`
     - Function: `get[Resource]ById(id)`

5. **Step 5: Pages (20 min)**
   - File: `app/page.tsx` - Home page
   - File: `app/[resource]/page.tsx` - List page
   - File: `app/[resource]/[id]/page.tsx` - Detail page

6. **Step 6: Components - Features (20 min)**
   - [Specific component implementations]

7. **Step 7: Polish & Test (10 min)**
   - Test all pages
   - Test responsiveness
   - Fix any styling issues
   - Write README

### Specific Instructions

#### Next.js App Router Patterns
```typescript
// Server component (default)
export default async function Page() {
    const data = await getData(); // Can fetch directly
    return <div>{/* render */}</div>;
}

// Client component (for interactivity)
'use client';
import { useState } from 'react';
export default function InteractiveComponent() {
    const [state, setState] = useState();
    return <div>{/* interactive UI */}</div>;
}
```

#### Tailwind Styling Pattern
```tsx
<div className="
    container mx-auto max-w-4xl px-4 py-8
    flex flex-col gap-6
    md:grid md:grid-cols-2 md:gap-8
">
    {/* content */}
</div>
```

### Common Pitfalls to Avoid
- ❌ Don't mix Server and Client components incorrectly
- ❌ Don't forget to add `'use client'` for interactive components
- ❌ Don't inline large amounts of CSS - use Tailwind classes
- ❌ Don't forget responsive breakpoints
- ✅ Use Next.js Image component for images
- ✅ Use semantic HTML (header, nav, main, footer)
- ✅ Test on different screen sizes
- ✅ Keep components small and focused

---

## Notes for Implementation

[Any additional context, design decisions, or clarifications that will help]

---

**Deliverable Checklist:**
- [ ] All pages load without errors
- [ ] Layout is responsive (mobile, tablet, desktop)
- [ ] Navigation works on all pages
- [ ] Data displays correctly
- [ ] Styling matches specification
- [ ] README includes setup and usage instructions