# Báo cáo xác minh — SS08 Exercise 04

> Trạng thái đầu: implementation và dependency đã được kiểm tra; remote workflow chưa chạy. Các trường runtime phía dưới sẽ chỉ được ghi PASS khi có log/job evidence thực tế.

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

## Kết quả remote (điền sau khi workflow thực thi)

| Hạng mục | Kết quả thực tế |
|---|---|
| Workflow run ID / URL | Chưa chạy |
| Commit SHA gắn với run | Chưa chạy |
| Job ID / runner OS | Chưa chạy |
| `GITHUB_TOKEN` login qua `docker login ghcr.io` | Chưa chạy |
| Resolved lowercase image | Chưa chạy |
| Index digest actual | Chưa chạy |
| Platform manifest baseline | `sha256:75e3c007db82899df1ed47eecdfd8b697daab2be091a302ac035e3a19fddfdf4` |
| OCI config descriptor baseline | `sha256:2e0d093b3cfd35263cbd99fcc4898ad223df7e1157c7a0509729bf18b13deade` |
| Local config/image ID actual | Chưa chạy |
| Detached app container state | Chưa chạy |
| `/actuator/health` readiness | Chưa chạy |
| PostgreSQL readiness / cleanup | Chưa chạy |
| Registry logout / resource cleanup | Chưa chạy |

## Duration và giới hạn

Đo từng step bằng monotonic nanosecond timer (`date +%s%N`) và tổng job bằng `completed_at - started_at` từ GitHub Actions job API. Queue time phải báo riêng, không gộp vào runner job duration. Mục tiêu <20 giây chưa thể kết luận cho đến khi có run thật; không giả lập thời lượng. PostgreSQL cold start, image download, app startup, GitHub runner scheduling và network có thể vượt mục tiêu.

## Evidence

Ảnh chụp và SHA-256 sẽ được thêm sau khi có run. Không có kết quả thành công hoặc screenshot giả lập trong bản ghi này.
