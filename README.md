# Tembo Connect

**Clinical Analyzer Integration Service**

Tembo Connect is a production-grade, local middleware service that bridges laboratory analyzers (ASTM / HL7) to clinical systems.

It operates as a managed system service on the analyzer host machine and delivers deterministic, structured clinical data to a configured EMR endpoint.

Tembo Connect is infrastructure. It is not a user application.

---

# 1. Purpose

Tembo Connect is designed for:

* Hospitals
* Diagnostic centers
* Laboratory environments
* Regulated clinical deployments

It provides deterministic transformation of analyzer output into EMR-ready structured payloads with service-level reliability.

---

# 2. Deployment Model

* Runs locally on analyzer host machine
* No cloud dependency
* No external data storage
* Outbound-only EMR communication
* Managed via OS-native service manager

---

# 3. Distribution Formats

Tembo Connect is distributed as:

* **Debian Package (`.deb`)** – Recommended for production
* **Linux Archive (`.tar.gz`)** – Manual installation
* **Windows Executable**
* **Raw Binary** – Testing only (non-production)

Source code is not included in production distributions.

---

# 4. Production Installation (Debian/Ubuntu)

The `.deb` package includes:

* Pre-install script
* Post-install script
* Automatic service registration
* Systemd integration
* Restart policy configuration

## Install Package

```bash
sudo dpkg -i tembo-connect_linux_<version>.deb
```

During installation, the post-install script automatically:

* Executes `tembo-connect install`
* Registers the systemd service
* Enables restart-on-failure
* Enables startup on system boot

No manual daemon configuration is required.

## Start Service

```bash
sudo systemctl start tembo-connect
```

## Verify Status

```bash
sudo systemctl status tembo-connect
```

---

# 5. Manual Installation (Linux Archive)

If deploying via `.tar.gz`:

```bash
tar -xzf tembo-connect-linux-amd64.tar.gz
cd tembo-connect
chmod +x tembo-connect
sudo ./tembo-connect install
```

The `install` command is mandatory for:

* Service registration
* Restart policy configuration
* Boot persistence
* Proper daemonization

Failure to execute `install` results in unmanaged execution.

---

# 6. Windows Installation

Register as a Windows Service:

```powershell
tembo-connect-windows-amd64.exe install
```

Start the service:

```powershell
sc start tembo-connect
```

You can also install via the .msi setup

Tembo Connect runs under the Windows Service Control Manager (SCM).

---

# 7. Service Management (Linux)

Start:

```bash
sudo systemctl start tembo-connect
```

Stop:

```bash
sudo systemctl stop tembo-connect
```

Restart:

```bash
sudo systemctl restart tembo-connect
```

View logs:

```bash
journalctl -u tembo-connect
```

---

# 8. Operational Behavior

Tembo Connect performs the following pipeline:

1. Listens to analyzer output (serial, TCP, or filesystem trigger).
2. Parses ASTM or HL7 payloads.
3. Validates structural integrity.
4. Transforms machine data into deterministic structured clinical data.
5. Delivers payload to configured EMR endpoint.
6. Retries failed deliveries with managed backoff.

The service is designed to tolerate:

* Temporary network failure
* EMR endpoint downtime
* Analyzer transmission delays

---

# 9. Raw Binary Mode (Non-Production)

Tembo Connect can be executed directly:

```bash
./tembo-connect
```

This mode:

* Runs in foreground
* Does not auto-restart
* Does not start on boot
* Is not service-managed

Raw mode is strictly for:

* Controlled testing
* Integration validation
* Debugging

It is not suitable for regulated clinical environments.

---

# 10. Logging & Observability

Linux:

* systemd journal (`journalctl -u tembo-connect`)

Windows:

* Windows Service logs

When running unmanaged:

* Standard output (stdout)

Logging is designed for infrastructure monitoring, not end-user interaction.

---

# 11. Security Model

* Executes locally on analyzer host
* Requires no inbound ports
* Communicates outbound to configured EMR endpoint
* Supports HTTPS delivery
* Does not relay data to third-party cloud services
* Does not persist clinical data externally

Tembo Connect is designed to minimize attack surface within clinical networks.

---

# 12. Production Requirements

Recommended:

* Dedicated analyzer host machine
* Stable network connectivity to EMR
* Managed OS environment (systemd or Windows SCM)
* Restricted administrative access

Not recommended:

* Running in foreground in production
* Deploying without service supervision
* Exposing unnecessary network ports

---

# 13. Support & Maintenance

Tembo Connect is maintained by Clinical Records Hub.

For enterprise deployment support, vendor integrations, or service-level agreements, contact your authorized deployment partner.
