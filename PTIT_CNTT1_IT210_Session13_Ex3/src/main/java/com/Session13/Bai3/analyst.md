1. Tại sao thiếu CascadeType.ALL gây lỗi TransientObjectException?

Trạng thái Transient: Khi bạn tạo mới một Prescription và các PrescriptionDetail, chúng đều ở trạng thái "Transient" (chưa được lưu vào DB, chưa có ID).

Lỗi tham chiếu: Khi bạn gọi session.save(prescription), Hibernate cố gắng lưu Đơn thuốc. Tuy nhiên, nó nhìn thấy trong danh sách details có những đối tượng PrescriptionDetail cũng đang là Transient.

Theo mặc định (không có Cascade), Hibernate sẽ không tự ý lưu các đối tượng liên quan. Nó tung ra lỗi này để cảnh báo: "Tôi không thể lưu Đơn thuốc vì nó đang tham chiếu đến những Chi tiết chưa từng tồn tại trong Database".

Giải pháp: CascadeType.ALL (hoặc cụ thể là PERSIST/SAVE_UPDATE) ra lệnh cho Hibernate: "Khi tôi làm gì với cha (Prescription), hãy làm tương tự với các con (PrescriptionDetail)".

2. Tại sao nên dùng FetchType.LAZY cho danh sách chi tiết thuốc?

Hiệu năng (Performance): Một đơn thuốc có thể có rất nhiều dòng chi tiết. Nếu dùng EAGER, mỗi khi bạn lấy thông tin đơn thuốc để hiển thị (ví dụ: chỉ lấy ngày kê đơn), Hibernate sẽ tự động thực hiện thêm các lệnh JOIN hoặc SELECT để lấy sạch toàn bộ chi tiết thuốc, gây lãng phí bộ nhớ và CPU.

Tối ưu hóa: Với LAZY, các chi tiết thuốc chỉ được tải lên khi bạn thực sự gọi đến hàm getDetails(). Điều này giúp ứng dụng chạy mượt mà hơn, đặc biệt khi xử lý danh sách hàng ngàn đơn thuốc.


3. Sơ đồ luồng dữ liệu khi thực hiện session.save(prescription)
   Khi bạn gọi lệnh lưu, Hibernate sẽ thực hiện các bước sau nhờ có cấu hình Cascade:

Phân tích đối tượng: Hibernate nhận đối tượng Prescription và duyệt qua danh sách details.

Lưu đối tượng Cha (Parent): - Thực hiện lệnh: INSERT INTO prescriptions (...) VALUES (...)

Lấy về ID vừa sinh tự động (ví dụ: ID = 10).

Lan truyền (Cascade): Nhờ có CascadeType.ALL, Hibernate tự động gán ID = 10 vào cột prescription_id của từng PrescriptionDetail trong danh sách.

Lưu đối tượng Con (Children): - Thực hiện hàng loạt lệnh: INSERT INTO prescription_details (prescription_id, ...) VALUES (10, ...) cho đến hết danh sách.

Hoàn tất: Tất cả dữ liệu được đồng bộ vào Database trong cùng một Transaction.