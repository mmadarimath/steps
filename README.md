# Step-by-Step Message App (React)

A simple React application that lets users navigate through a sequence of steps.  
Each step displays a message, highlights the active step visually, and supports toggling the entire UI open/closed.

This project demonstrates the basics of:

- React state (`useState`)
- Conditional rendering
- Controlled step logic
- UI state toggling
- Clean component structure

---

## Features

### **1. Step Navigation**
Users can move through three steps:

- Step 1 → "Learn React ⚛️"
- Step 2 → "Apply for jobs 💼"
- Step 3 → "Invest your new income 🤑"

Navigation buttons:

- **Previous** (blocked when on Step 1)
- **Next** (blocked when on Step 3)

The logic safely prevents navigating outside the 1–3 range.

---

### **2. Visual Step Highlight**
The three step indicators become active based on the current step:

