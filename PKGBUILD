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
pkgver='26.5.9'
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
    '17afde191b19828a753f0159b89aa436e16572713e16a9715a3c230ea8051db5e7c4ff1a50edc0120fb89cdb4e031fed25a21969c943a0e6bcfeae397cc55a55'
)
b2sums_aarch64=(
    'b112a91bf62741bc27f95bd5cbb389f2f129df9ed495b9dfd65b52f4fc81284e293dce75b0fb688732371e96160890ee47de385e5135a313cba70df0d6ec81dc'
)
package() {
    install -Dm755 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/xray && \
        install -Dm644 -t "${pkgdir}"/usr/lib/xray-core/ "${srcdir}"/{geoip.dat,geosite.dat} && \
        install -dm755 "${pkgdir}"/usr/bin/ "${pkgdir}"/etc/xray/ && \
        ln -sf /usr/lib/xray-core/xray "${pkgdir}"/usr/bin/xray
}
