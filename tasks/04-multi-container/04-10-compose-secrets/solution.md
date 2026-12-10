## Solution
```bash
printf 'ComposeSec_5520' | podman secret create compose_api_tok -

cat > /home/student/workspace/04-10/compose.yaml <<'EOF'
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

cd /home/student/workspace/04-10 && podman compose up -d
```

## Explanation
`podman-compose` mounts `compose_api_tok` at `/run/secrets/compose_api_tok`, and setting `API_TOKEN_FILE=/run/secrets/compose_api_tok` points `api-express` directly to that secret file (note: `podman-compose` v1.x rejects custom `target:` on `external: true` secrets).

## Common Mistakes
- Using long-form `target: api_token` with `external: true` in `podman-compose` (`Custom name/target reference ... for mounted external secret ... is not supported`) or omitting `API_TOKEN_FILE`.
