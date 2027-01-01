<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trường THPT Tây Ninh - Cổng thông tin &amp; Trang lớp 12A4</title>
  <style>
    :root {
      --main: #0f4c81;
      --main-dark: #093357;
      --bg: #f4f7fb;
      --card: #ffffff;
      --border: #d9e2ec;
      --text: #1f2937;
      --muted: #52606d;
      --ok: #0f766e;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      font-family: system-ui, -apple-system, "Segoe UI", sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
    }

    .wrap { max-width: 1040px; margin: 0 auto; padding: 0 16px; }

    header {
      background: linear-gradient(135deg, var(--main), var(--main-dark));
      color: #fff;
      padding: 22px 0;
    }
    header h1 { margin: 0; font-size: 28px; }
    header p { margin: 6px 0 0; opacity: 0.92; font-size: 15px; }

    nav { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 14px; }
    nav button {
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
      border: 1px solid rgba(255, 255, 255, 0.25);
      padding: 7px 13px;
      border-radius: 6px;
      cursor: pointer;
      font-size: 14px;
      font-weight: 500;
      transition: 0.2s;
    }
    nav button:hover,
    nav button.active {
      background: #fff;
      color: var(--main-dark);
      font-weight: 700;
    }

    .view { display: none; }
    .view.active { display: block; animation: fadeIn 0.25s ease; }
    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(4px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .card {
      background: var(--card);
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 20px;
      margin: 20px 0;
      box-shadow: 0 2px 8px rgba(15, 76, 129, 0.04);
    }
    .card h2 { margin-top: 0; color: var(--main-dark); }

    .grid-2 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 16px;
    }
    .grid-2 > .card { margin: 0; }

    figure { margin: 0; }
    figure img { width: 100%; height: 220px; object-fit: cover; border-radius: 8px; border: 1px solid var(--border); }
    figcaption { color: var(--muted); font-size: 14px; margin-top: 6px; }

    .video-box { position: relative; padding-bottom: 56.25%; height: 0; }
    .video-box iframe {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border: 0;
      border-radius: 8px;
    }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; }
    th, td { border: 1px solid var(--border); padding: 9px 10px; text-align: left; font-size: 14px; }
    th { background: #eef3f9; color: var(--main-dark); }
    tr:hover td { background: #f8fafc; }

    .bang-thi-dua th,
    .bang-thi-dua td { border-color: #cbd5e1; padding: 7px 8px; text-align: center; }
    .bang-thi-dua thead th { background: #f1f5f9; color: var(--text); }
    .bang-thi-dua tbody tr:nth-child(even) { background: #f8fafc; }

    .link-btn {
      background: none;
      border: none;
      color: var(--main);
      font-weight: 700;
      text-decoration: underline;
      cursor: pointer;
      padding: 0;
      font-size: inherit;
    }
    .link-btn:hover { color: var(--main-dark); }

    form { display: grid; gap: 12px; }
    label { display: flex; flex-direction: column; gap: 4px; font-weight: 600; }
    .checkbox-row { flex-direction: row; align-items: center; gap: 8px; font-weight: 400; cursor: pointer; }

    input, select, textarea, .btn {
      padding: 9px 12px;
      border-radius: 6px;
      border: 1px solid #cbd5e1;
      font-size: 14px;
      font-family: inherit;
    }
    input:focus, select:focus, textarea:focus {
      outline: none;
      border-color: var(--main);
      box-shadow: 0 0 0 3px rgba(15, 76, 129, 0.12);
    }

    .btn { background: var(--main); color: #fff; border: none; cursor: pointer; font-weight: 600; }
    .btn:hover { background: var(--main-dark); }
    .btn.secondary { background: #64748b; }
    .btn.secondary:hover { background: #475569; }
    .btn.active-filter { background: var(--main-dark); outline: 2px solid #93c5fd; }

    .row-flex { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; }
    .msg { color: var(--ok); font-weight: 600; margin: 6px 0 0; }

    /* Sơ đồ chỗ ngồi 12A4 */
    .to-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 14px;
      margin: 14px 0 20px;
    }
    .to-box {
      border: 1px solid var(--border);
      border-radius: 10px;
      padding: 12px;
      background: #f8fafc;
    }
    .to-box h4 { margin: 0 0 10px; color: var(--main-dark); }
    .desk-row {
      display: grid;
      grid-template-columns: 58px 1fr 1fr;
      gap: 6px;
      align-items: center;
      margin-bottom: 6px;
    }
    .desk-label { font-size: 12px; font-weight: 700; color: var(--muted); }
    .seat {
      background: #fff;
      border: 1px solid #cbd5e1;
      border-radius: 6px;
      padding: 5px 6px;
      font-size: 12px;
      text-align: center;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
    }

    footer {
      text-align: center;
      padding: 20px 0 36px;
      color: var(--muted);
      font-size: 14px;
      border-top: 1px solid var(--border);
      margin-top: 24px;
    }
  </style>
</head>
<body>
  <header>
    <div class="wrap">
      <h1 id="headerTitle">Trường THPT Tây Ninh</h1>
      <nav aria-label="Điều hướng chính">
        <button type="button" class="nav-btn active" data-view="school">Trang trường</button>
        <button type="button" class="nav-btn" data-view="info">Thông tin trường</button>
        <button type="button" class="nav-btn" data-view="activities">Hoạt động</button>
        <button type="button" class="nav-btn" data-view="ranking">Bảng thi đua</button>
        <button type="button" class="nav-btn" data-view="hdtn">Form HĐTN Đà Lạt</button>
        <button type="button" class="nav-btn" data-view="class12A4">Trang lớp 12A4</button>
      </nav>
    </div>
  </header>

  <main class="wrap">
    <!-- TỔNG QUAN TRƯỜNG -->
    <section id="view-school" class="view active">
      <div class="card">
        <h2>Chào mừng đến với Cổng thông tin Trường THPT Tây Ninh</h2>
        <p>Trang web tổng hợp thông tin nhà trường, hoạt động, bảng điểm thi đua, biểu mẫu HĐTN Đà Lạt và trang lớp 12A4.</p>
        <div class="grid-2">
          <div class="card">
            <h3>1. Thông tin cơ bản</h3>
            <p>Đường Nguyễn Chí Thanh, KP5, Phường Tân Ninh, Tỉnh Tây Ninh • doantruongthpttayninh@gmail.com</p>
            <button type="button" class="link-btn" data-jump="info">Xem chi tiết →</button>
          </div>
          <div class="card">
            <h3>2. Đăng ký HĐTN Đà Lạt</h3>
            <p>Biểu mẫu trực tuyến đăng ký tham gia hoạt động trải nghiệm dành cho học sinh toàn trường.</p>
            <button type="button" class="link-btn" data-jump="hdtn">Mở biểu mẫu →</button>
          </div>
          <div class="card">
            <h3>3. Hoạt động của trường</h3>
            <p>Hình ảnh lễ khai giảng và video lễ khai giảng.</p>
            <button type="button" class="link-btn" data-jump="activities">Xem ảnh &amp; video →</button>
          </div>
          <div class="card">
            <h3>4. Thi đua &amp; Trang lớp 12A4</h3>
            <p>Cập nhật bảng xếp hạng thi đua hàng tuần và liên kết trực tiếp đến trang lớp 12A4.</p>
            <button type="button" class="link-btn" data-jump="ranking">Bảng thi đua →</button> &nbsp;|&nbsp;
            <button type="button" class="link-btn" data-jump="class12A4">Trang lớp 12A4 →</button>
          </div>
        </div>
      </div>
    </section>

    <!-- 1. THÔNG TIN CƠ BẢN -->
    <section id="view-info" class="view">
      <div class="card">
        <h2>1. Thông tin cơ bản của trường</h2>
        <ul>
          <li><strong>Tên trường:</strong> Trường Trung Học Phổ Thông Tây Ninh</li>
          <li><strong>Địa chỉ:</strong> Đường Nguyễn Chí Thanh, Khu phố 5, Phường Tân Ninh, Tỉnh Tây Ninh</li>
          <li><strong>Điện thoại:</strong> (0276) 3822 345</li>
          <li><strong>Email Đoàn trường:</strong> doantruongthpttayninh@gmail.com</li>
        </ul>
      </div>
    </section>

    <!-- 2. HOẠT ĐỘNG CỦA TRƯỜNG -->
    <section id="view-activities" class="view">
      <div class="card">
        <h2>2. Hoạt động của trường (Hình ảnh &amp; Video)</h2>
        <div class="grid-2">
          <figure>
            <img src="https://i.postimg.cc/3WSJPkYK/IMG-5881.jpg" alt="Lễ khai giảng" />
            <figcaption>Lễ khai giảng năm học 2026-2027.</figcaption>
          </figure>
          <figure>
            <img src="https://i.postimg.cc/bdCNKZpN/IMG-5879.jpg" alt="Hình ảnh về lễ khai giảng" />
            <figcaption>Lễ khai giảng năm học 2026-2027.</figcaption>
          </figure>
        </div>
        <div style="margin-top:20px;">
          <h3>Video về lễ khai giảng</h3>
          <div class="video-box">
            <iframe
              src="https://www.youtube-nocookie.com/embed/12Te4oaKrWs"
              title="Video hoạt động trường THPT Tây Ninh"
              allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
              referrerpolicy="strict-origin-when-cross-origin"
              allowfullscreen>
            </iframe>
          </div>
        </div>
      </div>
    </section>

    <!-- 3. BẢNG ĐIỂM THI ĐUA -->
    <section id="view-ranking" class="view">
      <div class="card">
        <div style="text-align:center; margin-bottom:12px;">
          <div style="font-weight:700; font-size:13px; text-transform:uppercase;">
            Đoàn TNCS Hồ Chí Minh – BCH Trường THPT Tây Ninh
          </div>
          <h2 style="margin:4px 0 0;">Bảng điểm thi đua tuần 16 (Khối 12)</h2>
        </div>

        <div class="row-flex" style="margin-bottom:14px;">
          <input id="timLop" type="search" placeholder="Tìm lớp (VD: 12A1)..." style="flex:1; min-width:200px;" />
          <button type="button" class="btn" id="sapXep">Sắp xếp theo tổng điểm (Cao → Thấp)</button>
        </div>

        <div class="table-wrap">
          <table class="bang-thi-dua">
            <thead>
              <tr>
                <th rowspan="2">TT</th>
                <th rowspan="2">Lớp</th>
                <th rowspan="2">Tổng điểm tối đa</th>
                <th colspan="2">Điểm</th>
                <th rowspan="2">Tổng điểm</th>
                <th rowspan="2">TL (%)</th>
                <th rowspan="2">Loại</th>
                <th rowspan="2">Hạng</th>
                <th rowspan="2">Ghi chú</th>
              </tr>
              <tr>
                <th>Cộng</th>
                <th>Trừ</th>
              </tr>
            </thead>
            <tbody id="bangThiDua"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 4. BIỂU MẪU HĐTN ĐÀ LẠT -->
    <section id="view-hdtn" class="view">
      <div class="card">
        <h2>4. Biểu mẫu đăng ký tham gia HĐTN ở Đà Lạt</h2>
        <form id="formHdtn">
          <label>Họ và tên học sinh * <input type="text" name="hoTen" required placeholder="Nguyễn Văn A" /></label>
          <label>Lớp * <input type="text" name="lop" required placeholder="12A1" /></label>
          <label>SĐT phụ huynh * <input type="tel" name="sdt" required placeholder="09xx xxx xxx" /></label>
          <label>Vai trò mong muốn
            <select name="vaiTro">
              <option>Thành viên đội hình</option>
              <option>Văn nghệ</option>
              <option>Chụp ảnh</option>
            </select>
          </label>
          <label class="checkbox-row">
            <input type="checkbox" required />Tôi xác nhận đã có sự đồng ý của phụ huynh và cam kết chấp hành nội quy.
          </label>
          <div class="row-flex">
            <button type="submit" class="btn">Gửi đăng ký</button>
            <button type="button" class="btn secondary" id="btnXoa">Xóa danh sách tạm</button>
          </div>
          <p id="ketQua" class="msg"></p>
        </form>
      </div>

      <div class="card">
        <h3>Danh sách đăng ký tạm (lưu trên trình duyệt)</h3>
        <div class="table-wrap">
          <table>
            <thead>
              <tr><th>Họ tên</th><th>Lớp</th><th>SĐT phụ huynh</th><th>Vai trò</th></tr>
            </thead>
            <tbody id="dsDangKy"></tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- 5. TRANG LỚP 12A4 -->
    <section id="view-class12A4" class="view">
      <div class="card">
        <div class="row-flex" style="justify-content:space-between;">
          <div>
            <h2 style="margin:0;">Trang web lớp 12A4</h2>
            <p style="margin:4px 0 0; color:var(--muted);">Sĩ số bố trí: 4 tổ • Mỗi tổ 6 bàn • Mỗi bàn 2 ghế (48 chỗ ngồi)</p>
          </div>
          <button type="button" class="btn secondary" data-jump="school">← Quay về trang trường</button>
        </div>

        <hr style="border:0; border-top:1px solid var(--border); margin:18px 0;" />

        <h3>A. Danh sách &amp; sơ đồ chỗ ngồi (4 tổ × 6 bàn × 2 ghế)</h3>
        <div class="row-flex" id="toFilters" style="margin-bottom:10px;">
          <button type="button" class="btn active-filter" data-to="0">Tất cả 4 tổ</button>
          <button type="button" class="btn" data-to="1">Tổ 1</button>
          <button type="button" class="btn" data-to="2">Tổ 2</button>
          <button type="button" class="btn" data-to="3">Tổ 3</button>
          <button type="button" class="btn" data-to="4">Tổ 4</button>
        </div>

        <form id="formSeat" class="row-flex" style="margin-bottom:14px;">
          <select id="selTo" aria-label="Chọn tổ">
            <option value="1">Tổ 1</option>
            <option value="2">Tổ 2</option>
            <option value="3">Tổ 3</option>
            <option value="4">Tổ 4</option>
          </select>
          <select id="selBan" aria-label="Chọn bàn">
            <option value="1">Bàn 1</option><option value="2">Bàn 2</option><option value="3">Bàn 3</option>
            <option value="4">Bàn 4</option><option value="5">Bàn 5</option><option value="6">Bàn 6</option>
          </select>
          <select id="selGhe" aria-label="Chọn ghế">
            <option value="A">Ghế A</option>
            <option value="B">Ghế B</option>
          </select>
          <input id="inputHocSinh" type="text" placeholder="Tên học sinh..." required style="min-width:190px;" />
          <button type="submit" class="btn">Cập nhật chỗ ngồi</button>
        </form>

        <div class="to-grid" id="soDoChoNgoi"></div>

        <div class="table-wrap">
          <table>
            <thead>
              <tr><th>Tổ</th><th>Bàn</th><th>Ghế A</th><th>Ghế B</th></tr>
            </thead>
            <tbody id="bangChoNgoi"></tbody>
          </table>
        </div>

        <hr style="border:0; border-top:1px solid var(--border); margin:24px 0;" />

        <h3>B. Hình ảnh hoạt động chung của lớp 12A4</h3>
        <div class="grid-2" id="anhChungLop"></div>
      </div>
    </section>
  </main>

  <footer>
    <div class="wrap">
      © Trường THPT Tây Ninh •
      <button type="button" class="link-btn" data-jump="school">Trang trường</button> |
      <button type="button" class="link-btn" data-jump="class12A4">Trang lớp 12A4</button>
    </div>
  </footer>

  <script>
    const $ = (id) => document.getElementById(id);
    const esc = (s) => String(s ?? '').replace(/[&<>"']/g, (c) => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[c]));
    const readStore = (k, fallback) => { try { return JSON.parse(localStorage.getItem(k)) ?? fallback; } catch { return fallback; } };

    // 1. Điều hướng
    function openView(viewId) {
      document.querySelectorAll('.view').forEach((v) => v.classList.toggle('active', v.id === 'view-' + viewId));
      document.querySelectorAll('.nav-btn').forEach((b) => b.classList.toggle('active', b.dataset.view === viewId));
      const is12A4 = viewId === 'class12A4';
      $('headerTitle').textContent = is12A4 ? 'Trang web lớp 12A4 - THPT Tây Ninh' : 'Trường THPT Tây Ninh';
      $('headerSub').textContent = is12A4 ? '4 tổ • 24 bàn • 48 ghế' : 'Đoàn kết - Kỷ cương - Sáng tạo - Hội nhập';
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }
    document.querySelectorAll('.nav-btn').forEach((b) => b.addEventListener('click', () => openView(b.dataset.view)));
    document.querySelectorAll('[data-jump]').forEach((el) => el.addEventListener('click', () => openView(el.dataset.jump)));

    // 2. Bảng thi đua
    const duLieuKhoi12 = [
      { lop: '12A1', toiDa: 185, cong: 185, tru: 10, tong: 175, tl: 94.59, loai: 'A', hang: 9, ghiChu: '' },
      { lop: '12A2', toiDa: 180, cong: 177, tru: 80, tong: 97,  tl: 53.89, loai: 'B', hang: 12, ghiChu: '' },
      { lop: '12A3', toiDa: 180, cong: 180, tru: 30, tong: 150, tl: 83.33, loai: 'A', hang: 11, ghiChu: '' },
      { lop: '12A4', toiDa: 180, cong: 180, tru: 0,  tong: 180, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' },
      { lop: '12A5', toiDa: 180, cong: 177, tru: 0,  tong: 177, tl: 98.33, loai: 'A', hang: 7, ghiChu: '' },
      { lop: '12A6', toiDa: 180, cong: 177, tru: 0,  tong: 177, tl: 98.33, loai: 'A', hang: 7, ghiChu: '' },
      { lop: '12A7', toiDa: 180, cong: 180, tru: 0,  tong: 180, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' },
      { lop: '12A8', toiDa: 190, cong: 187, tru: 20, tong: 167, tl: 87.89, loai: 'A', hang: 10, ghiChu: '' },
      { lop: '12A9', toiDa: 180, cong: 180, tru: 0,  tong: 180, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' },
      { lop: '12A10', toiDa: 180, cong: 180, tru: 0, tong: 180, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' },
      { lop: '12A11', toiDa: 180, cong: 180, tru: 0, tong: 180, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' },
      { lop: '12A12', toiDa: 185, cong: 185, tru: 0, tong: 185, tl: 100.00, loai: 'A', hang: 1, ghiChu: '' }
    ];
    let sapXepGiam = true;

    function capNhatHienThi() {
      const q = $('timLop').value.trim().toLowerCase();
      const rows = duLieuKhoi12
        .filter((r) => r.lop.toLowerCase().includes(q))
        .sort((a, b) => (sapXepGiam ? b.tong - a.tong : a.tong - b.tong));

      $('bangThiDua').innerHTML = rows.length
        ? rows.map((r, i) => `
            <tr>
              <td>${i + 1}</td><td><strong>${esc(r.lop)}</strong></td><td>${r.toiDa}</td><td>${r.cong}</td><td>${r.tru}</td>
              <td><strong>${r.tong}</strong></td><td>${r.tl.toFixed(2).replace('.', ',')}</td><td>${esc(r.loai)}</td><td>${r.hang}</td><td>${esc(r.ghiChu)}</td>
            </tr>`).join('')
        : '<tr><td colspan="10" style="color:var(--muted);">Không tìm thấy lớp phù hợp.</td></tr>';
    }
    $('timLop').addEventListener('input', capNhatHienThi);
    $('sapXep').addEventListener('click', () => {
      sapXepGiam = !sapXepGiam;
      $('sapXep').textContent = `Sắp xếp theo tổng điểm (${sapXepGiam ? 'Cao → Thấp' : 'Thấp → Cao'})`;
      capNhatHienThi();
    });
    capNhatHienThi();

    // 3. Form HĐTN
    const KEY = 'hdtn_dalat_single_html';
    function renderDs() {
      const list = readStore(KEY, []);
      $('dsDangKy').innerHTML = list.length
        ? list.map((x) => `<tr><td>${esc(x.hoTen)}</td><td>${esc(x.lop)}</td><td>${esc(x.sdt)}</td><td>${esc(x.vaiTro)}</td></tr>`).join('')
        : '<tr><td colspan="4" style="text-align:center; color:var(--muted);">Chưa có học sinh nào đăng ký.</td></tr>';
    }
    $('formHdtn').addEventListener('submit', (e) => {
      e.preventDefault();
      const list = readStore(KEY, []);
      list.push(Object.fromEntries(new FormData(e.target).entries()));
      localStorage.setItem(KEY, JSON.stringify(list));
      $('ketQua').textContent = '✓ Đã ghi nhận đăng ký.';
      e.target.reset();
      $('formHdtn').lop.value = '12A4';
      renderDs();
    });
    $('btnXoa').addEventListener('click', () => { localStorage.removeItem(KEY); renderDs(); });
    renderDs();

    // 4. Lớp 12A4: 4 tổ × 6 bàn × 2 ghế + ảnh hoạt động chung
    const SEAT_KEY = 'lop_12a4_seats_v1';
    const DEFAULT_SEATS = (() => {
      const data = {};
      for (let t = 1; t <= 4; t++) {
        data[t] = [];
        for (let b = 1; b <= 6; b++) {
          const stt = (t - 1) * 12 + (b - 1) * 2;
          data[t].push({ ban: b, a: `HS ${stt + 1}`, bSeat: `HS ${stt + 2}` });
        }
      }
      return data;
    })();

    let seats = readStore(SEAT_KEY, DEFAULT_SEATS);
    let activeTo = 0;

    const CLASS_PHOTOS = [
      { title: 'Tập thể 12A4 tại Lễ khai giảng', src: 'https://i.postimg.cc/pm6jRP81/1K1STUL9V-4AD3O6.jpg' },
      { title: 'Sinh hoạt cờ ', src: 'https://i.postimg.cc/hQvJHwjY/IMG-5490.jpg' },
      { title: 'Hội trại ', src: 'https://i.postimg.cc/jn2WG92Y/IMG-5898.jpg' },
      { title: 'Hoạt động ngoại khóa ', src: 'https://i.postimg.cc/D40WtD0k/IMG-5899.jpg' }
    ];

    $('anhChungLop').innerHTML = CLASS_PHOTOS.map((p) => `
      <figure>
        <img src="${p.src}" alt="${esc(p.title)}" />
        <figcaption>${esc(p.title)}</figcaption>
      </figure>
    `).join('');

    function renderSeats() {
      const tos = activeTo ? [activeTo] : [1, 2, 3, 4];

      $('soDoChoNgoi').innerHTML = tos.map((t) => `
        <div class="to-box">
          <h4>Tổ ${t} (6 bàn • 12 ghế)</h4>
          ${seats[t].map((row) => `
            <div class="desk-row">
              <span class="desk-label">Bàn ${row.ban}</span>
              <div class="seat" title="${esc(row.a)}">${esc(row.a)}</div>
              <div class="seat" title="${esc(row.bSeat)}">${esc(row.bSeat)}</div>
            </div>
          `).join('')}
        </div>
      `).join('');

      $('bangChoNgoi').innerHTML = tos.flatMap((t) =>
        seats[t].map((row) => `
          <tr>
            <td>Tổ ${t}</td>
            <td>Bàn ${row.ban}</td>
            <td>${esc(row.a)}</td>
            <td>${esc(row.bSeat)}</td>
          </tr>
        `)
      ).join('');
    }

    $('toFilters').addEventListener('click', (e) => {
      const btn = e.target.closest('button[data-to]');
      if (!btn) return;
      activeTo = Number(btn.dataset.to);
      $('toFilters').querySelectorAll('button').forEach((b) => b.classList.toggle('active-filter', b === btn));
      renderSeats();
    });

    $('formSeat').addEventListener('submit', (e) => {
      e.preventDefault();
      const t = Number($('selTo').value);
      const b = Number($('selBan').value) - 1;
      const g = $('selGhe').value;
      const name = $('inputHocSinh').value.trim();
      if (!name) return;
      if (g === 'A') seats[t][b].a = name;
      else seats[t][b].bSeat = name;
      localStorage.setItem(SEAT_KEY, JSON.stringify(seats));
      $('inputHocSinh').value = '';
      renderSeats();
    });

    renderSeats();
  </script>
</body>
</html>
