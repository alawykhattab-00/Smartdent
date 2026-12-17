# Smartdent
AI DENTAL DETECTION APP

<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>SmartDent</title>
<style>
body {
  font-family: Arial;
  background: #eff8f8;
  text-align: center;
  padding: 30px 15px;
}
h1 { color: #087f83; }
.card {
  background: white;
  padding: 25px;
  border-radius: 18px;
  max-width: 400px;
  margin: 30px auto;
}
button {
  background: #087f83;
  color: white;
  border: 0;
  padding: 15px;
  border-radius: 10px;
  width: 100%;
}
</style>
</head>
<body>
<h1>🦷 SmartDent</h1>
<div class="card">
<h2>ابتسامتك تستحق العناية</h2>
<p>مرحباً بك في SmartDent</p>
<p>ارفع صورة أسنانك للمعاينة</p>
<input type="file" accept="image/*" id="photo">
<br><br>
<button onclick="checkPhoto()">ابدأ الفحص</button>
<p id="result"></p>
</div>
<script>
function checkPhoto() {
const file = document.getElementById("photo").files[0];
document.getElementById("result").textContent =
file ? "تم اختيار الصورة بنجاح!" : "اختر صورة أولاً";
}
</script>
</body>
</html>
