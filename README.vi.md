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
│       └── log/             nhật ký, chỉ ghi thêm, mỗi tháng một file
│                            (tạo YYYY-MM.md ở lần ghi đầu tiên)
├── archive/                 kho lưu chỉ đọc
└── _meta/
    ├── brain.base           truy vấn cho trang tổng (Obsidian Bases)
    └── templates/           task, decision, note, inbox, state, entity
                             (templates/vi/ = tiêu đề tiếng Việt)
```

File nặng hoặc tạo lại được (ảnh, video, PDF, bộ dữ liệu, bản build, `node_modules`) **không** để trong vault. Để ở một thư mục riêng như `brain-files/projects/<slug>/{artifacts,external,scratch}/` và ghi trong note theo dạng tương đối đó (`brain-files/projects/acme/artifacts/logo-v2.png`). Mỗi máy tự chọn nơi đặt `brain-files/`. Khi chuyển máy, giữ nguyên đường dẫn tham chiếu trong note và tra từ thư mục `brain-files/` trên máy đó. Chia sẻ note cũng không lộ tên người dùng hay tên thư mục trên máy.

## Quy ước

| Chủ đề | Quy tắc |
|---|---|
| Tên file = ID | `YYYY-MM-DD-slug.md` cho task, decision, inbox và note có ngày. Note "sống" (bảng giá, checklist) đặt tên không ngày, ghi đè khi lỗi thời. |
| Link | File có ngày: `[[YYYY-MM-DD-slug]]` khi tên đó là duy nhất trong vault. File khác, và file có ngày có thể trùng tên (cùng slug ở hai dự án): đường dẫn đầy đủ từ gốc vault, vd. `[[projects/acme/notes/pricing\|pricing]]`. Tên trơn có thể âm thầm trỏ nhầm file. |
| Frontmatter | Khoá và giá trị tiếng Anh (dashboard lọc theo đó). Thân bài viết ngôn ngữ nào cũng được. |
| Thời gian | Một múi giờ cố định. Frontmatter `YYYY-MM-DDTHH:mm`, thân bài `YYYY-MM-DD HH:mm`. |
| Danh tính | `by:` / `from:` ghi `<công cụ>@<nơi chạy>`, vd. `claude-code@main`, `codex@feature-x`, `human`. |
| Chỉ ghi thêm | `## Thread` của task và `log/` chỉ append. Không sửa dòng của người khác. |
| Không xoá | Task bỏ → `status: dropped`. Quyết định cũ → `status: superseded` + `superseded_by`. Mục inbox đã phân loại thì chuyển vào `archive/`. |
| Dữ kiện và nhận định | Dữ kiện có nguồn. Nhận định là điều tự suy ra: ghi trong mục `## Nhận định` kèm mức tin (`cao`/`vừa`/`thấp`), ngày kiểm và căn cứ. Chỉ lựa chọn người có thẩm quyền đã chốt mới thành decision. |
| Không ghi bí mật | Không lưu token, mật khẩu, số tài khoản, giấy tờ tuỳ thân. |

### Trạng thái task

```
todo → doing ⇄ needs-reply / blocked → review → done
                                              ↘ dropped
```

- `needs-reply` và `blocked` bắt buộc điền `waiting_on` (ai phải trả lời hoặc gỡ). Khi đang chờ chính bạn, ghi đúng giá trị `human`: task mới hiện ở view **Waiting on me**; giá trị khác sẽ hiện ở **Waiting on others**.
- Người làm dừng ở `review`, dán output kiểm chứng thật vào `## Kết quả`. Người (hoặc vai trò bạn chỉ định) mới đặt `done`.

### Dòng log

```
YYYY-MM-DD HH:mm | <danh tính> | [[task]] | <status mới> | <1 câu kết quả>
```

`[[task]]` theo đúng quy tắc link ở trên.

## Bắt đầu

1. Chép thư mục `vault/` tới nơi bạn muốn để note và mở làm vault Obsidian (Settings → Core plugins → bật **Bases** và **Templates**; đặt thư mục template là `_meta/templates/vi`).
2. Đổi tên `projects/example-project/` thành slug dự án đầu tiên, vd. `acme`.
3. Trong `projects/acme/STATE.md`, đổi `project: example-project` thành `project: acme` và điền mục tiêu hiện tại (mẫu tiêu đề tiếng Việt: `_meta/templates/vi/state.md`).
4. Tạo task đầu tiên: file mới `projects/acme/tasks/YYYY-MM-DD-first-task.md` từ template `task`, với `project: acme`, `status: todo` và điền giờ thật cho `created`/`updated`. Mở `Home.md`: task phải hiện ở mục **Active**.
5. Viết một file luật ngắn cho agent (vd. `AGENTS.md` / `CLAUDE.md` ở gốc vault): được đọc gì, được ghi gì, phải dùng template nào. Repo cố ý không kèm file này vì luật phụ thuộc công cụ và đội của bạn.

## Giấy phép

MIT, xem [LICENSE](LICENSE).
