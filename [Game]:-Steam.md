首先截至(2026-8-19), snap上的steam依旧是 x86 32bit ELF通过FEX转译的, 只认x86 proton, 必须换原生arm64客户端才能配arm64 proton. 目前可以去官方cdn下载
```shell
LATEST_ZIPFILE=$(curl -s https://client-update.steamstatic.com/steam_client_publicbeta_linuxarm64 | grep -E '"file"[[:space:]]+"bins_linuxarm64_linuxarm64.zip' | cut -d '"' -f4)
curl -o ~/Downloads/bins_linuxarm64_linuxarm64.zip "https://client-update.steamstatic.com/${LATEST_ZIPFILE}"
```