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

## Kết quả thực tế

Run cuối gắn với final `main` HEAD: **chưa có run để báo cáo**.

- GitHub Actions URL: [workflow runs](https://github.com/ng-trng-phcc/md05_ss08_bai_04/actions/workflows/ci.yml)
- Published digest baseline đã đối chiếu trước CI; kết quả pull, authentication, container readiness và job timing chỉ được ghi sau log/run thật.
- Mục tiêu <20 giây: chưa đánh giá; không suy diễn SLA từ image pull.
- Chi tiết: [verification report](docs/verification-report.md), [official research](docs/research-notes.md), [commands](homework/session_08/exercise_04/linux_commands.txt).

## Evidence

Ảnh genuine sẽ được thêm sau remote Actions run; không tạo ảnh minh họa kết quả khi chưa có run thật.

<!-- Evidence screenshots are embedded here after the successful remote workflow run. -->

## Chạy lại

Push lên `main` hoặc chọn **Actions → GHCR Pull and Verify → Run workflow**. Quyền workflow chỉ `contents: read` và `packages: read`. Workflow dùng image version/tag và digest baseline đã xác minh; nếu package digest đổi, run fail để điều tra thay vì âm thầm tin tag mutable.
