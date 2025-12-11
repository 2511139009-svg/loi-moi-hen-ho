<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>💌 Lời Mời Hoàn Hảo Từ Tớ! 💌</title>
    
    <link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@400;700&family=Comfortaa:wght@400;700&display=swap" rel="stylesheet">
    
    <style>
        /* ================================================= */
        /* == PHẦN 1: CUSTOM VARIABLES == */
        /* ================================================= */
        :root {
            --primary-color: #A0C4FF; 
            --secondary-color: #E7F0FF; 
            --background-color: #ffffff; 
            --text-color: #333366; 
            --shadow-color: rgba(160, 196, 255, 0.6); 
            
            --title-font: 'Dancing Script', cursive; 
            --body-font: 'Comfortaa', cursive; 
            --border-radius: 18px; 
            --transition-duration: 0.6s; 
        }

        /* ================================================= */
        /* == PHẦN 2: CẤU TRÚC VÀ HIỆU ỨNG (TỐI ƯU KÍCH THƯỚC & FULLSCREEN) == */
        /* ================================================= */
        
        /* Chắc chắn Fullscreen */
        html, body {
            height: 100%;
            width: 100%;
            margin: 0;
            padding: 0;
            overflow: hidden; 
        }

        body { 
            font-family: var(--body-font); 
            background-color: var(--secondary-color); 
            color: var(--text-color); 
            display: flex; 
            justify-content: center; 
            align-items: center; 
            height: 100%; 
            width: 100%;
            font-size: 14px; 
        }
        
        .page-container { 
            background: var(--background-color); 
            border-radius: var(--border-radius); 
            box-shadow: 0 15px 40px var(--shadow-color); 
            max-width: 600px; 
            width: 90%; 
            max-height: 95vh; 
            height: 95vh; 
            text-align: center; 
            position: relative; 
            min-height: 450px; 
            overflow: hidden; 
        }
        
        /* Cấu hình Trang (Page Sections) - Đã thêm cuộn dọc */
        .page { 
            width: 100%;
            height: 100%;
            padding: 25px; 
            box-sizing: border-box;
            position: absolute; 
            top: 0;
            left: 0;
            opacity: 0;
            visibility: hidden; 
            transform: translateY(30px);
            transition: opacity var(--transition-duration) ease-out, 
                        transform var(--transition-duration) ease-out,
                        visibility 0s linear var(--transition-duration);
            z-index: 1;
            display: flex;
            flex-direction: column;
            justify-content: flex-start; 
            align-items: center;
            overflow-y: auto; 
        }
        
        .page.active { 
            opacity: 1; 
            visibility: visible;
            transform: translateY(0); 
            z-index: 2; 
            transition: opacity var(--transition-duration) ease-out, 
                        transform var(--transition-duration) ease-out,
                        visibility 0s linear 0s;
        }
        
        .page.fade-out {
            opacity: 0;
            transform: translateY(-30px);
            visibility: hidden;
            z-index: 1;
        }

        /* --- CSS cho Tiêu đề, Nút và Menu --- */
        h1 { 
            font-family: var(--title-font); 
            color: var(--primary-color); 
            margin-bottom: 15px; 
            font-size: 2.5em; 
            line-height: 1.2; 
        }
        p { 
            font-size: 1em; 
            line-height: 1.5; 
            margin-bottom: 10px; 
        }
        .btn { 
            background-color: var(--primary-color); 
            color: white; 
            border: none; 
            padding: 12px 25px; 
            margin: 8px 4px; 
            border-radius: 50px; 
            cursor: pointer; 
            font-size: 1em; 
            font-weight: 700; 
            transition: background-color 0.3s, transform 0.2s; 
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15); 
        }
        .btn:hover { background-color: #799dff; transform: translateY(-3px); }
        .btn-secondary { background-color: var(--secondary-color); color: var(--primary-color); border: 2px solid var(--primary-color); box-shadow: none; }
        .btn-selected { background-color: var(--primary-color) !important; color: white !important; }
        
        /* Menu Table Styling */
        .menu-table { 
            width: 100%; 
            border-collapse: separate; 
            border-spacing: 0 10px; 
            margin-top: 15px; 
        }
        .menu-item-row { 
            padding: 10px 15px; 
            border-radius: var(--border-radius); 
            background-color: #f7f7ff; 
            text-align: left;
            display: flex;
            flex-direction: column; 
            gap: 5px; 
            box-shadow: 0 2px 8px rgba(0,0,0,0.05); 
            transition: transform 0.2s ease-in-out; 
        }
        .menu-item-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            width: 100%;
        }
        .other-input {
            width: 100%;
            padding: 8px; 
            border: 1px solid var(--primary-color);
            border-radius: 10px;
            box-sizing: border-box;
            font-family: var(--body-font);
            font-size: 1em;
            margin-top: 5px; 
            display: none; 
        }
        
        /* Date Options Styling */
        #page3 .date-options {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            margin-bottom: 10px; 
            width: 100%;
        }
        #page3 button {
             flex-grow: 1;
             margin: 5px;
        }
    </style>
