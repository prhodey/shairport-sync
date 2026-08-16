# Multi-room custom version 5.2.2

This fork's `5.2.2` release is based on upstream Shairport Sync `5.2.1`
(commit `08af668a5d17b4714da38981dea4c9039263a4cc`). It is a custom fleet
release, not an upstream Shairport Sync version.

## Buffered AirPlay 2 latency fix

Buffered AirPlay 2 can deliver `SETRATEANCHORI` before the first encoded
audio block establishes `conn->input_rate`. The latency handler converts
`audio_backend_latency_offset_in_seconds` to RTP frames, so a zero or stale
input rate causes the configured offset to be ignored or scaled at the wrong
sample rate.

During buffered stream `SETUP`, this change reads `audioFormatIndex`, maps
it to the initial SSRC format, and establishes the corresponding 44.1 kHz or
48 kHz input rate before the anchor is processed. The first packet remains
authoritative and can update the rate later.

Diagnostic logging records the selected initial rate and the raw/adjusted RTP
anchor. A 48 kHz validation sweep produced the expected conversions:

- `-250 ms` became `-12,000` frames.
- `+250 ms` became `+12,000` frames.

## Fleet build features

The deployed build uses:

```sh
autoreconf -fi
./configure \
  --sysconfdir=/etc \
  --with-alsa \
  --with-soxr \
  --with-avahi \
  --with-ssl=openssl \
  --with-systemd-startup \
  --with-airplay-2 \
  --with-metadata \
  --with-mqtt-client
make -j"$(nproc)"
make check
```

AirPlay 2 requires a compatible NQPTP installation. The validated fleet uses
NQPTP 1.2.8 with shared-memory interface `smi10`.
