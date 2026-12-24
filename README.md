# Container Security Workshop — Hello World

A beginner-friendly, hands-on workshop demonstrating container security using a simple Python Hello World application.

The workshop introduces container security concepts through practical exercises covering container images, vulnerability scanning, configuration assessment, runtime threat detection, and container hardening.

**GitHub Repository:** https://github.com/priandoyo/container

**Environment:** Google Colab, Google Cloud Shell, or Ubuntu Linux VM

**Level:** Beginner

---

## 1. Introduction

What exactly is container security?

Container security is the practice of protecting containerized applications throughout their lifecycle, from image creation and configuration to runtime execution.

It is not simply installing an antivirus or endpoint detection agent inside a container.

A container may run successfully while still having security weaknesses, such as:

- Vulnerable software packages.
- Excessive privileges.
- Insecure filesystem permissions.
- Unnecessary Linux capabilities.
- Unrestricted resource consumption.
- Suspicious runtime activities.
- Inadequate monitoring.

The objective of this workshop is to demonstrate these concepts using an intentionally simple application.

### Workshop scenario

Imagine a bank deploying a new application called **Hello World** inside a Docker container.

The application works correctly, but the bank's security team must determine whether its container environment is sufficiently protected.

Participants act as the Container Security Team.

Their mission is to assess, monitor, and improve the security of the container.

**The central question:**

> Can we demonstrate that a simple Hello World application is running inside a properly secured container?

---

## 2. Workshop Objectives

By completing this workshop, participants should understand five fundamental container security activities.

| No. | Objective | Description |
|---|---|---|
| 1 | Container image security | Identify known vulnerabilities in container images. |
| 2 | Configuration security | Identify insecure Dockerfile configurations. |
| 3 | Runtime security | Understand how suspicious container activities can be detected. |
| 4 | Container hardening | Apply security controls to reduce the attack surface. |
| 5 | Security verification | Assess whether security controls are implemented effectively. |

---

## 3. Container Security Architecture

The workshop uses a simple application deployed inside a container.

```text
                 Security Monitoring
                 +------------------+
                 |      Trivy       |
                 | Image Scanning   |
                 | Config Scanning  |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Container Image  |
                 |                  |
                 | Python Runtime   |
                 | Hello World App  |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Running Container|
                 |                  |
                 | Linux User       |
                 | Filesystem       |
                 | Capabilities     |
                 +------------------+
                          |
                          v
                 +------------------+
                 | Linux Host       |
                 | Docker Runtime   |
                 +------------------+
                          |
                          v
                 Runtime Monitoring
                 +------------------+
                 |      Falco       |
                 | Threat Detection |
                 +------------------+
```

The architecture introduces two different security perspectives:

**Image and configuration security**

Assess whether the container image and its configuration contain known vulnerabilities or insecure settings.

**Runtime security**

Monitor activities occurring while the container is running and identify suspicious behavior.

---

## 4. Technology Stack

This workshop uses open-source tools to demonstrate capabilities commonly found in commercial container security platforms.

| Technology | Function |
|---|---|
| Python | Develop the Hello World application. |
| Docker | Build and execute containers. |
| Trivy | Scan container images and configurations. |
| Falco | Monitor runtime activities and detect suspicious behavior. |
| Google Colab | Execute the educational Python notebook. |
| Google Cloud Shell / Ubuntu VM | Execute actual Docker and Falco exercises. |

### Relationship with Palo Alto Networks

The workshop can be used to introduce concepts found in commercial container security platforms, such as Palo Alto Networks Prisma Cloud and Cortex Cloud.

| Workshop capability | Open-source tool | Enterprise technology example |
|---|---|---|
| Image vulnerability scanning | Trivy | Prisma Cloud |
| Configuration assessment | Trivy | Prisma Cloud |
| Runtime threat detection | Falco | Prisma Cloud |
| Container hardening | Docker security controls | Container security policies |
| Security monitoring | Falco event outputs | Centralized security monitoring |

These are functional comparisons, not claims that the products provide identical functionality.

The workshop does not require a commercial Palo Alto Networks license.

---

## 5. Workshop Structure

The workshop is organized into ten cells in the Google Colab notebook.

