ARTEX – Local Ollama Integration

Overview

ARTEX is deployed in Kali Linux using Docker Compose.
Ollama runs locally on the Windows host.
ARTEX connects to the Windows-hosted Ollama service over the local virtual network.

LLM Configuration

Provider: Ollama (Native)
Profile name: Ghost01
Model: qwen-abliterated:latest
API key: Not required
Proxy: Not configured

Base URL

Use the Windows host IP address reachable from the Kali VM:

http://<WINDOWS_HOST_IP>:11434

Do not use the /v1 suffix with the native Ollama provider.

Windows Ollama Configuration

Ollama must listen on an address accessible to the Kali VM.

Required environment settings:

OLLAMA_HOST=0.0.0.0:11434
OLLAMA_MODELS=<OLLAMA_MODEL_DIRECTORY>

Keep the Ollama server running while ARTEX is using the model.

ARTEX Private Endpoint Allowlist

ARTEX restricts requests to private network endpoints by default.

Add the exact Windows host address and port to the ARTEX .env file:

ARTEX_LLM_PRIVATE_ENDPOINTS=<WINDOWS_HOST_IP>:11434

Recreate the ARTEX application container after changing the environment:

sudo docker compose up -d --force-recreate artex

Verify the variable inside the container:

sudo docker compose exec artex printenv ARTEX_LLM_PRIVATE_ENDPOINTS

Connectivity Verification

Check that ARTEX can reach the Ollama API:

sudo docker compose exec artex curl --max-time 10 http://<WINDOWS_HOST_IP>:11434/api/tags

A successful response should list the installed model.

Test native Ollama inference:

sudo docker compose exec artex curl --max-time 120 -s http://<WINDOWS_HOST_IP>:11434/api/chat -d '{"model":"qwen-abliterated:latest","messages":[{"role":"user","content":"Reply with OK"}],"stream":false,"options":{"num_predict":20}}'

Expected response: assistant content containing OK.

ARTEX Profile Verification

1. Open the ARTEX web interface.
2. Open LLM Pool.
3. Create or select the Ghost01 profile.
4. Confirm the Ollama provider and model settings.
5. Run Test Connection.
6. Confirm that the connection test succeeds.

Security Notes

- Never commit .env files or API credentials.
- Do not publish private keys, certificates, database files, or local lab data.
- Keep the private endpoint allowlist restricted to the required host and port.
- Do not expose Ollama port 11434 to the public internet.
- Replace the placeholder host IP with the actual local address when configuring the lab.

Verification Status

- ARTEX container can reach the Windows Ollama API.
- Ollama model discovery verified from the ARTEX container.
- Native Ollama inference verified from the ARTEX container.
- Ghost01 connection test successful.
