# Rank Studio

**A VALORANT profile preview for Windows x64. Coded by GHOSTY.**

[Download the latest installer](https://github.com/Penniedev/rank-studio-releases/releases/latest) · [Release history](https://github.com/Penniedev/rank-studio-releases/releases)

![Rank Studio Lookup showing results for a sample Riot ID](lookup.png)

## Get started

1. Open the latest release and download the file ending in `-x64-setup.exe`. Run it and open **Rank Studio**.
2. Choose a rank and division. Immortal and Radiant can also show a leaderboard position.
3. Open **Premier** to design a team badge, or **Friends** to create local profiles and simulated requests.
4. In **Lookup**, search by Riot ID to see a player’s card, level, rank and available Premier details. Choose **Save to Friends** to keep a local preview.

Lookup sends the Riot ID and optional API key to HenrikDev. A key entered in Studio stays in memory until you clear it or close the app.

You can preview a card without starting the game. **Friends** stays inside Studio. It doesn't add accounts or send invitations.

## Temporary display

With VALORANT open in the lobby, refresh the session and check the account name. **Review rank** shows the change before **Apply once** sends a single presence update. Friends may see it. The game decides which fields appear. Competitive rank, MMR and team membership stay unchanged.

Use **Restore** before switching accounts. Closing Studio normally also attempts cleanup. Keep the app open if it asks you to retry.

## Updates

Studio checks this repository at startup and verifies new downloads with its built-in update key. Choose **Updates** to check manually or **Install and restart** when ready. The `.sig` and `latest.json` files are for the updater. The installer has no Windows Authenticode publisher certificate.

The app stores virtual profiles locally. Cosmetic artwork loads from [VALORANT-API](https://valorant-api.com/). Activity history lasts for the current session.

---

Independent project by GHOSTY. VALORANT and its artwork belong to Riot Games. Riot Games does not endorse this project. [Font licenses](licenses/)
