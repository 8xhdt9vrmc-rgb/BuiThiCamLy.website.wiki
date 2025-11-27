<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>My Personal Website</title>

<style>
    body{
        margin:0;
        background:#f2e7df; /* nền kem pastel */
        font-family:"Cormorant Garamond","Georgia",serif;
        color:#7A1F1F; /* chữ đỏ đô */
    }

    .container{
        width:900px;
        background:#f8ece7;
        margin:40px auto;
        padding:40px 60px;
        box-shadow:0 0 25px rgba(0,0,0,0.15);
        border-radius:14px;
    }

    h1{
        text-align:center;
        font-size:60px;
        font-weight:300;
        margin-bottom:20px;
    }

    .intro{
        text-align:center;
        font-size:22px;
        line-height:1.7;
        width:85%;
        margin:auto;
        margin-bottom:40px;
    }

    /* Khung lớn */
    .frame-big{
        width:85%;
        margin:30px auto;
        border:16px solid transparent;
        border-image:url('https://i.imgur.com/ua5s1Lo.png') 60 round;
        border-radius:10px;
    }

    .frame-big img{
        width:100%;
        height:380px;
        object-fit:cover;
        border-radius:4px;
    }

    /* 2 ô nhỏ */
    .two-box{
        display:flex;
        justify-content:space-between;
        margin-top:40px;
    }

    .mini{
        width:48%;
        background:#f4dcd4;
        padding:20px;
        border-radius:10px;
        box-shadow:0 0 15px rgba(0,0,0,0.10);
        text-align:center;
    }
    .mini img{
        width:100%;
        height:230px;
        object-fit:cover;
        border-radius:8px;
        margin-bottom:15px;
    }

    footer{
        text-align:center;
        margin-top:60px;
        font-size:15px;
        opacity:0.8;
    }

    .btn{
        display:inline-block;
        padding:12px 34px;
        margin:20px auto;
        background:#C77F7F;
        color:white;
        border-radius:30px;
        text-decoration:none;
        font-size:18px;
        letter-spacing:1px;
    }
</style>
</head>

<body>

<div class="container">

    <h1>My World</h1>

    <div class="intro">
        Xin chào! Mình là học sinh lớp <b>12C5</b> – <b>THPT Trần Quốc Tuấn</b>.  
        Mình yêu thích cầu lông, học tiếng Trung, nghe nhạc, đi dạo và đặc biệt là rất thích chó mèo.  
        Đây là trang web ghi lại những điều mình yêu, những kỹ năng mình có và mục tiêu tương lai của mình.
    </div>

    <!-- Khung lớn -->
    <div class="frame-big">
        <img src="https://images.unsplash.com/photo-1529156069898-49953e39b3ac?q=80">
    </div>

    <!-- 2 ô nhỏ: Sở thích – Kỹ năng -->
    <div class="two-box">
        <div class="mini">
            <img src="https://images.unsplash.com/photo-1495231916356-a86217efff12?q=80">
            <h3>Sở thích</h3>
            🏸 Chơi cầu lông <br>
            🎧 Nghe nhạc <br>
            🚶 Đi dạo <br>
            🀄 Học tiếng Trung <br>
            🐶🐱 Yêu chó mèo
        </div>

        <div class="mini">
            <img src="https://images.unsplash.com/photo-1501004318641-b39e6451bec6?q=80">
            <h3>Kỹ năng</h3>
            ✔ Giao tiếp tốt <br>
            ✔ Kiên nhẫn, tử tế <br>
            ✔ Làm việc nhóm <br>
            ✔ Tư duy tích cực <br>
            ✔ Học nhanh – linh hoạt
        </div>
    </div>

    <!-- Mục tiêu -->
    <h1 style="margin-top:60px; font-size:50px;">Goals</h1>
    <div class="intro">
        → Thi tốt THPT  
        <br>→ Nâng cao tiếng Trung  
        <br>→ Đi du lịch nước ngoài  
        <br>→ Sống vui vẻ và phát triển bản thân  
    </div>

    <!-- Link đến trường -->
    <div style="text-align:center;">
        <a class="btn" 
           href="https://thpttranquoctuan.edu.vn" 
           target="_blank">Website Trường THPT Trần Quốc Tuấn</a>
    </div>

    <footer>© 2025 — Designed with pastel & love</footer>

</div>

</body>
</html>