</head>
<body>

<div class="page-container">
    
    <section id="page1" class="page">
        <h1>💌 Một Lời Mời Hoàn Hảo Đang Chờ Cậu! 💌</h1>
        <p style="font-size: 1.1em; margin-bottom: 30px;">
            Chào Minh Tuyến , tớ có một bất ngờ rất quan trọng muốn dành tặng riêng cho cậu đó!
        </p>
        <button class="btn" onclick="showPage(2)">💖 Bấm vào đây để khám phá! 🎁</button>
    </section>

    <section id="page2" class="page">
        <h1>✨ Sao Tớ Lại Làm Điều Đặc Biệt Này? ✨</h1>
        <p>Tớ nghĩ cậu là người đặc biệt nên tớ muốn mời cậu bằng cách độc đáo nhất này!</p>
        <p>Tớ thật sự bị thu hút bởi sự lạc quan và tràn đầy sức sống ở cậu. Tớ luôn thấy vui vẻ khi ở bên cậu.</p>
        <p>Và bây giờ, tớ có một đề nghị nho nhỏ...</p>
        <button class="btn" onclick="showPage(3)">👉 Tớ Muốn Mời Cậu Đi Đâu Đó ?</button>
    </section>

    <section id="page3" class="page">
        <h1>📍 [Địa Điểm] - Kế Hoạch Đã Lên! 🥂</h1>
        <p>Kế hoạch của tớ là: **16:30** Tớ qua đón cậu nè
            <p>**17:00** Chúng ta bắt đầu buổi hẹn nhé .</p>
            <p>**20:30** Tớ sẽ đưa cậu về và mong chờ buổi hẹn tiếp theo  </p>
        <p style="font-weight: bold; margin-top: 25px;">Cậu rảnh vào ngày nào trong ba tùy chọn dưới đây, hoặc đề xuất một ngày khác?</p>
        
        <div class="date-options">
            <button class="btn btn-secondary" id="date1" onclick="selectDate('Thứ hai, [Ngày 15 / Tháng 12]', this)">🗓️ Thứ hai, [Ngày 15 / Tháng 12]</button>
            <button class="btn btn-secondary" id="date2" onclick="selectDate('Thứ tư , [Ngày 17 / Tháng 12 ]', this)">🗓️ Thứ tư, [Ngày 17 / Tháng 12]</button>
            <button class="btn btn-secondary" id="date-other-btn" onclick="selectDate('Khác', this)">✍️ Ngày khác</button>
        </div>

        <div id="date-other-input-container" style="width: 100%;">
            <input type="text" id="date-other-input" class="other-input" placeholder="Điền ngày/giờ cậu rảnh (Ví dụ: Tối thứ Sáu tuần sau)">
        </div>

        <input type="hidden" id="selectedDate" value="">
        <p id="dateMessage" style="color: var(--primary-color); font-weight: bold; margin-top: 18px; display: none;">Tuyệt vời! Bây giờ, đến Menu Bí Mật!</p>
        <p id="date-error" style="color: red; display: none; margin-top: 10px;">Cậu chưa chọn ngày nào.</p>
        <button class="btn" id="nextToMenuBtn" onclick="showPage(4)" style="margin-top: 20px; display: none;">👉 Đến Menu và Chọn Món Cho Buổi Hẹn!</button>
    </section>

    <section id="page4" class="page">
        <h1>🍕 Cậu Thích Thưởng Thức Món Gì Cho Buổi Tối Này? 🍝</h1>
        <p>Tớ muốn cậu chọn "Món Chính" mà cậu yêu thích nhất nhé!</p>
        <div class="menu-table" id="dish-menu">
            <div class="menu-item-row">
                <div class="menu-item-content">
                    <span>**[Món 1: Jollibee]**</span>
                    <button class="btn-secondary" onclick="selectItem('Món Chính', '[Jollibee]', this)">😋 Chọn Món Này!</button>
                </div>
            </div>
            <div class="menu-item-row">
                <div class="menu-item-content">
                    <span>**[Món 2: Dookkie]**</span>
                    <button class="btn-secondary" onclick="selectItem('Món Chính', '[Dookkie]', this)">🍝 Chọn Món Này!</button>
                </div>
            </div>
            <div class="menu-item-row" id="dish-other-row">
                <div class="menu-item-content">
                    <span>**Tớ muốn chọn món khác!**</span>
                    <button class="btn-secondary" onclick="selectItem('Món Chính', 'Khác', this)">📝 Chọn Món Khác!</button>
                </div>
                <input type="text" id="dish-other-input" class="other-input" placeholder="Điền tên món ăn cậu thích...">
            </div>
        </div>
        <p id="dish-error" style="color: red; display: none; margin-top: 10px;">Cậu chưa nhập món ăn muốn chọn.</p>
        <button class="btn" id="nextToDrinkBtn" onclick="showPage(5)" style="margin-top: 25px; display: none;">Tiếp tục chọn Đồ Uống</button>
    </section>

    <section id="page5" class="page">
        <h1>🥂 Đồ Uống Đi Kèm và Lời Hồi Đáp Cuối Cùng! 🍹</h1>
        <p>Chọn một đồ uống để chúng mình cùng chuyện trò nhé!🎉</p>
        <div class="menu-table" id="drink-menu">
            <div class="menu-item-row">
                <div class="menu-item-content">
                    <span>**TRà hay Coffee**</span>
                    <button class="btn-secondary" onclick="selectDrink('trà hay coffee', this)">🍷 Chọn!</button>
                </div>
            </div>
            <div class="menu-item-row">
                <div class="menu-item-content">
                    <span>**Nước Ép Trái Cây Tươi**</span>
                    <button class="btn-secondary" onclick="selectDrink('Nước Ép Trái Cây', this)">🍊 Chọn!</button>
                </div>
            </div>
            <div class="menu-item-row" id="drink-other-row">
                <div class="menu-item-content">
                    <span>**Tớ muốn chọn đồ uống khác!**</span>
                    <button class="btn-secondary" onclick="selectDrink('Khác', this)">📝 Chọn Khác!</button>
                </div>
                <input type="text" id="drink-other-input" class="other-input" placeholder="Điền tên đồ uống cậu thích...">
            </div>
        </div>
        
        <p id="drink-error" style="color: red; display: none; margin-top: 10px;"></p>

        <button class="btn" id="confirmDrinkBtn" onclick="finalizeSelection()" style="margin-top: 25px; display: none;">🎉 Hoàn Tất Lựa Chọn & Xem Kết Quả! 🎉</button>

        <div id="confirmationMessage" style="margin-top: 30px; display: none; padding: 25px; background-color: var(--secondary-color); border-radius: var(--border-radius); width: 100%;">
            <h2 style="color: var(--primary-color);">🎉 HOORAY! Hẹn Hò Đã Được Chốt Rồi! 🎉</h2>
            <p style="font-size: 1.15em; font-weight: 500;">
                Tớ nhận được lựa chọn của cậu rồi! Vui quá đi mất! Cảm ơn cậu đã nhận lời nhé!
            </p>
            <p style="text-align: left; margin-top: 20px;">
                **Chi tiết cuộc hẹn:**<br>
                **Ngày:** <span id="finalDate" style="font-weight: bold;"></span><br>
                **Món Chính:** <span id="finalDish" style="font-weight: bold;"></span><br>
                **Đồ Uống:** <span id="finalDrink" style="font-weight: bold;"></span><br>
            </p>
            <p style="font-weight: 700; margin-top: 20px;">Tớ sẽ nhắn tin chi tiết cụ thể cho cậu nhé! Hẹn gặp cậu! ❤️</p>
        </div>
    </section>

