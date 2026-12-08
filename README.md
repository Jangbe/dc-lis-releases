# dc-lis-releases

Hanya rilis DC-LIS, tanpa source code. Setiap tag `v*` di repo source membangun dan mengunggah ke [Releases](../../releases):

- `dclis-linux-amd64`: binary Linux
- `dclis-windows-amd64.exe`: binary Windows
- `dclis-tenant`: script untuk server cloud
- `SHA256SUMS`: checksum semua file di atas

Di server cloud, pasang rilis dengan `sudo dclis-tenant deploy v1.2.0` (atau `latest`). Token-nya cukup fine-grained token dengan akses Contents: read-only ke repo ini saja.
