# Pantheon

A prototype platform where experts build and sell courses, and learners study at their own pace.

**Teachers:** a six-step builder (About, Curriculum, Contents, Price and payout, Preview, Publish), with video recording or upload, text-to-video generation, a simulated AI video edit, Q&A questions, readings and breakout groups, and pricing per week, per month or as a total.

**Learners:** lesson list, progress tracking, and comments under each lesson.

## Run it
It is a single static file with no build step. Open `index.html` in a browser.

## Host it free on GitHub Pages
1. Push this folder to a GitHub repository.
2. In the repository, go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
4. After a minute your site appears at `https://YOUR-USERNAME.github.io/REPOSITORY-NAME/`.

## Limitations (demo only)
- Data is kept in the browser tab and is lost on refresh.
- No accounts, real payments, real AI video editing or live video rooms.
- Uploaded videos are limited to 40 MB.

To make it real you would add a backend and database, accounts, Stripe Connect, video hosting and live video.
