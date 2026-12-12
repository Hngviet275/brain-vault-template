# brain-vault-template

Khung thư mục Markdown thuần cho một "bộ não thứ hai" dùng chung giữa bạn và các AI agent (Claude Code, Codex, Cursor…). Dùng được như một vault [Obsidian](https://obsidian.md), nhưng editor hay agent nào đọc được file cũng dùng được.

Repo này **chỉ có cấu trúc và template**: không có nội dung, không có luật điều phối agent. Chép về rồi tự viết luật riêng của bạn lên trên.

English: [README.md](README.md)

## Vì sao cần

Lịch sử chat mất đi; agent nào mở phiên mới cũng bắt đầu từ con số không. Một bố cục thư mục nhỏ và đoán được giúp agent trả lời nhanh ba câu:

1. Dự án đang ở đâu? → `STATE.md`
2. Đã chốt những gì? → `decisions/`
3. Biết gì đáng giữ lâu? → `notes/`

## Bố cục

```
vault/
├── Home.md                  trang tổng (view Obsidian Bases)
├── inbox/                   ý tưởng, yêu cầu chưa phân loại, xử lý sau
├── projects/
│   └── <slug-du-an>/
│       ├── STATE.md         ảnh chụp hiện tại, ≤ 40 dòng
│       ├── tasks/           1 file = 1 việc = 1 luồng trao đổi
│       ├── decisions/       1 file = 1 quyết định
│       ├── notes/           kiến thức dùng lâu dài
│       │   └── entities/    mỗi khách, đối tác, người liên hệ, sản phẩm một trang
│       └── log/YYYY-MM.md   nhật ký, chỉ ghi thêm
├── archive/                 kho lưu chỉ đọc
└── _meta/
    ├── brain.base           truy vấn cho trang tổng (Obsidian Bases)
    └── templates/           task, decision, note, inbox, state, entity
                             (templates/vi/ = tiêu đề tiếng Việt)
```

File nặng hoặc tạo lại được (ảnh, video, PDF, bộ dữ liệu, bản build, `node_modules`) **không** để trong vault. Để ở thư mục bên cạnh, vd. `../brain-files/projects/<slug>/{artifacts,external,scratch}/`, và ghi đường dẫn tuyệt đối trong note.

## Quy ước

| Chủ đề | Quy tắc |
|---|---|
| Tên file = ID | `YYYY-MM-DD-slug.md` cho task, decision, inbox và note có ngày. Note "sống" (bảng giá, checklist) đặt tên không ngày, ghi đè khi lỗi thời. |
| Link | File có ngày: `[[YYYY-MM-DD-slug]]`. File khác: đường dẫn đầy đủ từ gốc vault, vd. `[[projects/acme/notes/pricing\|pricing]]`, vì tên trơn dễ trùng giữa các dự án. |
| Frontmatter | Khoá và giá trị tiếng Anh (dashboard lọc theo đó). Thân bài viết ngôn ngữ nào cũng được. |
| Thời gian | Một múi giờ cố định. Frontmatter `YYYY-MM-DDTHH:mm`, thân bài `YYYY-MM-DD HH:mm`. |
| Danh tính | `by:` / `from:` ghi `<công cụ>@<nơi chạy>`, vd. `claude-code@main`, `codex@feature-x`, `human`. |
| Chỉ ghi thêm | `## Thread` của task và `log/` chỉ append. Không sửa dòng của người khác. |
| Không xoá | Task bỏ → `status: dropped`. Quyết định cũ → `status: superseded` + `superseded_by`. |
| Dữ kiện và nhận định | Dữ kiện có nguồn. Nhận định là điều tự suy ra: ghi trong mục `## Nhận định` kèm mức tin (`cao`/`vừa`/`thấp`), ngày kiểm và căn cứ. Chỉ lựa chọn người có thẩm quyền đã chốt mới thành decision. |
| Không ghi bí mật | Không lưu token, mật khẩu, số tài khoản, giấy tờ tuỳ thân. |

### Trạng thái task

```
todo → doing ⇄ needs-reply / blocked → review → done
                                              ↘ dropped
```

- `needs-reply` và `blocked` bắt buộc điền `waiting_on` (ai phải trả lời hoặc gỡ).
- Người làm dừng ở `review`, dán output kiểm chứng thật vào `## Kết quả`. Người (hoặc vai trò bạn chỉ định) mới đặt `done`.

### Dòng log

```
YYYY-MM-DD HH:mm | <danh tính> | [[task]] | <status mới> | <1 câu kết quả>
```

## Bắt đầu

1. Chép thư mục `vault/` tới nơi bạn muốn để note (hoặc mở thẳng làm vault Obsidian).
2. Đổi tên `projects/example-project/` thành slug dự án đầu tiên.
3. Điền `STATE.md` theo `_meta/templates/state.md`.
4. Viết một file luật ngắn cho agent (vd. `AGENTS.md` / `CLAUDE.md` ở gốc vault): được đọc gì, được ghi gì, phải dùng template nào. Repo cố ý không kèm file này vì luật phụ thuộc công cụ và đội của bạn.
5. Tuỳ chọn: đặt thư mục template của Obsidian là `_meta/templates` (hoặc `_meta/templates/vi`), bật core plugin Bases để xem các view trong `Home.md`.

## Giấy phép

MIT, xem [LICENSE](LICENSE).
