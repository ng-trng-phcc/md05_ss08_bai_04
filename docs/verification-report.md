# Báo cáo xác minh — SS08 Exercise 04

**Functional status: PASS. Performance target: NOT MET.**

## Nguồn và provenance

- Repository xuất bản Exercise 03: <https://github.com/ng-trng-phcc/md05_ss08_bai_03>.
- Package URL: <https://github.com/ng-trng-phcc/md05_ss08_bai_03/pkgs/container/payment-service>.
- Image/tag: `ghcr.io/ng-trng-phcc/payment-service:1.0.0`.
- Package visibility: Public.
- Application identity: QuickBite **user-service**. `payment-service` chỉ là GHCR alias đã được người dùng phê duyệt; image không được mô tả là có nghiệp vụ thanh toán.
- Source substitution disclosure: giữ nguyên từ Exercise 03; source audit ghi nhận source commit `5734a76ee28cc9a4fd164294fc3ac2b0080b2b9`.
- OCI index digest đã xác minh độc lập: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f`.
- `linux/amd64` platform manifest: `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4`.
- OCI config descriptor digest: `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade`.
- Image ID printed by Docker is daemon/image-store dependent; it is not interchangeable with index digest, platform manifest digest, or config descriptor. Workflow compares runtime image ID to the ID returned by the same runner's `docker image inspect`, and separately enforces registry index `RepoDigest`.
- Docker config xác nhận entrypoint `java -jar app.jar`, Java runtime image, cổng container 8081. Không có HEALTHCHECK trong image.

## Runtime và phương pháp

Image config xác nhận database PostgreSQL cần thiết. Workflow dùng PostgreSQL 17 Alpine đã pin index digest `sha256:84962f84a57fd2e6333de040999ad81cb6497e10bbf428579955fec06c5db325`, trên network Docker tạm không publish port. Credentials được sinh ngẫu nhiên cho runner, mask bằng `add-mask`, không lưu repo/secret. App chạy default entrypoint, không override command. Readiness dựa trên `/actuator/health` và JSON `status=UP`; giới hạn chờ 60 giây. Container app phải giữ trạng thái running, restart count bằng 0, image ID và entrypoint đúng.

## Kết quả remote — run #3

- Run ID: `51818596284` — <https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/runs/51818596284>.
- Job ID: `160200008789` — <https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/runs/51818596284/job/160200008789>.
- Commit SHA: `9c18f795bc8543cdfa3ea3502f1e7eb03470b37a`.
- Workflow conclusion: `success`; all eight actual steps completed successfully.
- Runner: GitHub-hosted Ubuntu `26.04.1 LTS`, image `ubuntu-26.04`, runner version `2.338.2`.
- Run creation: `2026-12-25T17:01:13Z`; job started `17:01:34Z`; job completed `17:02:03Z`. Queue/wait before job start: about 21 seconds, separate from job execution.
- Authentication: `Login Succeeded`, `GITHUB_TOKEN` passed via stdin; `github.actor` username `ng-trng-phcc`; no PAT.
- Workflow token permissions reported by runner: `contents: read`, `packages: read`, plus GitHub's `metadata: read`. No package/repository write permission.
- Actual image: `ghcr.io/ng-trng-phcc/payment-service:1.0.0`.
- Pull output digest and `RepoDigest`: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f` (exact baseline match).
- Platform: `linux/amd64`; platform manifest baseline `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4`.
- Docker daemon image ID on runner: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f`. This Docker image-store value equals the OCI index digest on the observed runner; the OCI config descriptor remains the distinct `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade`.
- Actual RepoDigest: `ghcr.io/ng-trng-phcc/payment-service@sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f`.
- Container: `ss08-bai04-verify`; started detached from the pulled image; default entrypoint `java -jar app.jar`.
- Runtime state: `running=true`, `status=running`, `restarts=0`.
- Readiness: `GET /actuator/health` returned `{"groups":["liveness","readiness"],"status":"UP"}`.
- Temporary DB: PostgreSQL readiness passed on isolated Docker network; no DB port was published. App/DB containers and network were removed; Docker logged out of GHCR.

| Hạng mục | Kết quả thực tế |
|---|---|
| Workflow run ID / URL | `51818596284` / <https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/runs/51818596284> |
| Commit SHA gắn với run | `9c18f795bc8543cdfa3ea3502f1e7eb03470b37a` |
| Job ID / runner OS | `160200008789` / Ubuntu 26.04.1 GitHub-hosted |
| `GITHUB_TOKEN` login qua `docker login ghcr.io` | PASS — `Login Succeeded` |
| Resolved lowercase image | PASS — `ghcr.io/ng-trng-phcc/payment-service:1.0.0` |
| Index digest actual | PASS — `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f` |
| Platform manifest baseline | `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4` |
| OCI config descriptor baseline | `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade` |
| Local Docker image ID actual | `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f` |
| Detached app container state | PASS — running, 0 restarts, expected image/entrypoint |
| `/actuator/health` readiness | PASS — `UP` |
| PostgreSQL readiness / cleanup | PASS / PASS |
| Registry logout / resource cleanup | PASS / PASS |

### Durations

| Stage | Measured duration |
|---|---:|
| GHCR authentication command | 1.685 s |
| PostgreSQL image pull + DB startup/readiness | 10.324 s |
| GHCR application image pull + digest/config checks | 3.327 s |
| Detached container creation | 0.464 s |
| Application startup + health readiness | 6.548 s |
| Cleanup + GHCR logout | 0.287 s |
| Entire GitHub Actions job (`started_at` → `completed_at`) | 29 s |
| Queue/wait (`created_at` → job start) | about 21 s (not included in job duration) |

The important setup and application stages overlap in the same measured job pipeline; step values have second-level API timestamp granularity except command timers. The cold PostgreSQL image and initialization alone takes 10.324 seconds. Performance target **NOT MET** (29 s > 20 s); functional acceptance **PASS**.

## Duration và giới hạn

Đo từng step bằng monotonic nanosecond timer (`date +%s%N`) và tổng job bằng `completed_at - started_at` từ GitHub Actions job API. Queue time được báo riêng, không gộp vào runner job duration. PostgreSQL cold start, image download, app startup, GitHub runner scheduling và network là các contributor thực tế.

## Evidence

Ảnh chụp genuine nằm trong `homework/session_08/exercise_04/`; tất cả là PNG readable, không có credential/token:

| File | SHA-256 |
|---|---|
| `01_ghcr_pull_workflow.png` | `4eb80ec3c2043092c4e296879b5c9fbb480d591730b53e67510bd9497ca100a5` |
| `02_ghcr_package_version.png` | `2a8752a46ed1de4f39b46ea44b3e932b0dd484c956524340869c972a1c0d1c7b` |
| `03_ghcr_authentication_success.png` | `e3a2c4370fb226a744a478d66646b36833c243a1eb05f34361554a45b370ec12` |
| `04_docker_pull_success.png` | `1e55fb3e55200fe5f06888916cd3c273963f055d4c9e87dbbd824350b8d374f7` |
| `05_detached_container_verified.png` | `ee24d95d4967f44982951298be94b898e1fa91398af179bb4ee065554267bc5c` |
| `06_github_actions_success.png` | `a9c2bb7e0ed2c2ad08924a2bb65f5d671ccf91c094f7c2e404ef0b6e7f917128` |
| `07_workflow_execution_duration.png` | `439d9312baebc4c11ceb12da0eb351eab48a1594e2b8a576bdbd6609d5190d65` |

Ảnh package, workflow source và successful run được chụp trực tiếp từ GitHub/browser. Ảnh authentication, pull, runtime và timing lấy từ output đã lọc của `gh run view 51818596284 --log`; không tạo log giả.
