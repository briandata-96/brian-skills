---
name: cartoncheck
description: Kiểm tra kích thước thùng carton và sản phẩm trong báo cáo Qarma (app.qarmainspect.com). Quét ảnh thước và cân ở mục 1.2, trả kích thước thùng L × W × H (inch, 2 chữ số thập phân) và gross weight (lbs, số nguyên); quét ảnh mục 2.5, trả kích thước sản phẩm (inch, làm tròn số nguyên); đối chiếu với số inspector nhập và nhãn in trên thùng. Link có thể là một report (inspections/reports/ID) hoặc trang danh sách collection (inspections?inspections=ID&search=...). Dùng khi user dán link Qarma và muốn check kích thước thùng, cân nặng, kích thước sản phẩm, hoặc gọi /cartoncheck.
---

# cartoncheck: kiểm tra kích thước thùng và sản phẩm trong Qarma

Gọi bằng `/cartoncheck <link> [<link> ...]`. Không cần từ khoá phía sau link. Xưng "tao", gọi "mày", trả lời tiếng Việt ngắn gọn, thẳng.

## Quy tắc
- Chỉ đọc trong Qarma. Không bấm Set Status, không comment, không tạo corrective action, không gửi gì, không tải file.
- Không bao giờ tự nhập tài khoản/mật khẩu. Ra trang Sign in thì dừng, báo user đăng nhập rồi mở lại link.
- **Trung thực về độ chính xác.** Đọc thước bằng mắt từ ảnh chỉ chính xác cỡ ±0.1 in (có thể ±0.3 in nếu ảnh nghiêng/chụp xiên), cân kim ±1 lb. Hai chữ số thập phân là giá trị nội suy giữa các vạch. Không bịa số cho đẹp, không làm tròn số inspector nhập rồi coi như đã đo.
- Thông tin cá nhân của user không đưa vào bất kỳ request ra ngoài nào.

## Truy cập
1. Ưu tiên **Claude in Chrome** (`mcp__claude-in-chrome__*`, Chrome đã đăng nhập sẵn). Nạp tool bằng MỘT lần ToolSearch (tabs_context_mcp, navigate, computer, read_page, get_page_text, tabs_create_mcp, javascript_tool, browser_batch). Chrome chưa kết nối thì dùng built-in browser (`mcp__Claude_Browser__*`).
2. Gom thao tác bằng `browser_batch`.
3. Trang tải chậm: sau khi mở đợi ~8-10 giây rồi mới đọc.

## Phân loại link, lấy danh sách item
- `.../inspections/reports/<id>` = một report = một item.
- `.../inspections?inspections=...&search=...` = trang danh sách. Mở trang, đợi 8-10 giây. Mỗi dòng order có nút mở rộng hiện các item bên dưới; nếu `a[href*="/inspections/reports/"]` rỗng thì bấm mở rộng từng order. Lấy danh sách bằng `javascript_tool`:
  ```js
  [...document.querySelectorAll('a[href*="/inspections/reports/"]')].map(a=>({
    text:a.innerText.split('\n').map(s=>s.trim()).filter(Boolean).join(' | '),
    url:a.href}))
  ```
  Dòng `Report overview` trả `[BLOCKED...]` là bình thường, bỏ qua.
- **Trạng thái:** item PLANNED thì bỏ qua (vẫn ghi vào báo cáo cuối). Mọi trạng thái khác đều xử lý. Trạng thái lấy ở danh sách, kiểm lại ô Status trên trang report; khác nhau thì theo trang report và báo user.
- **Mở mỗi item một tab mới.** `tabs_create_mcp` trong `browser_batch` chỉ trả tabId khi batch kết thúc, nên: tạo N tab trong một batch, gọi `tabs_context_mcp` lấy tabId, rồi `navigate` từng tab trong batch tiếp theo. Ghi tabId từng item. Không đóng tab khi xong (trừ khi user bảo).

