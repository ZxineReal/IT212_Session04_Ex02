Bạn là một Giảng viên Java có nhiều năm kinh nghiệm giảng dạy cho sinh viên mới bắt đầu học Java. Hãy đọc đoạn tài liệu về cơ chế Garbage Collection (GC) dưới đây và tóm tắt lại một cách ngắn gọn, dễ hiểu, dễ ghi nhớ.

Yêu cầu:

Không tóm tắt dưới dạng đoạn văn thông thường.
Hãy trình bày nội dung dưới dạng bảng so sánh giữa hai vùng bộ nhớ:
Young Generation
Old Generation
Bảng phải có đầy đủ các tiêu chí sau:
Các vùng con bên trong
Loại đối tượng lưu trữ
Điều kiện kích hoạt Garbage Collection (GC)
Tốc độ thực thi của GC
Sau phần bảng so sánh, hãy tạo một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng trong bộ nhớ Java, từ lúc được tạo bằng từ khóa new cho đến khi được thăng cấp (promoted) sang Old Generation.
Sơ đồ ASCII phải thể hiện rõ các bước:
Tạo đối tượng tại Eden Space
Minor GC xảy ra
Chuyển sang Survivor Space (S0/S1)
Sống sót qua nhiều lần Minor GC
Được promoted sang Old Generation
Major/Full GC khi Old Generation đầy
Cuối cùng, hãy đưa ra 3 ý chính quan trọng nhất cần ghi nhớ về cơ chế Garbage Collection trong Java.

Tài liệu cần tóm tắt:

Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1).Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).

Bảng so sánh Young Generation và Old Generation
Tiêu chí	Young Generation	Old Generation
Các vùng con bên trong	Eden Space, Survivor 0 (S0), Survivor 1 (S1)	Không chia thành Eden/Survivor, dùng để lưu các đối tượng sống lâu
Loại đối tượng lưu trữ	Đối tượng mới được tạo bằng new và các đối tượng có tuổi đời ngắn	Đối tượng đã tồn tại lâu, sống sót qua nhiều lần Minor GC
Điều kiện kích hoạt GC	Khi Eden Space đầy → xảy ra Minor GC	Khi Old Generation đầy → xảy ra Major GC/Full GC
Tốc độ thực thi của GC	Nhanh hơn vì chỉ quét vùng Young Generation	Chậm hơn nhiều vì phải xử lý lượng dữ liệu lớn, có thể quét toàn bộ Heap
Mức độ ảnh hưởng ứng dụng	Thường ảnh hưởng ít hơn	Có thể gây Stop-The-World, tạm dừng ứng dụng trong thời gian đáng kể
Sơ đồ ASCII: Hành trình của một đối tượng trong Java Heap
      new Object()
            |
            v
     +--------------+
     |  Eden Space  |
     +--------------+
            |
            | Eden đầy
            v
      [ Minor GC ]
            |
            | Đối tượng còn sống
            v
     +--------------+
     | Survivor S0  |
     +--------------+
            |
            | Minor GC tiếp theo
            v
     +--------------+
     | Survivor S1  |
     +--------------+
            |
            | Sống sót qua nhiều lần
            | Minor GC (tăng tuổi)
            v
     +------------------+
     | Old Generation   |
     +------------------+
            |
            | Old Gen đầy
            v
     [ Major / Full GC ]
            |
            v
   Dọn dẹp các đối tượng
   không còn được sử dụng
3 ý quan trọng nhất cần ghi nhớ
1. Đối tượng mới luôn được tạo ở Young Generation
Khi dùng từ khóa new, đối tượng được cấp phát vào Eden Space.
Đây là nơi chứa phần lớn các đối tượng có vòng đời ngắn.
2. Minor GC và Promotion
Khi Eden đầy → Minor GC được kích hoạt.
Đối tượng còn sống sẽ chuyển sang Survivor Space (S0/S1).
Nếu sống sót qua nhiều lần Minor GC, đối tượng sẽ được promoted sang Old Generation.
3. Full GC rất tốn kém
Khi Old Generation đầy, hệ thống thực hiện Major GC/Full GC.
Full GC chậm hơn nhiều so với Minor GC và có thể gây Stop-The-World, làm ứng dụng tạm dừng hoạt động.