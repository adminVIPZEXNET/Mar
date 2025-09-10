<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>لینکدونی | Link VIPZEXNET</title>
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.min.css" rel="stylesheet">
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.10.5/font/bootstrap-icons.css">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-color: #3498db;
            --secondary-color: #2980b9;
            --accent-color: #e74c3c;
            --light-bg: #f8f9fa;
            --dark-text: #2c3e50;
            --gradient: linear-gradient(135deg, var(--primary-color) 0%, var(--secondary-color) 100%);
            --rubika-color: #7c3aed;
            --eitaa-color: #00d25e;
        }

        body {
            font-family: 'Vazir', 'Tanha', 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #f5f7f9;
            color: var(--dark-text);
            padding-top: 56px;
        }
        
        .navbar {
            background: var(--gradient);
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
        }
        
        .hero-section {
            background: var(--gradient);
            color: white;
            padding: 60px 0;
            margin-bottom: 30px;
            text-align: center;
        }
        
        .link-card {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            margin-bottom: 20px;
            transition: transform 0.3s;
            overflow: hidden;
        }
        
        .link-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }
        
        .link-header {
            padding: 15px;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: center;
            justify-content: space-between;
        }
        
        .link-body {
            padding: 15px;
        }
        
        .link-footer {
            padding: 10px 15px;
            background-color: #f8f9fa;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .category-badge {
            display: inline-block;
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
            margin-left: 5px;
        }
        
        .rubika-badge {
            background-color: var(--rubika-color);
            color: white;
        }
        
        .eitaa-badge {
            background-color: var(--eitaa-color);
            color: white;
        }
        
        .btn-custom {
            background: var(--gradient);
            color: white;
            border: none;
            border-radius: 5px;
            padding: 8px 15px;
            transition: all 0.3s;
        }
        
        .btn-custom:hover {
            opacity: 0.9;
            color: white;
        }
        
        .admin-panel {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            padding: 20px;
            margin-bottom: 30px;
        }
        
        .admin-table {
            width: 100%;
            border-collapse: collapse;
        }
        
        .admin-table th, .admin-table td {
            padding: 12px;
            text-align: right;
            border-bottom: 1px solid #eee;
        }
        
        .admin-table th {
            background-color: #f8f9fa;
            font-weight: 600;
        }
        
        .status-badge {
            padding: 5px 10px;
            border-radius: 20px;
            font-size: 12px;
        }
        
        .status-pending {
            background-color: #fff3cd;
            color: #856404;
        }
        
        .status-approved {
            background-color: #d4edda;
            color: #155724;
        }
        
        .status-rejected {
            background-color: #f8d7da;
            color: #721c24;
        }
        
        .sidebar {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            padding: 20px;
            height: fit-content;
            position: sticky;
            top: 80px;
        }
        
        .sidebar-title {
            font-weight: 600;
            margin-bottom: 15px;
            padding-bottom: 10px;
            border-bottom: 1px solid #eee;
        }
        
        .sidebar-list {
            list-style: none;
            padding: 0;
            margin: 0;
        }
        
        .sidebar-list li {
            margin-bottom: 10px;
        }
        
        .sidebar-list a {
            color: var(--dark-text);
            text-decoration: none;
            display: flex;
            align-items: center;
            transition: color 0.3s;
        }
        
        .sidebar-list a:hover {
            color: var(--primary-color);
        }
        
        .sidebar-list i {
            margin-left: 8px;
        }
        
        .notification-item {
            padding: 15px;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: flex-start;
        }
        
        .notification-item:last-child {
            border-bottom: none;
        }
        
        .notification-icon {
            background-color: #f8f9fa;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 15px;
            flex-shrink: 0;
        }
        
        .add-link-form {
            background: white;
            border-radius: 10px;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.05);
            padding: 20px;
            margin-bottom: 30px;
        }
        
        @media (max-width: 768px) {
            .sidebar {
                position: static;
                margin-bottom: 20px;
            }
        }
    </style>
