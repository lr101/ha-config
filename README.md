# Home Assistant Configuration (`ha-config`)

Version-controlled Home Assistant YAML configuration for the ThinkPad `thinkpad-ha` stack.

## How deployment works

1. Edit YAML files here (`configuration.yaml`, `automations.yaml`, `scripts.yaml`, `scenes.yaml`, or new `packages/*.yaml` / dashboards) and push/merge to `main`.
2. Deploy via Komodo (`deploy-thinkpad-ha`):
   - Pulls this repository on ThinkPad into `/srv/homelab/thinkpad/ha/ha-config`.
   - Syncs tracked files into `/srv/homelab/thinkpad/ha/config/` without touching local runtime state (`secrets.yaml`, `.storage/`, `custom_components/`, etc.).
   - Runs `hass --script check_config --config /config` inside the `homeassistant` container and automatically rolls back if validation fails.
   - Restarts only the `homeassistant` container (leaving `mariadb` untouched) when config files changed.

## Secrets

Never commit `secrets.yaml` or plaintext credentials. Reference host-side secrets with `!secret <key>` (stored only in `/srv/homelab/thinkpad/ha/config/secrets.yaml` on ThinkPad).
