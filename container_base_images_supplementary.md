# Supplementary Document: Container Base Images, Version Selection and Runtime Lifecycle

**Document type:** Supplementary technical specification  
**Reference date:** 11 December 2026  
**Purpose:** Record the proposed Docker base images, alternative versions considered, version-selection rationale, support timelines, and additional runtime components required after obtaining the Apache Spark base image.

> **Lifecycle and availability note:** Version numbers, release dates, support dates, and security statements in this document reflect the supplied version research as of the reference date. Confirm the current vendor lifecycle pages and registry tags before approving a production build. A published support end date is not available for every release.

---

## 1. Recommended Base Image Summary

| Component | Recommended image | Selected version | Main reason |
|---|---|---:|---|
| NGINX | `nginx:1.30.9-alpine-slim` | 1.30.9 | Latest stable 1.30.x patch in the supplied research; includes additional security fixes over 1.30.8. |
| Grafana | `grafana/grafana:13.4.0` | 13.4.0 | Latest Grafana release in the supplied research. |
| Confluent Kafka Community | `confluentinc/cp-kafka:8.4.1` | 8.4.1 | Latest supported Community release and latest patch in the 8.4 branch. |
| Redis | `redis:8.2.13` | 8.2.13 | Extended/LTS release with the longest published EOL date among the listed Redis choices. |
| Apache Spark | `apache/spark:3.5.10-java17-python3` | Spark 3.5.10 | Official Apache Spark image selected for the Spark 3.5.10 and Java 17 runtime. Python 3.11 must be verified and installed explicitly if absent. |

### Recommended image pull commands

```bash
docker pull nginx:1.30.9-alpine-slim
docker pull grafana/grafana:13.4.0
docker pull confluentinc/cp-kafka:8.4.1
docker pull redis:8.2.13
docker pull apache/spark:3.5.10-java17-python3
```

---

## 2. NGINX

### 2.1 Recommended version

**Docker image**

```dockerfile
FROM nginx:1.30.9-alpine-slim
```

**Pull command**

```bash
docker pull nginx:1.30.9-alpine-slim
```

**Image source:** Official NGINX Docker image.

### 2.2 Version assessment and rationale

The NGINX 1.30 stable branch is identified as actively maintained in the supplied research. Version 1.30.9 is identified as the latest stable release in that branch.

Version 1.30.8 is intentionally not selected. According to the supplied security comparison, 1.30.9 fixes six additional security vulnerabilities that are not fixed in 1.30.8. The reported vulnerability classes include memory disclosure, buffer overflow, and use-after-free issues.

**Why 1.30.9 is preferred:** It retains the 1.30 stable release line while including the additional security corrections available in 1.30.9. Selecting 1.30.8 would leave those additional fixes unavailable in the selected image version.

### 2.3 Alternative if 1.30.8 is required

```dockerfile
FROM nginx:1.30.8-alpine-slim
```

Use this alternative only if a compatibility or deployment constraint requires 1.30.8 and the security implications have been reviewed and accepted.

---

## 3. Grafana

### 3.1 Recommended version

**Docker image**

```dockerfile
FROM grafana/grafana:13.4.0
```

**Pull command**

```bash
docker pull grafana/grafana:13.4.0
```

### 3.2 Version comparison

| Grafana version | Release information | Security support / EOL | Assessment |
|---|---|---|---|
| **13.4.0** | Released 8 December 2026; latest release in the supplied research. | End date not yet officially published. | **Recommended.** Latest release; choose when adopting the newest release is the priority and the support-date uncertainty is acceptable. |
| 13.3.3 | 13.3 branch released 20 October 2026; patch 13.3.3 released 8 December 2026. | Security support until 20 July 2027. | Alternative where a published support window is preferred over adopting the latest major/minor release. |
| 13.2.8 | 13.2 branch released 18 August 2026; patch 13.2.8 released 8 December 2026. | Security support until 18 May 2027. | Older supported alternative, with a shorter remaining support window than 13.3.3. |

### 3.3 Selection rationale

