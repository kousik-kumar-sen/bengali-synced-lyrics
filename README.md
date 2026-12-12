# 🎵 Synced Lyrics Archive — Automated AI Pipeline

![Automated Pipeline](https://img.shields.io/badge/Pipeline-Fully%20Automated-2ea44f?style=flat-square)
![AI Alignment](https://img.shields.io/badge/AI%20Sync-Meta%20MMS__FA%20(CUDA)-76b900?style=flat-square)
![Agent](https://img.shields.io/badge/Trigger-AnythingLLM%20%40agent-0969da?style=flat-square)
![LRCLIB](https://img.shields.io/badge/Published%20to-LRCLIB%20API-ff69b4?style=flat-square)

A curated archive of timestamped `.lrc` synced lyrics for Bengali, Hindi, and multilingual songs—**generated, aligned, published, and archived by a custom local-first AI automation pipeline I built from scratch.**

---

## ⚙️ How My Automated System Works

Every entry in this repository is produced end-to-end from a single local agent command (`@agent log <Song>, <Artist>`):

1. **Agent Orchestration (AnythingLLM):** A custom Node.js agent skill triggers the local Python pipeline directly from chat.
2. **Studio Metadata & Audio Verification:** Queries official studio metadata and duration, then pulls matching studio audio via `yt-dlp` and `FFmpeg` (filtering out live/music-video intros).
3. **GPU Forced Alignment (Local AI):** Normalizes Bengali, Devanagari, and multilingual scripts with `uroman` and runs **Meta's MMS Forced Aligner (`MMS_FA`)** on a local NVIDIA RTX 3050 GPU to lock timestamps to exact vocal onsets.
4. **Direct LRCLIB API Publishing:** Solves LRCLIB's SHA-256 Proof-of-Work challenge automatically and publishes via `/api/publish`, making lyrics instantly live for Rainmeter, LRCGET, and desktop players.
5. **Automated GitHub Sync:** Archives only the clean `.lrc` file into `lyrics/`, updates the table below, and commits & pushes automatically (no copyrighted audio is ever stored or uploaded).

---

## 📜 Synced Lyrics Index

| Song | Artist | Album | Lyrics |
| :--- | :--- | :--- | :--- |
| Boba Tunnel | Anupam Roy | Chotushkone | [Download `.lrc`](lyrics/Boba%20Tunnel%20-%20Anupam%20Roy.lrc) |
| Ek Minute Er Chumu | Debraj Bhattacharya, Hooligaanism & Anirban Bhattacharya | Ek Minute Er Chumu - Single | [Download `.lrc`](lyrics/Ek%20Minute%20Er%20Chumu%20-%20Debraj%20Bhattacharya%2C%20Hooligaanism%20%26%20Anirban%20Bhattacharya.lrc) |
| Bodlabe Gotipath | Hooligaanism, Subhadeep Guha, Anirban Bhattacharya, Debraj Bhattacharya | Bodlabe Gotipath | [Download `.lrc`](lyrics/Bodlabe%20Gotipath%20-%20Hooligaanism%2C%20Subhadeep%20Guha%2C%20Anirban%20Bhattacharya%2C%20Debraj%20Bhattacharya.lrc) |
| Pujar Gaan (From "Hooligaanism") | Hooligaanism, Anirban Bhattacharya, Subhadeep Guha, Debraj Bhattacharya | Pujar Gaan (From "Hooligaanism") | [Download `.lrc`](lyrics/Pujar%20Gaan%20%28From%20Hooligaanism%29%20-%20Hooligaanism%2C%20Anirban%20Bhattacharya%2C%20Subhadeep%20Guha%2C%20Debraj%20Bhattacharya.lrc) |
| Nithur Monohor | Ishaan | Nithur Monohor | [Download `.lrc`](lyrics/Nithur%20Monohor%20-%20Ishaan.lrc) |
| Maa | Anirban Bhattacharya, Debraj Bhattacharya, Subhadeep Guha, Hooligaanism | Maa | [Download `.lrc`](lyrics/Maa%20-%20Anirban%20Bhattacharya%2C%20Debraj%20Bhattacharya%2C%20Subhadeep%20Guha%2C%20Hooligaanism.lrc) |
| Ashtami Te Tomar Paray | Chirkut, Debayan Banerjee, Srijita Mitra, Subham Mitra | Ashtami Te Tomar Paray | [Download `.lrc`](lyrics/Ashtami%20Te%20Tomar%20Paray%20-%20Chirkut%2C%20Debayan%20Banerjee%2C%20Srijita%20Mitra%2C%20Subham%20Mitra.lrc) |
| Trendy Gaaner Story | Chirkut, Debayan Banerjee, Srijita Mitra, Subham Mitra | Trendy Gaaner Story | [Download `.lrc`](lyrics/Trendy%20Gaaner%20Story%20-%20Chirkut%2C%20Debayan%20Banerjee%2C%20Srijita%20Mitra%2C%20Subham%20Mitra.lrc) |
| E Molat E Rajyopat | Debayan Banerjee, Srijita Mitra, Pralay Sarkar | E Molat E Rajyopat | [Download `.lrc`](lyrics/E%20Molat%20E%20Rajyopat%20-%20E%20Molat%20E%20Rajyopat.lrc) |
| Tor Sudhu Tor | Rupak Tiary, June Das | DeSu7 (Original Motion Picture Soundtrack) | [Download `.lrc`](lyrics/Tor%20Sudhu%20Tor%20-%20Rupak%20Tiary%2C%20June%20Das.lrc) |
| Tomar Ghore Bosot Kore | Rishi Panda | Tomar Ghore Bosot Kore | [Download `.lrc`](lyrics/Tomar%20Ghore%20Bosot%20Kore%20-%20Rishi%20Panda.lrc) |
| HARE KRISHNA | Fakira | HARE KRISHNA | [Download `.lrc`](lyrics/HARE%20KRISHNA%20-%20Fakira.lrc) |
| Pehli Pehli Baar Mohabbat Ki Hai (From "Sirf Tum") | Kumar Sanu, Alka Yagnik | 90S Love Songs | [Download `.lrc`](lyrics/Pehli%20Pehli%20Baar%20Mohabbat%20Ki%20Hai%20%28From%20Sirf%20Tum%29%20-%20Kumar%20Sanu%2C%20Alka%20Yagnik.lrc) |
| Tomorrow Is Mine (From "Panchayat Season 5") | Anurag Saikia, Abdon Mech | Panchayat Season 5 (Music from the Series) | [Download `.lrc`](lyrics/Tomorrow%20Is%20Mine%20%28From%20Panchayat%20Season%205%29%20-%20Anurag%20Saikia%2C%20Abdon%20Mech.lrc) |
| Chalte Chalte | Ishaan, Manohar Shetty, Pritha Mazumdar, Shweta Pandit, Sonali Bhatawdekar, Udbhav | Mohabbatein (Original Motion Picture Soundtrack) | [Download `.lrc`](lyrics/Chalte%20Chalte%20-%20Ishaan%2C%20Manohar%20Shetty%2C%20Pritha%20Mazumdar%2C%20Shweta%20Pandit%2C%20Sonali%20Bhatawdekar%2C%20Udbhav.lrc) |

---

## 🎧 Compatibility & Note
All `.lrc` files use standard UTF-8 encoding with `[mm:ss.xx]` timestamps and work out of the box with **Rainmeter (`SyncedLyrics`)**, **LRCGET**, **MusicBee**, **Foobar2000**, and any LRCLIB-powered player.
