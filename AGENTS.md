# Agent rules for `ha-config`

## Secrets
- Never create, commit, or print `secrets.yaml` or plaintext passwords/tokens.
- Use `!secret <name>` references in YAML; secrets stay on ThinkPad in `/srv/homelab/thinkpad/ha/config/secrets.yaml`.

## Safety
- Never add `shell_command:` or `command_line:` integrations without explicit human approval (Home Assistant runs privileged on the ThinkPad host).
- Keep YAML valid and minimal.

## Deploying changes
1. Commit and push changes to `main` (or open a PR if `main` is protected).
2. Run `komodo deploy thinkpad-ha` (via the `komodo-ops` skill). Komodo pulls this repo, validates the config with `hass --script check_config`, rolls back automatically on error, and restarts `homeassistant` if anything changed.
3. Verify with `komodo status thinkpad-ha` and `komodo logs thinkpad-ha --tail 100`.
