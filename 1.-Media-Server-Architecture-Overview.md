# Media Server Architecture Overview

## Mục tiêu
- Lưu trữ video & hình ảnh từ camera
- Live view & Playback
- Scale theo số camera & thời gian lưu
- Mất 1 node không mất dữ liệu
- Từ cá nhân → production → enterprise

---

## Kiến trúc tổng thể

Client/UI
↓
Control API (Spring Boot)
↓
Metadata Cluster (MongoDB)
↓
Media Nodes (FFmpeg)
↓
Storage Cluster (MinIO / S3)

---

## Phân tách plane

### Control Plane
- Spring Boot
- Quản lý user, enterprise, camera
- Tìm kiếm playback
- Điều phối media node

### Media Plane
- FFmpeg / GStreamer
- Xử lý RTSP → HLS / MP4
- Stateless

### Data Plane
- Object Storage
- Replica / Erasure Coding
- Không phụ thuộc media node

---

## Nguyên tắc cốt lõi
1. Metadata-first
2. Media node stateless
3. Storage độc lập & replicated
