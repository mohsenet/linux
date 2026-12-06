## Self-Signed Certificate Generation

### srv1
```bash
# Install dependencies
sudo apt update && sudo apt install -y openssl python3-pip

# Generate certificate and key (replace 192.168.1.10 with srv1's actual IP)
openssl req -x509 -newkey rsa:2048 -sha256 -days 365 -noenc \
  -keyout server.key -out server.crt \
  -subj "/CN=192.168.1.10" \
  -addext "subjectAltName=IP:192.168.1.10,DNS:localhost"
```

```bash
# Create Minimal FastAPI Application
pip install fastapi uvicorn
cat > main.py <<'EOF'
from fastapi import FastAPI
app = FastAPI()

@app.get("/")
def read_root():
    return {"message": "Hello from srv1 HTTPS"}
EOF
```

```bash
# Start HTTPS service
# Listen on all interfaces, port 8443
uvicorn main:app --host 0.0.0.0 --port 8443 \
  --ssl-certfile server.crt \
  --ssl-keyfile server.key

# Execute on srv1 (or use scp to pull on srv2)
scp server.crt user@srv2_ip:/tmp/
```

### srv2
```bash
sudo cp /tmp/server.crt /usr/local/share/ca-certificates/srv1.crt
sudo update-ca-certificates

# Replace 192.168.1.10 with srv1's actual IP
curl https://192.168.1.10:8443/
```
