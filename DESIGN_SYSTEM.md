# SmartSplit - No-Code Design System

## Visual Design Overview

### Color Palette
- **Primary Blue**: #3B82F6 (Modern, trustworthy)
- **Secondary Green**: #10B981 (Success, money)
- **Accent Purple**: #8B5CF6 (Premium, innovation)
- **Warning Orange**: #F59E0B (Alerts, pending)
- **Error Red**: #EF4444 (Errors, overdue)
- **Neutral Gray**: #6B7280 (Text, subtle)
- **Background**: #F9FAFB (Clean, minimal)

### Typography
- **Headings**: Inter Bold (32px, 24px, 20px, 18px)
- **Body**: Inter Regular (16px, 14px)
- **Captions**: Inter Medium (12px)
- **Code**: JetBrains Mono (14px)

### Spacing System
- **Base Unit**: 4px
- **Small**: 8px, 12px, 16px
- **Medium**: 20px, 24px, 32px
- **Large**: 40px, 48px, 64px
- **Extra Large**: 80px, 96px, 128px

## Page Redesigns

### 1. Home Page - Hero Section
```
┌─────────────────────────────────────────────────────────┐
│  [Logo] SmartSplit                    [Login] [Sign Up]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│           Split Expenses Smartly                        │
│                                                         │
│    Never lose track of who owes what. SmartSplit       │
│    makes it easy to manage group expenses, send        │
│    reminders, and settle up with friends and family.    │
│                                                         │
│    [Get Started] [Create Group]                         │
│                                                         │
│    [Illustration: People splitting bills]              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 2. Dashboard - Overview
```
┌─────────────────────────────────────────────────────────┐
│  [Logo] SmartSplit                    [Profile] [Logout]  │
├─────────────────────────────────────────────────────────┤
│  Dashboard                                              │
│                                                         │
│  [Total Owed: $65.50] [Owed to You: $15.00]            │
│  [Active Groups: 3] [Pending: 2]                      │
│                                                         │
│  Quick Actions:                                         │
│  [Create Group] [Make Payment] [Send Reminders]       │
│                                                         │
│  Recent Activity:                                        │
│  • Dinner at Restaurant - $120 - Friends - Pending    │
│  • Movie tickets - $45 - Family - Settled              │
│  • Grocery shopping - $85 - Roommates - Pending         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 3. Groups Page - Management
```
┌─────────────────────────────────────────────────────────┐
│  Groups                                    [Create +]   │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [Friends Group] [Family Group] [Roommates Group]      │
│                                                         │
│  Friends Group:                                         │
│  👥 4 members | 💰 $450.25 total | 📅 2 hours ago      │
│  Your share: $112.50                                    │
│  [View Details] [Settings]                              │
│                                                         │
│  Family Group:                                          │
│  👥 3 members | 💰 $320.50 total | 📅 1 day ago        │
│  Your share: $106.67                                    │
│  [View Details] [Settings]                              │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 4. Expenses Page - Tracking
```
┌─────────────────────────────────────────────────────────┐
│  Expenses                                 [Add Expense]  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Filters: [All Groups ▼] [This Month ▼] [All Categories ▼] │
│                                                         │
│  Recent Expenses:                                       │
│  🍽️  Dinner at Restaurant    $120.00    Friends        │
│      Paid by: John Doe | Split: 4 ways | 2 hours ago   │
│      [View] [Edit] [Settle]                             │
│                                                         │
│  🎬  Movie tickets           $45.00     Family          │
│      Paid by: Jane Smith | Split: 3 ways | 1 day ago    │
│      [View] [Edit] [Settle]                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 5. Reminders Page - Management
```
┌─────────────────────────────────────────────────────────┐
│  Reminders                               [Create +]     │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [Pending: 2] [Sent: 4] [Paid: 8] [Overdue: 0]        │
│                                                         │
│  Pending Reminders:                                     │
│  📧 John Doe - $25.50 - Friends - Due: Jan 20          │
│      "Please settle your share for dinner"              │
│      [Send Now] [Edit] [Delete]                         │
│                                                         │
│  📧 Mike Johnson - $40.00 - Family - Due: Jan 18        │
│      "Outstanding balance for movie tickets"            │
│      [Send Now] [Edit] [Delete]                         │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 6. Pay Now Page - Payments
```
┌─────────────────────────────────────────────────────────┐
│  Pay Now                                                 │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  [Outstanding: $80.50] [Pending: 2] [Overdue: 1] [Paid: $72.50] │
│                                                         │
│  Outstanding Payments:                                  │
│  💳 Dinner at Restaurant    $25.50    Friends           │
│      Owed to: John Doe | Due: Jan 20 | Overdue         │
│      [Pay Now] [View Details]                          │
│                                                         │
│  💳 Movie tickets           $15.00    Family            │
│      Owed to: Jane Smith | Due: Jan 18 | Pending       │
│      [Pay Now] [View Details]                          │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

