# ⚡ VoltTrack

**VoltTrack** is a lightweight, offline-first academic companion designed specifically around the 8-semester **RUET EEE curriculum (1-1 to 4-2)**. It brings study resources, class test tracking, final exam target calculations, and CGPA analytics together into one clean, glassmorphic workspace.

🔗 **Live App:** [https://debarpanbachar132.github.io/volt-track/](https://debarpanbachar132.github.io/volt-track/)

---

## ✨ Key Features

- **📚 Study Vault (Resource Hub):** Organize course-wise **YouTube Classes**, **Lecture Slides**, **Books & PDFs**, **Previous Year Questions**, and **Assignments** by semester. Supports web/Google Drive URLs as well as local laptop file paths (e.g., `E:\RUET\...`) with one-click copy support.
- **📝 CT Tracker (Best 3 of 4):** Select any semester from `1-1` to `4-2` to automatically load its theory courses. Enter up to 4 Class Test scores (out of 20), and the lowest score is automatically dropped to calculate your Best-3 average.
- **🎯 Final Target Calculator:** Enter your Assignment (10) and Attendance (10) scores alongside your CT average (20) to see the exact marks needed in the semester final (out of 60) to achieve an `A+` or any target grade.
- **📊 Analytics & Progress:** Visual bar charts and progress bars to monitor CT completion and overall course standing at a glance.
- **🎓 Academic Hub (CGPA Calculator & Predictor):** Full 8-semester CGPA calculator with elective selection (synced with CT Tracker & Study Vault), GPA trend chart, grade distribution, and a target CGPA predictor.
- **📱 Offline-First PWA:** Installable directly from the browser on both desktop and mobile devices as a standalone app. Works smoothly without an internet connection.
- **💾 Full Backup & Restore:** Export and import all data (CT marks, CGPA grades, electives, and Study Vault links) anytime via JSON, plus CSV export for CT records.
- **☀️/🌙 Day & Night Mode:** Switch comfortably between a deep green/gold Night Mode and a warm cream/green Day Mode.

---

## ⚠️ Limitations

- **No Direct File/PDF Uploads:** Due to browser storage limits, large files cannot be uploaded directly. However, Google Drive links, YouTube links, and local laptop file paths are fully supported.
- **Local-Only Storage:** All data stays privately in your browser's `localStorage` with no automatic cloud sync. To move data between devices, export the JSON backup from one device and import it on the other.

---

## 🛠️ Tech Stack

- **HTML5, CSS3, Vanilla JavaScript** (Single-file SPA architecture)
- **Canvas API** for charts and progress visualizations
- **Progressive Web App (PWA):** `manifest.json` + Service Worker (`sw.js`)
- **LocalStorage API** for offline-first data persistence

---

## 📄 License

Free and open to use. Feel free to fork, suggest features, or share feedback!