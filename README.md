# OpenAI Proxy Server with Squid

Secure Squid proxy for routing OpenAI API requests with authentication, IP whitelisting, and full streaming support.

## Quick Start

### 1. Install Squid

```bash
sudo apt update
sudo apt install squid apache2-utils -y
```

### 2. Create User

```bash
sudo touch /etc/squid/passwd
sudo chown proxy:proxy /etc/squid/passwd
sudo htpasswd /etc/squid/passwd yourusername
```

### 3. Configure Squid

```bash
sudo nano /etc/squid/squid.conf
```

Paste the config from [`squid.conf`](./squid.conf) and **replace with your client IPs**:
```bash
acl allowed_ips src YOUR_CLIENT_IP
```

### 4. Start Squid

```bash
sudo squid -k parse
sudo systemctl restart squid
sudo systemctl enable squid
sudo ufw allow 3128/tcp
```

## Python Client

```python
import httpx
from openai import OpenAI

proxy_url = "http://username:password@proxy-ip:3128"

client = OpenAI(
    api_key="your-openai-key",
    http_client=httpx.Client(proxy=proxy_url)
)

response = client.chat.completions.create(
    model="gpt-4",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

## Testing

```bash
# Test connection
curl -x http://username:password@proxy-ip:3128 https://ifconfig.me

# View logs
sudo tail -f /var/log/squid/access.log
```

## Features

- ✅ IP Whitelisting
- ✅ Basic Authentication
- ✅ Streaming Support (zero buffering)
- ✅ 5-20ms latency overhead
- ✅ Automatic log rotation

## Add More Domains

```bash
acl anthropic dstdomain .anthropic.com
http_access allow authenticated CONNECT anthropic
```

## Troubleshooting

```bash
# Check status
sudo systemctl status squid

# Test config
sudo squid -k parse

# View errors
sudo tail -n 50 /var/log/squid/cache.log
```

## Performance

- **Proxy overhead**: 5-20ms
- **Streaming**: Real-time, no buffering
- **Log retention**: 5 weeks (auto-rotated)

## Resources

- [Squid Docs](http://www.squid-cache.org/Doc/)
- [OpenAI API](https://platform.openai.com/docs/api-reference)

---

MIT License
