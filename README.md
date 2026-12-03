# chatudy for Claude

This repository is the plugin marketplace for chatudy. chatudy saves the concepts you choose from a conversation as notes and flashcards in topic decks, then brings them back one question at a time when they are due.

## Install

1. In Claude on the web or in the desktop app, open [your plugins](https://claude.ai/customize/plugins/yours) and choose **Add > Add marketplace**.
2. Enter `hatchlab-io/chatudy-plugins`.
3. Install **chatudy** from this marketplace, then choose **Connect** for the chatudy connector on the plugin's **Connectors** tab.
4. In the connector settings, choose **Sign in now** and **Use Claude's published identity**, then add it.

Claude then opens chatudy, where you sign in and approve what Claude may do with your library.

## Contents

- `plugins/chatudy`: the plugin. Its README explains what it does and what it sends to chatudy.
- `.claude-plugin/marketplace.json`: the marketplace that lists it.

Each chatudy release replaces the files here, so a change made directly in this repository does not last. Setup guide: https://chatudy.com/en/install. Help: https://chatudy.com/en/support. Privacy policy: https://chatudy.com/en/privacy. Terms: https://chatudy.com/en/terms.

## License

The files in this repository are available under the MIT License in [LICENSE](LICENSE). The license gives no permission to use the chatudy name or logo to identify other products.