Grafana 13.4.0 is selected because it is the latest release identified in the supplied research. It provides the newest release baseline among the compared versions.

The trade-off is that a formal security-support end date has not yet been published for 13.4.0. If the deployment policy requires a known published support deadline before adoption, Grafana 13.3.3 is the more conservative alternative because its support date is stated as 20 July 2027.

Grafana 13.2.8 is less attractive for a new deployment because its stated support window ends earlier, on 18 May 2027.

### 3.4 Existing version status

The existing Grafana version **10.2.3 has reached End of Life** according to the supplied lifecycle assessment. It should therefore be replaced rather than retained as the target version for a new or upgraded deployment.

### 3.5 Docker commands for the alternatives

```bash
# Recommended: latest release
docker pull grafana/grafana:13.4.0

# Alternative: published support window through 20 July 2027
docker pull grafana/grafana:13.3.3

# Older alternative: published support window through 18 May 2027
docker pull grafana/grafana:13.2.8
```

Corresponding Dockerfile declarations:

```dockerfile
# Recommended
FROM grafana/grafana:13.4.0

# Alternative
# FROM grafana/grafana:13.3.3

# Older alternative
# FROM grafana/grafana:13.2.8
```

---

## 4. Confluent Kafka – Community Edition

### 4.1 Version lifecycle comparison

| Confluent Platform branch | Latest patch in supplied research | Community security/support until | Lifecycle assessment |
|---|---:|---|---|
| 8.1.x | 8.1.7 | 15 October 2026 | End of Life as of the reference date. |
| 8.2.x | 8.2.5 | 4 March 2027 | Supported, but has a shorter remaining support window. |
| 8.3.x | 8.3.3 | 17 June 2027 | Supported, with a longer window than 8.2.x. |
| **8.4.x** | **8.4.1** | **27 October 2027** | **Recommended: latest supported Community branch and longest listed support window.** |

**Lifecycle source identified in the supplied research:** Confluent official supported versions and lifecycle information.

### 4.2 Recommended version

**Docker image**

```dockerfile
FROM confluentinc/cp-kafka:8.4.1
```

**Pull command**

```bash
docker pull confluentinc/cp-kafka:8.4.1
```

### 4.3 Selection rationale

Confluent Platform 8.4.1 is selected because it is the latest patch in the 8.4 branch and the latest supported Community release in the supplied comparison.

The supplied version information identifies the included Apache Kafka line as **Kafka 4.4.x** and lists Community security/support through **27 October 2027**.

Compared with the other listed branches, 8.4.1 provides the latest branch baseline and the furthest stated Community support date. Version 8.1.7 is already at its stated EOL date as of this document's reference date. Versions 8.2.5 and 8.3.3 remain alternatives, but their support windows end earlier.

**Edition scope:** This selection is for Confluent Community use. Do not interpret the Community support date as an entitlement to Confluent Enterprise features or Enterprise support.

---

## 5. Redis

### 5.1 Version and lifecycle comparison

| Redis version | Release date | Release type | Support model | Published EOL | Standard image | Alpine image |
|---|---|---|---|---|---|---|
| 8.12.2 | 8 Dec 2026 | Standard | Short-Term Support | TBD | `redis:8.12.2` | `redis:8.12.2-alpine` |
| 8.10.5 | 8 Dec 2026 | Standard | Short-Term Support | TBD | `redis:8.10.5` | `redis:8.10.5-alpine` |
| 8.10.1 | 17 Aug 2026 | Standard | Short-Term Support | TBD | `redis:8.10.1` | `redis:8.10.1-alpine` |
| 8.8.6 | 8 Dec 2026 | Standard | Short-Term Support | 29 Jan 2027 | `redis:8.8.6` | `redis:8.8.6-alpine` |
| 8.6.10 | 8 Dec 2026 | Standard | Short-Term Support | 25 Nov 2026 | `redis:8.6.10` | `redis:8.6.10-alpine` |
| 8.4.10 | 8 Dec 2026 | Standard | Short-Term Support | 10 Aug 2026 | `redis:8.4.10` | `redis:8.4.10-alpine` |
| **8.2.13** | **8 Dec 2026** | **Extended** | **Long-Term Support** | **1 Sep 2030** | **`redis:8.2.13`** | **`redis:8.2.13-alpine`** |
| 7.4.12 | 26 Oct 2026 | Extended | Long-Term Support | 1 Dec 2029 | `redis:7.4.12` | `redis:7.4.12-alpine` |
| 7.2.17 | 26 Oct 2026 | Extended | Long-Term Support | 1 Dec 2029 | `redis:7.2.17` | `redis:7.2.17-alpine` |

