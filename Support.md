## Prerequisites

- Windows
  - Install Codecs like [K-Lite Codec Pack](https://codecguide.com/download_kl.htm)
- Linux
  - Install [Curl ](https://everything.curl.dev/get/linux)
  - Install [mpv media player](https://mpv.io/installation/)

---

__Audio not playing__
- [Windows] Install [K-Lite Codec Pack](https://codecguide.com/download_kl.htm) basic version is all you need.
- [Linux] Install [mpv](https://mpv.io/installation/)

__What does lite mode do__
- Reduce image quality to reduce memory usage.

__How to stop download__
- You can't currently, you will have to close the app.

__How to disable proxy__
- Clear the proxy input field.

__Proxy not working__
- Use HTTPS proxy, even then there are some limitation to accessing HTTPS domains

__Discover/Search is stalling__
- iTunes only allow you [20 requests per minute](https://affiliate.itunes.apple.com/resources/documentation/itunes-store-web-service-search-api/#:~:text=The%20Search%20API%20is%20limited%20to%20approximately%2020%20calls%20per%20minute%20(subject%20to%20change).)

__Can't find the podcast looking for__
- Recast use iTunes podcasts database, you can add direct RSS URL to subscription by modifying `Recast.json`, just make sure it follows iTunes XML RSS style.

__When Native Notification will be added__
- Recast aim to use only Sciter's features for cross-platform compatibility, so until Sciter add notification API Recast won't have notification.

---

__I have different issue__
- [Report it](https://github.com/MustafaHi/Recast/issues/new)