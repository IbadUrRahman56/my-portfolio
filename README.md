# Ibad Ur Rahman — Data Science Portfolio

An interactive, animated single-page portfolio built with plain **HTML, CSS and JavaScript** (no build step, no dependencies).

## Features
- Intro screen, animated hero, rotating profile ring (click it to add your photo)
- Animated background: aurora, flowing waves, dot-grid spotlight, floating data terms
- Custom cursor with glowing trail, click burst and context labels (desktop)
- Skills with animated bars, education charts, experience timeline
- Project cards with dashboard popups and live demo links
- Contact cards with copy buttons
- Light and dark mode, responsive, respects reduced-motion settings

## Projects shown
| Project | Live demo |
|---|---|
| ML Demand Forecasting Platform | https://ml-demand-forecasting-platform.vercel.app/ |
| Predictive Maintenance Platform | https://predictive-maintenance-ml004-prx5trzaa3avwu3fvpvxps.streamlit.app/ |
| Customer 360 Analytics and BI Platform | https://enterprise-customer-360-analytics.onrender.com |
| Mobile Phone Usage vs Academic Focus | simulated demo (no deployment yet) |

## Run locally
Open `index.html` in a browser.

## Deploy free with GitHub Pages
1. Create a new GitHub repository and upload `index.html`, `README.md` and `.nojekyll`.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After a minute your site is live at `https://<your-username>.github.io/<repo-name>/`.

## Customize
All content is inside `index.html`:
- Text and sections: the HTML near the top of `<body>`
- Skill levels: the `skills` object in the script
- Projects: the `D` array in the script
- Colors: the CSS variables at the top of `<style>` (`--acc`, `--acc2`)

## Add your photo permanently
The photo upload is saved only in each visitor's browser. To show your photo to everyone, convert it to a data URI or ask for help embedding it in `index.html`.
