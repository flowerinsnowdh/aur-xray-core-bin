# SPDX-License-Identifier: GPL-3.0-or-later

# Copyright (C) 2026  flowerinsnow
# 
# This program is free software: you can redistribute it and/or modify
# it under the terms of the GNU General Public License as published by
# the Free Software Foundation, either version 3 of the License, or
# (at your option) any later version.
# 
# This program is distributed in the hope that it will be useful,
# but WITHOUT ANY WARRANTY; without even the implied warranty of
# MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
# GNU General Public License for more details.
# 
# You should have received a copy of the GNU General Public License
# along with this program.  If not, see <https://www.gnu.org/licenses/>.

pkgname='xray-core-bin'
pkgver='26.5.3'
pkgrel='1'
pkgdesc='XTLS/Xray-core. Xray, Penetrates Everything. Also the best v2ray-core. Where the magic happens. An open platform for various uses.'
arch=(
    'x86_64'
    'aarch64'
)
url='https://github.com/XTLS/Xray-core'
license=(
    'MPL-2.0'
)
depends=(
    'coreutils'
)
provices=(
    "xray-core=$pkgver"
)
conflicts=(
    "xray-core"
)
backup=(
    'etc/xray/'
)
source_x86_64=(
    "https://github.com/XTLS/Xray-core/releases/download/v${pkgver}/Xray-linux-64.zip"
)
source_aarch64=(
    "https://github.com/XTLS/Xray-core/releases/download/v${pkgver}/Xray-linux-arm64-v8a.zip"
)
b2sums_x86_64=(
    '1b7afef8e5677f06801344b8c1ba61c3694eb1f36e5b922546bdbca20d37a291bbd355496abb6d12e4381aad364fb88145751dec3ec3c752cc84bf257c2c90a9'
)
b2sums_aarch64=(
    '70993735801740f027676960ee5eb37e7a3f01bc91a0a191cc1b9a0328c1167c315c444f80b49feecddacb99af88ae724af949e31de8fb23b112e90639f9a200'
)
package() {
    install -Dm755 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/xray && \
        install -Dm644 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/{geoip.dat,geosite.dat} && \
        install -dm755 "${pkgdir}"/usr/bin/ "${pkgdir}"/etc/xray/ && \
        ln -sf /usr/lib/xray-core/xray "${pkgdir}"/usr/bin/xray
}
