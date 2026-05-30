# Dashboard Simulator

**▶ Live demo: https://hypernovasystem.github.io/dashboard/**

A [DOMECS](https://github.com/HyperNovaSystem/domecs) demo of an industrial
hydraulic lift control dashboard.

## Features
- Lift height
- Visualize four hydraulic cylinders
  - Pressure gauge per cylinder
  - Extend/retract buttons per cylinder
- Emergency stop button
- Reset button
- Keyboard controls:
  - `QWER` to extend/retract cylinders
  - `Space` for E-stop
  - `R` for reset
  - `H` to input a target height (PID control to achieve the height by actuating the cylinders)

---

## Local development

This app depends on the DOMECS runtime packages via `file:../domecs/packages/*`,
so clone it **alongside** the [`domecs`](https://github.com/HyperNovaSystem/domecs)
repo:

```sh
# C:\dev\HyperNova\
#   ├─ domecs/
#   └─ dashboard/   <- here
npm install
npm test          # tsc --noEmit && vitest
npm run dev        # play in the browser
npm run deploy     # vite build + publish dist/ to the gh-pages branch
```

Built with DOMECS — an ECS-driven DOM engine. Extracted from the DOMECS
`example/` suite into its own repo.
