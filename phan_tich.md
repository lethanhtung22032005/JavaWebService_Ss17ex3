Phần 1 - Phân tích logic
Trong trường hợp:
"Chỉ người tạo ra task hoặc PO mới được phép xóa task"
nên ưu tiên sử dụng:
@PreAuthorize
thay vì:
@Secured
Sự khác biệt
@Secured
Chỉ kiểm tra role:
@Secured("ROLE_PO")
hoặc
@Secured({"ROLE_PO", "ROLE_SM"})
Không thể kiểm tra:
taskId
username hiện tại
dữ liệu từ database
kết quả trả về của service
=> Chỉ phù hợp cho phân quyền đơn giản theo vai trò.
@PreAuthorize
Hỗ trợ biểu thức SpEL:
@PreAuthorize("hasRole('PO')")
hoặc:
@PreAuthorize("@taskService.isTaskOwner(#taskId, authentication.name)")
Có thể:
kiểm tra role
kiểm tra tham số method
gọi service
kiểm tra dữ liệu trong DB
=> Phù hợp cho yêu cầu:
Chỉ người tạo task mới được xóa task
vì cần kiểm tra ai là chủ sở hữu của task.
Kết luận
Nên sử dụng:
@PreAuthorize
vì yêu cầu phân quyền phụ thuộc vào dữ liệu động (taskId, username, owner), trong khi @Secured chỉ kiểm tra role tĩnh.