# Ghi chú nghiên cứu — Module 05 / Session 08 / Exercise 04

Ngày tra cứu: 25-12-2026.

## Tài liệu chính thức

- GitHub tự động tạo `GITHUB_TOKEN` cho mỗi job: <https://docs.github.com/en/actions/security-for-github-actions/security-guides/automatic-token-authentication>
- GitHub Container Registry (GHCR): <https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry>
- Quyền GitHub Packages: <https://docs.github.com/en/packages/learn-github-packages/about-permissions-for-github-packages>
- Visibility và package access: <https://docs.github.com/en/packages/learn-github-packages/configuring-a-packages-access-control-and-visibility>
- Cú pháp workflow: <https://docs.github.com/en/actions/reference/workflows-and-actions/workflow-syntax>
- Docker login action (được xem xét; workflow này chọn Docker CLI trực tiếp): <https://github.com/docker/login-action>
- `docker login`: <https://docs.docker.com/reference/cli/docker/login/>
- `docker pull`: <https://docs.docker.com/reference/cli/docker/image/pull/>
- `docker run`: <https://docs.docker.com/reference/cli/docker/container/run/>

## Token và quyền tối thiểu

GitHub Actions tự cấp token ngắn hạn cho job; workflow truy cập token qua `${{ secrets.GITHUB_TOKEN }}`. Workflow truyền token qua stdin (`--password-stdin`) và không in token, không ghi token ra file. `github.actor` là username GitHub của actor chạy workflow và được truyền làm username Docker.

`permissions: contents: read` chỉ cấp quyền đọc nội dung repo (không cần checkout ở workflow hiện tại, nhưng được giữ theo yêu cầu bài). `packages: read` cấp quyền token đọc/tải package, không cấp quyền publish hay sửa package. Khi khai báo các quyền cụ thể, các quyền không nêu bị đặt về `none`; workflow không yêu cầu `packages: write`, `contents: write`, `id-token: write` hay quyền quản trị.

Quyền token không tự động cấp quyền trên mọi package riêng tư. GHCR package có granular access; repo chứa workflow có thể cần được thêm trong package Settings → Manage Actions access với role Read. Package hiện được Exercise 03 xác nhận Public; public GHCR image hỗ trợ anonymous pull, nhưng workflow vẫn đăng nhập bằng `GITHUB_TOKEN` đúng yêu cầu. Package Actions access cho repo Exercise 04 chưa được API kiểm chứng độc lập tại thời điểm ghi chú; kết quả login/pull trong run sẽ là bằng chứng thực tế. Không thay đổi package access nếu public package pull đã thành công.

## Namespace và image reference

Docker repository components (owner/namespace và package name) phải lowercase. `github.repository` là `OWNER/REPOSITORY` — ở đây là `ng-trng-phcc/md05_ss08_bai_04`, **không phải** image package. `github.repository_owner` chỉ là owner `ng-trng-phcc`; package name được khai báo riêng là `payment-service`. Bash `${VARIABLE,,}` chuẩn hóa cả owner và package trước khi tạo `ghcr.io/ng-trng-phcc/payment-service:1.0.0`. Tag version và digest không bị thay đổi.

`GITHUB_ENV` truyền image reference và các baseline bất biến đến những step kế tiếp trong cùng job. Ví dụ uppercase chỉ dùng biến harmless `NG-TRNG-PHCC` / `Payment-Service`; không gửi reference lỗi tới registry.

## Pull, digest và detached verification

`docker pull` tải image/manifest đã tồn tại trong registry; nó không chạy Gradle, không compile source và không build/push lại image. Tag `1.0.0` là tên có thể thay đổi, còn OCI index digest và platform manifest digest nhận dạng nội dung bất biến. Workflow kiểm tra index digest đã được phê duyệt, local config/image ID và `linux/amd64` platform.

`docker run -d` tạo container nền và trả về ID; lệnh này một mình không chứng minh process còn chạy. Workflow giữ entrypoint mặc định `java -jar app.jar`, kiểm tra image ID, entrypoint, running state, restart count, logs và gọi endpoint actuator `/actuator/health` đến khi status là `UP`, trong giới hạn hữu hạn. PostgreSQL là phụ thuộc runtime đã xác nhận; workflow tạo network và DB tạm, không publish port, sinh mật khẩu tạm đã mask, chờ `pg_isready`, rồi xóa app, DB, network và logout.

Không có Docker daemon trên workstation ở socket mặc định (`/var/run/docker.sock`); container verification sẽ chạy trên GitHub-hosted Ubuntu runner như yêu cầu.

## Exercise 03 dependency đã xác minh

- Repo nguồn xuất bản: <https://github.com/ng-trng-phcc/md05_ss08_bai_03>.
- Package: <https://github.com/ng-trng-phcc/md05_ss08_bai_03/pkgs/container/payment-service>.
- Image: `ghcr.io/ng-trng-phcc/payment-service:1.0.0`.
- OCI index digest: `sha256:be9ea5586b301d65b0860a98d5f7a92eeabc465dca2f7496f5872ec8944ce41f`.
- `linux/amd64` manifest: `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4`.
- OCI config descriptor digest: `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade`. Docker's local image ID may instead be the OCI index digest depending on daemon image store; do not conflate those digest types.
- Visibility: Public (Exercise 03 package verification); registry manifest was retrieved anonymously and digest matched report.
- Actual app: QuickBite `user-service`, Java 17 / Spring Boot, aliased as `payment-service` only for educational registry naming. It does not implement payment functionality.

## Hành động thực tế và giới hạn

Official docs trên được đọc trước khi triển khai. API liệt kê packages trả 403 do GitHub CLI auth hiện tại không có `read:packages`; không thay đổi auth hiện tại, không tạo PAT. Package và manifest vẫn được xác minh qua tài liệu Exercise 03, trang package và unauthenticated GHCR registry endpoint. Không có quyền quản lý/package Settings evidence qua API trong phiên này. Nếu workflow thất bại do package-level restriction, yêu cầu duy nhất cần làm thủ công là cấp Actions Read cho `md05_ss08_bai_04` tại package settings.
