ARTEX Installation

Environment
- OS: Kali Linux
- Deployment: Docker Compose
- Application: ARTEX
- Access: http://127.0.0.1:8787

Installation Steps

1. Clone the official ARTEX repository.
2. Review the installation instructions and Docker Compose configuration.
3. Configure environment variables using the example environment file.
4. Generate secure values for required secrets.
5. Validate the Docker Compose configuration.
6. Build the ARTEX Docker images.
7. Start the ARTEX services.
8. Complete the initial administrator setup through the web interface.

Verification

- ARTEX web interface accessible.
- ARTEX application container running.
- PostgreSQL container healthy.
- ARTEX runner container healthy.
- Runner successfully connected.

Notes

- Secrets and credentials must never be committed to GitHub.
- ARTEX is running locally.
- Local Ollama integration configured and verified. See OLLAMA-INTEGRATION.md.