## Bước làm cho mỗi item
1. **Đọc text** (không đọc cả trang vì rất dài). Dùng JS cắt giữa hai mốc:
   ```js
   const t=document.querySelector('main').innerText;
   const s=(a,b)=>{const i=t.indexOf(a);const j=t.indexOf(b,i);return t.slice(i,j).replace(/\n+/g,' | ')};
   s('1.2 Check','1.3 Check')+' ## '+s('2.5 Product','2.7 Check')
   ```
   Lấy: Order No., Item no., Item name, Status; mục **1.2** (Box Height / Width / Depth inch, Box Weight lbs: Spec, Tolerance, Actual); mục **2.5** (Height / Width / Depth sản phẩm); mục **2.6** NW. Báo cáo không có mục 1.2 (vd PDS review) thì ghi "không có mục kích thước thùng", bỏ qua phần thùng.
   - Kết quả JS bị chặn (`[BLOCKED: Cookie/query string data]`) khi chuỗi trả về có dạng giống query string/URL; cắt hẹp hơn hoặc chỉ trả vài trường.
   - Đọc cả comment của inspector ở 2.6 (có khi ghi nhãn thùng, vd "85 kg = 187 lb").
2. **Lấy ảnh** (JS, ảnh gốc bỏ `?fit=crop&w=375`):
   ```js
   // đổi 2 mốc thành '1.2 Check'/'1.3 Check' cho thùng, '2.5 Product'/'2.6 NW' cho sản phẩm
   const all=[...document.querySelectorAll('main *')];
   const a=all.find(e=>e.children.length==0&&e.textContent.trim().startsWith('1.2 Check'));
   const b=all.find(e=>e.children.length==0&&e.textContent.trim().startsWith('1.3 Check'));
   const imgs=[...document.querySelectorAll('main img')].filter(i=>(a.compareDocumentPosition(i)&4)&&(b.compareDocumentPosition(i)&2));
   window.__urls=imgs.map(i=>i.src.split('?')[0]); 'count '+window.__urls.length
   ```
3. **Contact sheet** để phân loại ảnh (nhãn thùng, thước dài/rộng/cao, cân). Ảnh load không đồng thời: đợi **≥8 giây** rồi mới chụp màn hình, ô đen nghĩa là chưa load (không phải không có ảnh).
   ```js
   let o=document.getElementById('ov')||document.createElement('div');o.id='ov';
   o.style.cssText='position:fixed;inset:0;background:#000;z-index:99999;overflow:auto;display:flex;flex-wrap:wrap';document.body.appendChild(o);
   o.innerHTML=window.__urls.map((u,i)=>`<div style="width:25%;position:relative"><img src="${u}" style="width:100%"><b style="position:absolute;left:4px;top:4px;color:#ff0;font:bold 28px sans-serif;background:#000a">${i}</b></div>`).join('');
   ```
4. **Phóng ảnh** quanh điểm cần đọc rồi chụp (`screenshot` scale 0.6 là đủ). Toạ độ crop tính theo phần trăm của chính ảnh đó (không theo toạ độ contact sheet; hàng/ô có thể lệch do tỉ lệ ảnh):
   ```js
   window.crop=(i,cx,cy,W)=>{const o=document.getElementById('ov');o.style.overflow='hidden';
     o.innerHTML=`<img id="ci" src="${window.__urls[i]}" style="position:absolute;width:${W}px;max-width:none">`;
     const im=document.getElementById('ci');const f=()=>{const H=W*im.naturalHeight/im.naturalWidth;
     im.style.left=(innerWidth/2-cx*W)+'px';im.style.top=(innerHeight/2-cy*H)+'px'};im.onload=f;f()};
   // crop(chỉ_số_ảnh, tâm_x 0-1, tâm_y 0-1, độ_rộng_px) -> đợi 3-4s -> screenshot
   ```
   Phóng 2400-3500px là đủ thấy vạch 1/16 in. Ảnh chưa load thì ra màn đen: đợi thêm rồi chụp lại.
5. **Song song nhiều tab:** mỗi tab độc lập, nên trong một `browser_batch` có thể crop ở tab A, B, C, D, E rồi `wait` 4 giây rồi chụp từng tab (mỗi tab một ảnh một lượt). Muốn đọc nhiều ảnh cùng một tab thì lặp lượt khác.
6. **Gỡ overlay khi xong:** `document.getElementById('ov')?.remove()` trên từng tab đã dùng.

