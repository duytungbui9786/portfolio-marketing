# Portfolio — Build Log

Trang portfolio 1 file `index.html` tĩnh (HTML + CSS inline, không JS ngoài animation CSS), width cố định 841px, font "Be Vietnam Pro". Ảnh nằm trong `assets/`, chia theo từng case study.

---

## 0. Cấu trúc chung

- `.page` — khung 841px, `overflow:hidden`, nền trắng, chứa toàn bộ section theo thứ tự dọc.
- Mỗi section được đánh số bằng comment `<!-- ══ N. TÊN ══ -->` trong HTML và khối `/* N. TÊN */` tương ứng trong `<style>`.
- Bảng màu đỏ lặp lại theo từng brand (không dùng chung 1 mã cho tất cả):
  | Brand | Đỏ chính |
  |---|---|
  | Site chung / Skill / 3M | `#E63428`, `#EC3E28`, `#CC1F1F` |
  | Babilala | `#E02F22` |
  | Monkey Junior | `#EC3E28` |
  | Miaket | `#FF4133` |

---

## 1. HEADER

Thẻ trắng bo góc (`.hdr-card`, shadow nhẹ) chứa wordmark "PORTFOLIO", sticker cam tên + năm đè lên góc dưới-phải, ngôi sao, mũi tên con trỏ đen, và băng keo đỏ (`.hdr-tape`) tràn ra ngoài card ở cạnh dưới.

## 2. TICKER

Băng đỏ chạy chữ "CONTENT MARKETING" lặp vô hạn — cơ chế marquee dùng chung cho mọi ticker trong trang:
```css
@keyframes marquee { 0%{transform:translateX(0)} 100%{transform:translateX(-50%)} }
.ticker-track { display:flex; white-space:nowrap; animation:marquee 22s linear infinite; }
```
Nội dung bên trong track phải lặp lại **đúng 2 lần liên tiếp** (hoặc là bội số của 1 pattern) để `-50%` tạo vòng lặp liền mạch.

## 3. INFO

Section nền `#f2f2f2`, cao ~458px. Ảnh avatar (giấy trắng nghiêng phía sau tạo hiệu ứng polaroid) đặt tại x=30/y=47, đè lên băng cam `#ec3e28` có lưới caro (`repeating-linear-gradient` trắng 18% opacity, spacing 39px) bắt đầu từ y=156. Bio card kính mờ (`backdrop-filter: blur(6px)`, nền trắng 72% opacity) đặt bên phải, x=394/y=138. Dải đỏ + nút "Résumé" nằm sát đáy section.

*(Spec pixel chi tiết ban đầu của section này xem Git history / phần cũ của file — đã gộp vào bảng trên cho gọn.)*

## 4. INSIGHTS

Băng đỏ dưới INFO chứa nút Resume đè lên, theo sau là 2 ảnh insight full-width xếp dọc.

## 5. WHERE TO FIND ME

3 mục liên hệ (email / phone / facebook) xếp hàng ngang, icon ký tự đơn giản.

## 6. KINH NGHIỆM

Pill đỏ "KINH NGHIỆM" căn giữa làm heading, bên dưới là grid 2 cột (`display:grid; grid-template-columns:1fr 1fr`) chứa 4 job card — mỗi card có ngày, tên công ty, role pill màu theo trạng thái (`.orange/.green/.red`), và bullet list mô tả.

## 7. SKILL — bảng thông báo đỏ

