# AetherRTL

AetherRTL is AetherSDR's RTL-SDR server: it lets AetherSDR use an RTL-SDR
dongle plugged into another computer, such as a Raspberry Pi at the antenna.
It is based on [rtl-sdr](https://osmocom.org/projects/rtl-sdr/wiki) by Steve
Markgraf and the Osmocom project, from its GitHub home
[steve-m/librtlsdr](https://github.com/steve-m/librtlsdr).

It was approved in [AetherSDR RFC #8216](https://github.com/aethersdr/AetherSDR/issues/8216).

## Status

This repository currently matches rtl-sdr 2.0.3; no AetherRTL changes have
landed yet. The planned work, from the RFC:

- **Acknowledged settings.** The server answers every command with the value it
  actually applied, so AetherSDR shows what the dongle is really doing.
- **A secure link.** TLS, with a first connection approved by pairing (a code
  shown on the server). After that, the client's certificate is remembered.
- **Dongle identity.** The greeting reports the dongle's serial number, so
  AetherSDR can save calibration per dongle.
- **A clean retune.** The acknowledgement for a retune marks where the samples
  at the new frequency begin.
- **A versioned protocol document**, in this repository.

AetherSDR will keep working with the stock `rtl_tcp` server as well, with
settings shown as unconfirmed and a warning that the link is not secured.

## Building

The build is unchanged from rtl-sdr. On Debian or Raspberry Pi OS:

```sh
sudo apt install libusb-1.0-0-dev git cmake pkg-config
cmake -S . -B build -DINSTALL_UDEV_RULES=ON -DDETACH_KERNEL_DRIVER=ON
cmake --build build
sudo cmake --install build
sudo ldconfig
```

Remove any packaged `librtlsdr` first, so the system uses this one.

## Following upstream

`main` holds the full history of rtl-sdr's `master`. To bring in newer
upstream work, merge it with a merge commit (not a squash), so later merges
stay clean:

```sh
git remote add upstream https://github.com/steve-m/librtlsdr.git
git fetch upstream
git merge upstream/master
```

## License

GPL-2.0-or-later, as upstream. See [`COPYING`](COPYING).