| Cell | Activity | Description |
|---|---|---|
| 1 | Introduction | Explain objectives and scenario. |
| 2 | Environment check | Check Python, operating system and Docker availability. |
| 3 | Create Hello World application | Develop the Python application. |
| 4 | Create Dockerfiles | Create insecure and hardened configurations. |
| 5 | Install Trivy | Install the vulnerability scanner. |
| 6 | Image scanning | Scan the Python base image. |
| 7 | Configuration scanning | Assess insecure Dockerfile settings. |
| 8 | Runtime detection | Demonstrate suspicious activity detection using Python simulation. |
| 9 | Container hardening | Apply Docker security controls on a real Docker host. |
| 10 | Export workshop files | Package the application and Dockerfiles. |

---

## 6. Exercise 1 — Create the Hello World Application

The first exercise creates a simple Python HTTP server.

The application displays:

```text
Hello World!

Container Security Workshop

UID: 0
GID: 0
```

The application uses Python's built-in HTTP server.

```python
from http.server import HTTPServer, BaseHTTPRequestHandler
import os

class Handler(BaseHTTPRequestHandler):

    def do_GET(self):

        body = f"""<html>
        <h1>Hello World!</h1>
        <p>Container Security Workshop</p>
        <p>UID: {os.getuid()}</p>
        <p>GID: {os.getgid()}</p>
        </html>"""

        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.end_headers()
        self.wfile.write(body.encode())

HTTPServer(("0.0.0.0", 8080), Handler).serve_forever()
```

### Why display UID and GID?

The application displays the Linux user and group IDs under which the application executes.

This is important for demonstrating the Principle of Least Privilege.

For example:

```text
UID: 0
```

Indicates root execution.

```text
UID: 10001
```

Indicates execution under a separate, non-root user in our example.

The application itself remains unchanged. Only its execution environment changes.

This demonstrates an important container security principle:

**A secure container is not necessarily achieved by modifying the application. It can also be achieved by securing the environment in which the application executes.**

---

## 7. Exercise 2 — Create Two Docker Configurations

The next exercise introduces two Dockerfiles.

### A. Insecure Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

USER root

EXPOSE 8080

CMD ["python", "app.py"]
```

This configuration explicitly runs the application as root.

### B. Hardened Dockerfile

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --uid 10001 --create-home appuser

COPY --chown=appuser:appuser app.py .

USER 10001

EXPOSE 8080

CMD ["python", "app.py"]
```

This configuration introduces a non-root user.

### Comparison

| Configuration | Insecure | Hardened |
|---|---|---|
| Base image | Python Slim | Python Slim |
| Execution user | Root | Non-root |
| UID | 0 | 10001 |
| Application | Hello World | Hello World |

The application is identical in both configurations.

The objective is to demonstrate how container configuration affects security.

---

## 8. Exercise 3 — Container Image Vulnerability Scanning

**Tool: Trivy**

Container images include more than application source code.

They also contain software packages, operating system components, libraries, and runtime dependencies.

These components can contain known security vulnerabilities.

For example:

```text
Python container image
|
+-- Hello World application
|
+-- Python runtime
|
+-- System libraries
|
+-- Linux operating system packages
```

Trivy can identify known vulnerabilities in the image.

### Command

```bash
trivy image \
  --image-src remote \
  --scanners vuln \
  --severity CRITICAL,HIGH,MEDIUM,LOW \
  python:3.12-slim
```

### Expected findings

The scan can report:

| Field | Description |
|---|---|
| Vulnerability ID | CVE identifier. |
| Package | Affected software package. |
| Installed version | Currently installed version. |
| Severity | Critical, High, Medium or Low. |
| Fixed version | Version containing an available fix, if known. |

Actual results depend on the image version and vulnerability database.

### Discussion

Participants should consider:

1. Does the container image contain known vulnerabilities?
2. Are any vulnerabilities critical or high severity?
3. Is a fixed version available?
4. Should the image be approved for deployment?

**Learning objective:** Understand that an application can be correctly developed but still inherit vulnerable components from its base image.

---

## 9. Exercise 4 — Container Configuration Assessment

**Tool: Trivy**

Image vulnerability scanning is not sufficient.

