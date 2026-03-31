# Drivee Social Media Agent — Workflow Documentation

Last updated: 2026-03-30 | Project: Drivee (Toronto parking & ticket app)

## Overview
Automates creation and distribution of a 9-second cinematic viral video for Drivee across X, Instagram, YouTube Shorts, and Facebook.

## Assets
- Video: Drivee_App_Ad_Generation.mp4 (9s, 9:16 vertical, ~6MB)
- Google Drive: https://drive.google.com/drive/folders/1dBAVjjDQixsihvqFiMHkYy2LxkKZhYyM
- Facebook Page: https://www.facebook.com/profile.php?id=100088686670103
- Website: quiteworld.com

## STEP 1 — Generate Video Prompt (ChatGPT)
URL: https://chat.openai.com
Prompt: 9-second cinematic Drivee video, Toronto urban vibe, pain→solution→relief arc, vertical 9:16 for TikTok/Reels.
Logic: Save best prompt. Regenerate up to 3x if weak.

## STEP 2 — Generate Video (Gemini Veo)
URL: https://gemini.google.com | Login: eugen@azxa.io
Settings: ~9 seconds, vertical 9:16, cinematic/realistic
Generate 3-5 versions. Pick best based on hook quality in first 2 seconds.

## STEP 3 — Save to Google Drive
Folder: https://drive.google.com/drive/folders/1dBAVjjDQixsihvqFiMHkYy2LxkKZhYyM
Naming: drivee-video-[date]-v1.mp4

## STEP 4 — Post on X (Twitter)
URL: https://x.com/home
Caption:
  Got a parking ticket in Toronto?
  Drivee helps you: Track deadlines | Avoid late fees | Scan tickets with AI | Find free parking
  Try it: quiteworld.com
  #Toronto #Parking #Drivee

## STEP 5 — Instagram Reel
URL: https://www.instagram.com/
Flow: Create → Upload → Crop → Edit → New reel → type caption → Share
Caption: Toronto drivers 🚗 Stop overpaying. Drivee: avoid fees, scan tickets, find parking. #Toronto #Parking #Drivee #TorontoLife
⚠️ file_upload CDP blocked by UWP sandbox — open native picker and let user select file manually.

## STEP 6 — YouTube Shorts
URL: https://www.youtube.com/
Title: Stop Overpaying Parking Tickets (Toronto Hack)
Description: Drivee helps Toronto drivers avoid late fees, scan tickets, and find free parking. Try it: quiteworld.com
Tags: Toronto parking, parking ticket, avoid fines, Drivee app
Settings: Not Made for Kids → Public → Publish
⚠️ YouTube Studio "Next" button JS fix:
  Array.from(document.querySelectorAll('button,[role="button"]')).find(b=>b.textContent.trim()==='Next')?.click();

## STEP 7 — Facebook
URL: https://www.facebook.com/profile.php?id=100088686670103
Flow: "What's on your mind?" → Add Photo/Video → upload → caption → Next → Post
Caption: If you drive in Toronto, this will save you money. Drivee helps: avoid late fees, scan tickets with AI, find free parking. Try: quiteworld.com
⚠️ Facebook composer text fix: find ref → left_click ref → ctrl+a → Delete → type
⚠️ Next button JS fix: same as YouTube above.

## STEP 8 — Optimization Loop
Check views after 2-6 hours. If weak → regenerate with stronger hook (ticket stress in first 2 sec, clear money loss visual).

## Pro Tips
- First 2 seconds = EVERYTHING (ticket stress immediately)
- Sequence: ticket → money loss → Drivee solves it
- Keep text overlays BIG and minimal
- Toronto visuals (CN Tower, TTC, rainy streets) = higher conversion
- 9:16 vertical format required for all platforms

## Results (2026-03-30)
- Instagram: Reel published successfully ✅
- YouTube: https://youtu.be/i1DI9PrBSwA ✅
- Facebook: Published on Drivee.ca page ✅
