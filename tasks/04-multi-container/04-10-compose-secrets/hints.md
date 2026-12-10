## Level 1 — Nudge
Mount `compose_api_tok` using short-form `secrets: [compose_api_tok]` (since `podman-compose` does not support custom `target:` on `external: true` secrets) and point `API_TOKEN_FILE=/run/secrets/compose_api_tok`!

## Level 2 — Approach
Create `compose_api_tok` via `printf 'ComposeSec_5520' | podman secret create compose_api_tok -`, write `compose.yaml` with `external: true` and `API_TOKEN_FILE: /run/secrets/compose_api_tok`, and run `podman compose up -d`.

## Level 3 — Key Commands
```bash
printf 'ComposeSec_5520' | podman secret create compose_api_tok -
cat > ~/workspace/04-10/compose.yaml <<'EOF'
services:
  api:
    image: localhost/api-0410:1.0
    container_name: compose-sec-api
    ports:
      - "3410:3000"
    environment:
      AUTH_REQUIRED: "true"
      API_TOKEN_FILE: /run/secrets/compose_api_tok
    secrets:
      - compose_api_tok
secrets:
  compose_api_tok:
    external: true
EOF
cd ~/workspace/04-10 && podman compose up -d
```
