# NVSX — Hướng Dẫn Sử Dụng

Bộ skill OpenSpec dành riêng cho NukeViet 5.x. Tích hợp sẵn context NukeViet (guard constants, security patterns, module/theme structure, database conventions).

## Command Reference

| Command | Mục đích |
|---------|----------|
| `/nvsx-plan` | Suy nghĩ, khám phá vấn đề (không code) |
| `/nvsx-ff` | Tạo change + tất cả artifacts một lần |
| `/nvsx-apply` | Triển khai tasks |
| `/nvsx-apply-with-log` | Triển khai + xác minh bằng runtime log |
| `/nvsx-verify` | Kiểm tra implementation |
| `/nvsx-archive` | Lưu trữ change hoàn thành |
| `/nvsx-vibe` | Chẩn đoán và sửa bug |
| `/nvsx-git-pull` | Pull remote + giải quyết xung đột |

## Các Trường Hợp Sử Dụng

### Case 1: Có Ý Tưởng Mơ Hồ

```
/nvsx-plan
→ Thảo luận, vẽ diagram, so sánh options
→ Khám phá codebase NukeViet thực tế

/nvsx-ff them-dark-mode
→ Khi đã rõ, tạo change + artifacts

/compact                    ← nên compact nếu explore dài
/nvsx-apply
→ Triển khai

/nvsx-archive
```

### Case 2: Biết Rõ Muốn Làm Gì (Nhanh)

```
/nvsx-ff them-xac-thuc-nguoi-dung
→ Tạo change + proposal + specs + design + tasks

/nvsx-apply
→ Triển khai tất cả tasks (auto-verify khi xong)

/nvsx-archive
```

Tổng: 3 commands.

### Case 3: Cần Xác Minh Runtime (Logic Phức Tạp)

```
/nvsx-ff them-thanh-toan
→ Tạo change + artifacts

/nvsx-apply-with-log
→ Triển khai + chèn verify log [VLOG]
→ Auto-verify tĩnh xong → yêu cầu bạn test thủ công
→ Bạn gửi runtime log → AI phân tích tìm bug
→ Lặp cho đến khi sạch → xóa log

/nvsx-archive
```

### Case 4: Verify Trước Khi Archive

```
/nvsx-verify them-xac-thuc
→ Báo cáo:
  Completeness: 5/5 tasks ✓
  Correctness: 3/3 requirements ✓
  Architecture: SOLID ✓
  Security: NukeViet checklist ✓

/nvsx-archive
```

### Case 5: Gặp Bug Sau Triển Khai

```
/nvsx-vibe
→ Mô tả bug
→ AI truy vết code (5 Whys, không đoán)
→ Chẩn đoán + sơ đồ ASCII
→ Bạn xác nhận → AI sửa tại nguyên nhân gốc
```

Với UI bug, AI tạo DevTools script cho bạn paste vào Console → gửi output → AI phân tích.

### Case 6: Tiếp Tục Sau Crash/Compact

```
/nvsx-apply
→ Đọc tasks.md, tìm task đầu tiên còn [ ]
→ Tiếp tục từ đó
```

Hoặc chỉ định change:
```
/nvsx-apply them-xac-thuc
```

### Case 7: Explore Giữa Chừng Implementation

```
/nvsx-apply them-xac-thuc
→ Đang implement, gặp vấn đề phức tạp

/nvsx-plan them-xac-thuc
→ Suy nghĩ, vẽ diagram, so sánh approaches
→ Quyết định update design

/nvsx-apply
→ Tiếp tục implement
```

### Case 8: Pull Code Từ Remote

```
/nvsx-git-pull
→ Preview thay đổi sắp về
→ Xung đột đơn giản: tự động giải quyết
→ Xung đột phức tạp: nhóm theo chủ đề → hỏi quyết định
→ Chuyển sang /nvsx-ff → /nvsx-apply để giải quyết
```

### Case 9: Quên Archive

Không sao. Archive khi nào cũng được:
```
/nvsx-archive ten-change-cu
```

### Case 10: Cải Thiện Tính Năng Đã Archive

Tạo change mới. Code vẫn trong codebase, archive chỉ là lịch sử:
```
/nvsx-ff cai-thien-xac-thuc
→ Đọc code hiện tại + có thể tham khảo archive cũ

/nvsx-apply
/nvsx-archive
```

## Flow Diagrams

### Flow Nhanh
```
ff ──────▶ apply ──────▶ archive
```

### Flow Có Explore
```
plan ──▶ ff ──▶ apply ──▶ archive
              (compact)
```

### Flow Có Runtime Log
```
ff ──▶ apply-with-log ──▶ [user test] ──▶ [log analysis] ──▶ archive
```

### Flow Linh Hoạt
```
                ┌──────────────────┐
                ▼                  │
plan ◀────▶ ff ──▶ apply ──▶ verify ──▶ archive
                    │   ▲
                    ▼   │
                  vibe ─┘
```

## Tóm Tắt Theo Tình Huống

| Tình huống | Commands |
|------------|----------|
| Ý tưởng mơ hồ | `plan` → `ff` → `apply` → `archive` |
| Biết rõ, muốn nhanh | `ff` → `apply` → `archive` |
| Logic phức tạp, cần runtime verify | `ff` → `apply-with-log` → `archive` |
| Cẩn thận trước archive | `verify` → `archive` |
| Gặp bug | `vibe` |
| Gặp khó giữa chừng | `plan` (anytime) |
| Pull code | `git-pull` |
| Crash/compact | `apply` (tự tiếp tục) |

## Compact Strategy

| Tình huống | Compact? |
|------------|----------|
| Explore ngắn, FF nhanh | Không cần |
| Change nhỏ (2-3 tasks) | Không cần |
| Explore dài, nhiều diagrams | Nên compact |
| Change lớn (7+ tasks) | Nên compact |

Artifacts lưu trong file → `/nvsx-apply` đọc lại từ disk, không cần context cũ.

## Direct Plan Mode

Khi không muốn tạo openspec change chính thức:
```
/nvsx-plan
→ Thảo luận, quyết định approach

/nvsx-apply
→ Phát hiện không có change → dùng Direct Plan Mode
→ Trích xuất tasks từ hội thoại → triển khai trực tiếp
```

Phù hợp cho thay đổi nhỏ (<10 tasks). Với thay đổi lớn, AI sẽ gợi ý dùng `/nvsx-ff`.

