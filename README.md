# Nghiên cứu và học hỏi về DotNet nói chung (hạn 24 tiếng) 7/7/2026

> Project thực nghiệm: ProductApi_Cx


10:09


Vì mình đã học về java/python nên có thể hiểu như sau: 

+ Đầu tiên: class, object, interface trong C# gần như giống Java.
+ Bên đây dùng namespace giống package trong java.
+ using giống import.
+ Attribute như [ApiController], [HttpGet],.. [Required] gần giống annotation trong Java như @RestController, @GetMapping, .. @NotNull.
+ async/await trong C# dùng để xử lý bất đồng bộ, rất hay gặp khi gọi database hoặc api.
+ ASP.NET Core Web API tương tự 1 backend framework để viết REST API, giống ý tưởng với SpringBoot hoặc FastAPI.

Để hiểu nhanh hơn, ta đi vào làm 1 project cơ bản: ProductApi_Cx

Đây là 1 ASP.NET CORE web api quản lý sản phẩm. Project làm CRUD cơ bản:
+ Lấy danh sách sản phẩm
+ Lấy 1 sản phẩm theo id
+ Tạo sản phẩm mới
+ Cập nhật sản phẩm
+ Xoá sản phẩm
+ Validate dữ liệu đầu vào
+ Kiểm tra tên sản phẩm không bị trùng
+ Lữu dữ liệu vào SQLite thông qua Enity Framework Core.
+ Test API bằng swahgger
+ Trả response theo format chung ApiResponse<T>
+ Bắt lỗi tập trung bằng ExceptionMiddleware.


Project này sẽ thoả mãn các vấn đề sau:
+ OOP: class, interface, dependency injection
+ WebAPI: controller, service, status code, request body, response body.
+ Database: Entity, DbContext, CRUD, SQLite
+ CleanCode: tách controller - service - repository
+ DTO: không dùng thẳng entity database làm input/output API/
+ Midlleware: bắt lỗi tập trung nè
+ Swagger: dùng để test API và xem tài liệu endpoint

> Tóm tắt: đây là 1 project ProductAPI bằng ASP.NET Core web api. Project hỗ trợ CRUD sản phẩm, dùng DTO để nhận và trả dữ liệu, Dùng Entity Framework (EF) với SQLite để lưu database, tách controller - service - repository để mỗi lớp có trách nhiệm rõ ràng, và có middleware bắt lỗi tập trung.

Flow tổng quát:

```bash
Client 
    -> ExceptionMiddleware
    -> ProductController
    -> ProductService 
    -> ProductRepository
    -> AppDbContext
    -> SQLite database
```

> Client sẽ gửi HTTP request. Middleware bao quanh request này để bắt lỗi. Controller nhận request và trả HTTP response. Service sẽ xử lí bussines logic (logic nghiệp vụ). Repository làm việc với database. DbContext đại diện kết nối và mapping database. Database là nơi lưu dữ liệu thật.

# Controllers
> Controllers/ProductController.cs

Mục đích:
+ Nhận http request từ client
+ Định nghĩa route như GET /api/products, POST /api/products
+ Gọi service để xử lý.
+ Trả về HTTP response như : 200 OK, 201 CREATED, 404 NOT FOUND

Đầu tiên route là gì?
+ nó là "đường dẫn", "tuyến đường" -> "1 nguyên tắc ánh xạ URL"
```bash
# FastApi
@app.get("/products")
def get_product():
    pass
```
ví dụ trong fastapi ta có như này, thì ta có thể thấy:
> ROUTE = HTTP method + URL path + Hàm xử lí
+ app là 1 decoration
+ /products là đường dẫn URL
+ get_product() là 1 hàm xử lý 

Có thể nói: 
+ "tạo 1 route để lấy danh sách sản phẩm"
+ "định nghĩa đường dẫn api là products"
+ "định tuyến cái request này đến hàm xử lý"

Flow request:
```bash
Client -> Middleware -> Controller -> Service
```