## Component Library

### Buttons
- **Primary**: Blue background, white text, rounded corners
- **Secondary**: White background, blue border, blue text
- **Danger**: Red background, white text
- **Success**: Green background, white text
- **Ghost**: Transparent background, colored text

### Cards
- **Elevated**: White background, subtle shadow, rounded corners
- **Flat**: White background, border, rounded corners
- **Interactive**: Hover effects, subtle animations

### Forms
- **Input Fields**: Rounded corners, focus states, validation
- **Select Dropdowns**: Custom styling, search functionality
- **Checkboxes/Radio**: Custom styling, accessibility
- **Date Pickers**: Calendar integration, mobile-friendly

### Navigation
- **Top Navigation**: Logo, main menu, user profile
- **Side Navigation**: Collapsible, icons, active states
- **Breadcrumbs**: Clear hierarchy, clickable
- **Pagination**: Numbered, previous/next, mobile-friendly

## Mobile Design

### Responsive Breakpoints
- **Mobile**: 320px - 768px
- **Tablet**: 768px - 1024px
- **Desktop**: 1024px+

### Mobile-First Features
- **Touch-Friendly**: 44px minimum touch targets
- **Swipe Gestures**: Swipe to delete, swipe to complete
- **Pull-to-Refresh**: Native mobile experience
- **Bottom Navigation**: Easy thumb access
- **Floating Action Button**: Quick add expense

## Accessibility

### WCAG 2.1 AA Compliance
- **Color Contrast**: 4.5:1 minimum ratio
- **Keyboard Navigation**: Full keyboard support
- **Screen Readers**: Proper ARIA labels
- **Focus Management**: Clear focus indicators
- **Text Scaling**: Up to 200% zoom support

## Animation & Interactions

### Micro-Interactions
- **Button Hover**: Subtle scale and color change
- **Card Hover**: Lift effect with shadow
- **Loading States**: Skeleton screens, spinners
- **Success States**: Checkmark animations
- **Error States**: Shake animations, color changes

### Page Transitions
- **Slide**: Horizontal slide between pages
- **Fade**: Smooth fade in/out
- **Scale**: Zoom in/out for modals
- **Stagger**: Sequential element animations

## Data Visualization

### Charts & Graphs
- **Pie Charts**: Expense categories
- **Bar Charts**: Monthly spending
- **Line Charts**: Spending trends
- **Progress Bars**: Payment completion
- **Donut Charts**: Group contributions

### Icons & Illustrations
- **Feather Icons**: Consistent icon set
- **Custom Illustrations**: Brand-specific graphics
- **Emoji Integration**: Fun, relatable elements
- **Status Indicators**: Color-coded states

## Implementation Notes

### No-Code Tools Recommended
1. **Figma**: For design system and mockups
2. **Storybook**: For component documentation
3. **Zeplin**: For developer handoff
4. **Principle**: For animations and interactions
5. **InVision**: For prototyping and user testing

### Design Tokens
- **Colors**: CSS custom properties
- **Typography**: Font scale and weights
- **Spacing**: Consistent spacing units
- **Shadows**: Elevation system
- **Border Radius**: Consistent corner radius

This design system provides a comprehensive foundation for the SmartSplit application with modern, accessible, and user-friendly interfaces.
