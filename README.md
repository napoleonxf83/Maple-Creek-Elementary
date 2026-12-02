# Maple Creek Elementary — Grade 6 School Life

A self-contained HTML5 open-world Grade 6 school life game optimized for **iPhone, iPad, and 32-inch Android screens**, ready to publish directly on **GitHub Pages**.

## Highlights
- **Unified Global Campus Clock (Real-World UTC Synchronized)**: Derived deterministically from `Date.now()` so every student on iPhone, iPad, 32" Android, or PC worldwide experiences the exact same 20-real-minute school day (`08:00 AM–04:00 PM`) and daylight cycle, while each student's personal daily class itinerary and events remain uniquely randomized!
- **Shared Campus Multiplayer & Proximity Student Chat**: Other students appear live on the same campus with glowing green online halos; walk close (or tap them) to open **Live Proximity Chat** with quick English phrases or free typing! Works out of the box across saved student accounts & local tabs (`BroadcastChannel`), and supports **Global Cross-Device Sync** via an optional free Firebase Realtime Database URL in **👤 Accounts → Shared-Campus Multiplayer Sync**.
- **Permanent Upgrade-Safe Account Vault (`v4`)**: Automatically migrates and preserves 100% of existing student accounts (with a shadow backup vault) across every future version upgrade, remembers every device, and supports cross-device Save Codes.
- **Grand Campus (`4400 × 3000`), 12 Pass-Through Animals & World Map Geography**: 6 Knowledge Statues, 5 tree species, Olympic Swimming Pool, 2 playgrounds, 12 English-speaking wildlife animals, interactive **🗺️ World Map Geography Class**, pre-answer **Key Words (核心生词提示)** bar, Chinese question & answer translations on wrong answers, 12-instrument Music Museum & Theory Lab, randomized World Cuisine Canteen, and escalating PE Action Arena games with English bosses & auto-bell stop.

## Publish on GitHub Pages
1. Upload `index.html`, `README.md`, and `.nojekyll` to the root of a public GitHub repository.
2. Go to **Settings → Pages**, select **Deploy from a branch** (`main` / `/ (root)`), and click **Save**.

## Optional: Enable Live Cross-Device Shared Campus (iPhone + iPad + 32" Android Together)
1. Create a free project at Firebase Console and enable **Realtime Database** (start in test mode).
2. Copy your database URL (e.g., `https://your-school-default-rtdb.firebaseio.com`).
3. Open **👤 Accounts** in the game, paste the URL into **Shared-Campus Multiplayer Sync**, and click **Connect** on each device!
