# Maintainer: Petr Kracik <petrkr@petrkr.net>

pkgname=mpremote
pkgver=1.26.1
pkgrel=1
pkgdesc='This CLI tool provides an integrated set of utilities to remotely interact with and automate a MicroPython device over a serial connection'
arch=('any')
url='https://docs.micropython.org/en/latest/reference/mpremote.html'
license=('MIT')
depends=(
	'python-platformdirs'
	'python-pyserial'
)
# Because mpremote uses hatch-vcs to generate the version, we need to fetch
# the git repo (not the release tar).
source=(
  "git+https://github.com/micropython/micropython.git#tag=v$pkgver"
)
# Since we are referencing a stable tag, we can also provide its hash.
sha256sums=(
  'fa9730177c44636f4ec19fdec98bac83447508f40858fae88df5763e2e6d2a19'
)
makedepends=(
  'python-build'
  'python-hatch-requirements-txt'
  'python-hatch-vcs'
  'python-installer'
  'python-wheel'
)

build() {
    cd "micropython/tools/mpremote"
    python -m build --wheel --no-isolation
}

package() {
    cd "micropython/tools/mpremote"
    python -m installer --destdir="$pkgdir" dist/*.whl
}