We must also examine how the container is configured.

For example:

```dockerfile
USER root
```

This explicitly runs the application as root.

An attacker exploiting the application may obtain root privileges within the container.

This increases the potential impact of a compromise.

### Scan the insecure Dockerfile

```bash
trivy config \
  --file-patterns dockerfile:Dockerfile.insecure \
  /content/container-security-lab
```

### Security assessment

Participants should investigate:

- Does the container execute as root?
- Is the base image version controlled?
- Are unnecessary privileges enabled?
- Does the application require a writable filesystem?
- Are sensitive credentials embedded in the image?

### Learning objective

Understand the difference between software vulnerability scanning and configuration security assessment.

---

## 10. Exercise 5 — Runtime Threat Detection

**Tool: Falco (concept demonstration)**

Container security does not end when an image passes vulnerability scanning.

We must also monitor activities occurring while the container is running.

Consider a scenario where an application container unexpectedly:

- Executes a shell.
- Runs a suspicious utility.
- Modifies sensitive system files.
- Executes processes under root privileges.

These activities may indicate suspicious behavior.

### Falco

Falco is an open-source runtime security tool that monitors system activity using kernel-level event sources and applies security rules to identify suspicious behavior.

However, the Google Colab notebook uses a Python-based simulation rather than an actual Falco deployment.

### Example simulated events

```python
events = [
    {
        "user": "appuser",
        "process": "python",
        "action": "read",
        "path": "/app/app.py"
    },
    {
        "user": "root",
        "process": "sh",
        "action": "write",
        "path": "/etc/unauthorized-change"
    },
    {
        "user": "root",
        "process": "curl",
        "action": "execute",
        "path": "/usr/bin/curl"
    }
]
```

### Detection rules

```python
def detect(event):

    alerts = []

    if event["user"] == "root":
        alerts.append("Root execution detected")

    if event["action"] == "write" and event["path"].startswith(("/etc/", "/usr/")):
        alerts.append("Sensitive directory modification")

    if event["process"] in ["curl", "wget", "nc"]:
        alerts.append("Suspicious utility execution")

    return alerts
```

### Example output

```text
SECURITY ALERT: Root execution detected

SECURITY ALERT: Sensitive directory modification

SECURITY ALERT: Suspicious utility execution
```

These alerts illustrate the intended detection logic, not actual Falco output.

### Learning objective

Understand the runtime detection process:

```text
Observe Activity
       |
       v
Evaluate Security Rules
       |
       v
Identify Suspicious Behavior
       |
       v
Generate Security Alert
```

**Important:** This Python exercise uses predefined synthetic events. It does not monitor actual Linux kernel events or container processes.

For actual runtime monitoring, deploy Falco on a suitable Linux host.

---

## 11. Exercise 6 — Container Hardening

The next exercise applies security controls to the container.

The objective is to reduce the attack surface and limit the potential consequences of application compromise.

### Security controls

| Control | Purpose |
|---|---|
| Non-root user | Reduce execution privileges. |
| Read-only filesystem | Prevent unauthorized filesystem modifications. |
| Drop Linux capabilities | Reduce available kernel privileges. |
| No new privileges | Prevent privilege escalation through supported mechanisms. |
| Memory limits | Restrict memory consumption. |
| CPU limits | Restrict CPU consumption. |

### Build the hardened container

Execute on a real Docker host:

```bash
docker build \
  -f Dockerfile.secure \
  -t hello-secure .
```

### Run with security restrictions

```bash
docker run -d \
  --name hello-secure \
  --read-only \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  --memory 128m \
  --cpus 0.5 \
  -p 8080:8080 \
  hello-secure
```

### Verify execution privileges

```bash
docker exec hello-secure id
```

Expected user:

```text
uid=10001(appuser)
```

### Inspect the container

```bash
docker inspect hello-secure
```

### Test filesystem restrictions

```bash
docker exec hello-secure touch /app/test.txt
```

Expected result:

```text
Read-only file system
```

The container should reject this filesystem modification.

Note that application compatibility must be tested before enforcing a read-only filesystem. Applications requiring temporary writable storage may need an explicitly configured temporary filesystem.

### Learning objective

