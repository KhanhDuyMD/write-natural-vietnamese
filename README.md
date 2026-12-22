# Viết tiếng Việt tự nhiên

`write-natural-vietnamese` là skill dành cho Claude và Codex để soạn, dịch và biên tập văn bản tiếng Việt, đặc biệt là đề cương, luận văn và bài báo y khoa. Skill hướng dẫn trợ lý ưu tiên thuật ngữ tiếng Việt đã được chuyên ngành sử dụng, giữ nguyên số liệu và diễn đạt kết luận đúng với bằng chứng.

## Ví dụ biên tập

Giả sử một nghiên cứu cắt ngang ghi nhận 18% người tham gia ở nhóm A và 12% ở nhóm B có triệu chứng mất ngủ.

**Bản nháp**

> Kết quả nghiên cứu cho thấy có sự gia tăng đáng chú ý về tỷ lệ mất ngủ ở nhóm A so với nhóm B, với mức tăng là 6%.

**Bản chỉnh sửa**

> Tỷ lệ người có triệu chứng mất ngủ ở nhóm A là 18%, cao hơn nhóm B (12%) 6 điểm phần trăm.

Câu sửa nêu rõ tiêu chí khảo sát và mức chênh lệch giữa hai nhóm. Cụm “có sự gia tăng” dễ khiến người đọc hiểu rằng nghiên cứu đã theo dõi sự thay đổi theo thời gian.

## Cài đặt

Claude và Codex dùng chung tệp `SKILL.md`. Chọn cách cài theo công cụ bạn dùng. Các lệnh dưới đây chạy trong PowerShell và cần có Git.

### Claude Code

```powershell
git clone https://github.com/KhanhDuyMD/write-natural-vietnamese.git "$env:USERPROFILE\.claude\skills\write-natural-vietnamese"
```

### Codex

```powershell
git clone https://github.com/KhanhDuyMD/write-natural-vietnamese.git "$env:USERPROFILE\.agents\skills\write-natural-vietnamese"
```

### Dùng cả hai với một bản cài

Cài theo lệnh của Codex, rồi tạo liên kết để Claude Code đọc cùng thư mục đó.

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.claude\skills"
```

```powershell
New-Item -ItemType Junction -Path "$env:USERPROFILE\.claude\skills\write-natural-vietnamese" -Target "$env:USERPROFILE\.agents\skills\write-natural-vietnamese"
```

### Claude trên web và ứng dụng

Trong thư mục kho đã clone, tạo tệp ZIP rồi tải lên ở mục quản lý Skills của Claude.

```powershell
git archive --format=zip --prefix=write-natural-vietnamese/ -o write-natural-vietnamese.zip HEAD
```

### Cập nhật

Chạy lệnh sau trong thư mục đã cài. Với bản tải lên Claude trên web, hãy tạo lại tệp ZIP và tải lên lần nữa.

```powershell
git pull --ff-only
```

## Cách dùng

Trong Claude Code, gọi `/write-natural-vietnamese`. Trong Codex, gọi `$write-natural-vietnamese`. Trên Claude web và ứng dụng, nhắc tên skill trong yêu cầu. Gửi kèm đoạn văn hoặc tài liệu cần xử lý, cùng quy định riêng của cơ sở đào tạo hay tạp chí nếu có.

Các ví dụ dưới đây dùng cú pháp của Claude Code. Với Codex, thay `/` bằng `$`.

### Biên tập luận văn

> /write-natural-vietnamese Chỉnh phần Đặt vấn đề dưới đây. Nêu rõ khoảng trống nghiên cứu, giữ nguyên mục tiêu đã duyệt và số thứ tự trích dẫn. Chỉ trả lại bản đã chỉnh.

### Viết phần kết quả từ bảng số liệu

> /write-natural-vietnamese Viết phần Kết quả theo từng mục tiêu từ các bảng đính kèm. Phân biệt ước lượng thô và ước lượng hiệu chỉnh. Nếu số liệu giữa các bảng mâu thuẫn, báo riêng để tôi kiểm tra.

### Dịch tài liệu y khoa

> /write-natural-vietnamese Dịch đoạn sau cho bác sĩ nội trú. Ưu tiên thuật ngữ tiếng Việt. Khi chưa có cách dịch đáng tin cậy, giữ thuật ngữ gốc và giải thích ngắn ở lần xuất hiện đầu tiên.

## Phạm vi rà soát

- **Văn phong** — Rút gọn câu dịch sát chữ, bỏ lời bình thiếu căn cứ và giữ giọng văn nhất quán giữa các đoạn.
- **Thuật ngữ** — Đối chiếu cách gọi trong lời văn, bảng và hình. Giữ nguyên tên thang đo, mã biến và đơn vị khi cần.
- **Diễn giải kết quả** — Kiểm tra nhóm tham chiếu, thời điểm đo và độ bất định. Phân biệt mối liên quan với quan hệ nhân quả, ý nghĩa thống kê với ý nghĩa lâm sàng.
- **Nguồn dẫn** — Khi có toàn văn và danh mục tài liệu, đối chiếu trích dẫn theo cả hai chiều. Nếu thiếu nguồn gốc, nêu rõ nhận định nào chưa xác minh được.

Để rà soát một nhận định khoa học, hãy cung cấp bài báo gốc hoặc đường dẫn có thể truy cập. Chỉ dựa vào danh mục tài liệu tham khảo thì chưa đủ để xác nhận tác giả đã báo cáo kết quả gì.

## Tài liệu trong kho

- [Hướng dẫn chính](SKILL.md) trình bày quy tắc biên tập và các ví dụ sửa câu tiếng Việt.
- [Hướng dẫn viết bản thảo học thuật và y khoa](references/ban-thao-y-khoa.md) trình bày cách viết từng phần, từ nhan đề đến kiến nghị, và cách phân biệt đề cương với báo cáo nghiên cứu đã hoàn thành.