</div>

<script>
    let date = "";
    let dish = "";
    let drink = ""; 
    let currentPage = 1;
    const transitionDuration = 600; 

    // Hàm chung để chuyển trang với hiệu ứng và Validation
    function showPage(pageNumber) {
        // Validation logic (đã giữ nguyên từ lần trước)
        if (currentPage === 3 && pageNumber === 4) {
            const otherDateInput = document.getElementById('date-other-input');
            if (date === '' || (date === 'Khác' && otherDateInput.value.trim() === '')) {
                document.getElementById('date-error').textContent = date === '' ? 'Cậu chưa chọn ngày nào.' : 'Cậu cần nhập ngày muốn đề xuất.';
                document.getElementById('date-error').style.display = 'block';
                return;
            }
            document.getElementById('date-error').style.display = 'none';
        }
        
        if (currentPage === 4 && pageNumber === 5) {
            const otherDishInput = document.getElementById('dish-other-input');
            if (dish === '' || (dish === 'Khác' && otherDishInput.value.trim() === '')) {
                document.getElementById('dish-error').textContent = dish === '' ? 'Cậu chưa chọn món chính nào.' : 'Cậu cần nhập tên món ăn muốn chọn.';
                document.getElementById('dish-error').style.display = 'block';
                return; 
            }
            document.getElementById('dish-error').style.display = 'none';
        }

        // Logic chuyển trang
        const oldPage = document.getElementById('page' + currentPage);
        const newPage = document.getElementById('page' + pageNumber);

        if (oldPage && currentPage !== pageNumber) {
            oldPage.classList.remove('active');
            oldPage.classList.add('fade-out');
        }

        setTimeout(() => {
            if (oldPage && currentPage !== pageNumber) {
                 oldPage.classList.remove('fade-out'); 
            }

            newPage.style.visibility = 'visible';
            currentPage = pageNumber;
            
            setTimeout(() => {
                newPage.classList.add('active');
            }, 10);
            
        }, (oldPage && currentPage !== pageNumber) ? transitionDuration : 0);
    }
    
    // --- KHỞI TẠO ---
    document.addEventListener('DOMContentLoaded', () => {
        showPage(1); 
    });


    // --- HÀM XỬ LÝ CHỌN THỨC UỐNG MỚI ---
    function selectDrink(selectedDrink, element) {
        document.querySelectorAll('#page5 .btn-secondary').forEach(btn => {
            btn.classList.remove('btn-selected');
        });
        element.classList.add('btn-selected');
        
        drink = selectedDrink;
        document.getElementById('drink-error').style.display = 'none';
        document.getElementById('confirmDrinkBtn').style.display = 'block'; // Hiển thị nút xác nhận
        document.getElementById('confirmationMessage').style.display = 'none';

        const otherInput = document.getElementById('drink-other-input');

        if (selectedDrink === 'Khác') {
            otherInput.style.display = 'block';
            otherInput.oninput = () => {
                if (otherInput.value.trim() !== '') {
                    document.getElementById('drink-error').style.display = 'none';
                }
            };
        } else {
            otherInput.style.display = 'none';
            otherInput.value = '';
        }
    }

    // --- HÀM XỬ LÝ KẾT THÚC (CHẠY KHI BẤM NÚT MỚI) ---
    function finalizeSelection() {
        const otherDrinkInput = document.getElementById('drink-other-input');

        // 1. Validation cuối cùng cho đồ uống
        if (drink === '') {
            document.getElementById('drink-error').textContent = 'Cậu chưa chọn đồ uống nào.';
            document.getElementById('drink-error').style.display = 'block';
            return;
        }

        if (drink === 'Khác' && otherDrinkInput.value.trim() === '') {
            document.getElementById('drink-error').textContent = 'Cậu cần nhập tên đồ uống muốn chọn.';
            document.getElementById('drink-error').style.display = 'block';
            return; 
        }

        document.getElementById('drink-error').style.display = 'none';

        // 2. Lấy giá trị cuối cùng từ input fields nếu chọn 'Khác'
        const finalDateValue = (date === 'Khác') 
            ? (document.getElementById('date-other-input').value || 'Không rõ (Chờ xác nhận)') 
            : date;

        const finalDishValue = (dish === 'Khác') 
            ? (document.getElementById('dish-other-input').value || 'Không rõ (Chờ xác nhận)') 
            : dish;

        const finalDrinkValue = (drink === 'Khác') 
            ? (otherDrinkInput.value || 'Không rõ (Chờ xác nhận)')
            : drink;

        // 3. Hiển thị kết quả
        document.querySelectorAll('#page5 .btn-secondary').forEach(btn => {
            btn.disabled = true; 
        });
        document.getElementById('confirmDrinkBtn').style.display = 'none'; // Ẩn nút xác nhận
        document.querySelectorAll('.menu-table').forEach(table => table.style.display = 'none');
        document.getElementById('finalDate').textContent = finalDateValue;
        document.getElementById('finalDish').textContent = finalDishValue;
        document.getElementById('finalDrink').textContent = finalDrinkValue;
        document.getElementById('confirmationMessage').style.display = 'block';
    }


    // --- HÀM CHỌN MÓN ĂN (GIỮ NGUYÊN) ---
    function selectDate(selectedDate, element) {
        document.querySelectorAll('#page3 .btn-secondary').forEach(btn => {
            btn.classList.remove('btn-selected');
        });
        element.classList.add('btn-selected');
        date = selectedDate;
        document.getElementById('date-error').style.display = 'none';
        document.getElementById('dateMessage').style.display = 'block';
        document.getElementById('nextToMenuBtn').style.display = 'block';
        const otherInput = document.getElementById('date-other-input');
        if (selectedDate === 'Khác') {
            otherInput.style.display = 'block';
            otherInput.oninput = () => {
                if (otherInput.value.trim() !== '') {
                    document.getElementById('date-error').style.display = 'none';
                }
            };
        } else {
            otherInput.style.display = 'none';
            otherInput.value = ''; 
        }
    }

    function selectItem(type, item, element) {
        if (type === 'Món Chính') {
            document.querySelectorAll('#page4 .btn-secondary').forEach(btn => {
                btn.classList.remove('btn-selected');
            });
            document.getElementById('nextToDrinkBtn').style.display = 'block';
            document.getElementById('dish-error').style.display = 'none';
            element.classList.add('btn-selected');
            dish = item;
            const otherInput = document.getElementById('dish-other-input');
            if (item === 'Khác') {
                otherInput.style.display = 'block';
                otherInput.oninput = () => {
                    if (otherInput.value.trim() !== '') {
                         document.getElementById('dish-error').style.display = 'none';
                    }
                };
            } else {
                otherInput.style.display = 'none';
                otherInput.value = '';
            }
        }
    }
</script>

</body>
</html>
