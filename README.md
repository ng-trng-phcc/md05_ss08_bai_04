# SS08 Exercise 04 — Pull và xác minh image GHCR bằng GitHub Actions

[![GHCR Pull and Verify](https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/workflows/ci.yml)

## Mục tiêu và dependency

Workflow trên GitHub-hosted `ubuntu-latest` dùng token tự động `secrets.GITHUB_TOKEN` để đăng nhập GHCR, pull image đã được xuất bản trong [SS08 Exercise 03](https://github.com/ng-trng-phcc/md05_ss08_bai_03), xác minh digest và chạy container detached để kiểm tra ứng dụng thật. Không checkout source, Gradle, compile, `docker build` hay push image. Pull image đã có chỉ tải các layer/manifest đã xuất bản; không biên dịch lại ứng dụng.

- Image: `ghcr.io/ng-trng-phcc/payment-service:1.0.0`
- Package: <https://github.com/ng-trng-phcc/md05_ss08_bai_03/pkgs/container/payment-service>
- OCI index baseline: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f`
- `linux/amd64` manifest: `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4`
- OCI config descriptor: `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade`
- Package public; public GHCR images có thể pull ẩn danh, nhưng workflow vẫn thực hiện login tường minh theo yêu cầu.
- **Disclosure:** package tên `payment-service` là alias giáo dục đã được cho phép. Image thực tế chứa QuickBite **user-service** (Java 17 / Spring Boot), không tuyên bố có nghiệp vụ payment.

## Workflow hoàn chỉnh

Source of truth đầy đủ: [`.github/workflows/ci.yml`](.github/workflows/ci.yml). Workflow có các bước: lowercase normalization, login, PostgreSQL tạm (dependency thực tế), pull/digest verify, detached app startup, actuator readiness, cleanup. Nó không build source hay image.

`secrets.GITHUB_TOKEN` là token ngắn hạn GitHub cấp tự động cho job, gửi tới `docker login` bằng stdin nên không in hoặc lưu token. `github.actor` cung cấp login username; đó là identity của actor, không phải credential. `packages: read` cấp token permission để đọc package, không cho push. `contents: read` cấp quyền đọc repo. Quyền token và package-level Actions access là hai lớp riêng: package private có thể cần thêm repository tiêu thụ vào Manage Actions access (Read). Không dùng PAT hay custom registry secret.

`github.repository` trả `OWNER/REPOSITORY`; repo consumer ở đây không phải package. `github.repository_owner` trả owner; `payment-service` được khai báo riêng. `${VARIABLE,,}` trong Bash hạ chữ owner và package name xuống lowercase, sau đó ghi `IMAGE_REF` vào `$GITHUB_ENV` để step kế tiếp dùng.

`docker pull` lấy image từ registry, không chạy compiler. `docker run -d` tạo container chạy nền nhưng không tự chứng minh app còn sống. Workflow giữ entrypoint `java -jar app.jar`, so image ID/entrypoint, kiểm tra running/restart count/logs, rồi chờ `/actuator/health` trả `UP`. PostgreSQL là dependency được xác nhận từ cấu hình runtime; DB tạm trên Docker network riêng không publish port, credential ngẫu nhiên được mask, và tài nguyên được dọn ở cleanup.

## Kết quả thực tế — functional PASS

Run xác minh thành công: [#3 — Correct immutable image identity verification](https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/runs/51818596284).

- Commit của run evidence: `9c18f795bc8543cdfa3ea3502f1e7eb03470b37a`.
- Job: `160200008789` — [Pull and Verify Published Image](https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/runs/51818596284/job/160200008789).
- GitHub-hosted runner: Ubuntu 26.04.1 LTS.
- `GITHUB_TOKEN` login: `Login Succeeded`; username từ `github.actor` là `ng-trng-phcc`; không dùng PAT.
- Digest pull: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f` — khớp baseline Exercise 03.
- Detached container: `ss08-bai04-verify`, `running=true`, `restarts=0`, entrypoint `java -jar app.jar`.
- Readiness: `/actuator/health` trả `status=UP`.
- Cleanup: PostgreSQL tạm, app container, Docker network và GHCR login đều được cleanup/logout.
- Mục tiêu <20 giây: **NOT MET**; job execution thực tế là `29 s` (queue/wait khoảng `21 s` tách riêng). Functional result và performance target được đánh giá độc lập.
- Chi tiết: [verification report](docs/verification-report.md), [official research](docs/research-notes.md), [commands](homework/session_08/exercise_04/linux_commands.txt).

## Evidence

Các ảnh dưới đây là screenshot genuine từ GitHub/browser và output `gh run view --log` của run `51818596284`; không chứa token/credential.

### A — Workflow source

![Workflow source](homework/session_08/exercise_04/01_ghcr_pull_workflow.png)

### B — GHCR package và version

![GHCR package](homework/session_08/exercise_04/02_ghcr_package_version.png)

### C — GHCR authentication success

![GHCR authentication success](homework/session_08/exercise_04/03_ghcr_authentication_success.png)

### D — Image pull và digest

![Docker pull success](homework/session_08/exercise_04/04_docker_pull_success.png)

### E — Detached container và readiness

![Detached container verification](homework/session_08/exercise_04/05_detached_container_verified.png)

### F — Successful Actions workflow

![Successful workflow](homework/session_08/exercise_04/06_github_actions_success.png)

### G — Execution duration

![Workflow execution duration](homework/session_08/exercise_04/07_workflow_execution_duration.png)

## Chạy lại

Push lên `main` hoặc chọn **Actions → GHCR Pull and Verify → Run workflow**. Quyền workflow chỉ `contents: read` và `packages: read`. Workflow dùng image version/tag và digest baseline đã xác minh; nếu package digest đổi, run fail để điều tra thay vì âm thầm tin tag mutable.
