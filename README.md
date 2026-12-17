Sabarish D — Developer Portfolio

Personal portfolio website for Sabarish D, B.Tech Artificial Intelligence & Machine Learning student at Bannari Amman Institute of Technology, focused on Python backend development, RESTful APIs, and database optimization.

Features

Light High-Contrast UI with an optional Dark Mode toggle (saved in localStorage)

Interactive API Profile Card switching between profile.json, education.json, and focus.json

Filterable Engineering Projects with detail modals and tech stack tags

Searchable Technical Skills Matrix organized by Languages, Backend, Databases, Web, Developer Tools, and Core CS

Built-in Resume Section with a full-screen PDF preview modal and one-click Download Resume buttons (Sabarish_D_Resume_Updated.pdf)

Education Timeline and Contact Form with one-click email/phone copy actions

Project Structure

portfolio/
├── index.html                      # Main portfolio website
├── Sabarish_D_Resume_Updated.pdf   # Resume PDF linked for preview and download
├── vercel.json                     # Vercel static deployment configuration
├── package.json                    # Project metadata
└── README.md                       # Setup and deployment guide


Push to GitHub

Open a terminal inside the extracted project folder and run:

git init
git add .
git commit -m "Initial portfolio release"
git branch -M main
git remote add origin https://github.com/DSABARISH-D/portfolio.git
git push -u origin main


To push future updates:

git add .
git commit -m "Update portfolio"
git push


Deploy on Vercel

Option 1: Vercel Dashboard (Recommended — Auto-Deploys on Push)

Go to vercel.com/new and sign in with GitHub.

Select the repository DSABARISH-D/portfolio and click Import.

Keep Framework Preset as Other.

Leave Build Command and Output Directory empty.

Click Deploy.

Option 2: Vercel CLI

npm install -g vercel
vercel --prod


Contact

Email: sabarishd2006@gmail.com

Phone: +91-8056074355

GitHub: github.com/DSABARISH-D

LinkedIn: linkedin.com/in/sabarish-d-9a176235b
