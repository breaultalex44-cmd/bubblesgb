# 🛸 BUBBLES GB - Personal Interest Matrix

**Bubbles GB** is an interactive web dashboard designed to track, rank, and organize your personal interests, hobbies, and focus areas. Built with a clean dark-mode 2027 UI, responsive multi-screen layouts (including a right-side action panel and a bottom-left **INFO** modal), mission snapshot logging, and drag-and-drop reordering, it works as a flexible personal interest board.

---

## ✨ Features & Capabilities

* **Responsive 2027 Dark UI:** Adaptable across desktop, tablet, and mobile screen sizes with the **Bubbles GB** mark in the top left, a right-side action panel (responsive dock on smaller screens), and a bottom-left **INFO** button.
* **Operator Override Mode:** Secure edit mode (authenticated via passcode `boogieis15`) allowing drag-and-drop node re-ranking, arrow shifting, node additions, and inline editing to make the page your own.
* **Dynamic Rank Tracking:** Real-time rank badges, climb/drop deltas compared to your latest snapshot, and enjoyability index bars (1–100 scale).
* **Mission History Vault:** Save dated snapshot records ("Mission Logs") of your rankings and notes to track how your priorities shift over time.
* **Page Info & Cache Notice:** Quick **INFO** modal in the bottom-left corner explaining the `boogieis15` passcode and reminding you to export backups since data runs in your browser cache and can be erased automatically by your device.
* **Portable JSON Sync:** Export and import your complete nodes and mission snapshot history as `.json` files for backup or transfer.
* **Cloud & Local Persistence:** Syncs with Firebase Firestore when configured/online, with automatic fallback to browser `localStorage`.

---

## 🔒 Security & Operator Access

To modify rank order, add new nodes, or edit existing items:

1. Click **OPERATOR** in the action panel.
2. Enter the security passcode:
```text
boogieis15

```


3. Once unlocked, drag cards to reorder, use the arrow buttons to shift rankings, or add/edit nodes.

---

## 🚀 Quick Start

1. Open `index.html` in any modern web browser.
2. Search or filter interests by category, switch between **Grid View** and **List View**, or change the sort order.
3. Use **SAVE LOG** and **VAULT** to record and review snapshots, **DATA** to export/import `.json` backups, and **INFO** in the bottom-left corner for passcode and browser-cache backup details.

---

## 🛠️ Tech Stack

* **HTML5 & Tailwind CSS**
* **JavaScript (ES6+)**
* **Lucide Icons**
* **Firebase Firestore / Auth** (Optional cloud sync with `localStorage` fallback)
