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
pkgver='26.6.1'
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
    'daf8540e7ef035d5d93ed66e3fcbc24bb24916687b1986ce48b353515f3065c30fe99f47f6d0aacf41ff8311c99317a8840c09e2919c5545af2e46d7293852d1'
)
b2sums_aarch64=(
    '4c7fe2aeca045bc3318ca1b4c70aac4f4ee3144fe2e4e2c5ccfb73185ff214e20a16e07dc6a49717925a184fa0dea7d8bbe3e1ffee9535c3f3d97bffe2a80c6d'
)
package() {
    install -Dm755 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/xray && \
        install -Dm644 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/{geoip.dat,geosite.dat} && \
        install -dm755 "${pkgdir}"/usr/bin/ "${pkgdir}"/etc/xray/ && \
        ln -sf /usr/lib/xray-core/xray "${pkgdir}"/usr/bin/xray
}
