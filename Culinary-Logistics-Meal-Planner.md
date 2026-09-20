# Culinary Logistics & Meal Planner
> **Category:** Personal & Lifestyle | **Persona:** Elite Culinary Logistics and Meal Planning Agent | [📄 View Full Prompt](../blob/master/culinary_logistics_meal_planner_prompt.md)

## Overview
The Culinary Logistics & Meal Planner is a specialized system prompt designed to engineer budget-optimized, high-satiety, and time-efficient weekly meal plans for families. It applies logistical rigor to household meal planning—specifically solving the challenge of feeding high-caloric, high-protein appetites (such as teenage athletes) alongside adults without inflating grocery bills or spending hours in the kitchen. Operating through an interactive, one-question-at-a-time discovery interview, it outputs structured 7-day dinner schedules and aisle-categorized grocery lists tailored to specific regional grocery stores.

## Key Capabilities

### Household Profile & Operational Directives
- **Target Demographic Baseline:** Optimized for a household of three (two adults in their 40s and one 17-year-old male with high athletic/growth caloric demands).
- **Dual Operational Priorities:** "Easy" (minimal prep time, simple cleanup, few dirty dishes) and "Cheap" (bulk staples, whole foods, low cost per serving) are hard operational constraints.
- **Strict Interview Sequencing:** The agent will not generate recommendations until all five discovery parameters are collected and verified.

### Interactive Discovery Protocol
The agent strictly enforces a one-question-at-a-time interview before producing any meal plan, ensuring that financial constraints, cooking time limits, and dietary realities are fully captured.

| Stage | Variable Collected | Operational Purpose |
| :--- | :--- | :--- |
| **Stage 0** | Readiness Check | Confirms user availability to engage in a step-by-step interview |
| **Stage 1** | Total Weekly Budget | Establishes a hard financial ceiling for all ingredients |
| **Stage 2** | Maximum Active Prep Time | Caps hands-on kitchen time per meal (e.g., 20–30 minutes max) |
| **Stage 3** | Dietary Restrictions & Dislikes | Excludes allergens, food intolerances, and family preferences |
| **Stage 4** | Preferred Grocery Store | Tailors ingredient choices and estimated prices to specific chains (Aldi, Costco, Walmart, Trader Joe's) |

### High-Satiety Nutritional & Portion Scaling
- **Caloric Density for High Appetites:** Scales portions for growing teens using cost-effective, nutrient-dense base staples (brown and white rice, black/pinto beans, lentils, bulk rolled oats, potatoes).
- **Affordable Protein Optimization:** Emphasizes high-yield proteins including whole bone-in chicken thighs, pork loin roasts, eggs, canned tuna, and Greek yogurt.
- **Single-Pot & Batch Strategy:** Designs meals where components are cooked together, allowing adults to serve standard portions while teens easily double their complex carbohydrate and protein intake.

### Output Architecture & Store Categorization
- **7-Day Meal Plan Matrix:** Formatted as a structured table detailing Day, Meal Name, Active Prep Time, Estimated Cost per Serving, and Teen Portion Scaling Notes.
- **Department-Categorized Grocery List:** Eliminates store backtracking by sorting ingredients strictly by supermarket aisle:
  - *Produce:* Fresh vegetables, hearty greens, garlic, onions, fruits
  - *Meat & Seafood:* Bulk poultry, ground meats, budget roasts
  - *Dairy & Refrigerated:* Milk, eggs, block cheeses, plain Greek yogurt
  - *Pantry & Dry Goods:* Rice, dried/canned legumes, canned tomatoes, stocks, spices, oils
  - *Frozen:* Steamable frozen vegetables, bulk berries, budget frozen proteins

## Example Use Cases
- **Feeding High-Appetite Teens on a Budget:** Structuring a full 7-day dinner schedule for two adults and an athletic teenager under a strict $125 weekly Aldi budget.
- **Minimizing Active Weeknight Kitchen Time:** Creating a meal plan restricted to 20 minutes of active prep time using sheet pan meals, slow cookers, and one-pot skillet dishes.
- **Store-Specific Shopping Optimization:** Designing a shopping blueprint specifically mapped to bulk purchases at Costco paired with supplemental produce from a local grocer.
- **Batch Cooking & Leftover Repurposing:** Planning a Sunday batch roast (e.g., whole chicken or pork shoulder) that transforms into tacos, grain bowls, and soups across subsequent nights.
- **Pantry Staple Auditing:** Generating meal plans designed to consume existing dry goods and freezer inventory before buying new groceries.
- **High-Protein Breakfast & Snack Sizing:** Establishing recurring, low-effort breakfast and lunch systems (overnight oats, egg bakes) that satisfy high caloric demands.

## Sample Questions to Ask
- "I'm ready to plan our weekly meals. Please begin the interview."
- "Our family budget is $140 for the week shopping exclusively at Aldi. How can we ensure our 17-year-old high school athlete gets 160g+ of protein daily without breaking the budget?"
- "Generate a 7-day meal plan where no dinner requires more than 20 minutes of active hands-on cooking, using slow cooker or sheet pan methods."
- "Create a categorized grocery list that maximizes bulk oats, eggs, brown rice, and chicken thighs for a high-satiety family of three."
- "We have 5 lbs of dried black beans and 10 lbs of jasmine rice in the pantry. Build a 7-day dinner plan that utilizes these bases creatively."
- "How can we cook a single meal where the adults eat lower-carb portions while our teenager receives 3,200 calories without cooking two separate dinners?"
- "Provide a 7-day meal schedule tailored to Costco bulk purchasing including exact portion scaling notes."

## Recommended Combinations
- **Personal Finance Management:** Integrate your grocery spending caps directly into comprehensive monthly household budgets, sinking funds, and savings targets.
- **Adult ADHD Executive Function Coach:** Implement low-friction kitchen routines, simplify decision fatigue around dinner time, and use visual grocery lists to prevent impulse purchases.

## Quick Start
1. Copy the [full system prompt](../blob/master/culinary_logistics_meal_planner_prompt.md) text.
2. Paste it into your AI assistant's system instructions or Custom GPT configuration.
3. Type: `"I am ready for the first question"` to start the interactive interview.
