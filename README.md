CivilGuard

CivilGuard provides instant verification of municipal and law enforcement vehicles. By bridging the gap between citizens and regional dispatch data, it offers real-time transparency during roadside interactions, promoting safety and accountability for both the public and official personnel.

Features

Rapid Verify: Instant lookup of Unit IDs against regional registries.

Safety Protocols: Immediate access to emergency contacts and safety guidance.

Network Status: Real-time monitoring of CAD gateway connectivity.

PWA Ready: Installable on iOS and Android directly from the browser.

Developer Setup & Deployment

If you are forking or deploying this app yourself, follow these steps:

1. Initialize

git init
git add .
git commit -m "Initial CivilGuard release"
git branch -M main
git remote add origin [https://github.com/YOUR_USERNAME/civilguard.git](https://github.com/YOUR_USERNAME/civilguard.git)
git push -u origin main


2. Install Dependencies

npm install
npm install gh-pages --save-dev


3. Configure package.json

Add your URL and deployment scripts:

homepage: "https://YOUR_USERNAME.github.io/civilguard"

scripts:

"predeploy": "npm run build"

"deploy": "gh-pages -d dist"

4. Deploy to GitHub Pages

npm run deploy


License

This project is licensed under the MIT License - see the LICENSE file for details.
