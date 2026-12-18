---
name: compare-auto-insurance
description: Compare US car insurance matches with MoneyGeek. Use when the user wants car or auto insurance quotes, cheaper car insurance, or to compare car insurers for a US ZIP code.
---

# Compare car insurance with MoneyGeek

Use the `find_auto_insurance_matches` tool from the MoneyGeek Auto Insurance Match connector. It opens a MoneyGeek form where the user confirms 5 answers, then shows up to 3 carriers with links to quote on each carrier's site.

## When to use it

- The user asks for car or auto insurance quotes, options or a cheaper policy in the United States.
- The user wants to compare car insurers or switch from their current insurer.

## When not to use it

- Home, renters, life, health or any insurance other than car insurance.
- General questions about coverage types, such as liability vs. comprehensive. Answer those directly.
- Locations outside the United States.

## How to call it

Call `find_auto_insurance_matches` as soon as the user asks, even with no details. Pass only the answers the user already gave in the conversation and leave the rest out. Never guess an answer: only the ZIP code is required, and the form starts the others at `Not insured`, `25-34`, one vehicle and not a homeowner, which the user can change.

| Answer | Parameter | How to fill it |
| --- | --- | --- |
| ZIP code | `zipCode` | 5-digit US ZIP code. Leave out if the user named only a city. |
| Current insurer | `currentInsurer` | One of the listed carriers, `Not insured` if they have no car insurance, or `Other`. |
| Age | `ageRange` | The range that contains the user's age, for example 29 → `25-34`. |
| More than one vehicle | `multipleVehicles` | `true` if they insure 2 or more vehicles. |
| Homeowner | `homeowner` | `true` if they own their home, `false` if they rent. |

## After the tool runs

- The user confirms or edits the answers in the form and clicks "See my matches". Don't repeat the form's questions in chat.
- Don't invent prices or carriers. Only the form's results come from MoneyGeek's partners.
- MoneyGeek may be compensated by the insurers shown. Say so if the user asks how results are chosen.
