## Checklist for releases

### Tag and sign

```sh
git tag -a -s $VERSION_TAG $COMMIT
git push upstream $VERSION_TAG
```

Please keep the git tag message consistent. See `git show 3.1.3.1`
for an example.

Note: user name and email in Git must match name and email in GPG.

### Build Windows and macOS packages

#### Windwos package

```sh
cd electrum-ftc
docker build -t electrum-image .
docker run --rm --detach --name tmp_electrum -i electrum-image
docker cp tmp_electrum:/contrib/build-wine/dist .
docker stop tmp_electrum
ls ./dist
```

#### macOS package

`./make_osx` and hope for the best :)

### Sign all binaries

```sh
cd dist
sha256sum electrum-ftc-3.*.{exe,dmg} > SHA256SUMS
gpg --output SHA256SUMS.sign --detach-sign SHA256SUMS
```

Verification can be done using these commands:

```sh
sha256sum -c SHA256SUMS
gpg --verify SHA256SUMS.sign SHA256SUMS
```

### Upload image to Github's release page

On the [release page](https://github.com/Feathercoin-Foundation/electrum-ftc/releases)
create a new release based on the new tag and upload the following files

* `electrum-ftc-$VERSION-portable.exe`
* `electrum-ftc-$VERSION-setup.exe`
* `electrum-ftc-$VERSION-standalone.exe`
* `electrum-ftc-$VERSION.dmg`
* `SHA256SUMS`
* `SHA256SUMS.sign`

Don't forget to publish the release ;)

### Update current_release branch

The `current_release` branch is used by Linux users to install
directly from GitHub using pip.

```sh
git push upstream +$COMMIT:current_release
```

Note: GitHub doesn't allow to overwrite the default branch. Temporarily
choose a different branch to be the default branch to allow overwriting
`current_release`.

### Testing

Ask testing team to go through the testing script.

### Update links

Update download links on [feathercoin.com](https://feathercoin.com/#wallets).

### Announce

1. Announce on [t.me/FeathercoinSecurity](t.me/FeathercoinSecurity)

1. Forward above message to other relevant Telegram groups

1. Write blog post

1. Tweet about blog post

1. Share link to above tweet in relevant Telegram groups but *not*
   in FeathercoinSecurity
