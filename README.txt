GlowZone - FINAL package (website + server + mobile app)
=======================================================

This final ZIP contains a production-ready-ish demo to help you upload quickly.
It includes:
- web/        -> Frontend (index.html, admin.html, assets/images/*.svg)
- server/     -> Node/Express + Mongoose (server.js, seed.js, Dockerfile)
- app/        -> Expo React Native skeleton (App.js)
- docker-compose.yml -> Start MongoDB + server with one command
- README -> This file

Quick start (recommended - using Docker)
---------------------------------------
1) Install Docker & Docker Compose on your server/PC.
2) Copy this project folder to your host.
3) Run: docker-compose up --build -d
4) Server will be available on http://<your-host-ip>:3000 and MongoDB on 27017.
5) Seed products (if needed): exec into server container and run `node seed.js` OR run locally `cd server && npm install && MONGO_URI=mongodb://mongo:27017/glowzone node seed.js`

Quick start (without Docker - local testing)
-------------------------------------------
1) cd server
2) npm install
3) set environment variable MONGO_URI (eg: mongodb://localhost:27017/glowzone) if your mongo is local
4) node server.js
5) Open http://localhost:3000 in browser

Admin panel
-----------
- Open /admin.html on the site (http://localhost:3000/admin.html)
- Add products using the form (it posts to /api/products)
- For demo admin auth use username: admin and password: admin123 at /api/auth (demo only)

Notes & Next steps
------------------
- Replace SVG placeholder images in web/assets/images/ with real product images (jpg/png).
- Secure admin endpoints and add authentication for production.
- If you want, I can build APK/IPA and push to a web host for you (paid service or help with deployment).
