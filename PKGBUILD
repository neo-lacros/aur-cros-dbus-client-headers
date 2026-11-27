# Maintainer: Shadichy <shadichy@blisslabs.org>

pkgname=cros-dbus-client-headers
pkgver=0.0.1
pkgrel=1
pkgdesc='Generated ChromiumOS D-Bus client proxy/mock headers and pkg-config metadata'
arch=('any')
url='https://chromium.googlesource.com/chromiumos/platform2'
license=('BSD-3-Clause')
provides=(
  'libdebugd-client'
  'libsession_manager-client'
  'libpower_manager-client'
  'libshill-dbus-client'
  'libshill-client'
  'libpatchpanel-client'
  'libtpm_manager-client'
  'libml-client'
)
depends=('cros-libchrome' 'cros-system-api' 'dbus')
optdepends=('cros-libbrillo: brillo headers needed at compile time when consuming the generated proxies')
makedepends=('cros-dbus-bindings' 'git')
options=('!lto')

_license_sha256='d20e000b94db73939f262badd4994a6451c7f61ddd192e13c90f48399af2c9c6'
_local_src_dir=""

_resolve_local_src() {
  _local_src_dir=""
  [[ -n "${CROS_LOCAL_SRC:-}" ]] || return 0

  local _candidate
  for _candidate in \
    "${CROS_LOCAL_SRC}/tree/src/platform2" \
    "${CROS_LOCAL_SRC}/src/platform2" \
    "${CROS_LOCAL_SRC}/platform2" \
    "${CROS_LOCAL_SRC}"; do
    if [[ -f "${_candidate}/debugd/dbus_bindings/dbus-service-config.json" ]]; then
      _local_src_dir="${_candidate}"
      return 0
    fi
  done
}

_resolve_local_src
if [[ -n "${_local_src_dir}" ]]; then
  source=('LICENSE')
  sha256sums=("${_license_sha256}")
else
  source=(
    "platform2::git+https://chromium.googlesource.com/chromiumos/platform2.git#branch=main"
    'LICENSE'
  )
  sha256sums=('SKIP' "${_license_sha256}")
fi

prepare() {
  local _src_dir="${srcdir}/platform2"

  _resolve_local_src
  if [[ -n "${_local_src_dir}" ]]; then
    _src_dir="${_local_src_dir}"
  fi

  rm -rf "${srcdir}/work"
  mkdir -p "${srcdir}/work"

  tar -C "${_src_dir}" -cf - \
    debugd login_manager power_manager shill patchpanel tpm_manager ml |
    tar -C "${srcdir}/work" -xf -
}

