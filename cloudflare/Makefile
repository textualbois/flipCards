# Cloudflare Tunnel helpers.
#
# Usage examples:
#   make list
#   make info
#   make run
#   make serve-frontend

TUNNEL_NAME ?= old-swede
CONFIG_FILE ?= $(HOME)/.cloudflared/config.yml
FRONTEND_PORT ?= 5173
FRONTEND_DIR ?= ../frontend

.PHONY: list info run login serve-frontend version update

# List Cloudflare tunnels available to the authenticated account.
list:
	cloudflared tunnel list

# Show status/details for the configured tunnel.
info:
	cloudflared tunnel info $(TUNNEL_NAME)

# Start the configured tunnel and proxy public traffic to the local services in CONFIG_FILE.
run:
	cloudflared tunnel --config $(CONFIG_FILE) run $(TUNNEL_NAME)

# Open Cloudflare login in a browser and refresh ~/.cloudflared/cert.pem.
login:
	cloudflared tunnel login

# Serve the local frontend on the port expected by ~/.cloudflared/config.yml.
serve-frontend:
	python3 -m http.server $(FRONTEND_PORT) -d $(FRONTEND_DIR)

# Print the installed cloudflared version.
version:
	cloudflared --version

# Update cloudflared using the package manager available on this OS. (if its macos do brew, if its...)
update:
	@if [ "$$(uname -s)" = "Darwin" ]; then \
		brew upgrade cloudflared; \
	elif command -v apk >/dev/null 2>&1; then \
		apk update && apk upgrade cloudflared; \
	elif command -v apt-get >/dev/null 2>&1; then \
		sudo apt-get update && sudo apt-get install --only-upgrade cloudflared; \
	elif command -v dnf >/dev/null 2>&1; then \
		sudo dnf upgrade -y cloudflared; \
	elif command -v yum >/dev/null 2>&1; then \
		sudo yum update -y cloudflared; \
	else \
		echo "No supported package manager found for updating cloudflared."; \
		exit 1; \
	fi
