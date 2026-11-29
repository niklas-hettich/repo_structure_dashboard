# 🌴 GitTree — GitHub Repository Structure Visualizer

**GitTree** is a lightweight, zero-dependency web dashboard that takes any GitHub repository URL (or `owner/repo`) and visualizes its complete file and folder hierarchy as an interactive tree.

## ✨ Features

- **🌿 Interactive Visual Tree (SVG Graph)**: Pan, zoom, and click on folders to expand or collapse branches dynamically.
- **📁 Directory Explorer**: Search and filter files or folders in real time, with file type icons, file sizes, and per-folder/per-file line counts.
- **📝 Total Lines of Code (LOC)**: Automatically calculates and aggregates the total lines of code across the entire repository, individual folders, and files.
- **📄 Resizable Code & Metadata Inspector**: Click any file or folder to inspect its metadata and preview up to 1,000 lines of source code directly in the browser. Drag the left border of the inspector panel to resize it freely.
- **📋 ASCII Tree Generator**: Generate and copy a clean `├── / └──` ASCII representation of the repository structure with a single click—ideal for documentation and READMEs.
- **🔀 Branch Switcher**: Automatically detects all branches of a repository and lets you switch between them seamlessly.
- **🔑 Optional GitHub Token Support**: Add a Personal Access Token (stored strictly locally in your browser's `localStorage`) to increase the GitHub API rate limit from 60 to 5,000 requests/hour and inspect **private repositories**.

---

## 🚀 How to Run Locally

GitTree requires **no external packages or build steps**—just Python 3 (pre-installed on macOS and most Linux distributions).

1. **Clone the repository:**
   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. **Start the local server:**
   ```bash
   python3 server.py 8080
   ```
   *(You can replace `8080` with any port you prefer; defaults to `8080` if omitted.)*

3. **Open the dashboard in your browser:**
   Navigate to [http://localhost:8080](http://localhost:8080)

---

## 🌐 Running without a Server / GitHub Pages

You can access this page [here](https://niklas-hettich.github.io/repo_structure_dashboard/).

---

## 📂 Project Structure

```text
📦 GitTree
├── 🌐 index.html   # Standalone frontend application (HTML, CSS, SVG graph & JS logic)
├── 🐍 server.py    # Minimal Python HTTP server for localhost hosting
└── 📘 README.md    # Project documentation
```
