(This page is intended for cointop authors)

Flatpak

- [github.com/flathub/com.github.miguelmota.Cointop](https://github.com/flathub/com.github.miguelmota.Cointop)
  - update source url and sha256 to new revision archive
  - alternatively: update tag 

Homebrew

- [github.com/Homebrew/homebrew-core/pulls](https://github.com/Homebrew/homebrew-core/pulls)
  - create a new pull request with updated url and sha256 

Snapcraft

- install [snapcraft](https://gist.github.com/miguelmota/6b76bb094526dd7d635b46a911116f84),
- `snapcraft login`
- run `make snap/build-and-deploy`

Copr

- get copr api key from [https://copr.fedorainfracloud.org/api/](https://copr.fedorainfracloud.org/api/) and save it to `~/.config/copr`
- `make copr/install/cli`
- `make rpm/install/deps`
- `make rpm/dirs`
- `make rpm/cp/specs`
- `make rpm/download VERSION=1.0.0` # update version
- `make rpm/build`
- `make copr/build` # this will submit a build to copr.fedorainfracloud.org

