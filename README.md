# Container Security Workshop — Hello World

A beginner-friendly, hands-on workshop that introduces container security through a simple Python Hello World application.

The workshop follows the accompanying Google Colab notebook cell by cell. Participants learn how to create a containerized application, scan its image, assess its configuration, understand runtime threat detection, and apply container hardening controls.

**Repository:** https://github.com/priandoyo/container  
**Notebook:** [container.ipynb](https://github.com/priandoyo/container/blob/main/container.ipynb)  
**Level:** Beginner  
**Tools:** Python, Docker, Trivy, and (for the extended runtime lab) Falco

---

## 1. Introduction: What Is Container Security?

A container is a packaged application environment that includes the application and its dependencies. Containers commonly run using an engine such as Docker and share the host operating system's kernel.

**Container security** is the practice of protecting container images, configurations, runtime workloads, and the infrastructure that runs them.

It does not simply mean installing an antivirus or XDR agent inside every container.

A container can run successfully while still having important security weaknesses:

- Vulnerable software packages.
- Excessive privileges.
- Insecure filesystem permissions.
- Unnecessary Linux capabilities.
- Unrestricted resource consumption.
- Suspicious runtime activities.
- Inadequate monitoring.

The objective of this workshop is to demonstrate these concepts using an intentionally simple application.

### Workshop scenario

A company deploys a small internal application called **Hello World** inside a Docker container.

The application works correctly, but the security team needs to assess its container:

- Is its image vulnerable?
- Is it running with excessive privileges?
- Can suspicious activities be detected?
- What security controls can reduce the impact of a compromise?

Participants act as the company's Container Security Team.

**Central question: How do we assess, improve, and demonstrate the security of a simple containerized application?**

---

## 2. Workshop Objectives

By completing this workshop, participants should understand:

| Area | Learning objective |
|---|---|
| Container fundamentals | Explain the relationship between an application, image, container, runtime, and host. |
| Image security | Scan an image for known vulnerabilities. |
| Configuration security | Identify insecure settings in a Dockerfile. |
| Runtime security | Understand how suspicious workload activity can be detected. |
| Container hardening | Apply controls such as non-root execution, read-only filesystems, and resource limits. |
| Security verification | Collect evidence and explain what has and has not been secured. |

---

## 3. Container Security Architecture

The workshop deliberately separates the application, container environment, and security tools.

```text
              Container Security Activities
     +--------------------------------------------+
     |                                            |
     |  Image and Configuration     Runtime       |
     |  Assessment                  Monitoring    |
     |                                            |
     |  Trivy                       Falco*        |
     |                                            |
     +----------------------+---------------------+
                            |
                            v
                 +----------------------+
                 |   Container Image    |
                 |                      |
                 | Python Runtime       |
                 | Hello World App      |
                 +----------------------+
                            |
                            v
                 +----------------------+
                 |  Running Container   |
                 |                      |
                 | Process Identity     |
                 | Filesystem           |
                 | Linux Capabilities   |
                 | Resource Limits      |
                 +----------------------+
                            |
                            v
                 +----------------------+
                 |     Linux Host       |
                 |    Docker Runtime    |
                 +----------------------+

* Falco is introduced conceptually in Colab.
  Actual Falco monitoring requires a suitable Linux host.
```

The architecture introduces two important security perspectives:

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

---

## 5. Open-Source vs. Enterprise Container Security

Open-source tools are useful for learning and implementing focused security controls.

Enterprise platforms often combine multiple capabilities, provide centralized management, integrate with broader security operations, and offer vendor support.

They should not be assumed to be interchangeable or feature-for-feature equivalent.

### 5.1 Capability comparison

| Security capability | Open-source example | Enterprise product examples |
|---|---|---|
| Container image vulnerability scanning | Trivy | Palo Alto Prisma Cloud, applicable Cortex Cloud capabilities, other CNAPP platforms |
| Image and configuration policy checks | Trivy | Prisma Cloud, other cloud-native application protection platforms |
| Runtime threat detection | Falco | Prisma Cloud runtime protection, other workload protection products |
| Container hardening | Docker and Linux security controls | Container platform policies and workload security controls |
| Kubernetes security | Kubernetes native controls, Falco | CNAPP and workload protection platforms |
| Endpoint and host detection | OSQuery and other host security tools | Cortex XDR and other EDR/XDR platforms |
| Centralized security operations | Forward tool events to a SIEM | Cortex XSIAM, Microsoft Sentinel, Splunk |

### 5.2 Understanding Palo Alto Networks products

**Prisma Cloud / Cortex Cloud**

These are cloud and application security platform offerings. Depending on product edition, licensed capabilities, and deployment, they can cover areas such as cloud posture, image scanning, vulnerability management, and workload runtime protection.

**Cortex XDR**

Cortex XDR is primarily an extended detection and response platform. It provides endpoint and broader detection and response capabilities.

It should not be treated as synonymous with a container image scanner or as proof that every container is hardened.

**Cortex XSIAM**

Cortex XSIAM focuses on security operations, analytics, alert correlation, and investigation across multiple security data sources.

It complements container security tools but does not replace image hardening or runtime controls.

### 5.3 What does each tool actually do?

| Tool | Main responsibility | What it does not automatically do |
|---|---|---|
| Trivy | Identify known vulnerabilities and configuration issues. | Automatically fix all vulnerabilities. |
| Falco | Detect suspicious runtime activities. | Automatically block every suspicious action. |
| Docker | Build, run, isolate, and restrict containers. | Guarantee that applications are secure. |
| Prisma Cloud | Provide broader cloud-native security capabilities. | Guarantee security simply because it is installed. |
| Cortex XDR | Provide endpoint detection and response. | Replace container image scanning and hardening. |
| Cortex XSIAM | Correlate and investigate security events. | Replace container runtime enforcement. |

**Key message:** Installing a security product is not proof that a container is secure. The company needs evidence that relevant controls are configured, operating, monitored, and remediated when they fail.

---

## 6. Follow the Google Colab Notebook Cell by Cell

Open the notebook:

[container.ipynb — Google Colab Workshop](https://github.com/priandoyo/container/blob/main/container.ipynb)

The notebook currently contains nine cells. Follow them in order.

### Cell 1 — Introduction

**Type:** Markdown content.

Introduces the workshop scenario, objectives, and tools.

The scenario is intentionally simple: a company deploys a Hello World application, and the security team assesses its container.

### Cell 2 — Environment Check

**Type:** Python.

The notebook imports Python modules and checks the execution environment.

```python
import os, platform, shutil, subprocess, textwrap, json, pathlib

print("Python:", platform.python_version())
print("Platform:", platform.platform())
print("Docker executable available:", shutil.which("docker") is not None)
print("Running as root:", os.geteuid() == 0)
```

It checks:

- Python version.
- Operating system and platform information.
- Whether a Docker executable is available.
- Whether the notebook process runs as root.

**Why it matters:**

The notebook runs in a managed Colab environment.

A Docker client executable, if present, does not necessarily mean a usable Docker daemon is available.

Colab should not be assumed to provide the host-level privileges required for a complete container runtime lab.

### Cell 3 — Create the Hello World Application

**Type:** Python.

This cell creates the working directory and writes the application source code into `app.py`.

The application uses Python's built-in HTTP server and listens on port 8080.

It returns a simple HTML page containing:

```text
Hello World!
Container Security Workshop
UID: ...
GID: ...
```

The UID and GID show the user and group under which the application process executes.

This is important because container security often starts with identity and privilege.

- UID 0 represents root.
- A non-zero UID can represent a restricted application user.

The code is first stored in a Python variable called `app_py`.

The following line writes it to a real file:

```python
(WORKDIR / "app.py").write_text(app_py)
```

**Why it matters:**

The application source code is separate from the container image. It becomes part of the image later through the Dockerfile.

### Cell 4 — Create Dockerfiles

**Type:** Python.

This cell creates two Dockerfiles:

- `Dockerfile.insecure`
- `Dockerfile.secure`

**A. Insecure Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

COPY app.py .

USER root

EXPOSE 8080

CMD ["python", "app.py"]
```

This configuration explicitly runs the application as root.

**B. Hardened Dockerfile**

```dockerfile
FROM python:3.12-slim

WORKDIR /app

RUN useradd --uid 10001 --create-home appuser

COPY --chown=appuser:appuser app.py .

USER 10001

EXPOSE 8080

CMD ["python", "app.py"]
```

This configuration creates and uses a non-root user.

| Configuration | Insecure | Hardened |
|---|---|---|
| Base image | Python Slim | Python Slim |
| Execution user | Root | Non-root |
| UID | 0 | 10001 |
| Application | Hello World | Hello World |

The application is identical in both configurations. Only the execution environment changes.

**Why it matters:**

Running as non-root follows the Principle of Least Privilege. It reduces the privileges available to a process if the application is compromised.

It does not, by itself, make the entire container secure.

### Cell 5 — Install Trivy

**Type:** Python with a shell command.

This cell downloads and installs Trivy using its official installation script.

It then checks the installed version.

Trivy is an open-source security scanner. In this workshop, it is used for image vulnerability scanning and Dockerfile configuration assessment.

**Why it matters:**

Security assessment needs a tool that can inspect the software components and configuration used by a workload.

For production or repeatable training environments, use a pinned and verified Trivy release rather than automatically installing the latest version.

### Cell 6 — Scan the Container Image

**Type:** Python.

This cell runs:

```bash
trivy image \
  --image-src remote \
  --scanners vuln \
  --severity CRITICAL,HIGH,MEDIUM,LOW \
  python:3.12-slim
```

It scans the remote `python:3.12-slim` base image for known vulnerabilities.

It does not require a local Docker daemon for this remote-image scan.

Trivy may report:

| Field | Description |
|---|---|
| Vulnerability ID | CVE identifier. |
| Package | Affected software package. |
| Installed version | Currently installed package version. |
| Severity | Critical, High, Medium or Low. |
| Fixed version | Version containing an available fix, if known. |

**Why it matters:**

An application can be correctly developed but still inherit vulnerable operating-system packages or runtime dependencies from its base image.

Actual results depend on the image version and vulnerability database.

**Discussion question:**

What should the development or security team do when a critical vulnerability is identified in the base image?

### Cell 7 — Scan Dockerfile Configuration

**Type:** Python.

This cell runs Trivy configuration scanning against the intentionally insecure Dockerfile:

```bash
trivy config \
  --file-patterns dockerfile:Dockerfile.insecure \
  /content/container-security-lab
```

It assesses configuration issues rather than scanning installed packages for CVEs.

Participants should examine:

- Does the container execute as root?
- Is the base image version controlled?
- Are unnecessary privileges enabled?
- Does the application require a writable filesystem?
- Are sensitive credentials embedded in the image?

**Why it matters:**

Image vulnerability scanning and configuration assessment answer different questions.

Both are needed for a broader security review.

### Cell 8 — Runtime Threat Detection Simulation

**Type:** Python.

This cell introduces runtime detection concepts using predefined synthetic events.

The sample events represent activities such as:

- An application process reading its own application file.
- A root shell writing to a sensitive directory.
- A utility such as `curl` being executed.

A Python function evaluates those events against simple rules and prints alerts.

Example rules include:

- Detect a process running as root.
- Detect writes under `/etc` or `/usr`.
- Detect execution of selected utilities.

**Why it matters:**

Vulnerability and configuration scanning take place before or during deployment assessment.

Runtime security focuses on what happens while the workload is executing.

**Important limitation:**

This is a teaching simulation, not Falco.

The events are predefined Python dictionaries. The cell does not observe actual processes, containers, or Linux kernel events.

For a live runtime demonstration, install Falco on a suitable Linux VM and configure rules to observe actual system activity.

### Cell 9 — Container Hardening

**Type:** Command reference.

This cell provides Docker commands for a real Docker host, such as a suitable Ubuntu VM.

Build the hardened image:

```bash
docker build -f Dockerfile.secure -t hello-secure .
```

Run it with additional restrictions:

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

Verify the process identity:

```bash
docker exec hello-secure id
docker inspect hello-secure
```

The controls demonstrate:

| Docker control | Purpose |
|---|---|
| Non-root user in Dockerfile | Reduces process privileges. |
| `--read-only` | Makes the container root filesystem read-only. |
| `--cap-drop ALL` | Removes Linux capabilities from the container. |
| `no-new-privileges` | Prevents processes from gaining additional privileges through supported mechanisms. |
| `--memory 128m` | Sets a memory limit. |
| `--cpus 0.5` | Limits CPU allocation. |

Test a filesystem write:

```bash
docker exec hello-secure touch /app/test.txt
```

The operation should fail because the root filesystem is read-only.

**Why it matters:**

These are actual runtime restrictions when applied by Docker on a suitable host. They are not merely scanner findings.

The sample application should be tested for compatibility. Some applications require writable temporary directories; configure explicit temporary storage where necessary.

---

## 7. Where to Run the Exercises

Google Colab is useful for the Python notebook and remote Trivy scans.

It is not a dependable general-purpose Docker host and does not provide the kernel access needed for real Falco monitoring.

| Activity | Google Colab | Google Cloud Shell | Dedicated Ubuntu VM |
|---|---|---|---|
| Python notebook | Yes | Yes | Yes |
| Remote Trivy image scan | Yes | Yes | Yes |
| Trivy configuration scan | Yes | Yes | Yes |
| Docker build and run | Not a dependable supported environment | Check Docker and daemon permissions | Yes |
| Container hardening | Explanation / command reference | Environment-dependent | Yes |
| Actual Falco monitoring | No | Not guaranteed | Yes, with suitable kernel access |

### Recommended learning path

**Stage A — Google Colab**

Run notebook Cells 1–8 to understand the application, image scanning, configuration assessment, and runtime detection concepts.

**Stage B — Ubuntu VM or suitable Google Compute Engine VM**

Complete Cell 9 and extend the exercise with real Docker execution and Falco runtime monitoring.

Google Cloud Shell can be used for command-line work where its available permissions and runtime support the required operations.

---

## 8. Container Security Lifecycle

The workshop follows a simplified lifecycle:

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

| Stage | Example | Main question |
|---|---|---|
| Build | Docker | What is included in the image? |
| Scan | Trivy image | Does it contain known vulnerabilities? |
| Assess | Trivy config | Is the configuration insecure? |
| Monitor | Falco | Is suspicious behavior occurring? |
| Harden | Docker controls | Can privileges and attack surface be reduced? |
| Verify | Scanner and runtime inspection | Are controls actually effective? |

This is an educational lifecycle for the workshop, not a formal or exhaustive security framework.

---

## 9. Workshop Discussion and Assessment

Participants should be able to explain:

1. Why is a working application not necessarily a secure container?
2. What is the difference between a container image and a running container?
3. Why does running as root increase risk?
4. What is the difference between image vulnerability scanning and configuration assessment?
5. What can runtime monitoring detect that image scanning cannot?
6. Why does a Falco alert not automatically mean an attack has been prevented?
7. What does a read-only filesystem protect?
8. Why are Linux capabilities relevant to container security?
9. Why is installing a commercial security product not sufficient evidence of security?
10. What evidence would demonstrate that container security controls are effective?

### Expected assessment evidence

| Area | Evidence |
|---|---|
| Image security | Trivy vulnerability scan output |
| Configuration security | Trivy Dockerfile assessment |
| Runtime detection concept | Python simulated alert output |
| Container identity | Docker process UID/GID inspection |
| Filesystem restriction | Failed write attempt in read-only container |
| Privilege restrictions | Docker inspection of security settings |
| Resource controls | Docker CPU and memory configuration |

The current Colab notebook provides real Trivy scans and a runtime detection simulation.

The live Docker and Falco evidence must be collected separately on a suitable Linux host.

---

## 10. References and Documentation

### Open-source tools

- [Docker](https://www.docker.com/)
- [Docker Engine Security](https://docs.docker.com/engine/security/)
- [Trivy](https://trivy.dev/)
- [Trivy Documentation](https://trivy.dev/latest/)
- [Falco](https://falco.org/)
- [Falco Documentation](https://falco.org/docs/)
- [OWASP Docker Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)

### Enterprise platforms

- [Palo Alto Networks Prisma Cloud](https://www.paloaltonetworks.com/prisma/cloud)
- [Palo Alto Networks Cortex Cloud](https://www.paloaltonetworks.com/cortex/cloud)
- [Palo Alto Networks Cortex XDR](https://www.paloaltonetworks.com/cortex/cortex-xdr)
- [Microsoft Defender for Cloud](https://learn.microsoft.com/en-us/azure/defender-for-cloud/)
- [Wiz](https://www.wiz.io/)
- [Aqua Security](https://www.aquasec.com/)
- [Sysdig](https://sysdig.com/)

### Kubernetes security

- [Kubernetes Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/)
- [Kubernetes Security Overview](https://kubernetes.io/docs/concepts/security/)

---

## 11. Conclusion

Container security is not simply about installing a security product and assuming that a workload is protected.

It requires understanding what is inside the image, how the container is configured, what the application can access, what happens at runtime, and whether security controls are actually enforced.

This workshop uses a simple Hello World application to demonstrate the core principles without requiring a complex application architecture or a commercial security license.

**A simple application. A real security assessment. Multiple layers of protection.**

---

## License

This repository is intended for educational and demonstration purposes.
