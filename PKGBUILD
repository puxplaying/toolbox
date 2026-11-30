# Maintainer: Georg Wagner <puxplaying_at_gmail_dot_com>
# Maintainer: Mark Wagie <mark_at_manjaro_dot_org>
# Contributor: Chrysostomus <forum.manjaro.org/u/Chrysostomus>
# Contributor: konung-yaropolk <https://github.com/konung-yaropolk>

pkgname=bmenu
pkgver=0.26
pkgrel=1
pkgdesc="Bash scripts providing a collection of terminal applications in a simple UI"
arch=('any')
url="https://github.com/puxplaying/toolbox/"
license=('GPL-3.0-or-later')
depends=(
  'bash'
  'btop'
  'cmus'
  'cpupower'
  'dialog'
  'dmidecode'
  'findutils'
  'fontconfig'
  'fzf'
  'gawk'
  'inxi'
  'iputils'
  'lm_sensors'
  'ncdu'
  'pacman'
  'powertop'
  'pv'
  'sed'
  'sudo'
  'util-linux'
  'wget'
  'xorg-xinput'
)
optdepends=(
  'cmatrix: Enter The Matrix'
  'cups: Manage printers'
  'sane: Manage scanners'
  'meld: Diff operations'
  'mhwd: Manjaro Linux Hardware Detection'
  'pacui: Package Manager UI'
  '7zip: Fast 7z file compression with password protection'
  'pciutils: lspci based driver listing for archhw (optional, /sys works without it)'
  'translate-shell: CLI Translator'
  'simple-scan: Scanner GUI when xsane is not available'
  'xdg-utils: xdg-open in the touchpad menu'
  'ranger: File manager operations'
  'tar: Fast Tar file compression'
  'zstd: Fast Zstd file compression'
  'parted: Disk utility entry parted'
  'gptfdisk: Disk utility entries cgdisk and gdisk'
  'gparted: Graphical disk utility'
  'gnome-disk-utility: Disk utility entry gnome-disks'
  'nano: Editor fallback when EDITOR is unset and no vi/vim is installed'
  'lxinput: Touchpad configuration GUI in the touchpad menu'
  'testdisk: File recovery entry in the Setup menu'
  'mc: File manager fallback when ranger is not installed'
  'man-db: Man page entry in the touchpad menu and the package previews'
  'networkmanager: nmtui network UI in System & Settings entry 2'
  'netctl: wifi-menu network UI in System & Settings entry 2'
)
source=("$pkgname-$pkgver.tar.gz::$url/archive/$pkgver.tar.gz")
sha256sums=('c952483cf855ca305abc94153885b0cf6670ce626d78c00c5872b390c48577bb')

prepare() {
  cd "toolbox-$pkgver"

  # toolbox script conflicts with Arch extra toolbox package
  mv -f bin/toolbox "bin/$pkgname"
  sed -i "s/Exec=toolbox/Exec=$pkgname/g" toolbox.desktop
}

package () {
  cd "toolbox-$pkgver"
  install -Dm755 bin/* -t "$pkgdir/usr/bin/"
  install -Dm644 toolbox.desktop -t "$pkgdir/usr/share/applications/"
  install -Dm644 toolbox.png -t "$pkgdir/usr/share/pixmaps/"
}

