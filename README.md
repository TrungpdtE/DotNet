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




