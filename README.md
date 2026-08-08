# PhpMetrics Homebrew tap

Homebrew formula for [PhpMetrics](https://www.phpmetrics.org), the static
analyzer for PHP.

```bash
brew tap phpmetrics/phpmetrics
brew install phpmetrics
```

Then:

```bash
phpmetrics --report-html=./report ./src
```

## About this repository

`Formula/phpmetrics.rb` is generated: it is mirrored automatically from
[PhpMetrics/PhpMetrics](https://github.com/PhpMetrics/PhpMetrics) every time a
release is promoted, by the `homebrew.yml` workflow there.

Send pull requests and issues to the main repository rather than here; changes
made directly to this repository are overwritten at the next release.

The formula installs the phar and depends on the `php` formula. Standalone
binaries (macOS, Linux, Windows) are attached to each
[GitHub release](https://github.com/PhpMetrics/PhpMetrics/releases) if you'd
rather not depend on a Homebrew PHP.
