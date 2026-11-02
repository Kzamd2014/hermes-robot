# Hermes robot

Setup notes for a SpotPear 1.28" ESP32-S3 robot (non-touch) used as a voice device
for Hermes Agent, running on a Chromebook.

- `REVIEW.md`: security review, pinned versions, and what was installed and tested.
- `hermes-gateway.service`: the sandboxed systemd service for the gateway.

To install the service:

```bash
sudo cp hermes-gateway.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now hermes-gateway
```

The factory flash backup, firmware images and third-party sources are deliberately
not in this repository. The backup may contain Wi-Fi credentials, so keep it private.
