# Dovell — Operations Dashboard Animation

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-blue?style=for-the-badge&logo=github)](https://mrchandrayee.github.io/dovell-operations-dashboard/)
[![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)](https://developer.mozilla.org) [![CSS](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)](https://developer.mozilla.org) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](./LICENSE)

A responsive recreation of the dashboard shown in the supplied 5.2-second screen recording.

## Screens/pages
- Today: Wednesday 4 November, daily focus job, task checklist, pipeline and daily summary
- Jobs: drag-and-drop kanban board with Survey, Design, Order, Fit and Sign-off stages
- Site plan: weekly crew schedule, waiting-for-fit-date list and crew capacity
- Crews, Money, Materials and Customers overview pages
- Reports: revenue report, measure selector and monthly bar chart

## UI details reflected from the recording
- Dovell / Kitchens & Bathrooms brand
- Dark forest-green operations UI
- Sidebar sections WORKSHOP and BUSINESS
- Priya Halloran, Operations lead
- Overdue balance badge, global search and New action
- Focus job: Eleanor Whitcombe, Shaker kitchen in sage, Clifton, £21,700
- Pipeline stages: Survey, Design, Order, Fit, Sign-off
- Reports revenue display: £819,850

## Run
No build process or dependencies needed. Extract the ZIP, then open `index.html` in a modern browser.

Optional local server:
```bash
python3 -m http.server 8000
```
Open http://localhost:8000.

## Interactions
- Navigate through the left sidebar.
- Toggle checklist items on Today.
- Drag job cards between kanban stages.
- Open the New dialog and add a job.
- Change report metric.
- Toggle light/dark appearance.
- Search job cards with the top search box (Cmd/Ctrl + K focuses it).

## Source extraction note
The screen recording includes a readable code pane labelled `src/motion.ts`. It shows an exported `slidePill` helper, lead-edge/trail-follow motion, `gap`, `clipPath`, `translate3d`, and `power3.out` / `power3.inOut` easing with durations around 0.36s and 0.55s. The full source is too small to recover character-perfectly, and only the motion snippet is shown. The dashboard HTML, CSS and interactions here are reconstructed from the visible product screens; this is not the original unseen repository.

## 👨‍💻 Author

**mrchandrayee** · [GitHub](https://github.com/mrchandrayee)

## 📄 License

[MIT License](./LICENSE)
