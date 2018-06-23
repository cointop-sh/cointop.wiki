(This page is intended for cointop authors)

Flatpak

- [github.com/flathub/com.github.miguelmota.Cointop](https://github.com/flathub/com.github.miguelmota.Cointop)
  - update source url and sha256 to new revision archive

Homebrew

- [github.com/Homebrew/homebrew-core/pulls](https://github.com/Homebrew/homebrew-core/pulls)
  - create a new pull request with updated url and sha256 

Snapcraft

- install [snapcraft](https://gist.github.com/miguelmota/6b76bb094526dd7d635b46a911116f84),
- `snapcraft login`
- run `make snap/build-and-deploy`

Copr

- get copr api key from [https://copr.fedorainfracloud.org/api/](https://copr.fedorainfracloud.org/api/) and save it to `~/.config/copr`