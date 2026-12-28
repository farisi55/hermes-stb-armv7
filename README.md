# Hermes Agent — Native Termux ARMv7 (X98 Mini)

Port eksperimental [Hermes Agent](https://github.com/NousResearch/hermes-agent) agar berjalan **native** di Termux ARM32/Bionic (Android TV 11, STB X98 Mini) — **tanpa** PRoot, QEMU, dual boot, root, atau modifikasi firmware/eMMC.

> ⚠️ **Status:** Experimental community port — bukan official support dari Nous Research. Upstream Hermes hanya mendukung Termux Android `aarch64` (`arm64-v8a`); target ini adalah `armeabi-v7a` / Termux `arm`.

---

## Status Saat Ini

✅ **SELESAI — Hermes berjalan native dan aktif via Telegram** (13–14 November 2026)

| Metrik | Nilai |
|---|---|
| Python | 3.14.8 (Clang 21, Bionic) |
| ABI wheel | `android_30_armeabi_v7a` / `android_24_armeabi_v7a` |
| Hermes | `vgit.4b40ffb` (2026.9.24), OpenAI SDK 2.54.0 |
| Metode install | git clone + editable `pip install -e .` |
| Build arsitektur | native on-device (`rust-std-armv7-linux-androideabi` 1.99.1) |
| Gateway | Telegram polling, bot menjawab pesan dari HP |

---

## Target Perangkat

| Item | Nilai |
|---|---|
| Device | STB `X98mini` (board `ap201`, platform `amlogic,s4`) |
| OS | Android 11 / SDK 30 (Android TV) |
| ABI aplikasi | `armeabi-v7a, armeabi` (32-bit) |
| CPU | ARMv8 Cortex-A35 (`0xD04`) — hardware 64-bit, firmware 32-bit |
| `uname -m` | `armv8l` (Linux 5.4.125) |
| Termux | F-Droid 0.118.3, `dpkg` arch `arm` |
| Python | 3.14.8, SOABI `cpython-314-arm-linux-androideabi` |
| RAM / swap | 3750 MB / 1875 MB |
| Network | Ethernet `eth0` 100 Mbps |

> **Catatan ABI:** `arm`, `armhf`, `armeabi-v7a`, dan `aarch64` bukan label yang bisa dipertukarkan. Termux memakai Android **Bionic** dengan dpkg arch `arm` — bukan Debian `armhf`/glibc.

---

## Arsitektur Target

```text
X98 Mini — Android 11 (tetap OS utama)
└── Termux (ARM32 / Bionic / dpkg arch=arm)
    ├── Python 3.14 native Termux
    ├── venv ~/venv-hermes
    ├── Hermes Agent (source dipatch minimal, editable install)
    ├── dependency native dibangun on-device (C/Rust)
    ├── launcher: hermes
    ├── config/data: ~/.hermes atau HERMES_HOME
    └── Ethernet → LLM provider API / Telegram
```

---

## Isi Repository

| File | Deskripsi |
|---|---|
| `LAPORAN-PORTING-HERMES-TERMUX-ARMV7.md` | Laporan lengkap hasil porting: baseline, toolchain, spike kompatibilitas, akar masalah & solusi, urutan install terbukti, verifikasi akhir |
| `PRD-Hermes-Termux-ARMv7-X98-Mini.md` | Product Requirements Document: sasaran, non-goals, requirement fungsional/non-fungsional, acceptance criteria, risiko |
| `OPENCODE-PROMPT-PACK.md` | Paket prompt bertahap untuk OpenCode (setup REA → baseline → audit → feasibility → implementasi → acceptance test) |
| `cat dari claude.txt` | Diskusi arsitektur lanjutan "Dual Node": STB sebagai smart-home agent + VPS sebagai virtual company, terhubung via `hermes peer` |
| `Hermes-Termux-ARMv7-OpenCode-Starter.zip` | Starter pack berisi PRD + Prompt Pack |

---

## Tiga Akar Masalah & Solusinya

### 1. maturin menolak `armv8l`
`maturin` hanya mengenali `armv7l`/`aarch64`/`i686`/`x86_64`. Solusinya: `LD_PRELOAD` shim `~/uname_fix.so` yang mengganti `utsname.machine` → `armv7l` **hanya untuk proses maturin** (tidak global, agar `sysconfig` Python tidak error).

### 2. Modul abi3 gagal import (`PyExc_*` tidak ditemukan)
maturin tidak me-link cdylib abi3 ke `libpython` (pyo3 #1082). Solusi: `patchelf --add-needed libpython3.14.so` pada semua `*.abi3.so` di site-packages.

### 3. Patch portabilitas source Hermes
| File | Masalah | Patch |
|---|---|---|
| `pm/store.py` | `current_target()` hanya kenal arm64/x64 → RuntimeError saat wizard | tambah `armv7l/armv8l/armv7/armhf/arm → arch="arm"` |
| `hermes_platform/host/facts.py` | `_ARCH_NAMES` tanpa entri ARM32 → `normalize_arch()` = "unknown" | tambah mapping ARM32 → `"arm"` |
| `gateway/platforms/helpers.py` | `os.link()` tidak ada di Python Android | ganti `os.link(temporary, path)` → `os.replace(temporary, path)` |

---

## Instalasi (Ringkas)

Ringkasan urutan yang terbukti — detail lengkap ada di [`LAPORAN-PORTING-HERMES-TERMUX-ARMV7.md`](./LAPORAN-PORTING-HERMES-TERMUX-ARMV7.md).

```bash
# 0. venv & toolchain
python -m venv ~/venv-hermes && source ~/venv-hermes/bin/activate
pkg install binutils make pkg-config patchelf libheif
pip install --upgrade "maturin>=1.10,<2" setuptools wheel pybind11

# 1. dependency native (C/Rust) — satu per satu, bangun on-device
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation pydantic==2.14.1
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation cffi==2.1.1
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation cryptography==50.0.2
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation jiter==0.19.0
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation rpds-py
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation firecrawl-anydoc==0.2.4
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation resvg-py==0.5.0

# 2. runtime web/gambar
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation "httptools==0.8.0"
pip install -q openai==2.54.0 certifi==2026.10.19 fastapi uvicorn websockets PyJWT
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation Pillow==13.0.0

# 3. Hermes
git clone --depth 1 https://github.com/NousResearch/hermes-agent
cd hermes-agent && pip install --no-build-isolation --no-deps -e .

# 4. Telegram + opsional
pip install -q "python-telegram-bot[webhooks]==22.8"
ANDROID_API_LEVEL=30 LD_PRELOAD=$HOME/uname_fix.so pip install --no-build-isolation "pillow-heif>=1.4.0,<2"
pip install -q cdp-use==1.4.5 fetch-use==0.4.0 && pip install --no-deps browser-harness==0.1.13

# 5. patchelf massal untuk modul abi3
for f in $(find ~/venv-hermes/lib/python3.14/site-packages -name "*.abi3.so"); do
  patchelf --add-needed libpython3.14.so "$f"
done

hermes --version
```

Build Rust besar di ARMv7 bisa memakan 10–30 menit dengan RAM+swap mepet — jangan diinterrupt.

---

## Penggunaan

```bash
hermes setup            # konfigurasi provider (mis. OpenRouter free) + Telegram
hermes gateway          # gateway Telegram (polling)
```

**Autostart** (`~/.bashrc`):

```bash
termux-wake-lock 2>/dev/null
if ! tmux has-session -t hermes 2>/dev/null; then
  tmux new -d -s hermes 'source ~/venv-hermes/bin/activate && hermes gateway'
fi
```

### Opsional: Dual Node (STB ↔ VPS)

STB dapat dihubungkan ke Hermes resmi di VPS via `hermes peer` (lihat `cat dari claude.txt`):

```bash
# Di STB
hermes peer add vps --url http://<IP-VPS>:8642 --key <API_SERVER_KEY>
hermes peer list
hermes peer dm vps "halo dari STB"
```

Di VPS perlu `API_SERVER_ENABLED=true` + `API_SERVER_KEY`, dan koneksi sebaiknya melalui **Tailscale** (jangan buka port 8642 ke internet publik).

---

## Batasan & Catatan Jujur

- `nemo_relay` tidak di-install (extra opsional) → warning runtime, tidak memengaruhi fungsi.
- `browser-harness` terpasang tetapi tidak berguna di STB: butuh Chrome desktop via CDP. Tidak ada Chromium ARM32.
- `pip check` melaporkan *"not supported on this platform"* untuk wheel buatan sendiri — false positive karena pip tidak mengenal tag `android_*`; semua sudah diverifikasi lewat import test.
- Pillow ditahan di 13.0.0 demi stabilitas Hermes.
- **Jangan jalankan `hermes update` di STB** sampai ada rilis resmi ARMv7 atau siap mengulang proses porting — patch di `pm/store.py`, `facts.py`, dan `gateway/platforms/helpers.py` akan tertimpa.
- Suhu 72°C saat idle dan RAM 3.7 GB + swap sangat mepet — pantau ventilasi dan hindari beban paralel tinggi.
- Gateway Telegram berjalan via polling; Android dapat menghentikan proses background sehingga tidak ada jaminan 24/7.
- Risiko keamanan: API key tidak boleh masuk shell history/log; port API server VPS jangan diekspos tanpa VPN.

---

## Referensi

- Hermes Agent — https://github.com/NousResearch/hermes-agent
- Hermes Termux Guide — https://hermes-agent.nousresearch.com/docs/getting-started/termux
- Hermes Platform Support — https://hermes-agent.nousresearch.com/docs/getting-started/platform-support
- termux-packages (build.sh python-cryptography, PR #31042 hermes-agent) — https://github.com/termux/termux-packages
- REA (Reverse Engineer Anything) — https://github.com/morluto/rea
- PEP 738 / Android wheel tags — https://peps.python.org/pep-0738/
- pyo3 issue #1082 (abi3 tidak link libpython)
- maturin `src/target/platform_tag.rs` (daftar arch Android)
