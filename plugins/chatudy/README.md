# chatudy

Keep learning with AI. chatudy keeps track of what to review.

chatudy saves the concepts you choose from a conversation as notes and flashcards in topic decks, then brings them back one question at a time when they are due. Your own rating of each answer sets the next review.

## Use it

After you install the plugin, choose Connect for the chatudy connector on the plugin's Connectors tab. In the connector settings, choose Sign in now and Use Claude's published identity. Claude then asks you to sign in to chatudy and approve what Claude may do with your library.

- "Save what I just learned as cards"
- "Let's study this topic and save notes as we go"
- "Quiz me on the cards due today"
- "End the study session"

When a question is due, chatudy shows the front of the card. Ask to see the answer, then rate how well you recalled it. You can also review and edit your cards in your chatudy library on the web.

## Data

The plugin connects to chatudy at https://chatudy.com/mcp and to no other server. Claude sends chatudy short notes and cards in these cases:

- You ask Claude to save something. Claude sends the points you chose.
- You start a study session, or call chatudy with a study question, which starts one. Until the session ends, Claude also saves the words, expressions and concepts you ask about, without asking each time. Claude is told to say so when the session starts.

To stop, say "End the study session" or "Stop saving". The plugin tells Claude to send only what you are learning, not messages about other things or the conversation itself. A graph, diagram or photo already discussed can be attached to a card that needs it. An image you upload is sent only when you ask to save that image.

When you review or edit cards, Claude sends your ratings and changes, and chatudy sends Claude the card content and results your permissions cover. Claude also receives a code that identifies your chatudy account and, when it checks your connection, your plan, its status and period, and this month's card counts.

The skills in this plugin are instructions for Claude and run no code. You can disconnect from your chatudy account settings or from Claude's connector settings. Setup guide: https://chatudy.com/en/install. Help: https://chatudy.com/en/support. Privacy policy: https://chatudy.com/en/privacy. Terms: https://chatudy.com/en/terms.

## License

The files in this plugin are available under the MIT License in LICENSE. The license gives no permission to use the chatudy name or logo to identify other products.
