# ManageAwards

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](./LICENSE)

A Discord giveaway bot built with **discord.js v14** slash commands and **MongoDB** persistence.

## Installation

```bash
git clone https://github.com/Aronshire/ManageAwards.git
cd ManageAwards
npm install
npm start
```

## Configuration

Before starting the bot, open `./src/config.js` and configure:

- Your **Discord Bot Token**
- Your **MongoDB URI** (MongoDB Atlas or a local MongoDB instance)

## Slash Commands

### `/giveaway` — Start a Giveaway

- **Usage:** `/giveaway channel time winner-count prize`
- **Example:** `/giveaway #awardchannel 10d 2 Discord Nitro`
- **Supported Durations:** `1s` (second), `1m` (minute), `1d` (day), `1y` (year)

![Giveaway Command](https://user-images.githubusercontent.com/64329332/188336471-b960a82d-7d37-4d4e-8413-0a6169d94e33.png)
![Giveaway Embed](https://user-images.githubusercontent.com/64329332/188336479-9d517618-e71b-420d-83a3-ab709fec3698.png)

### `/end` — End a Giveaway Early

- **Usage:** `/end giveaway-id`
- **Example:** `/end 6327984492`

![End Command](https://user-images.githubusercontent.com/64329332/188336548-c97f6052-b41e-441f-af6c-797a96963543.png)
![End Result](https://user-images.githubusercontent.com/64329332/188336552-69bb2948-45ca-4c73-9adc-77f29ad4924d.png)

### `/reroll` — Reroll Winner(s)

- **Usage:** `/reroll giveaway-id`
- **Example:** `/reroll 6327984492`

![Reroll Command](https://user-images.githubusercontent.com/64329332/188336570-faee0a77-4e2a-48b4-b6b8-60fae58b953c.png)
![Reroll Result](https://user-images.githubusercontent.com/64329332/188336577-2ce33d29-28ee-45f6-899d-e3dd22fd3815.png)

## Customizing Messages

You can customize embed strings via `options.messages` in `./src/commands/giveaway.js`:

```js
messages: {
    giveaway: "🎉🎉 **GIVEAWAY** 🎉🎉",
    giveawayEnded: "🎉🎉 **GIVEAWAY ENDED** 🎉🎉",
    timeRemaining: "Time remaining: **{duration}**!",
    inviteToParticipate: "Click the Enter button to participate!",
    participants: "Entries: {participants}",
    winMessage: "Congratulations, {winners}! You won **{prize}**!",
    embedFooter: "Giveaways",
    noWinner: "Giveaway cancelled, no valid participations.",
    hostedBy: "Hosted by: {user}",
    winners: "Winner(s): {winners}",
    endedAt: "Ended at",
}
```

To add custom template variables, extend `replaceMessage` in `./src/giveaway/index.js`.

## License

Released under the [MIT License](./LICENSE).
