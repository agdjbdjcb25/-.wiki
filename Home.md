```html name=index.html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>العقارات</title>
  <link
    href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.0/dist/css/bootstrap.rtl.min.css"
    rel="stylesheet"
  />
  <style>
    body {
      background-color: #f7f7f7;
      font-family: 'Cairo', sans-serif;
    }

    .property-card {
      border-radius: 15px;
      box-shadow: 0 4px 10px rgba(0, 0, 0, 0.1);
      transition: transform 0.3s;
      background-color: #fff;
    }

    .property-card:hover {
      transform: scale(1.02);
    }

    .property-image {
      border-top-left-radius: 15px;
      border-top-right-radius: 15px;
      max-height: 200px;
      object-fit: cover;
      width: 100%;
    }

    .property-details {
      padding: 15px;
    }

    h1 {
      color: #2c3e50;
      margin: 30px 0;
    }
  </style>
</head>
<body>

  <div class="container">
    <h1 class="text-center">عقارات مميزة</h1>
    <div class="row g-4">
      <!-- عقار 1 -->
      <div class="col-md-4">
        <div class="property-card">
          <img src="https://source.unsplash.com/featured/?house" alt="صورة العقار" class="property-image" />
          <div class="property-details">
            <h5>فيلا فاخرة في جدة</h5>
            <p>الموقع: جدة - حي الشاطئ</p>
            <p>المساحة: 350 م²</p>
            <p>السعر: 2,500,000 ريال</p>
            <span class="badge bg-success">متاحة</span>
          </div>
        </div>
      </div>

      <!-- عقار 2 -->
      <div class="col-md-4">
        <div class="property-card">
          <img src="https://source.unsplash.com/featured/?apartment" alt="صورة العقار" class="property-image" />
          <div class="property-details">
            <h5>شقة راقية في الرياض</h5>
            <p>الموقع: الرياض - العليا</p>
            <p>المساحة: 120 م²</p>
            <p>السعر: 800,000 ريال</p>
            <span class="badge bg-danger">مباعة</span>
          </div>
        </div>
      </div>

      <!-- عقار 3 -->
      <div class="col-md-4">
        <div class="property-card">
          <img src="https://source.unsplash.com/featured/?building" alt="صورة العقار" class="property-image" />
          <div class="property-details">
            <h5>عمارة استثمارية</h5>
            <p>الموقع: المدينة المنورة - قرب الحرم</p>
            <p>المساحة: 700 م²</p>
            <p>السعر: 5,000,000 ريال</p>
            <span class="badge bg-warning text-dark">تحت العرض</span>
          </div>
        </div>
      </div>
    </div>
  </div>

</body>
</html>
```

