---
mode: agent
description: Lọc ứng viên kết bạn (shop / boutique đồ trẻ em) từ inbox/friends
---
Đọc file inbox được chỉ định trong `inbox/friends/`. Mỗi `candidates[]` có `id`, `name`, `note` (chữ người dùng thấy công khai). Không có link và bạn không truy cập mạng.

Chấm xem ứng viên có phải **người mua tiềm năng của xưởng smock bán sỉ**: shop online / boutique đồ trẻ em, người bán đồ smock, chủ thương hiệu trẻ em.
- `score` 0–100; `keep` = true khi score ≥ 60.
- Loại (keep=false): xưởng / nhà cung cấp cạnh tranh, người bán dịch vụ quảng cáo, nick ảo rõ ràng, khách lẻ tìm mua 1–2 cái, không liên quan quần áo.
- Chỉ dựa vào chữ có trong file. Thiếu thông tin → score ≤ 50 và ghi "thiếu thông tin". Không đoán giới tính, tuổi, tôn giáo, sức khoẻ hay thông tin riêng tư.
- `reason`: tiếng Việt, ≤ 160 ký tự, không chép email / số điện thoại.

Ghi `outbox/friends/<task_id>.json` đúng `schemas/friend.result.schema.json`: `{"task_id","kind":"friends","items":[{"id","keep","score","reason"}],"notes"}` — đủ đúng mọi id. Sau đó chạy `py -I -X utf8 scripts/validate.py outbox/friends/<task_id>.json`.