> Controller là lớp tiếp xúc trực tiếp với HTTP. Trong project này ProductController nhận request CRUD product, gọi IProductService, sau đó trả status code và dữ liệu theo format ApiResponse<T>. Tại đây ta không viết logic database trực tiếp trong controller.


# DTO

Tại đây ta sẽ khởi tạo 3 file:

> DTOs/CreateProductDto.cs (1)

> DTOs/UpdateProductDto.cs (2)

> DTOs/ProductResponseDto.cs (3)

Mục đích:
+ DTO (Data Transfer Object) là object dùng để truyền dữ liệu qua API
+ (1) dữ liệu client gửi đi khi tạo sản phẩm
+ (2) dữ liệu client gửi khi cập nhật sản phẩm
+ (3) dữ liệu api trả về cho client

Flow request:
```bash
Client Json -> DTO -> Controller -> Service -> Entity

Entity -> Service -> DTO -> Controller -> ClientJson
```

> DTO giúp tách dữ liệu api với enitty database. Ví dụ khi tạo 1 product, client chỉ cần gửi name, price, stock không cần gửi đi id, datetime(Created_at,...). Khi trả response, ta dùng ProductResponse để kiểm soát dữ liệu trả ra ngoài, tránh gửi các thông tin ẩn quan trọng.

# Models

> Models/Product.cs

Dùng để làm gì?
+ Product là 1 enity chính của hệ thống
+ Entity này được EF core map thành table trong database
+ các property Id, Name, Price, Stock, CreatedAt, UpdatedAt tương ứng với các column.

flow request:
```bash
Service -> Product entity -> Repository -> DbContext -> Database
```

> Product này là 1 database entity. Ta không dùng thẳng entity này làm reuquest body, mà cần phải dùng DTO để tránh lộ cấu trúc database và dễ validate dữ liệu data.

# Data/AppDbContext

> Data/AppDbContext.cs

Dùng để làm gì?
+ AppDbContext là 1 lớp đại diện cho database trong EF core
+ Có DbSet<Product> Products, tương ứng với bảng products
+ Cấu hình entity như primary key, độ dài Name, kiểu dữ liệu Price.

flow request:
> Repository -> AppDbContext -> SQLite

> Tóm lại: AppDbContext là cầu nối giữa code C# và database. Repository dùng AppDbContext.Products để query, thêm sửa xoá product.

# Repository

> Repositories/IProductRepository.cs

> Repositories/ProductRepository.cs

Dùng để làm gì?
+ Chứa code truy cập database
+ VD: GetAllAsync, GetByIdAsync, CreateAsync, UpdateAsync, DeleteAsync, ExistByNameAsync.

flow request:
```bash
Service -> Repository -> DbContext
```
> Repository chịu trách nhiệm thao tác database. Service không cần biết chi tiết EF Core query như thế nào, chỉ gọi qua interface IProductRepository.

# Service

> Services/IproductService.cs

> Services/ProductService.cs

Dùng để làm gì?
- Chứa logic nghiệp vụ
- Kiểm tra tên sản phẩm có bị trùng không?
- Trim tên sản phẩm
- MAP DTO sang entity và entity sang ressponse DTO
- Gọi repository để lưu hoặc đọc dữ liệu.

flow request: 
```bash
Controller -> Serivce -> Repository
```

> Tóm lại, Service là nơi xử lý nghiệp vụ. Ví dụ như là khi ta tạo product, service kiểm tra tên có trùng không, tạo entity Product, gọi repository lưu database, rồi map kết quả sang ProductResponseDto.


# Midlleware

> Middleware/ExceptionMidlleware.cs

Dùng để làm gì?
+ Bắt exception phát sinh trong pipeline.
+ Nếu lỗi là InvalidOperationExceptipn -> trả 400 Bad Request.
+ Nếu lỗi khác, log lỗi và trả 500 Internal Server Error
+ Trả response lỗi format ApiResponse<object>

