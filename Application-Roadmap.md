# Project Roadmap

This issue outlines the major feature areas (epics) for the MVP release of the Chore & Reward App. Each section will contain links to related issues as they are added.

---

## Authentication

- [x] User registration & login
- [x] Authentication flow

---

## Profile Management

Requirements

- [x] Parent profile
- [x] Parent dashboard skeleton
- [x] Child profile
- [x] Child dashboard skeleton
- [x] Add children and view/edit individual profile details

Notes

- Parent will register and then create child profiles
- Parent will login on each separate device, and then the children will be able to select their personal profile
- On opening the app, every user will be presented with options for each child, and a separate option for "I'm a parent" that requires a passcode or face ID

---

## Task System (CURRENT)

- [ ] Task creation and assignment (parents)
- [ ] View and complete tasks (children)
- [ ] Task approval (parents)
- [ ] Task calendar (editable by parents, viewable by children)

Notes

- Tasks need to have a title, description, points, xp
- Tasks will have one or more of the following additional fields, in specific combinations, to represent when and how often the task is assigned: frequency, due_date, day_of_week, days_of_week, start_date, end_date
- Creating and assigning tasks will update entries in the Chores and Chore Assignments tables
- Completing tasks will update entries in the Chore Assignments table, and alert the parent to approve them
- Approving tasks will grant that child points and XP, which will need to update the child's entry in the Children table

---

## Rewards Shop

- [ ] Create and customize points rewards (parents)
- [ ] Show archived rewards (parents)
- [ ] save for and redeem points rewards (children)
- [ ] save for and redeem XP rewards (children)
- [ ] XP levels and avatars (children)

---

## Stats Summary

- [ ] View completed tasks
- [ ] Track earned/spent points
- [ ] View redeemed rewards

---

## Settings

- [ ] Settings screen (parents)
- [ ] I Need Help modal (parents and children)
- [ ] Give Feedback screen (parents)
- [ ] Premium purchase/cancelation screen (parents)

---

## Polish

- [ ] Color palette, color distribution, gradients, and shadows
- [ ] Font style, size, and weight
- [ ] Verbage, word clarity, conciseness, intention
- [ ] Element spacing and alignment
- [ ] Visual effects and transitions
- [ ] Consistent, clean icons
- [ ] Character animations and variations
- [ ] Haptic feedback and sound effects
- [ ] Empty states, loading states
- [ ] Ways to celebrate progress, completion, consistency

---