### 5.2 Recommended version

**Standard Docker image**

```dockerfile
FROM redis:8.2.13
```

**Pull command**

```bash
docker pull redis:8.2.13
```

**Alpine alternative**

```dockerfile
FROM redis:8.2.13-alpine
```

**Alpine pull command**

```bash
docker pull redis:8.2.13-alpine
```

### 5.3 Selection rationale

Redis 8.2.13 is selected because it is listed as an Extended Release with Long-Term Support and a published EOL date of **1 September 2030**.

The latest listed standard releases, including 8.12.2 and 8.10.5, are classified as Short-Term Support releases and have no published EOL date in the supplied comparison. They may be newer, but the supplied information does not establish a comparable long-term support commitment.

Redis 8.2.13 therefore provides the stronger lifecycle choice for a deployment that prioritizes a predictable, longer maintenance horizon over selecting the highest available version number.

Redis 7.4.12 and 7.2.17 are also listed as Extended/LTS releases, but their published EOL date of 1 December 2029 is earlier than the 1 September 2030 date listed for Redis 8.2.13.

**Image variant:** The standard image `redis:8.2.13` is the selected default. Use `redis:8.2.13-alpine` only if the Alpine variant is specifically required and its compatibility has been validated.

---

## 6. Apache Spark – Docker Runtime and Version Lifecycle Specification

### 6.1 Selected base Docker image

**Official Apache image**

```dockerfile
FROM apache/spark:3.5.10-java17-python3
```

**Pull command**

```bash
docker pull apache/spark:3.5.10-java17-python3
```

### 6.2 Base image details

| Item | Selected value / status |
|---|---|
| Image publisher | Apache Software Foundation |
| Image repository | `apache/spark` |
| Spark version | 3.5.10 |
| Java version | 17 |
| Scala version | 2.12 |
| Python | Python 3; minor version must be verified in the image |
| Required Python version | 3.11.x |
| Python 3.11 status | Not guaranteed by the image tag; install explicitly if absent |
| Image type | Official Apache Spark image |

### 6.3 Required version matrix and support timeline

| Component | Selected version | Release date / baseline | Security support / EOL information |
|---|---|---|---|
| Apache Spark | 3.5.10 | 22 November 2026 (as supplied) | Spark 3.5.x security maintenance through November 2027 (as supplied). |
| Java JDK | 17 LTS | September 2021 | Oracle Premier Support ends September 2026; Oracle Extended Support continues until September 2029. Dates depend on JDK vendor/distribution. |
| Python | 3.11.x | October 2022 | Security-fix-only maintenance through October 2027. Python does not use an official LTS designation. |
| PySpark | 3.5.10 | Same version line as Spark | Follows the selected Spark 3.5.x lifecycle; November 2027 as supplied. |
| Scala | 2.12 | Scala line used by the selected Spark distribution | No separate EOL date specified here. |
| Delta Lake | 3.3.3 | 3.3 release line | No fixed official EOL date specified here. |
| Oracle JDBC | 23.2.0.0 | 2023 release line | No standalone EOL date specified here. |
| Avatica JDBC | 1.29.0 | 20 September 2026 (as supplied) | No official EOL date specified here. |

**Lifecycle interpretation**

