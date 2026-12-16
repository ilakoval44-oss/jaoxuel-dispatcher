# Jaoxuel's Dispatcher: Privacy Policy

Last updated: December 2026

Jaoxuel's Dispatcher is a system monitor for Windows. It has no accounts, no ads and no analytics.
The developer does not collect or sell any data.

## What stays on your PC
CPU, GPU, memory, disk and network readings, the process list, FPS, game sessions and all settings
are read and stored only on your computer (in the app's folder or in `%LOCALAPPDATA%\JaoxuelDispatcher`).

## What goes over the internet, and only when you use the feature
- **Weather:** the city names you choose are sent to Open-Meteo (open-meteo.com) to get the forecast.
- **Connection quality and speed test:** small test requests to public servers (for example Cloudflare speed test).
- **Chat, friends and statuses (optional):** your nickname, avatar (a letter, an emoji or a small photo you pick),
  messages, pictures you send in chats, groups you create or join, and your friend list are stored in a
  Firebase Realtime Database (Google) so other users and your friends can see them. Messages in the general chat
  are visible to everyone who uses the app; direct messages and groups are meant only for their members.
  If you enable it, friends also see a short status: the game you play, PC load, your favorite games (by play time)
  and, only after you allow "Friends see my PC", your hardware (processor, graphics card, memory) and live load.
  "Private profile" in your profile hides games and PC from friends completely. You can block people and report
  messages. To have your data deleted, contact us (below).
- **AI assistant (optional):** the messages you type in the AI window are sent to Google Gemini
  using **your own** API key, together with a short summary of the current PC load (CPU, GPU, memory,
  top programs) so it can answer questions about your computer. Pictures are sent only when you paste them.
  If you choose Claude in Settings > AI, the same goes to Anthropic (api.anthropic.com) with your own Anthropic key
  instead, and Anthropic's terms apply. Questions to Jao over a game are sent the same way.
  The key and your chat history (folder `ai_chats`) are stored only on your PC; delete a chat in the AI window
  to remove it. Google's terms apply to that request.
- **Phone page (optional):** works only inside your local network, protected by a one-time code.

## Contact
Questions or deletion requests: open an issue at https://github.com/ilakoval44-oss/jaoxuel-dispatcher
