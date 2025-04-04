# Simsonmeets Git Wiki

## 📌 Overview
Welcome to the **Simsonmeets** Git Wiki! This repository contains the codebase for [[Simsonmeets](https://eronax.de/)](https://eronax.de), a platform dedicated to showcasing **moped and car meetups**.

---

## 🚀 Project Structure

### 📂 Folder Structure
```
/simsonmeets
│-- /config        # Configuration files
│-- /cyborg        # html template
│-- /migrations    # database migrations
│-- /modules       # Main application source code
│-- /storage       # craft cms storage folder
│-- /template      # twig files to render
│-- /vendor        # Installed dependencies
│-- /vite          # typescript files
│-- /web           # Static assets
```

### 🛠️ Tech Stack
- **Backend**: Craft CMS 5
- **Frontend**: Vite + TypeScript
- **Libraries**:
  - SweetAlert (UI alerts)
  - Leaflet (Interactive maps)
  - Calendar.js (Event scheduling)

---

## 💡 Getting Started

### 🔹 1. Clone the Repository
```sh
git clone https://github.com/yourusername/simsonmeets.git
cd simsonmeets
```

### 🔹 2. Install Dependencies
```sh
npm install
```

### 🔹 3. Start Development Server
```sh
npm run dev
```

### 🔹 4. Build for Production
```sh
npm run build
```

---

## 🔄 Version Control & Branching

### 📌 Branching Strategy
- `main` → Stable production branch
- `dev` → Development branch
- `feature/{name}` → New features
- `bugfix/{name}` → Bug fixes

### 📌 Commit Guidelines
Use descriptive commit messages:
```sh
git commit -m "[Feature] Added event filtering feature"
git commit -m "[Fix] Resolved mobile responsiveness issues"
```

---

## 🛠 Deployment

### 🚀 Deploying to Production
1. Build the project:
```sh
npm run build
```
2. Upload the `/dist` folder to the server.
3. Restart the server to apply changes.

---

## 📢 Contributing
We welcome contributions! Please follow these steps:
1. Fork the repository.
2. Create a new branch (`feature/{name}` or `bugfix/{name}`).
3. Commit your changes and push the branch.
4. Open a Pull Request.

---

## 📞 Support & Contact
For any issues or suggestions, feel free to reach out:
- Website: [[eronax.de](https://eronax.de/)](https://eronax.de)
- Email: [zapfetim@gmail.com](mailto:zapfetim@gmail.com)
- GitHub Issues: [[Repository Issues](https://github.com/Er0nax/Simsonmeets/issues)](https://github.com/Er0nax/Simsonmeets/issues)

Happy coding! 🚀