Understand how security controls can restrict what an application is allowed to do inside a container.

---

## 12. Google Colab vs Google Cloud Shell

The workshop uses Google Colab for the Python-based learning exercises.

However, actual container runtime security requires an appropriate Linux environment.

| Capability | Google Colab | Google Cloud Shell | Ubuntu VM |
|---|---|---|---|
| Python execution | Yes | Yes | Yes |
| Trivy image scanning | Yes | Yes | Yes |
| Trivy configuration scanning | Yes | Yes | Yes |
| Docker build and run | Not supported as a dependable Docker host | Environment-dependent | Yes |
| Container hardening | Simulation / explanation | Environment-dependent | Yes |
| Actual Falco monitoring | No | Not guaranteed | Yes, with appropriate kernel access |

### Recommended approach

**Google Colab**

Use for:
- Introduction to container security.
- Hello World application creation.
- Trivy image scanning.
- Trivy configuration scanning.
- Python-based runtime detection simulation.
- Security assessment exercises.

**Ubuntu VM / Google Compute Engine**

Use for:
- Actual Docker image building.
- Container execution.
- Container hardening.
- Falco installation.
- Actual runtime threat detection.

Google Cloud Shell is useful for command-line exercises, but its host-level Docker and kernel permissions should be checked before relying on it for runtime monitoring.

---

## 13. Container Security Lifecycle

The workshop introduces a simplified container security lifecycle.

```text
       BUILD
         |
         v
       SCAN
         |
         v
      ASSESS
         |
         v
      MONITOR
         |
         v
      HARDEN
         |
         v
      VERIFY
```

| Stage | Activity | Example |
|---|---|---|
| Build | Create container image | Docker |
| Scan | Identify vulnerabilities | Trivy |
| Assess | Identify insecure configurations | Trivy |
| Monitor | Detect suspicious activities | Falco |
| Harden | Apply security controls | Docker |
| Verify | Confirm security improvements | Trivy and Docker inspection |

This is an educational lifecycle rather than a formal or exhaustive container security framework.

---

## 14. Final Workshop Assessment

Participants should compare the original and hardened container configurations.

| Security Domain | Initial Condition | Improved Condition |
|---|---|---|
| Image security | Not assessed | Trivy vulnerability scan |
| Configuration | Root execution | Non-root execution |
| Runtime monitoring | Not monitored | Detection exercise |
| Filesystem | Writable by default | Read-only configuration |
| Linux capabilities | Default capabilities | Capabilities dropped |
| Privilege escalation | Not explicitly restricted | No-new-privileges |
| Resource consumption | No explicit limits | CPU and memory limits |

### Expected outcomes

At the end of this workshop, participants should understand:

1. A working container is not necessarily a secure container.
2. Container security is broader than installing an antivirus or XDR agent.
3. Image scanning identifies known vulnerabilities but does not automatically fix them.
4. Configuration assessment identifies insecure settings.
5. Runtime monitoring helps detect suspicious activities.
6. Container hardening reduces privileges and limits potential damage.
7. Security products support security operations, but their installation alone does not prove that a container is secure.

---

## 15. Open-Source and Enterprise References

### Open-source tools

- [Docker](https://www.docker.com/)
- [Trivy](https://trivy.dev/)
- [Falco](https://falco.org/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

### Enterprise security platforms

- [Palo Alto Networks Prisma Cloud](https://www.paloaltonetworks.com/prisma/cloud)
- [Palo Alto Networks Cortex Cloud](https://www.paloaltonetworks.com/cortex/cloud)

### Technical documentation

- [Docker Engine Security](https://docs.docker.com/engine/security/)
- [Falco Documentation](https://falco.org/docs/)
- [Trivy Documentation](https://trivy.dev/latest/)
- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)

---

## 16. Conclusion

Container security is not about installing a security product and assuming that the container is protected.

It is about understanding the security posture of the container, identifying weaknesses, monitoring activities, enforcing appropriate controls, and verifying their effectiveness.

Using a simple Hello World application, this workshop demonstrates the fundamental concepts of container security without requiring a complex application architecture or a commercial security platform.

**A simple application. A real container. Multiple layers of security.**

---

## License

This repository is intended for educational and demonstration purposes.
