# BÀI 3: Đọc hiểu và dò lỗi logic lặp qua Prompt

## 1. Vì sao prompt thô dễ làm AI bỏ sót lỗi

Prompt "Mã này bị lỗi gì?" quá chung chung vì không cung cấp hành vi mong đợi, kết quả thực tế hoặc ca kiểm thử làm lỗi xuất hiện. Đoạn mã vẫn đúng cú pháp, biên dịch thành công và không nhất thiết tạo ra cảnh báo từ trình biên dịch Java. Vì vậy, AI có thể chỉ nhận xét về cách đặt tên, độ phức tạp hai vòng lặp hoặc trường hợp mảng `null` mà bỏ qua lỗi logic chính.

Lỗi nằm ở câu lệnh khởi tạo vòng lặp bên trong:

```java
for (int j = i; j < arr.length; j++)
```

Ngay ở lần lặp đầu tiên, `j` bằng `i`, nên biểu thức `arr[i] == arr[j]` trở thành `arr[i] == arr[i]` và luôn đúng. Phương thức vì thế trả về `arr[0]` đối với mọi mảng không rỗng, kể cả mảng không có phần tử trùng lặp.

Một prompt gỡ lỗi tốt cần bổ sung:

- Vai trò kiểm toán mã nguồn.
- Mục tiêu tìm lỗi logic thay vì chỉ lỗi cú pháp.
- Mã nguồn đầy đủ.
- Ca kiểm thử có đầu vào, kết quả mong đợi và kết quả thực tế.
- Ràng buộc sử dụng `HashSet` và đạt độ phức tạp O(N).
- Định dạng đầu ra rõ ràng.

## 2. Prompt tối ưu và log chat thực tế

````text
Người dùng:
Bạn hãy đóng vai trò là một Code Auditor chuyên kiểm tra lỗi logic và hiệu năng trong mã Java.

Hãy kiểm toán phương thức findDuplicate dưới đây:

```java
public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        for (int i = 0; i < arr.length; i++) {
            for (int j = i; j < arr.length; j++) {
                if (arr[i] == arr[j]) {
                    return arr[i];
                }
            }
        }

        return null;
    }
}
```

Ca kiểm thử làm lỗi xuất hiện:
- Đầu vào: new int[] {1, 2, 3, 4}
- Kết quả mong đợi: null vì không có phần tử trùng lặp.
- Kết quả thực tế: 1.

Yêu cầu:
1. Xác định chính xác nguyên nhân gây ra kết quả sai.
2. Giải thích vì sao mã vẫn biên dịch được nhưng sai về logic.
3. Viết lại phương thức bằng HashSet để giảm độ phức tạp thời gian từ O(N^2) xuống O(N).
4. Trả về phần tử đầu tiên được gặp lại khi duyệt mảng từ trái sang phải; trả về null nếu không có phần tử trùng.
5. Xử lý an toàn trường hợp mảng null hoặc rỗng.
6. Trình bày bằng tiếng Việt và cung cấp một lớp Java hoàn chỉnh trong khối mã Markdown.

AI:
Nguyên nhân lỗi nằm ở việc vòng lặp bên trong bắt đầu với j = i. Khi đó, ngay lần so sánh đầu tiên, arr[i] được so sánh với chính nó nên điều kiện arr[i] == arr[j] luôn đúng. Với một mảng không rỗng, phương thức trả về arr[0] ngay lập tức.

Đây là lỗi logic chứ không phải lỗi cú pháp. Việc so sánh một phần tử với chính nó hoàn toàn hợp lệ trong Java, nên trình biên dịch không thể kết luận rằng lập trình viên đã viết sai yêu cầu nghiệp vụ.

Có thể dùng HashSet để lưu các giá trị đã gặp. Phương thức add của HashSet trả về false nếu giá trị đã tồn tại, nhờ đó có thể phát hiện phần tử được gặp lại đầu tiên chỉ trong một lần duyệt:

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int value : arr) {
            if (!seen.add(value)) {
                return value;
            }
        }

        return null;
    }
}
```

Độ phức tạp thời gian trung bình là O(N) vì mỗi phần tử được xử lý một lần và thao tác thêm hoặc kiểm tra trong HashSet có thời gian trung bình O(1). Độ phức tạp không gian là O(N).
````

## 3. Mã nguồn Java đã sửa

```java
import java.util.HashSet;
import java.util.Set;

public class DuplicateFinder {

    public static Integer findDuplicate(int[] arr) {
        if (arr == null || arr.length == 0) {
            return null;
        }

        Set<Integer> seen = new HashSet<>();

        for (int value : arr) {
            if (!seen.add(value)) {
                return value;
            }
        }

        return null;
    }
}
```

## 4. Đánh giá hiệu năng

Mã cũ sử dụng hai vòng lặp nên có độ phức tạp thời gian O(N^2). Mã mới chỉ duyệt mảng một lần và sử dụng `HashSet`, vì vậy có độ phức tạp thời gian trung bình O(N) và độ phức tạp không gian O(N).

Với đầu vào `{1, 2, 3, 4}`, tập hợp lần lượt nhận các giá trị 1, 2, 3 và 4, không có thao tác `add` nào trả về `false`, nên kết quả đúng là `null`.
