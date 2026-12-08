**[EN](README.en.md) | [RU](README.ru.md)**

This repository contains up-to-date server lists for [**LSB (Launcher & Server Browser)**](https://ongg.net/threads/183/), a program for playing Counter-Strike 1.6.

It serves as a centralized data source that lets LSB clients always have access to a fresh list of game servers without manual updates.

## Repository Contents

The repository includes four main text files.

### ms.txt

The main server list. It contains the addresses of active Counter-Strike 1.6 game servers in the format `Host:Port`.

- **Purpose:** used by LSB clients to populate the "Internet" tab with up-to-date servers.
- **Updates:** the file is updated regularly to add new servers and remove inactive ones. It is also updated automatically every 15 minutes (if there are changes).
- **How do I add my server?** Follow this [link](https://ongg.net/ms/add) and read the instructions on the page.

### rating.txt

A list of popular Counter-Strike 1.6 game servers in the format `Host:Port Rating_Points`.

- **Purpose:** used by LSB clients to populate the "Rating" tab with popular servers chosen by LSB users.
- **Updates:** the file is updated automatically every day. The more people use LSB to play on your server, the more popular it becomes.

### sort.txt

A list of promoted Counter-Strike 1.6 game servers in the format `Host:Port Position #HEXColor`.

- **Purpose:** used by LSB clients to populate the "Internet" tab with promoted servers added by game server administrators.
- **Updates:** the file is updated automatically every 15 minutes (if there are changes).
- **How do I add my server?** Follow this [link](https://ongg.net/ms/add) and read the instructions on the page.
- **Where do I get a promo code?** A promo code can be purchased or obtained for free. Send a direct message on [Telegram](https://t.me/erjan62) or [ONGG](https://ongg.net/root/).

### blacklist.txt

A list of servers that have been excluded from the main list.

- **Purpose:** used to filter out unwanted, unstable, and fake servers, servers without FastDL, and mirror servers. This improves the quality of the main list provided in `ms.txt`.
- **Updates:** the file is updated after Issues are reviewed, as well as after complaints from the ONGG community.

## Contributing

This repository is maintained by the community to keep the server lists up to date. If you would like to suggest changes (for example, to add a new popular server or report one that is not working), please open an Issue in this repository.
