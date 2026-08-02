# Functions Explanation - AgriAssist

This document provides a comprehensive explanation of all functions in the AgriAssist codebase.

## Table of Contents
1. [AI Functions](#ai-functions)
2. [Server Actions](#server-actions)
3. [Utility Functions](#utility-functions)
4. [Context & Hooks](#context--hooks)
5. [Toast System](#toast-system)
6. [Component Functions](#component-functions)
7. [Additional Hooks](#additional-hooks)

---

## AI Functions

### 1. `detectDisease` (src/ai/flows/disease-detection-from-image.ts)

**Purpose**: Detects plant diseases from leaf images using AI.

**Parameters**:
- `input: DetectDiseaseInput` - An object containing:
  - `photoDataUri: string` - Base64 encoded image data URI (format: `data:<mimetype>;base64,<encoded_data>`)

**Returns**: `Promise<DetectDiseaseOutput>` - An object containing:
- `diseaseName: string` - Name of the detected disease or "None" if healthy
- `confidence: number` - Confidence level (0-1) of the detection
- `treatmentRecommendation: string` - Recommended treatment for the disease
- `isHealthy: boolean` - Whether the plant appears healthy

**How it works**:
- Uses Google's Gemini 2.0 Flash model via Genkit AI
- Sends the image to the AI model with a prompt asking for disease analysis
- Parses the JSON response and returns structured disease information
- Includes fallback error handling if parsing fails

**Example Usage**:
```typescript
const result = await detectDisease({
  photoDataUri: 'data:image/jpeg;base64,/9j/4AAQSkZJRg...'
});
```

---

### 2. `recommendFertilizer` (src/ai/flows/fertilizer-recommendation.ts)

**Purpose**: Provides AI-powered fertilizer recommendations based on crop and soil conditions.

**Parameters**:
- `input: FertilizerRecommendationInput` - An object containing:
  - `cropType: string` - Type of crop being grown
  - `soilAnalysis: string` - Detailed soil analysis (N, P, K levels, pH, organic matter)
  - `location: string` - Geographical location of the farm
  - `growingStage: string` - Current growing stage of the crop

**Returns**: `Promise<FertilizerRecommendationOutput>` - An object containing:
- `recommendations: string` - Detailed fertilizer types and application rates
- `environmentalConsiderations: string` - Information on minimizing environmental impact

**How it works**:
- Uses Google's Gemini 2.0 Flash model via Genkit AI
- Constructs a detailed prompt with all input parameters
- Requests structured JSON output with recommendations
- Includes error handling and fallback parsing

**Example Usage**:
```typescript
const result = await recommendFertilizer({
  cropType: 'Tomatoes',
  soilAnalysis: 'N: Low, P: Medium, K: High, pH: 6.5, Organic Matter: 2%',
  location: 'Central Valley, CA',
  growingStage: 'Vegetative'
});
```

---

## Server Actions

### 3. `getFertilizerRecommendationAction` (src/app/actions.ts)

**Purpose**: Server action wrapper for fertilizer recommendation that handles errors gracefully.

**Parameters**:
- `input: FertilizerRecommendationInput` - Same as `recommendFertilizer` function

**Returns**: `Promise<{ success: boolean, data?: FertilizerRecommendationOutput, error?: string }>`

**How it works**:
- Calls the `recommendFertilizer` function
- Wraps the result in a success/error response format
- Catches and logs errors, returning user-friendly error messages
- Used by Next.js client components to call server-side AI functions

**Example Usage**:
```typescript
const result = await getFertilizerRecommendationAction({
  cropType: 'Corn',
  soilAnalysis: '...',
  location: '...',
  growingStage: '...'
});

if (result.success) {
  console.log(result.data.recommendations);
} else {
  console.error(result.error);
}
```

---

### 4. `detectDiseaseAction` (src/app/actions.ts)

**Purpose**: Server action wrapper for disease detection that handles errors gracefully.

**Parameters**:
- `input: DetectDiseaseInput` - Same as `detectDisease` function

**Returns**: `Promise<{ success: boolean, data?: DetectDiseaseOutput, error?: string }>`

**How it works**:
- Calls the `detectDisease` function
- Wraps the result in a success/error response format
- Catches and logs errors, returning user-friendly error messages
- Used by Next.js client components to call server-side AI functions

**Example Usage**:
```typescript
const result = await detectDiseaseAction({
  photoDataUri: 'data:image/jpeg;base64,...'
});

if (result.success) {
  console.log(result.data.diseaseName);
} else {
  console.error(result.error);
}
```

---

## Utility Functions

### 5. `cn` (src/lib/utils.ts)

**Purpose**: Utility function to merge Tailwind CSS class names conditionally.

**Parameters**:
- `...inputs: ClassValue[]` - Variable number of class value arguments (strings, objects, arrays)

**Returns**: `string` - Merged class names string

**How it works**:
- Uses `clsx` to handle conditional classes
- Uses `tailwind-merge` to resolve Tailwind class conflicts (e.g., if both `p-2` and `p-4` are provided, only `p-4` is kept)
- Essential for component styling in React/Next.js applications

**Example Usage**:
```typescript
const className = cn(
  'base-class',
  isActive && 'active-class',
  { 'conditional-class': someCondition },
  'another-class'
);
// Returns: "base-class active-class conditional-class another-class"
```

---

## Context & Hooks

### 6. `LanguageProvider` (src/context/language-context.tsx)

**Purpose**: React context provider that manages application language state and translations.

**Parameters**:
- `children: React.ReactNode` - Child components to wrap

**Returns**: `JSX.Element` - Context provider component

**How it works**:
- Manages language state (supports 'en', 'hi', 'kn' - English, Hindi, Kannada)
- Loads saved language preference from localStorage on mount
- Provides `language`, `setLanguage`, and `t` (translation function) to child components
- Persists language selection to localStorage

**Features**:
- Multi-language support (English, Hindi, Kannada)
- Persistent language preference
- Translation function `t(key)` to get translated strings

---

### 7. `useLanguage` (src/context/language-context.tsx)

**Purpose**: React hook to access language context in components.

**Parameters**: None

**Returns**: `LanguageContextType` - Object containing:
- `language: Language` - Current language ('en' | 'hi' | 'kn')
- `setLanguage: (language: Language) => void` - Function to change language
- `t: (key: string) => string` - Translation function

**How it works**:
- Uses React's `useContext` to access `LanguageContext`
- Throws error if used outside `LanguageProvider`
- Provides easy access to language state and translation function

**Example Usage**:
```typescript
function MyComponent() {
  const { language, setLanguage, t } = useLanguage();
  
  return (
    <div>
      <h1>{t('Dashboard')}</h1>
      <button onClick={() => setLanguage('hi')}>Switch to Hindi</button>
    </div>
  );
}
```

---

## Toast System

### 8. `toast` (src/hooks/use-toast.ts)

**Purpose**: Function to display toast notifications in the application.

**Parameters**:
- `props: Toast` - Toast configuration object:
  - `title?: React.ReactNode` - Toast title
  - `description?: React.ReactNode` - Toast description
  - `action?: ToastActionElement` - Optional action button
  - Other toast props (variant, duration, etc.)

**Returns**: `{ id: string, dismiss: () => void, update: (props: ToasterToast) => void }`

**How it works**:
- Generates unique ID for the toast
- Dispatches ADD_TOAST action to add toast to state
- Returns control functions (dismiss, update)
- Automatically removes toast after delay (TOAST_REMOVE_DELAY)

**Example Usage**:
```typescript
const { toast } = useToast();

toast({
  title: "Success",
  description: "Operation completed successfully",
  variant: "default"
});
```

---

### 9. `useToast` (src/hooks/use-toast.ts)

**Purpose**: React hook to access toast functionality and state.

**Parameters**: None

**Returns**: `{ toasts: ToasterToast[], toast: Function, dismiss: Function }`

**How it works**:
- Manages toast state using React state and reducer pattern
- Subscribes to toast state changes
- Provides `toast` function to create new toasts
- Provides `dismiss` function to dismiss specific or all toasts
- Limits to TOAST_LIMIT (1) toast at a time

**Example Usage**:
```typescript
function MyComponent() {
  const { toast, dismiss, toasts } = useToast();
  
  const showToast = () => {
    toast({ title: "Hello", description: "World" });
  };
  
  return (
    <div>
      <button onClick={showToast}>Show Toast</button>
      <button onClick={() => dismiss()}>Dismiss All</button>
    </div>
  );
}
```

---

### 10. `reducer` (src/hooks/use-toast.ts)

**Purpose**: Reducer function to manage toast state transitions.

**Parameters**:
- `state: State` - Current toast state
- `action: Action` - Action to perform (ADD_TOAST, UPDATE_TOAST, DISMISS_TOAST, REMOVE_TOAST)

**Returns**: `State` - New toast state

**How it works**:
- Handles four action types:
  - `ADD_TOAST`: Adds new toast, limits to TOAST_LIMIT
  - `UPDATE_TOAST`: Updates existing toast by ID
  - `DISMISS_TOAST`: Marks toast(s) as dismissed, schedules removal
  - `REMOVE_TOAST`: Removes toast(s) from state

---

### 11. `genId` (src/hooks/use-toast.ts)

**Purpose**: Generates unique IDs for toast notifications.

**Parameters**: None

**Returns**: `string` - Unique ID string

**How it works**:
- Uses a counter that increments and wraps around
- Returns counter value as string
- Simple but effective for toast ID generation

---

### 12. `addToRemoveQueue` (src/hooks/use-toast.ts)

**Purpose**: Schedules a toast for removal after a delay.

**Parameters**:
- `toastId: string` - ID of toast to remove

**Returns**: `void`

**How it works**:
- Creates a timeout to remove toast after TOAST_REMOVE_DELAY
- Prevents duplicate removal scheduling
- Stores timeout in `toastTimeouts` Map

---

### 13. `dispatch` (src/hooks/use-toast.ts)

**Purpose**: Dispatches actions to update toast state and notify listeners.

**Parameters**:
- `action: Action` - Action to dispatch

**Returns**: `void`

**How it works**:
- Updates memory state using reducer
- Notifies all registered listeners of state change
- Enables reactive toast updates across components

---

## AI Configuration

### 14. Genkit AI Initialization (src/ai/genkit.ts)

**Purpose**: Configures and initializes the Genkit AI framework with Google AI plugin.

**How it works**:
- Reads `GOOGLE_GENAI_API_KEY` from environment variables
- Initializes Genkit with Google AI plugin
- Provides fallback stub if initialization fails
- Exports `ai` object and `z` (Zod) for use in flows

**Configuration**:
- API Version: `v1beta`
- Base URL: `https://generativelanguage.googleapis.com`
- Model: Gemini 2.0 Flash (used in flows)

**Error Handling**:
- Warns if API key is missing
- Provides fallback stub functions if initialization fails
- Logs errors for debugging

---

## Component Functions

### 15. `Header` (src/components/header.tsx)

**Purpose**: Main application header component with navigation, language selector, and user menu.

**Parameters**: None

**Returns**: `JSX.Element` - Header component

**Features**:
- Responsive navigation (desktop menu, mobile sheet)
- Language selector dropdown (English, Hindi, Kannada)
- User profile dropdown with avatar
- Sticky header with backdrop blur
- Uses translation function for internationalization

**How it works**:
- Displays logo and navigation links on desktop
- Shows hamburger menu on mobile that opens a sheet
- Provides language switching via dropdown
- Shows user profile menu with logout option

---

### 16. `Nav` (src/components/nav.tsx)

**Purpose**: Navigation component that renders navigation links.

**Parameters**: None

**Returns**: `JSX.Element` - Navigation links

**Features**:
- Highlights active route
- Uses translation function for link labels
- Responsive styling

**Navigation Items**:
- Dashboard
- Crop Planning
- Fertilizer
- Disease Detection
- Market Prices
- Weather

---

### 17. `PageHeader` (src/components/page-header.tsx)

**Purpose**: Reusable page header component for consistent page titles and descriptions.

**Parameters**:
- `title: string` - Page title
- `description?: string` - Optional page description
- `children?: ReactNode` - Optional additional content (e.g., action buttons)

**Returns**: `JSX.Element` - Page header component

**How it works**:
- Displays title and optional description
- Allows additional content via children prop
- Consistent styling across all pages

**Example Usage**:
```typescript
<PageHeader 
  title="Dashboard" 
  description="Welcome back, here's your farm's overview."
>
  <Button>Action</Button>
</PageHeader>
```

---

### 18. `AppProviders` (src/components/app-providers.tsx)

**Purpose**: Wrapper component that provides all context providers to the application.

**Parameters**:
- `children: React.ReactNode` - Child components

**Returns**: `JSX.Element` - Provider wrapper

**How it works**:
- Wraps application with `LanguageProvider`
- Can be extended to include other providers (theme, auth, etc.)
- Used in root layout to provide context to all pages

---

### 19. `Toaster` (src/components/ui/toaster.tsx)

**Purpose**: Component that renders toast notifications in the application.

**Parameters**: None

**Returns**: `JSX.Element` - Toast container component

**How it works**:
- Uses `useToast` hook to get current toasts
- Maps over toasts and renders each one
- Provides toast viewport for positioning
- Handles toast title, description, and actions

**Features**:
- Automatic toast rendering
- Supports toast actions
- Responsive positioning

---

## Additional Hooks

### 20. `useIsMobile` (src/hooks/use-mobile.tsx)

**Purpose**: React hook to detect if the current viewport is mobile-sized.

**Parameters**: None

**Returns**: `boolean` - `true` if viewport width < 768px, `false` otherwise

**How it works**:
- Uses `window.matchMedia` to listen for viewport changes
- Checks if width is less than MOBILE_BREAKPOINT (768px)
- Updates state when viewport size changes
- Cleans up event listener on unmount

**Example Usage**:
```typescript
function MyComponent() {
  const isMobile = useIsMobile();
  
  return (
    <div>
      {isMobile ? <MobileView /> : <DesktopView />}
    </div>
  );
}
```

---

## Summary

This codebase implements an agricultural assistance application with:

1. **AI Features**: Disease detection and fertilizer recommendation using Google's Gemini AI
2. **Server Actions**: Next.js server actions for secure AI function calls
3. **Internationalization**: Multi-language support (English, Hindi, Kannada)
4. **UI Utilities**: Class name merging, toast notifications
5. **State Management**: Context API for language, reducer pattern for toasts

All functions are designed with error handling, type safety (TypeScript), and user experience in mind.

