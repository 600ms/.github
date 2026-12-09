# Contributing to 600ms projects

Thanks for taking the time to contribute. These projects are small, and clear reports and focused changes are the most useful kind of help.

## Before you start

- Open an issue before a large change. It is easier to agree on the shape before code exists.
- For a bug, include the project and version, your operating system, the command or URL, and what you expected to happen.
- For a data problem, check the source first. OSRS Wiki data is maintained by the wiki community. Fix the wiki when the wiki is wrong, and open an issue here when a 600ms tool mishandles correct data.

## What we look for

- **Respectful API use.** Tools that fetch community data must send an honest contact `User-Agent`, cache responses, serialize requests, and stay within documented limits. Do not add scraping, browser automation, or a second path to the network.
- **Tests and docs.** Behavior changes need a test and an update to the relevant documentation.
- **Small surface.** Prefer one clear change over a broad refactor. Keep public contracts stable unless the change is explicitly about the contract.
- **Kindness.** Follow the [Code of Conduct](https://github.com/600ms/.github/blob/main/CODE_OF_CONDUCT.md).

## Security

Do not open a public issue for a security problem. Follow the [security policy](https://github.com/600ms/.github/blob/main/SECURITY.md).

## License

Each repository states its own license. By contributing, you agree that your contribution is licensed under that repository's license.