build() {
  set -euo pipefail

  local _upstream_generator
  _upstream_generator="$(command -v go-generate-chromeos-dbus-bindings)" || {
    printf 'ERROR: go-generate-chromeos-dbus-bindings not found (install cros-dbus-bindings)\n' >&2
    return 1
  }

  mkdir -p "${srcdir}/bin"
  cat > "${srcdir}/bin/generate-chromeos-dbus-bindings" <<EOF
#!/bin/sh
exec "${_upstream_generator}" "\$@"
EOF
  chmod 755 "${srcdir}/bin/generate-chromeos-dbus-bindings"
  export PATH="${srcdir}/bin:${PATH}"

  local _generator
  _generator="$(command -v generate-chromeos-dbus-bindings)" || {
    printf 'ERROR: generate-chromeos-dbus-bindings wrapper is not on PATH\n' >&2
    return 1
  }

  local _src_dir="${srcdir}/work"
  local _out_dir="${srcdir}/out"
  local _pc_dir="${srcdir}/pc"

  _gen() {
    local _config="$1"
    local _proxy="$2"
    local _mock="$3"
    local _proxy_path="$4"
    shift 4

    mkdir -p "$(dirname "${_proxy}")" "$(dirname "${_mock}")"

    local -a _args=()
    if [[ -n "${_config}" ]]; then
      _args+=("-service-config=${_config}")
    fi
    _args+=(
      "-proxy=${_proxy}"
      "-mock=${_mock}"
      "-proxy-path-for-mocks=${_proxy_path}"
    )

    "${_generator}" "${_args[@]}" "$@"
  }

  _write_pc() {
    local _pc_name="$1"
    local _pc_desc="$2"
    local _pc_cflags="$3"

    cat > "${_pc_dir}/${_pc_name}.pc" <<EOF
Name: ${_pc_name}
Description: ${_pc_desc}
Version: ${pkgver}
Requires:
Requires.private:
Libs:
Libs.private:
Cflags: ${_pc_cflags}
EOF
  }

  rm -rf "${_out_dir}" "${_pc_dir}"
  mkdir -p "${_pc_dir}"

  _gen "${_src_dir}/debugd/dbus_bindings/dbus-service-config.json" \
    "${_out_dir}/debugd/dbus-proxies.h" \
    "${_out_dir}/debugd/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/debugd/dbus_bindings/org.chromium.debugd.xml"

  _gen "${_src_dir}/login_manager/dbus_bindings/dbus-service-config.json" \
    "${_out_dir}/session_manager/dbus-proxies.h" \
    "${_out_dir}/session_manager/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/login_manager/dbus_bindings/org.chromium.SessionManagerInterface.xml"

  _gen "${_src_dir}/power_manager/dbus_bindings/dbus-service-config.json" \
    "${_out_dir}/power_manager/dbus-proxies.h" \
    "${_out_dir}/power_manager/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/power_manager/dbus_bindings/org.chromium.PowerManager.xml"

  _gen "${_src_dir}/shill/dbus_bindings/dbus-service-config.json" \
    "${_out_dir}/shill/dbus-proxies.h" \
    "${_out_dir}/shill/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.Device.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.IPConfig.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.Manager.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.Profile.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.Service.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.Task.dbus-xml" \
    "${_src_dir}/shill/dbus_bindings/org.chromium.flimflam.ThirdPartyVpn.dbus-xml"

  _gen "${_src_dir}/tpm_manager/common/dbus_bindings/dbus-service-config.json" \
    "${_out_dir}/tpm_manager/dbus-proxies.h" \
    "${_out_dir}/tpm_manager/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/tpm_manager/common/dbus_bindings/org.chromium.TpmManager.xml"

  _gen "" \
    "${_out_dir}/ml/dbus-proxies.h" \
    "${_out_dir}/ml/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/ml/dbus_bindings/org.chromium.MachineLearning.AdaptiveCharging.xml"

  _gen "${_src_dir}/patchpanel/dbus_bindings/patchpanel-dbus-service-config.json" \
    "${_out_dir}/patchpanel/dbus-proxies.h" \
    "${_out_dir}/patchpanel/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/patchpanel/dbus_bindings/org.chromium.patchpanel.xml"

  _gen "${_src_dir}/patchpanel/dbus_bindings/socketservice-dbus-service-config.json" \
    "${_out_dir}/socketservice/dbus-proxies.h" \
    "${_out_dir}/socketservice/dbus-proxy-mocks.h" \
    dbus-proxies.h \
    "${_src_dir}/patchpanel/dbus_bindings/org.chromium.socketservice.xml"

  _write_pc 'libdebugd-client' \
    'ChromiumOS debugd D-Bus client proxy headers' \
    '-I/usr/include/debugd-client'
  _write_pc 'libsession_manager-client' \
    'ChromiumOS session manager D-Bus client proxy headers' \
    '-I/usr/include/session_manager-client'
  _write_pc 'libpower_manager-client' \
    'ChromiumOS power manager D-Bus client proxy headers' \
    '-I/usr/include/power_manager-client'
  _write_pc 'libshill-client' \
    'ChromiumOS shill D-Bus client handwritten headers' \
    '-I/usr/include/shill-client'
  _write_pc 'libshill-dbus-client' \
    'ChromiumOS shill D-Bus generated proxy and mock headers' \
    '-I/usr/include/shill-dbus-client -I/usr/include/shill-client -I/usr/include'
  _write_pc 'libpatchpanel-client' \
    'ChromiumOS patchpanel D-Bus client headers' \
    '-I/usr/include/chromeos -I/usr/include/patchpanel-client'
  _write_pc 'libtpm_manager-client' \
    'ChromiumOS tpm_manager D-Bus client proxy headers' \
    '-I/usr/include/tpm_manager-client'
  _write_pc 'libml-client' \
    'ChromiumOS machine learning D-Bus client proxy headers' \
    '-I/usr/include/ml-client'

  _write_pc 'libdebugd-client-test' \
    'ChromiumOS debugd D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/debugd-client-test'
  _write_pc 'libsession_manager-client-test' \
    'ChromiumOS session manager D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/session_manager-client-test'
  _write_pc 'libpower_manager-client-test' \
    'ChromiumOS power manager D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/power_manager-client-test'
  _write_pc 'libshill-client-test' \
    'ChromiumOS shill D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/shill-client-test'
  _write_pc 'libtpm_manager-client-test' \
    'ChromiumOS tpm_manager D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/tpm_manager-client-test'
  _write_pc 'libml-client-test' \
    'ChromiumOS machine learning D-Bus client proxy and mock headers (test)' \
    '-I/usr/include/ml-client-test'
}