`.skill-board` nền là ảnh `background.png` (bảng đỏ bo góc có 4 lỗ đinh + thanh ngang mờ ở giữa trên). Cấu trúc:
- `.skill-board-hd` — 2 label "Skills" / "Tools" nằm trên 1 dòng, căn giữa theo bề rộng của thanh ngang trong ảnh nền, đẩy xuống dưới hình cà chua lớn (`.skill-tomato-big`, absolute, đè lên góc trên-trái).
- `.skill-columns` — flex row 2 cột: `.skill-col-left` (Strategy/Social — các tag `.stag` bo méo nhẹ bằng `rotate` xen kẽ) và `.skill-col-right` (Creative logos + `.skill-tool-card` — thẻ trắng bo góc chứa logo tool, có ribbon trang trí `.skill-tool-ribbon` đặt **tách riêng khỏi** card làm sibling tuyệt đối để nhô ra ngoài mép card mà không bị bo góc "cắt" (bài học: không dùng 2 background-image xếp lớp cho hiệu ứng này — lớp trên sẽ đè vuông góc lên corner-radius của lớp dưới).
- `.slogo-pair` — mỗi hàng logo dùng `flex:1; min-width:0` trên các `<img>` để chúng tự co giãn lấp đầy hàng bất kể tỉ lệ ảnh gốc khác nhau (bài học flexbox: thiếu `min-width:0` khiến ảnh tràn ra ngoài do `min-width:auto` mặc định chặn shrink).

## 8–9. CASE STUDY: 3M AUTOFILM

Pattern "case study" lặp lại cho mọi brand phía sau, gồm 3 khối:
1. **Ticker + Hero** — băng chạy tên brand, cách 1 khoảng trắng (`*-gap`), rồi `*-hero` nền đỏ có caro (`::before` với `repeating-linear-gradient` 2 chiều), chứa ảnh sản phẩm/logo bên trái và card thoại bên phải (đè nhẹ lên nhau bằng `margin-left` âm).
2. **Plan/Campaign** — banner đỏ tiêu đề + block text (heading nhỏ + bullet có nhãn bold), kết bằng 1 box đỏ bo góc chứa pill trắng "VAI TRÒ" + nội dung.
3. **Case-study report** — ảnh chart/số liệu (`casestudy.png`) chèn nguyên khối full-width — không dựng lại bằng CSS vì đây là ảnh chụp dashboard/chart thật.

## 10–13. CASE STUDY: BABILALA

Giống pattern trên, khác biệt chính:
- Logo mascot (`.lala-logo`) dùng `position:absolute` phóng to, `bottom` âm để **nhô ra khỏi mép dưới** của hero — do đó `.lala-hero` phải đổi `overflow:hidden → visible` và thêm `margin-bottom` bù lại, nếu không `.page{overflow:hidden}` sẽ cắt mất phần nhô ra.
- Report được xuất thành **nhiều ảnh rời** (`image.png`, `image copy.png`→`image_copy.png`, `image_2..4.png`) ghép lại bằng cách xếp chồng sát nhau (không gap) — vì mỗi ảnh là 1 lát cắt của cùng 1 thanh nền màu (thanh xanh navy bên trái), xếp đúng thứ tự sẽ tự nối liền mạch.
- Content mẫu (`Content social post`, `Content PR`) là ảnh chụp bài đăng/bài viết thật, xếp full-width hoặc 2 cột (`.lala-pr-row`, dùng `flex:1; min-width:0` như trên).

## 14–16. CASE STUDY: MONKEY JUNIOR

Cùng pattern, khác:
- Ticker **có chạy animation** (`ticker-track`) — Monkey Junior yêu cầu slide chạy thay vì đứng yên như Babilala.
- Card trong hero dùng `width` cố định + `margin:0 auto` để tự căn giữa phần không gian còn lại (sau khi trừ chỗ cho logo absolute), thay vì `flex:1` kéo giãn hết cỡ.
- Pill tiêu đề card (`.monkey-card-pill`) đặt `position:absolute; top:0; transform:translate(-50%,-50%)` để đè lên đúng viền trên của card — pattern pill "cưỡi" lên border dùng lại ở Miaket/plan-role.

## 17–18. CASE STUDY: MIAKET

Cùng pattern; điểm khác: card hero căn trái (không có pill, chỉ có dòng bold mở đầu + đoạn text), ticker chạy animation.

## 19. FOOTER

1 ảnh full-width (`footer.png` — chữ "thank you, let's connect" + hoạ tiết cà chua) đóng trang, hô ứng lại motif cà chua ở section Skill.

---

## Asset organization

- Toàn bộ ảnh gốc từng nằm trong `.figma/` (dot-folder — dễ bị các platform deploy tĩnh như Netlify/Vercel bỏ qua) đã đổi tên thành `assets/`.
- Đã dọn 11 file không dùng: 9 ảnh screenshot thiết kế gốc dùng để đối chiếu lúc build (`design_full.png`, `section_*.png`, `figma.png`, `figma_full.png`) + 2 asset thừa (`small_tomato.png`, `infor/background.png`).
- File `assets/lala/image copy.png` (có khoảng trắng trong tên) đã đổi thành `image_copy.png` để tránh phụ thuộc URL-encoding (`%20`).

## Kỹ thuật lặp lại nhiều lần (đáng nhớ khi build thêm case study mới)

1. **Marquee ticker**: dùng chung `@keyframes marquee` + class `.ticker-track`; nội dung bên trong phải lặp nguyên 1 chu kỳ 2 lần.
2. **Logo/mascot nhô ra khỏi khung**: `position:absolute` trên phần tử logo + `overflow:visible` trên khung cha + `margin-bottom` bù trừ trên khung cha để `.page{overflow:hidden}` không cắt mất.
3. **Pill "cưỡi" lên viền card**: `position:absolute; top:0; left:50%; transform:translate(-50%,-50%)`.
4. **Hàng ảnh/logo tỉ lệ khác nhau chia đều 1 hàng**: `flex:1; min-width:0` trên từng ảnh — thiếu `min-width:0` là nguyên nhân phổ biến nhất gây tràn/mất ảnh trong các hàng flex ở trang này.
5. **Report/dashboard nhiều ảnh nối tiếp**: xếp trực tiếp không gap, đúng thứ tự xuất — không tự dựng lại chart bằng CSS.