</head>
<body>
    <!-- نوار导航 -->
    <nav class="navbar navbar-expand-lg navbar-dark fixed-top">
        <div class="container">
            <a class="navbar-brand" href="#">
                <i class="fas fa-link me-2"></i>
                لینکدونی VIPZEXNET
            </a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav">
                <span class="navbar-toggler-icon"></span>
            </button>
            <div class="collapse navbar-collapse" id="navbarNav">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="#">صفحه اصلی</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">دسته‌بندی‌ها</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">ثبت لینک</a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="#">پنل ادمین</a>
                    </li>
                </ul>
                <form class="d-flex">
                    <input class="form-control me-2" type="search" placeholder="جستجو لینک...">
                    <button class="btn btn-outline-light" type="submit">جستجو</button>
                </form>
            </div>
        </div>
    </nav>

    <!-- بخش هیرو -->
    <div class="hero-section">
        <div class="container">
            <h1 class="display-5 fw-bold">لینکدونی VIPZEXNET</h1>
            <p class="lead">یک دنیای متفاوت از لینک‌ها - دسته‌بندی شده و مدیریت شده</p>
            <a href="#" class="btn btn-light btn-lg mt-3">ثبت لینک جدید</a>
        </div>
    </div>

    <div class="container">
        <div class="row">
            <!-- سایدبار -->
            <div class="col-lg-3">
                <div class="sidebar mb-4">
                    <h3 class="sidebar-title">دسته‌بندی‌ها</h3>
                    <ul class="sidebar-list">
                        <li><a href="#"><i class="fas fa-robot"></i> ربات‌ها</a></li>
                        <li><a href="#"><i class="fab fa-rubika"></i> روبیکا</a></li>
                        <li><a href="#"><i class="fab fa-telegram"></i> ایطا</a></li>
                        <li><a href="#"><i class="fas fa-bullhorn"></i> اطلاع‌رسانی</a></li>
                        <li><a href="#"><i class="fas fa-code"></i> برنامه‌نویسی</a></li>
                        <li><a href="#"><i class="fas fa-gamepad"></i> بازی</a></li>
                    </ul>
                </div>

                <div class="sidebar">
                    <h3 class="sidebar-title">پنل ادمین</h3>
                    <ul class="sidebar-list">
                        <li><a href="#"><i class="fas fa-tachometer-alt"></i> پیشخوان</a></li>
                        <li><a href="#"><i class="fas fa-link"></i> مدیریت لینک‌ها</a></li>
                        <li><a href="#"><i class="fas fa-users"></i> مدیریت کاربران</a></li>
                        <li><a href="#"><i class="fas fa-cog"></i> تنظیمات</a></li>
                        <li><a href="#"><i class="fas fa-sign-out-alt"></i> خروج</a></li>
                    </ul>
                </div>
            </div>

            <!-- محتوای اصلی -->
            <div class="col-lg-9">
                <!-- فرم ثبت لینک -->
                <div class="add-link-form">
                    <h3 class="mb-4">ثبت لینک جدید</h3>
                    <form>
                        <div class="row">
                            <div class="col-md-6 mb-3">
                                <label for="linkTitle" class="form-label">عنوان لینک</label>
                                <input type="text" class="form-control" id="linkTitle" placeholder="مثال: ربات چت ناشناس">
                            </div>
                            <div class="col-md-6 mb-3">
                                <label for="linkCategory" class="form-label">دسته‌بندی</label>
                                <select class="form-select" id="linkCategory">
                                    <option selected>انتخاب دسته‌بندی</option>
                                    <option value="rubika">روبیکا</option>
                                    <option value="eitaa">ایطا</option>
                                    <option value="bot">ربات</option>
                                    <option value="notification">اطلاع‌رسانی</option>
                                </select>
                            </div>
                        </div>
                        <div class="mb-3">
                            <label for="linkUrl" class="form-label">آدرس لینک</label>
                            <input type="url" class="form-control" id="linkUrl" placeholder="https://example.com">
                        </div>
                        <div class="mb-3">
                            <label for="linkDescription" class="form-label">توضیحات</label>
                            <textarea class="form-control" id="linkDescription" rows="3" placeholder="توضیحات کامل درباره لینک"></textarea>
                        </div>
                        <button type="submit" class="btn btn-custom">ثبت لینک</button>
                    </form>
                </div>

                <!-- لینک های نمونه -->
                <div class="link-card">
                    <div class="link-header">
                        <h4 class="mb-0">ربات چت ناشناس چتوکرام</h4>
                        <span class="category-badge rubika-badge">روبیکا</span>
                    </div>
                    <div class="link-body">
                        <p class="mb-2">ربات چت ناشناس که می‌توانید با آن با افراد مختلف حرف بزنید، بازی کنید و وقت بگذرانید.</p>
                        <p class="text-muted small">ایدی ربات: @GeramBot | @GeramBot | @GeramBot</p>
                        <p class="mb-0">متفاوت‌ترین ربات چت ناشناس با قابلیت پیدا کردن افراد نزدیک و کلی امکانات دیگر</p>
                    </div>
                    <div class="link-footer">
                        <a href="https://rubika.ir/Chato_Geram" class="btn btn-sm btn-custom">مشاهده لینک</a>
                        <div>
                            <span class="text-muted me-3"><i class="fas fa-eye me-1"></i> 245</span>
                            <span class="text-muted"><i class="fas fa-calendar me-1"></i> 1403/06/15</span>
                        </div>
                    </div>
                </div>

                <div class="link-card">
                    <div class="link-header">
                        <h4 class="mb-0">نسخه نهایی یکشنبه 1404/5/29</h4>
                        <span class="category-badge eitaa-badge">ایطا</span>
                    </div>
                    <div class="link-body">
                        <p class="mb-0">توضیحات: نسخه نهایی یکشنبه با ویژگی‌های جدید و رفع مشکلات نسخه قبلی منتشر شد.</p>
                    </div>
                    <div class="link-footer">
                        <a href="#" class="btn btn-sm btn-custom">مشاهده لینک</a>
                        <div>
                            <span class="text-muted me-3"><i class="fas fa-eye me-1"></i> 189</span>
                            <span class="text-muted"><i class="fas fa-calendar me-1"></i> 1404/05/29</span>
                        </div>
                    </div>
                </div>

                <div class="link-card">
                    <div class="link-header">
                        <h4 class="mb-0">هوش مصنوعی پیشرفته</h4>
                        <span class="category-badge rubika-badge">روبیکا</span>
                    </div>
                    <div class="link-body">
                        <p class="mb-0">کاربران عزیز هوش مصنوعی پیشرفته با قابلیت‌های جدید به ربات اضافه شد.</p>
                    </div>
                    <div class="link-footer">
                        <a href="#" class="btn btn-sm btn-custom">مشاهده لینک</a>
                        <div>
                            <span class="text-muted me-3"><i class="fas fa-eye me-1"></i> 312</span>
                            <span class="text-muted"><i class="fas fa-calendar me-1"></i> 1404/06/09</span>
                        </div>
                    </div>
                </div>

                <!-- پنل ادمین -->
                <div class="admin-panel mt-5">
                    <h3 class="mb-4">پنل مدیریت لینک‌ها</h3>
                    <div class="table-responsive">
                        <table class="admin-table">
                            <thead>
                                <tr>
                                    <th>عنوان لینک</th>
                                    <th>دسته‌بندی</th>
                                    <th>تاریخ ثبت</th>
                                    <th>وضعیت</th>
                                    <th>عملیات</th>
                                </tr>
                            </thead>
                            <tbody>
                                <tr>
                                    <td>ربات چت ناشناس</td>
                                    <td><span class="category-badge rubika-badge">روبیکا</span></td>
                                    <td>1403/06/15</td>
                                    <td><span class="status-badge status-approved">تایید شده</span></td>
                                    <td>
                                        <button class="btn btn-sm btn-success me-1"><i class="fas fa-check"></i></button>
                                        <button class="btn btn-sm btn-danger me-1"><i class="fas fa-times"></i></button>
                                        <button class="btn btn-sm btn-primary"><i class="fas fa-edit"></i></button>
                                    </td>
                                </tr>
                                <tr>
                                    <td>نسخه نهایی یکشنبه</td>
                                    <td><span class="category-badge eitaa-badge">ایطا</span></td>
                                    <td>1404/05/29</td>
                                    <td><span class="status-badge status-pending">در انتظار بررسی</span></td>
                                    <td>
                                        <button class="btn btn-sm btn-success me-1"><i class="fas fa-check"></i></button>
                                        <button class="btn btn-sm btn-danger me-1"><i class="fas fa-times"></i></button>
                                        <button class="btn btn-sm btn-primary"><i class="fas fa-edit"></i></button>
                                    </td>
                                </tr>
                                <tr>
                                    <td>هوش مصنوعی پیشرفته</td>
                                    <td><span class="category-badge rubika-badge">روبیکا</span></td>
                                    <td>1404/06/09</td>
                                    <td><span class="status-badge status-rejected">رد شده</span></td>
                                    <td>
                                        <button class="btn btn-sm btn-success me-1"><i class="fas fa-check"></i></button>
                                        <button class="btn btn-sm btn-danger me-1"><i class="fas fa-times"></i></button>
                                        <button class="btn btn-sm btn-primary"><i class="fas fa-edit"></i></button>
                                    </td>
                                </tr>
                            </tbody>
                        </table>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <!-- اسکریپت‌های بوت‌استراپ -->
    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/js/bootstrap.bundle.min.js"></script>
    <script>
        // اینجا می‌توانید اسکریپت‌های مدیریت پنل ادمین را اضافه کنید
        document.addEventListener('DOMContentLoaded', function() {
            console.log('صفحه لینکدونی VIPZEXNET بارگذاری شد');
            
            // مدیریت وضعیت لینک‌ها در پنل ادمین
            const approveButtons = document.querySelectorAll('.btn-success');
            const rejectButtons = document.querySelectorAll('.btn-danger');
            
            approveButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const statusCell = this.closest('tr').querySelector('.status-badge');
                    statusCell.className = 'status-badge status-approved';
                    statusCell.textContent = 'تایید شده';
                });
            });
            
            rejectButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const statusCell = this.closest('tr').querySelector('.status-badge');
                    statusCell.className = 'status-badge status-rejected';
                    statusCell.textContent = 'رد شده';
                });
            });
        });
    </script>
</body>
</html>