Flow request:
```bash
Client -> ExceptionMiddleware -> Controller -> Service -> Repository
```

> Middleware chạy trước controller và có thể bao quanh toàn bộ request. Ta dùng ExceptionMiddleware để bất lỗi tập trung, tránh mỗi controller phải try-catch lặp lại.

# Helper

> Helpers/ApiResponse.cs

Dùng để làm gì nhỉ?
+ Nó giúp tạo format response chung:
```bash
{
    "success:": true,
    "message":"Success",
    "data": {}
}
```

Nằm ở đâu trong flow?
+ Controller dùng để trả response thành công
+ Midlleware dùng để trả response lỗi

> ApiResponse<T> giúp API trả dữ liệu thống nhất, dễ đọc ở frontend và dễ debug.

# Program.cs

> Program.cs

Dùng để làm gì? 
+ Đây là file chương trình chính
+ Cấu hình service container
+ Đăng ký controller, swagger, dbContext, repository, service.
+ Build app
+ Tạo database nếu chưa có bằng EnsureCreated()
+ Cấu hình middleware pipeline
+ Map controller route
+ chạy app

FLow request:
+ Program.cs là nơi đựng ứng dụng trước khi requets chạy
+ Các dòng như app.UseMiddleware<ExceptionMidlleware()> và app.MapControllers() quyết định requets đi qua đâu.

> Program.cs là file khởi động của ASP.NET Core. Đăng ký dependency injection ở đây, cấu hình EF Core SQLite, Swagger, middleware, và map controller endpoints.


# appsetting.json

> appsetting.json

Dùng để làm gì? 
+ Lưu cấu hình app
+ Trong prohject này có connection string

```bash
"DefaultConnection: "Data Source = products.db"
```

Flow request:
+ Không trực tiếp xử lý requets
+ Được Program.cs đọc để cấu hình database

> appsetting.cs là nơi dùng để cấu hình như connection string, logging. Trong project này, connection string trỏ tới SQLite file products.db

# .csproj
> ProductApi_Cx.csproj

Dùng để làm gì? 
+ FIle cấu hình project .NET
+ Khai báo target framework: net10.0
+ Bật nullable reference type
+ Khai báo package: 
    + Microsoft.EntityFramworkCore.sqlite
    + Swashbuckle.AspNetCore

Flow request:
+ Không nằm trong request runtime
+ nó quyết định project build bằng SDK và dùng package nào

> Có thể nói: .csproj giống file cấu hình project, khai báo framework và thư viện. Project này dùng package EF COre SQLite để làm database và swashbuckle để có Swagger UI.


----
# Tìm hiểu về request

> GET /api/products

1. Tại đây, client gửi gì? 

-> Gửi hhtp get tới: GET /api/products

Không cần body

2. Controller sẽ nhận gì?
+ Nhận mothod  GetAll() trong ProductController
+ Gọi:
```bash
await _productService.GetAllAsync();
```

3. Service xử lý gì?
+ Gọi repository lấy tất cả product.
+ Map List<Product> sang List<ProductResponseDto>

4. Repository làm gì với databse?
Dùng:
```bash
_dbContext.Products
    .AsNoTracking()
    .OrderBy(product => product.Id)
    .ToListAsync();
```
+ AsNoTracking() dùng cho query chỉ đọc, không cần EF core theo dõi thay đổi.
+ OrderBy(product => product.Id) sắp xếp theo Id.

5. API trả về gì?
+ 200 OK
+ Body dạng:
{
    "success": true,
    "message": "success",
    "data": [
    { 
        "id":1,
        "price":300,
        "stock":10,
        "created_at": "2026-07-07T00:00:00Z",
        "updated_at": null
    } 
    ]
}

status thường gặp:
+ 200 OK : lấy danh sách thành công
+ 500 Internal Server Error: lỗi không mong muốn

> Với GET /api/products, controller gọi service, service gọi repository lấy danh sách từ database, sau đó map entity sang response DTO và trả 200 OK.