package() {
  local _name
  for _name in debugd session_manager power_manager shill tpm_manager ml; do
    install -Dm644 "${srcdir}/out/${_name}/dbus-proxies.h" \
      "${pkgdir}/usr/include/${_name}-client/${_name}/dbus-proxies.h"
    install -Dm644 "${srcdir}/out/${_name}/dbus-proxy-mocks.h" \
      "${pkgdir}/usr/include/${_name}-client/${_name}/dbus-proxy-mocks.h"
    install -Dm644 "${srcdir}/out/${_name}/dbus-proxies.h" \
      "${pkgdir}/usr/include/${_name}-client-test/${_name}/dbus-proxies.h"
    install -Dm644 "${srcdir}/out/${_name}/dbus-proxy-mocks.h" \
      "${pkgdir}/usr/include/${_name}-client-test/${_name}/dbus-proxy-mocks.h"
  done

  install -Dm644 "${srcdir}/out/shill/dbus-proxies.h" \
    "${pkgdir}/usr/include/shill-dbus-client/shill/dbus-proxies.h"
  install -Dm644 "${srcdir}/out/shill/dbus-proxy-mocks.h" \
    "${pkgdir}/usr/include/shill-dbus-client/shill/dbus-proxy-mocks.h"

  install -Dm644 "${srcdir}/out/patchpanel/dbus-proxies.h" \
    "${pkgdir}/usr/include/patchpanel-client/patchpanel/dbus-proxies.h"
  install -Dm644 "${srcdir}/out/patchpanel/dbus-proxy-mocks.h" \
    "${pkgdir}/usr/include/patchpanel-client/patchpanel/dbus-proxy-mocks.h"
  install -Dm644 "${srcdir}/out/socketservice/dbus-proxies.h" \
    "${pkgdir}/usr/include/patchpanel-client/socketservice/dbus-proxies.h"
  install -Dm644 "${srcdir}/out/socketservice/dbus-proxy-mocks.h" \
    "${pkgdir}/usr/include/patchpanel-client/socketservice/dbus-proxy-mocks.h"

  install -Dm644 "${srcdir}/work/shill/dbus/client/client.h" \
    "${pkgdir}/usr/include/shill/dbus/client/client.h"
  install -Dm644 "${srcdir}/work/shill/dbus/client/fake_client.h" \
    "${pkgdir}/usr/include/shill/dbus/client/fake_client.h"

  install -d "${pkgdir}/usr/include/chromeos/patchpanel/dbus"
  sed '/.pb.h/! s|patchpanel/|chromeos/patchpanel/|g' \
    "${srcdir}/work/patchpanel/dbus/client.h" \
    > "${pkgdir}/usr/include/chromeos/patchpanel/dbus/client.h"
  chmod 644 "${pkgdir}/usr/include/chromeos/patchpanel/dbus/client.h"
  grep -Fq 'chromeos/patchpanel/' \
    "${pkgdir}/usr/include/chromeos/patchpanel/dbus/client.h"

  sed '/.pb.h/! s|patchpanel/|chromeos/patchpanel/|g' \
    "${srcdir}/work/patchpanel/dbus/fake_client.h" \
    > "${pkgdir}/usr/include/chromeos/patchpanel/dbus/fake_client.h"
  chmod 644 "${pkgdir}/usr/include/chromeos/patchpanel/dbus/fake_client.h"
  grep -Fq 'chromeos/patchpanel/' \
    "${pkgdir}/usr/include/chromeos/patchpanel/dbus/fake_client.h"
  grep -Fq '#include "chromeos/patchpanel/dbus/client.h"' \
    "${pkgdir}/usr/include/chromeos/patchpanel/dbus/fake_client.h"

  install -Dm644 "${srcdir}/pc/libdebugd-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libdebugd-client.pc"
  install -Dm644 "${srcdir}/pc/libsession_manager-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libsession_manager-client.pc"
  install -Dm644 "${srcdir}/pc/libpower_manager-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libpower_manager-client.pc"
  install -Dm644 "${srcdir}/pc/libshill-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libshill-client.pc"
  install -Dm644 "${srcdir}/pc/libshill-dbus-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libshill-dbus-client.pc"
  install -Dm644 "${srcdir}/pc/libpatchpanel-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libpatchpanel-client.pc"
  install -Dm644 "${srcdir}/pc/libtpm_manager-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libtpm_manager-client.pc"
  install -Dm644 "${srcdir}/pc/libml-client.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libml-client.pc"
  install -Dm644 "${srcdir}/pc/libdebugd-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libdebugd-client-test.pc"
  install -Dm644 "${srcdir}/pc/libsession_manager-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libsession_manager-client-test.pc"
  install -Dm644 "${srcdir}/pc/libpower_manager-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libpower_manager-client-test.pc"
  install -Dm644 "${srcdir}/pc/libshill-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libshill-client-test.pc"
  install -Dm644 "${srcdir}/pc/libtpm_manager-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libtpm_manager-client-test.pc"
  install -Dm644 "${srcdir}/pc/libml-client-test.pc" \
    "${pkgdir}/usr/lib/pkgconfig/libml-client-test.pc"

  install -Dm644 "${srcdir}/LICENSE" \
    "${pkgdir}/usr/share/licenses/${pkgname}/LICENSE"
}
