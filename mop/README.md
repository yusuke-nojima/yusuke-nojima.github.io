# Scalarization in Multiobjective Optimization

A standalone HTML / JavaScript port of `mop.py` for GitHub Pages.

## Quick start

Open `index.html` in a web browser. No Python installation, server, build process, CDN, or external dependency is needed.

## Deploy to GitHub Pages

1. Create or open a GitHub repository and upload `index.html` to the root of the publishing branch (e.g., `main`).
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select the branch (e.g., `main`) and folder **/(root)**, and click **Save**.
4. Once the deployment completes, open the URL shown on the Pages settings screen (normally `https://<username>.github.io/<repository>/` for a project site).

See [GitHub Pages documentation](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Features

- Two-objective minimization over [0, 1]², with the original ten candidate solutions.
- Weighted sum, Tchebycheff (`Theby`) and modified Tchebycheff (`ModTheby`, ρ = 0.1).
- Linked weight sliders with step 0.001 and w1 + w2 = 1.
- 50 filled contour bands using the Viridis colormap; the color scale automatically follows the chosen method and weights.
- Minimum-scalar-value candidates in blue, other candidates in red.
- Live table of candidate values, optional solution IDs, pointer and keyboard inspection, and reset.
- Ties within an absolute numerical tolerance of 1e-12 are treated as equal.

## Implementation

All CSS and JavaScript are embedded in `index.html`. The contours use SVG polygon clipping of the square against the linear inequalities that define each sublevel set `S ≤ t`. This avoids a sampled 100 × 100 grid and gives exact piecewise-linear boundaries (up to floating-point precision). Color band limits are equally spaced from zero to the maximum scalar value at (1, 1). Both the weights and objective ranges are nonnegative, so this point attains the maximum for all three functions.

To change the candidate solutions, edit the `points` array in the script. If changing their count, also update the descriptive text referring to ten candidates. The formulas are in the `methods` object. If you add a non-piecewise-linear scalarization, you will need to change the contour renderer as well.

The original Python file is not required for the web version.
