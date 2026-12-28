# Bonfire privacy notice for Gaming Studio

Effective December 27, 2026. The Gaming Studio administrator operates Bonfire and handles privacy requests at [timmythomann@gmail.com](mailto:timmythomann@gmail.com).

Bonfire helps Discord members organize games and listen to Fire Radio. Cinder is an optional AI feature. You can use Bonfire without asking Cinder anything.

## What goes where

- Discord delivers your commands and interactions to Bonfire. Bonfire uses server, channel, message and member identifiers to check access, route replies and update cards. Other people with channel access can see public posts. Discord manages its own copies under [Discord’s privacy policy](https://discord.com/privacy).
- Ready Checks and parties use game details, times, preferences, hosts, responses and group membership. Bonfire saves these records so sessions can survive restarts. An optional full-group alert goes to the host by DM. Older versions retain closed records. Starting with the Cinder 5.0 update, cleanup runs at startup and about every 15 seconds while online. It removes closed Ready Checks and disbanded parties from the active database once their final Discord updates are resolved, including older finalized records. Records awaiting retries remain until resolved. Open parties remain until disbanded.
- Empty Chair saves the invitation, participants and expiry. Hidden invitations hide the host on the public card. A match reveals participants to each other. Bonfire removes closed invitations during cleanup.
- Fire Radio uses voice membership and playback state to manage the listening session. It requests audio from external music hosts. It does not record members’ voices.
- [FadeHost](https://www.fadehost.com/privacy/) hosts the deployed bot, files and operational logs. Local testing uses separate storage. Removing a local record does not change the hosted copy.

## Optional AI questions

In enabled channels, choosing Yes to share in `/ask` sends your question to [Groq](https://console.groq.com/docs/your-data) with Cinder’s instructions and style settings. Only you see the slash reply in Discord. A direct mention followed by “ask Groq” and a question sends that question to Groq and posts the answer publicly. The AI may make mistakes. Leave out private information, credentials and other people’s messages.

Bonfire does not add your Discord identifiers or surrounding conversation to the AI request. Anything you type into the question itself is part of the request. Cinder does not save a transcript or train models. The operator has enabled Groq’s Inference APIs Zero Data Retention setting for this service. Groq still collects usage metadata.

Cinder uses the server ID to locate its encrypted settings and usage record. Channel configuration and assistant style persist across restarts. Daily member and request identifiers, timestamps and usage counts limit abuse and prevent duplicate replies. They clear from active state within a minute of midnight UTC while running or on the next enabled startup. Channel settings and provider cooldowns persist separately from the daily reset.

## Reports, corrections and deletion

Backups and operational logs may outlast active records. The operator checks relevant copies when handling requests. Visiting this notice on GitHub Pages is subject to [GitHub’s privacy statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

Email [timmythomann@gmail.com](mailto:timmythomann@gmail.com) privately to report a problem, request a copy, correct information or ask for deletion. You can also find this address with `/report`. Include the affected feature and approximate time. Never send passwords or API keys. The operator will verify the request, respond privately and address applicable stored copies. Removing application data does not remove public Discord posts automatically.
