# Lab: Product Teardown

Đề bài gốc: [memo.md](memo.md)

## Cấu trúc thư mục

```
.
├── memo.md               # Đề bài (giữ nguyên, không sửa)
├── teardown.md           # BÀI NỘP CHÍNH, viết bản cuối ở đây
├── README.md             # File này: cấu trúc + checklist
└── notes/                # Nháp & nghiên cứu (nộp kèm để truy nguồn, không chấm)
    ├── sources.md        # Log mọi link/nguồn đã đọc
    ├── timeline-raw.md   # Nháp các mốc trước khi chọn ≥3 nước đi lớn
    ├── jtbd-raw.md       # Nháp JTBD, review người dùng, trích dẫn
    ├── moat-raw.md       # Nháp bóc lớp wrapper/moat + bằng chứng
    └── ai-log-raw.md     # Ghi lại AI làm gì trong lúc làm (để viết §5)
```

## Quy trình đề xuất

1. **Chọn sản phẩm**: ghi tên + lý do vào đầu `teardown.md`.
2. **Thu thập nguồn**: mỗi link đọc được ghi vào `notes/sources.md` (kèm ngày, ý chính).
3. **§1 Timeline**: liệt kê hết các mốc trong `notes/timeline-raw.md` → chọn ≥3 nước đi lớn.
4. **§2 JTBD**: gom review/phàn nàn người dùng vào `notes/jtbd-raw.md` → viết JTBD + bốn lực.
5. **§3 Wrapper/moat**: điền bảng bóc lớp trong `notes/moat-raw.md` → chạy 2 phép thử → kết luận.
6. **§4 Dự đoán**: phải bám vào một lớp cụ thể ở §3.
7. **§5 AI log**: ghi liên tục trong `notes/ai-log-raw.md`, cuối cùng tổng hợp.

## Checklist trước khi nộp

- [x] Header: họ tên, mã học viên, lý do chọn (1–2 câu)
- [x] §1: ≥3 nước đi, mỗi nước đủ 5 ý (thời điểm, nước đi, bối cảnh, vì sao lớn, link)
- [x] §2: JTBD đúng mẫu "Khi…, tôi muốn…, để…" + cách cũ
- [x] §2: đủ 4 lực + chỉ ra lực mạnh nhất và vì sao
- [x] §3: mỗi lớp có/không **kèm bằng chứng**
- [x] §3: đã thử "model ngày mai" và "chép trong 6 tháng"
- [x] §3: câu kết luận đúng mẫu, có vế "Kết luận này sai nếu…"
- [x] §4: ≥1 dự đoán 6–12 tháng, có trích lớp ở §3
- [x] §5: tách rõ việc AI làm / việc tự làm / cách kiểm lại
- [ ] Mọi link đều mở được (kiểm tự động 30/11/2026: tất cả trả 200, trừ #4 nasdaq và #8 mb.com.ph trả 403 → cần mở bằng trình duyệt)
