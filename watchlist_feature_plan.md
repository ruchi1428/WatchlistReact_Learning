## **Developer name:** Ruchi

## **Feature chosen:** Option A — Watchlist Feature

## **Date submitted:** 4 May 2026

---

# ## 1. Feature Breakdown


| #   | Task                               | Why this order?                         |
| --- | ---------------------------------- | --------------------------------------- |
| 1   | Create `useWatchlist` hook         | Core state must exist before UI uses it |
| 2   | Define Watchlist item type         | Ensures consistent data structure       |
| 3   | Update `ContentCard` component     | UI needs to reflect watchlist state     |
| 4   | Implement add/remove toggle logic  | Connect UI with state                   |
| 5   | Create `WatchlistScreen`           | Display saved items                     |
| 6   | Add navigation to Watchlist screen | Final step to access feature            |


---

# ## 2. Full Prompt — Task 1

**Which task:** Task 1 — Create `useWatchlist` hook

---

### Context

```
We are building a React Native app using TypeScript.

Project structure:
- src/hooks
- src/components
- src/screens

We are implementing a Watchlist feature where users can add/remove items.

No backend is required. Use local state only.

All business logic must be inside hooks, not inside UI components.
```

---

### Decomposition

```
I focused only on state management and excluded UI and navigation.

I decided not to include persistence (AsyncStorage) to keep it simple.

The goal is to create a reusable hook that manages watchlist items.
```

---

### The full prompt:

```
Create a custom hook `useWatchlist` in `src/hooks/useWatchlist.ts`.

Requirements:
- Manage a list of watchlist items (id, title, thumbnail)
- Provide functions:
  - addToWatchlist(item)
  - removeFromWatchlist(id)
  - isInWatchlist(id)
- Use React state only

Constraints:
- Use strict TypeScript types (no `any`)
- Keep logic simple and reusable
- Do not include UI logic
```

---

# ## 3. Full Prompt — Task 3

**Which task:** Task 3 — Update ContentCard

---

### Context

```
We already have a reusable ContentCard component in src/components.

It displays content details like title and image.

We need to add Watchlist functionality to it.
```

---

### Decomposition

```
I decided to keep the component stateless and reusable.

I avoided adding state inside the component and instead used props.

This ensures separation of concerns between UI and logic.
```

---

### The full prompt:

```
Update `src/components/ContentCard.tsx` to support Watchlist functionality.

Requirements:
- Add a bookmark icon at top-right
- Accept props:
  - isInWatchlist (boolean)
  - onToggleWatchlist (function)
- Icon should visually indicate saved vs unsaved

Constraints:
- Do not manage state inside component
- Keep component reusable
- Do not add new libraries
```

---

# ## 4. Plan Mode Outline

**Which task:** Task 6 — Navigation setup

---

### Questions the agent should ask before starting:

-   
Should Watchlist be accessed via bottom tab or navigation push?  

-   
What is the existing navigation structure?  


---

### Files the agent should reference:

- `src/navigation/MainStack.tsx` — to follow existing navigation pattern  

- `src/screens/HomeScreen.tsx` — for consistency  


---

### Steps the plan should contain:

1. Create Watchlist screen route  

2. Add navigation entry (button/tab)  

3. Connect screen with navigation  


---

### What should the agent NOT do:

- Do not change existing navigation structure unnecessarily  

- Do not add new navigation libraries  


---

# ## 5. `.cursor/rules` Additions

---

### Rule 1:

```
All shared state must be implemented in custom hooks inside src/hooks.
```

**Why:** Prevents AI from placing logic inside UI components.

---

### Rule 2:

```
Components must remain stateless unless explicitly required.
```

**Why:** Keeps UI reusable and clean.

---

### Rule 3:

```
Do not modify navigation structure without explicit instruction.
```

**Why:** Avoids breaking app navigation unexpectedly.

---

# ## 6. AI Failure Anticipation

---

## Failure 1:

**What AI will likely get wrong:**  
  
Adding state inside ContentCard component

---

**How you would catch it:**  
  
Check for useState or logic inside component

---

**Follow-up prompt:**

```
Refactor this component:
- Remove all state logic
- Use props for watchlist state
- Keep component stateless
```

---

## Failure 2:

**What AI will likely get wrong:**  
  
Using `any` type or weak typing

---

**How you would catch it:**  
  
Look for `any` or missing interfaces

---

**Follow-up prompt:**

```
Refactor this:
- Remove all `any` types
- Add proper TypeScript interfaces
- Ensure strict typing
```

---

# ## 7. One Thing I Learned

Before this exercise, I used AI mainly for generating code quickly. Now I understand that AI-first development is more about structuring tasks and giving clear instructions rather than writing code myself.

The biggest shift for me was learning that when AI makes mistakes, I should improve the prompt instead of fixing the code manually. This changes the role from coding to managing AI output.