- **Spark 3.5.10:** The supplied lifecycle assessment identifies November 2027 as the end of the Spark 3.5.x extended security-maintenance period. This should not be assumed to cover separately maintained projects, including the Spark Kubernetes Operator.
- **Java 17:** Java 17 is an LTS release. The stated support dates are Oracle's dates; other JDK vendors can have different support policies.
- **Python 3.11:** Python 3.11 is in security-fix-only maintenance, with support stated through October 2027. It is not an officially designated Python LTS release.
- **Delta Lake 3.3.3:** Selected for Spark 3.5.x compatibility and the Scala 2.12 artifact line. No fixed EOL date is stated in the supplied information.
- **Ubuntu:** Verify the operating-system distribution and release actually used by the selected image. If the final image uses Ubuntu 22.04, standard support ends April 2027 and Ubuntu Pro ESM continues until May 2032. Do not assume the image uses Ubuntu 22.04 without checking it.

### 6.4 Why this Spark runtime is selected

The selected runtime locks Spark and PySpark to **3.5.10**, Java to **17**, and the required Python runtime to **3.11.x**.

This combination is chosen to retain the Spark 3.5 generation while using a Java LTS release and a defined Python minor version. Delta Lake 3.3.3 is selected for compatibility with Spark 3.5.x and its Scala 2.12 JVM artifact.

The base image tag includes Spark, Java 17, Scala, and Python 3. However, the `python3` tag does not itself guarantee Python 3.11. The actual Python minor version must be checked, and Python 3.11 must be installed explicitly if the image does not already contain it.

### 6.5 Components included in the base image

| Component | Base image status |
|---|---|
| Apache Spark 3.5.10 | Included |
| Java 17 | Included |
| Scala 2.12 | Included |
| Spark SQL | Included |
| PySpark libraries | Included with the Spark distribution |
| Py4J | Included with the Spark distribution |
| Python 3 | Included; minor version to verify |
| Python 3.11 | Not guaranteed; install if absent |
| Delta Lake 3.3.3 | Not included; add separately |
| Oracle JDBC 23.2.0.0 | Not included; add separately |
| Avatica JDBC 1.29.0 | Not included; add separately |

### 6.6 Steps after obtaining the base image

#### Step 1 – Verify the versions in the image

```bash
docker run --rm apache/spark:3.5.10-java17-python3 java -version

docker run --rm apache/spark:3.5.10-java17-python3 python3 --version

docker run --rm apache/spark:3.5.10-java17-python3 spark-submit --version
```

Confirm the actual Java, Python, and Spark versions before modifying the image.

#### Step 2 – Install Python 3.11 if required

- Install Python 3.11 alongside the existing system Python if it is not already present.
- Install pip for Python 3.11.
- Do not replace the operating system's system Python unless the image's operating-system requirements explicitly call for it.
- Ensure the Python 3.11 executable is available at a consistent path in driver and executor containers.

#### Step 3 – Configure PySpark to use Python 3.11

- Reuse the PySpark 3.5.10 libraries bundled with the Spark distribution.
- Configure Python 3.11 as the Spark driver and executor interpreter.
- Set `PYSPARK_PYTHON` and, where required, `PYSPARK_DRIVER_PYTHON` to the Python 3.11 executable.
- Verify Python and Py4J compatibility.
- Do not install a second, mismatched Spark distribution through pip.

#### Step 4 – Add Delta Lake 3.3.3

Install the Python package:

```bash
python3.11 -m pip install delta-spark==3.3.3
```

Use the matching Scala 2.12 JVM artifact:

```text
io.delta:delta-spark_2.12:3.3.3
```

Include the required transitive JVM dependencies and configure Spark to load the matching JARs. Keep the Python package and JVM artifact versions aligned.

#### Step 5 – Add JDBC dependencies

Add the following JAR dependencies:

```text
Oracle JDBC: 23.2.0.0
Avatica JDBC: 1.29.0
```

Place the JAR files in a controlled directory within the image and configure the Spark classpath or the relevant Spark JDBC options to use them.

#### Step 6 – Install the remaining Python dependencies

- Pin Python package versions.
- Install packages using Python 3.11's pip.
- Verify that every package supports Python 3.11.
- Keep dependency versions reproducible through a requirements or lock file.

