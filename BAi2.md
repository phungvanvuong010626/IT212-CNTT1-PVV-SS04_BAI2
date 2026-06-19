1. Prompt sau khi tối ưu
   Hãy đóng vai trò là một Java Debugger (chuyên gia gỡ lỗi Java).

Tôi đang gặp lỗi NullPointerException trong chương trình Java dưới đây.

Mã nguồn:

import java.util.List;

public class UserManager {

    private List<String> users;

    public void addUser(String user) {
        users.add(user);
    }

}

Stack Trace:

Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.List.add(Object)" because "this.users" is null
at UserManager.addUser(UserManager.java:7)
at Main.main(Main.java:6)

Nhiệm vụ:

1. Phân tích Stack Trace và xác định nguyên nhân gốc rễ (Root Cause) của lỗi.
2. Giải thích vì sao lỗi xảy ra.
3. Đề xuất cách sửa an toàn nhất bằng cách khởi tạo danh sách bằng ArrayList.
4. Không phá vỡ tính bao đóng (Encapsulation) của OOP.
5. Trả về mã nguồn Java hoàn chỉnh đã được sửa và giải thích ngắn gọn bằng tiếng Việt.

Ràng buộc:

- Giữ nguyên chức năng của chương trình.
- Không thay đổi kiểu dữ liệu của thuộc tính users.
- Không chuyển users thành public.
- Sử dụng Java 11.

2. Mã nguồn Java hoàn chỉnh và an toàn
   import java.util.ArrayList;
   import java.util.List;

public class UserManager {

    private final List<String> users;

    public UserManager() {
        this.users = new ArrayList<>();
    }

    public void addUser(String user) {
        users.add(user);
    }

    public List<String> getUsers() {
        return new ArrayList<>(users);
    }

}
Giải thích
Nguyên nhân lỗi: Biến users được khai báo nhưng chưa được khởi tạo nên có giá trị null.
Khi gọi users.add(user), chương trình phát sinh NullPointerException.
Cách sửa an toàn nhất là khởi tạo danh sách trong constructor bằng new ArrayList<>().
Thuộc tính users vẫn là private, giúp đảm bảo tính bao đóng (Encapsulation).
Phương thức getUsers() trả về một bản sao của danh sách để tránh mã bên ngoài sửa đổi trực tiếp dữ liệu nội bộ.
