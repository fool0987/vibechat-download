# VibeChat download

A static landing page for downloading the Android APK. The site has no framework,
build step, dependencies, server-side code, or required environment variables.
`index.html` is the entry point and `vibechat.apk` is served as a static file.

## Deploy to Vercel

1. Import this repository from the Vercel dashboard.
2. Set the project **Root Directory** to `.` (the repository root).
3. Use the **Other** framework preset. Leave the Build Command and Install
   Command unset; this project does not need a build or dependency install.
4. If Vercel asks for an **Output Directory**, set it to `.` so the root
   `index.html` and `vibechat.apk` are deployed.
5. Deploy. Future pushes to the connected branch will create deployments.

No environment variables are needed. There are no API routes, persistent
processes, or background jobs; the site and APK are served directly as static
assets.