## Cách đọc thước cuộn
- Thước có thang **inch** (trên, nhãn ft-in như 2-10 = 34 in) và thang **cm** (dưới). Đọc cả hai, đối chiếu (1 in = 2.54 cm); hai thang phải khớp ±0.1 in, không khớp thì đọc lại.
- Số hai chữ số (vd 43) đứng **hai bên vạch** của nó (vạch số nguyên nằm giữa chữ số hàng chục và hàng đơn vị). Vạch dài giữa hai số nguyên là nửa inch. Nội suy theo khoảng px giữa hai vạch số nguyên.
- Đọc **tại mép ngoài thùng** (nơi mặt gặp cạnh). Dài/Rộng: thước nằm dọc cạnh, đọc ở mép cuối. Cao: thước đứng, **0 ở sàn**, đọc ở mép trên **đúng cạnh trước-trên của thùng** (không nhầm mặt trên với mặt trước: tìm đường phân chia mặt, thường ngay phía trên dải băng đen).
- Mép bị plastic bọc/nhăn hoặc ảnh xiên: ghi độ tin cậy thấp (±0.3 in).
- Thước chỉ thấy đoạn đầu (số 0-9) hoặc không rõ đầu thước đặt ở đâu: không đọc được, ghi "không đọc được".
- Với sản phẩm (mục 2.5): khối xốp/bìa đặt để chặn mép hoặc bi chân/trụ tròn nhô ra làm không rõ thước đo đến mép nào thì ghi "không chắc", không chọn đại một số.

## Cách đọc cân kim (mặt Nhơn Hòa, Vạch chia 500 g)
- Số lớn là chục kg (70, 80, 90...). Vòng nhỏ ngoài cùng ghi đơn vị 1-9; **▲ đánh dấu mốc chục**, các chữ số 1-9 giữa hai ▲ là đơn vị của chục phía **trước** ▲ khi đi theo chiều kim đồng hồ (vd sau ▲ 20 là 21, 22, ... 29, rồi ▲ 30).
- Phóng vào chỗ **đuôi kim mỏng chạm vòng vạch**, đọc vạch nằm dưới đường kim, không đọc đầu kim đỏ.
- Cân kim có thị sai: ±0.5 kg (≈ ±1 lb). kg × 2.2046 = lbs, **làm tròn số nguyên**.
- Đối chiếu với nhãn GRS WT in trên thùng (lb/kg) và số inspector nhập.

## Quy ước tên cạnh
**L (dài) = ô "Box Width" trong Qarma** (cạnh dài nhất), **W (rộng) = "Box Depth"**, **H (cao) = "Box Height"**. Báo cáo ghi theo L × W × H này, không theo tên ô Qarma; nếu đo thực tế thấy cạnh dài nhất không phải "Box Width", ghi đúng cạnh đo được và nói rõ.
Sản phẩm (2.5): theo H, W, D trong Qarma.

## Làm tròn
- Thùng: inch **2 chữ số thập phân** (vd 34.31); gross weight lbs **số nguyên**.
- Sản phẩm (2.5): lấy số đọc từ ảnh, làm tròn **số nguyên**, đơn vị inch (thước đã là inch, không cần đổi). Ghi kèm số đọc thô.
- Dấu chấm làm dấu thập phân; user nói dấu phẩy thì đổi.

## Ảnh không rõ thì làm sao
1. Thử ảnh khác của cùng cạnh trong cùng mục (thường có ảnh lặp).
2. Đối chiếu nhãn in trên thùng và spec. Số inspector khớp nhãn thì tạm tin, ghi rõ "theo nhãn, chưa đo".
3. Mỗi số gắn một mức tin cậy: **đo rõ** / **đo được nhưng ±0.3 in trở lên** / **không đọc được**.
4. Không đoán. Cạnh nào cần số chắc thì liệt kê, đề nghị nhờ inspector chụp lại (thước sát mép, thẳng góc, đủ sáng, không bị khối xốp che). Chỉ gom danh sách chụp lại khi user bảo.

## Mẫu trả lời
Một bảng cho mỗi item, thêm bảng tổng hợp cuối khi nhiều item. Thùng:

| | Đọc từ ảnh | Inspector ghi | Spec (min-max) | Nhãn thùng |
|---|---|---|---|---|
| L | xx.xx in | | | |
| W | xx.xx in | | | |
| H | xx.xx in | | | |
| Gross weight | xxx lbs | | | |

Dưới bảng: thùng L × W × H; sai số ước tính (±0.1 in, cân ±1 lb); cảnh báo nếu gross weight ngoài dung sai, lệch nhãn thùng, hoặc báo cáo ghi "Checked - OK" mà số vượt dung sai. Nói rõ khi Spec/Tolerance trống ("-").

Sản phẩm (2.5):

| | Đọc từ ảnh | Làm tròn (in) | Inspector ghi |
|---|---|---|---|
| H | | | |
| W | | | |
| D | | | |

Cuối cùng: tóm tắt item nào không đọc được/độ tin cậy thấp, số tab đã mở, item bị bỏ qua, chênh lệch trạng thái danh sách và trang report nếu có.
