# Half Marathon Pace Simulator
A single-file browser tool for runners to test whether a half marathon pace goal fits a training timeline.
<!-- demo GIF: add docs/demo.gif here -->
Live demo: https://dreamerskymaster.github.io/half-marathon-pace-simulator/

## What it does
- Calculates target race pace (13.1094 miles), total pace drop, and required weekly improvement rate in real time.
- Provides three interactive sliders: weeks until race (5 to 20, default 14), target finish time (110 to 160 min, default 130), and current base pace (9:00 to 12:30 per mile, default 11:15).
- Flags weekly progression rates with three risk levels: safe (`<= 5.0 sec/wk`), aggressive (`5.1 to 8.0 sec/wk`), and high injury risk (`> 8.0 sec/wk`).
- Plots a linear week-by-week pace trajectory with `MM:SS /mi` axis labels and hover tooltips showing exact seconds.
- Includes three preset buttons: Target 2:10 (14 wks), Conservative (18 wks, 2:15), and Sub-2:00 Push (8 wks, 2:00).

## How it works
- **Stack**: Vanilla HTML/CSS/JavaScript with Tailwind CSS CDN, Chart.js CDN, and Google Fonts (Inter). Zero build tooling or Node.js required.
- `index.html`: Contains the layout, slider controls, KPI cards, physiological threshold logic, and Chart.js setup in a single file.
- `calculateSimulation()`: Computes target pace `(minutes * 60) / 13.1094`, linear weekly trajectory, and risk badge state.
- `LICENSE`: MIT license file.

## Run it locally
Open the live demo at https://dreamerskymaster.github.io/half-marathon-pace-simulator/ or open `index.html` directly in any browser:
```bash
git clone https://github.com/dreamerskymaster/half-marathon-pace-simulator.git
cd half-marathon-pace-simulator
open index.html
```
On Windows, double-click `index.html` or run `start index.html`.

## Project context
Interactive visualization using a fictionalized amateur runner scenario created for public sharing.

## Feasibility & Physiological Logic

The dashboard computes progression dynamics in real-time as input parameters change:

1. **Target Pace Calculation**:
   $$\text{Target Pace (sec/mi)} = \frac{\text{Target Time (minutes)} \times 60}{13.1094\text{ miles}}$$

2. **Weekly Improvement Rate**:
   $$\text{Weekly Drop (sec/wk)} = \frac{\text{Base Pace (sec)} - \text{Target Pace (sec)}}{\text{Weeks Until Race}}$$

3. **Injury Risk Assessment**:
   - **$\le 5.0\text{ sec/wk}$ (Safe Progression)**: Aerobic threshold adaptation comfortably sustained across 3 runs/week without overloading tendons.
   - **$5.1\text{ to }8.0\text{ sec/wk}$ (Aggressive - Monitor for Injury)**: Stretches neuromuscular adaptation limits; requires disciplined sleep, recovery, and volume spacing.
   - **$> 8.0\text{ sec/wk}$ (High Injury Risk - Extend Timeline)**: Exceeds mitochondrial and collagen remodeling capacity; timeline extension recommended.

---

## License
MIT License. See [LICENSE](LICENSE).

Built by [Ajith Srikanth](https://manufx.vercel.app) · [GitHub](https://github.com/dreamerskymaster)
