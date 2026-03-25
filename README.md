<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Sunshine Coffee - TP.HCM</title>

<style>
body {
  font-family: Arial, sans-serif;
  margin: 0;
  background: linear-gradient(to right, #ffe4e1, #fff);
}

nav {
  background: #ff6f61;
  padding: 15px;
  text-align: center;
}

nav a {
  color: white;
  margin: 0 20px;
  text-decoration: none;
  font-weight: bold;
  font-size: 18px;
}

nav a:hover {
  color: yellow;
}

section {
  display: none;
  padding: 30px;
}

.active {
  display: block;
}

h1 {
  color: #ff6f61;
  text-align: center;
}

.intro {
  text-align: center;
  max-width: 700px;
  margin: auto;
}

.hero {
  width: 100%;
  height: 300px;
  object-fit: cover;
  border-radius: 0 0 20px 20px;
}

.gallery {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
}

.gallery img {
  width: 30%;
  margin: 10px;
  border-radius: 15px;
  transition: 0.3s;
}

.gallery img:hover {
  transform: scale(1.08);
}

.card {
  background: #ffe4e1;
  padding: 20px;
  margin: 15px auto;
  border-radius: 15px;
  max-width: 600px;
  box-shadow: 0 4px 10px rgba(0,0,0,0.1);
}

form {
  max-width: 450px;
  margin: auto;
}

form input, form textarea, form select {
  width: 100%;
  padding: 10px;
  margin: 10px 0;
  border-radius: 8px;
  border: 1px solid #ccc;
}

button {
  background: #ff6f61;
  color: white;
  padding: 12px;
  border: none;
  border-radius: 8px;
  width: 100%;
  font-size: 16px;
  cursor: pointer;
}

button:hover {
  background: #ff3b2e;
}
</style>
</head>

<body>

<nav>
  <a href="#" onclick="showPage('home')">Giới thiệu</a>
  <a href="#" onclick="showPage('events')">Sự kiện</a>
  <a href="#" onclick="showPage('booking')">Đặt chỗ</a>
</nav>

<!-- TRANG 1 -->
<section id="home" class="active">
  <img class="hero" src="https://images.unsplash.com/photo-1501339847302-ac426a4a7cbb" alt="Quán cafe đẹp">

  <h1>🌟 Sunshine Coffee 🌟</h1>
  <p class="intro">Sunshine Coffee là quán cafe mới mở tại TP.HCM với phong cách hiện đại, không gian thoáng đãng và nhiều góc check-in đẹp. Đây là địa điểm lý tưởng cho học sinh, sinh viên và dân văn phòng.</p>

  <h2>📍 Địa chỉ</h2>
  <p>123 Nguyễn Trãi, Quận 1, TP.HCM</p>

  <h2>🕒 Giờ mở cửa</h2>
  <p>07:00 - 22:30 mỗi ngày</p>

  <h2>☕ Menu nổi bật</h2>
  <ul>
    <li>Cafe sữa đá</li>
    <li>Latte nghệ thuật</li>
    <li>Trà đào cam sả</li>
    <li>Matcha đá xay</li>
    <li>Bánh ngọt handmade</li>
  </ul>

  <h2>✨ Điểm đặc biệt</h2>
  <ul>
    <li>Không gian sống ảo cực đẹp</li>
    <li>Wifi mạnh, học tập thoải mái</li>
    <li>Âm nhạc chill thư giãn</li>
  </ul>

  <h2>📸 Không gian quán</h2>
  <div class="gallery">
    <img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085">
    <img src="https://images.unsplash.com/photo-1442512595331-e89e73853f31">
    <img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93">
    <img src="https://images.unsplash.com/photo-1511920170033-f8396924c348">
    <img src="https://images.unsplash.com/photo-1464306076886-da185f6a4a5f">
    <img src="https://images.unsplash.com/photo-1504674900247-0877df9cc836">
  </div>
</section>

<!-- TRANG 2 -->
<section id="events">
  <h1>🎉 Sự kiện nổi bật</h1>

  <div class="card">
    <h3>Workshop Vẽ Tranh</h3>
    <p>Thời gian: 30/03/2026</p>
    <p>Trải nghiệm sáng tạo nghệ thuật.</p>
  </div>

  <div class="card">
    <h3>Khuyến mãi khai trương</h3>
    <p>Giảm 20% toàn menu.</p>
  </div>

  <div class="card">
    <h3>Đêm Acoustic</h3>
    <p>Thời gian: 05/04/2026</p>
    <p>Âm nhạc nhẹ nhàng.</p>
  </div>
</section>

<!-- TRANG 3 -->
<section id="booking">
  <h1>📝 Đặt chỗ online</h1>

  <form>
    <label>Họ và tên:</label>
    <input type="text" required>

    <label>Số điện thoại:</label>
    <input type="tel" required>

    <label>Thời gian:</label>
    <input type="datetime-local" required>

    <label>Số lượng người:</label>
    <input type="number" required>

    <label>Khu vực:</label>
    <select>
      <option>Trong nhà</option>
      <option>Ngoài trời</option>
    </select>

    <label>Ghi chú:</label>
    <textarea></textarea>

    <button type="submit">Đặt chỗ</button>
  </form>
</section>

<script>
function showPage(pageId) {
  document.querySelectorAll('section').forEach(sec => sec.classList.remove('active'));
  document.getElementById(pageId).classList.add('active');
}
</script>

</body>
</html>
images.unsplash.com
