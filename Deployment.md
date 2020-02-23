(This page is intended for cointop authors)

Release

```bash
git tag 1.x.x
make release

openssl dgst -sha256 1.x.x.tar.gz # for homebrew
```

Homebrew

- [github.com/Homebrew/homebrew-core/pulls](https://github.com/Homebrew/homebrew-core/pulls)
  - create a new pull request with updated url and sha256 in `Formula/cointop.rb`
  - `brew bump-formula-pr --url='https://github.com/miguelmota/cointop/archive/1.x.x.tar.gz' --sha256='abc...123' cointop`

Flatpak

- update version before creating release tag in `.flathub/com.github.miguelmota.Cointop.appdata.xml`
- [github.com/flathub/com.github.miguelmota.Cointop](https://github.com/flathub/com.github.miguelmota.Cointop)
  - update source url and sha256 to new revision archive
  - alternatively: update tag 

Snapcraft

- install [snapcraft](https://gist.github.com/miguelmota/6b76bb094526dd7d635b46a911116f84)
- `snapcraft login`
- run `make snap`

Copr

- get copr api key from [https://copr.fedorainfracloud.org/api/](https://copr.fedorainfracloud.org/api/) and save it to `~/.config/copr`
- update version and commit hash in `.rpm/cointop.spec`
- `make copr/install/cli`
- `make rpm/install/deps`
- `make copr/deploy`

AUR

- go to [https://aur.archlinux.org/packages/cointop/](https://aur.archlinux.org/packages/cointop/) and git clone AUR repo 
- update version and hash in `PKGBUILD` and `.SRCINFO` files and push (must be a maintainer to write)
- push to `ssh://aur@aur.archlinux.org/cointop.git`

FreeBSD

- Unfortunately the maintainers of the FreshPort [package](https://www.freshports.org/finance/cointop/) still haven't given me access to update it.