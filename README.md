# Smart Environment Monitor — IoT Sprint Landing Page

A responsive landing page for an Arduino Uno + DHT22 temperature and humidity monitoring project.

## Files
- `index.html` — page content
- `styles.css` — responsive styling
- `.htmlvalidate.json` — HTML validation rules
- `.github/workflows/deploy.yml` — validates HTML before deploying to GitHub Pages

## Part (a): Manual deployment with Netlify Drop
1. Open https://app.netlify.com/drop and sign in if asked.
2. Drag the entire project folder (the folder containing `index.html` and `styles.css`) into the drop area.
3. Wait for Netlify to publish it and open the generated site URL.
4. Save the URL and capture a screenshot of the live page.

## Part (b): GitHub Actions deployment
1. Create a GitHub repository, for example `iot-smart-environment-monitor`.
2. Upload all project files, including the hidden `.github` folder and `.htmlvalidate.json`, to the repository's `main` branch.
3. In the repository, open Settings → Pages. Set the build and deployment source to **GitHub Actions**.
4. Open the Actions tab. The workflow should run the HTML validation job and then the deployment job.
5. When both jobs pass, open Settings → Pages and visit the published URL.
6. Make a valid visible change to `index.html` (for example, change the closing heading text to `Smarter monitoring starts with good data.`), commit and push it to `main`. Capture the successful workflow and the updated live page.

## Part (c): Demonstrate a failed test and skipped deployment
1. Temporarily edit `index.html` and introduce an HTML error, such as deleting the closing `</p>` tag from the introductory paragraph.
2. Commit and push this intentionally invalid version to `main`.
3. Open Actions and capture the failed **Validate landing page** step. The **Deploy to GitHub Pages** job should be skipped because it depends on the test job (`needs: test`).
4. Fix the missing `</p>` tag, commit and push again.
5. Confirm that validation passes and deployment succeeds. Capture the successful run and corrected live page.

## Notes
- Do not leave the invalid HTML version deployed.
- A manual Netlify deployment is separate from the GitHub Actions deployment. For the automated test/skip demonstration, use the GitHub Pages workflow in this repository.
- If the workflow cannot deploy, confirm that Settings → Pages uses GitHub Actions and that the workflow has the permissions shown in `deploy.yml`.