#### Step 7 – Build and validate the custom image

- Use a multi-stage Docker build where it provides a clear benefit.
- Keep the Apache Spark installation and version unchanged.
- Include the required JARs and pinned Python dependencies.
- Configure the Spark and Python environment variables.
- Keep credentials and other secrets outside the image.
- Run validation for Java, Python, Spark, PySpark, Delta Lake, Oracle JDBC, and Avatica before publishing the image.

### 6.7 Final Spark runtime version lock

| Component | Final version |
|---|---|
| Base image | `apache/spark:3.5.10-java17-python3` |
| Java | 17 |
| Python | 3.11.x |
| Apache Spark | 3.5.10 |
| PySpark | 3.5.10 |
| Scala | 2.12 |
| Delta Lake | 3.3.3 |
| Oracle JDBC | 23.2.0.0 |
| Avatica JDBC | 1.29.0 |

### 6.8 Spark lifecycle review checkpoints

| Component | Stated support milestone | Required planning action |
|---|---|---|
| Python 3.11 | October 2027 | Plan the Python minor-version upgrade before security support ends. |
| Spark / PySpark 3.5.x | November 2027 | Plan the Spark and PySpark upgrade before the stated extended security-maintenance period ends. |
| Java 17 (Oracle) | September 2029 extended support end | Review the JDK vendor's support policy and plan the next Java LTS migration. |
| Delta Lake 3.3.3 | No fixed EOL date stated | Track Delta Lake release and compatibility announcements. |
| Oracle JDBC 23.2.0.0 | No standalone EOL date stated | Track Oracle JDBC support and security updates. |
| Avatica JDBC 1.29.0 | No official EOL date stated | Track Avatica releases and compatibility updates. |

---

## 7. Consolidated Dockerfile Base Image Declarations

The following are the selected base image declarations for the five components. They are separate images and should not be combined into one Dockerfile.

```dockerfile
# NGINX
FROM nginx:1.30.9-alpine-slim
```

```dockerfile
# Grafana
FROM grafana/grafana:13.4.0
```

```dockerfile
# Confluent Kafka Community
FROM confluentinc/cp-kafka:8.4.1
```

```dockerfile
# Redis
FROM redis:8.2.13
```

```dockerfile
# Apache Spark runtime
FROM apache/spark:3.5.10-java17-python3
```

---

## 8. Final Selection Rationale

| Component | Selected version | Decision basis | Main lifecycle consideration |
|---|---:|---|---|
| NGINX | 1.30.9 | Latest stable patch in the supplied 1.30.x research and includes six additional reported security fixes over 1.30.8. | Continue tracking the maintained 1.30 stable branch and apply subsequent security patches. |
| Grafana | 13.4.0 | Latest release in the supplied comparison. | Formal security-support end date is not yet published in the supplied information. |
| Confluent Kafka Community | 8.4.1 | Latest supported Community branch and latest patch in 8.4.x. | Stated Community support through 27 October 2027. |
| Redis | 8.2.13 | Extended/LTS release with a published EOL of 1 September 2030. | Preferable lifecycle horizon to the listed short-term releases. |
| Apache Spark | 3.5.10 | Selected official Spark image with Java 17; aligns with the required Spark/PySpark version lock. | Plan Spark/PySpark migration before November 2027; verify and provide Python 3.11 separately if necessary. |

## 9. Operational Notes

1. Use explicit version tags rather than floating tags such as `latest`.
2. Confirm that every selected tag exists in the intended registry and architecture.
3. Recheck vendor lifecycle information before production approval and periodically thereafter.
4. Pin the final image by digest in controlled production deployments when immutable image identity is required.
5. Record the date of each image review and the date of the next lifecycle review.
6. A support or EOL date applies to the specific vendor product, edition, branch, and support policy stated. Do not assume that one vendor's lifecycle date applies to a related project or dependency.
7. Treat versions with an unpublished EOL date as having an unknown published end date, not as having unlimited support.

---

**End of supplementary document.**
