# VRemote Documentation

Tài liệu canonical của **VRemote** — hệ thống quản trị và điều khiển edge box từ xa trong bộ vplus.

## Tài liệu chính

| Nhóm | Tài liệu |
|---|---|
| **Cài đặt & triển khai** | [`INSTALL.md`](INSTALL.md) — runbook cài đặt thủ công lên production |
| **Sử dụng** | [`USAGE.md`](USAGE.md) — console, REST API, vòng đời thiết bị |
| Yêu cầu | [`requirements/REQ-VREMOTE-001-remote-admin.md`](requirements/REQ-VREMOTE-001-remote-admin.md) |
| Kiến trúc domain | [`design/DSG-VREMOTE-001-remote-admin-architecture.md`](design/DSG-VREMOTE-001-remote-admin-architecture.md) |
| Chuẩn hóa v0.2.0 | [`design/DSG-VREMOTE-002-platform-standardization.md`](design/DSG-VREMOTE-002-platform-standardization.md) |
| Góp ý tích hợp platform | [`PLATFORM-INTEGRATION-FEEDBACK.md`](PLATFORM-INTEGRATION-FEEDBACK.md) — bài học + đề xuất gửi `vplus-platform/core-lib` |
| Trạng thái (canonical) | [`implementation/STATUS.md`](implementation/STATUS.md) — snapshot code/runtime evidence, cập nhật 2026-11-29 |
| Inventory & path map | [`inventory/documentation-path-map-2026-11-29.md`](inventory/documentation-path-map-2026-11-29.md) — 23 tài liệu/artifact, lifecycle và canonical source |
| Runbook (nội bộ) | [`implementation/RUNBOOK.md`](implementation/RUNBOOK.md) |

> Cài đặt bằng CI/CD: xem [`../deploy/DEPLOY.md`](../deploy/DEPLOY.md). Hợp đồng API máy-đọc: [`../api/vremote/README.md`](../api/vremote/README.md).

 > `implementation/P1-STATUS.md`, `implementation/P1-implementation-status.md` và `implementation/P1-next-code.md` là tài liệu lịch sử/snapshot; không dùng thay `STATUS.md`.
>
> `inventory/documentation-path-map-2026-11-27.md` là inventory cũ (16 artifact, baseline 7c81edb); đã được thay bằng path map 2026-11-29.

## Nguồn chuyển

Các tài liệu VRemote được chuyển từ `sab-com-vn/edge-agent/docs` sang repo sản phẩm `vplus-vn/vremote/docs`, theo quyết định tổ chức repo trong DSG-VREMOTE-001.

- `sab-com-vn/edge-agent` tiếp tục là repo **VBridge** (web ↔ phần cứng).
- `vplus-vn/vremote` là repo **VRemote** (remote operator ↔ màn hình/OS của box), xây trên `vplus-platform`.

## Trạng thái

REQ/DSG-001 vẫn là **DRAFT**; DSG-002 là target kiến trúc. `vremote_v0.1.0` là baseline lịch sử đóng băng, không phải mô tả đầy đủ trạng thái code hiện tại. Không coi v0.2.0 hoặc Production là hoàn tất nếu chưa có bằng chứng code/runtime/owner acceptance trong `implementation/STATUS.md`.
