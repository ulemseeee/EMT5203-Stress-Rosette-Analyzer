# EMT 5203 Stress & Strain Rosette Analyzer

An interactive, single-page web application for the EMT 5203 Experimental Stress Analysis practical.

## Run locally
Open `index.html` in a modern web browser. No packages, server, API key, or paid service is required.

## Deploy with GitHub Pages
1. Create a **public** GitHub repository (for example `emt5203-stress-rosette`).
2. Upload `index.html` and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under Build and deployment, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear in the Pages section.

## Features
- 2D stress transformation, principal stresses and directions, maximum in-plane shear, and selected-plane stresses.
- Interactive Mohr's circle and rotated stress-element sketch.
- Rectangular (0°, 45°, 90°) and delta (0°, 60°, 120°) rosette reduction.
- Principal strains and plane-stress principal stresses.
- Built-in validation cases and equations/assumptions guide.

## Equations and conventions
See the **Equations & Guide** tab in the application. Positive angle is counter-clockwise from +x. Stress inputs must use a consistent unit. The rosette form takes microstrain (με), Young's modulus in MPa, and Poisson's ratio as a decimal. Plane-stress, homogeneous isotropic linear elasticity is assumed for rosette-to-stress conversion.

## Validation
The Validation tab provides two stress cases and one case for each rosette type. Independently verify the values by hand and include your working in the practical report. Do not treat the built-in examples as a substitute for independent calculations.

## Academic integrity
AI-assisted development is permitted by the assignment, but you must be able to explain and defend the implementation. Review the source code, test the calculations, and adapt the README/report to reflect your own verification. Do not publish personal data, passwords, tokens, or credentials.
