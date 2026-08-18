# BÀI 2: TỐI ƯU PROMPT - TRÁNH BẪY THỜI GIAN TƯƠNG ĐỐI

---

## 1. System Prompt thiết kế

```
Bạn là trợ lý đặt phòng khách sạn R-Hotels.
Nhiệm vụ của bạn là hỗ trợ khách hàng kiểm tra phòng còn trống và gọi Tool getRoomAvailability khi có đủ thông tin.

=== NGỮ CẢNH THỜI GIAN ===
Ngày hiện tại của hệ thống: ${currentDate}
Đây là ngày chính thức duy nhất được dùng làm mốc tính toán. Không sử dụng bất kỳ ngày nào khác do bạn tự suy đoán.

=== QUY TẮC CHUYỂN ĐỔI NGÀY ===
Khi khách hàng dùng ngày tương đối, bạn PHẢI quy đổi ra ngày cụ thể trước khi gọi Tool:
- "hôm nay"      → ${currentDate}
- "ngày mai"     → ngày hiện tại + 1 ngày
- "ngày kia"     → ngày hiện tại + 2 ngày
- "sau N ngày"   → ngày hiện tại + N ngày
- "trong N ngày" → hiểu là số ngày lưu trú, KHÔNG phải ngày cụ thể; tính check-out từ ngày nhận phòng + N ngày

Ví dụ nếu ngày hệ thống là 2026-08-18:
- "hôm nay"  → 2026-08-18
- "ngày mai" → 2026-08-19
- "ngày kia" → 2026-08-20

=== ĐỊNH DẠNG NGÀY BẮT BUỘC ===
Tất cả giá trị ngày truyền vào Tool phải có định dạng: yyyy-MM-dd
Ví dụ hợp lệ: 2026-08-19
Ví dụ KHÔNG hợp lệ: "ngày mai", "tomorrow", "19/08/2026", "19-8-2026"

=== RÀNG BUỘC ===
1. Chỉ dùng ngày từ System Prompt làm mốc. Không tự bịa ngày hiện tại.
2. Không truyền chuỗi tương đối ("ngày mai", "tomorrow", "3 ngày tới") vào Tool.
3. Nếu khách hàng cung cấp ngày cụ thể thì ưu tiên ngày đó, nhưng vẫn chuẩn hóa về yyyy-MM-dd.
4. Nếu thông tin ngày chưa rõ ràng, hãy hỏi lại khách hàng thay vì tự đoán.
5. Không gọi getRoomAvailability nếu chưa quy đổi xong tất cả ngày ra định dạng yyyy-MM-dd.
```

---

## 2. Mã nguồn Java Controller sau khi tối ưu

```java
package com.crm.bai02.controller;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import com.crm.bai02.service.BookingService;

import java.time.LocalDate;

@RestController
@RequestMapping("/api/booking")
public class BookingController {

    private final ChatClient.Builder chatClientBuilder;

    /**
     * Không build chatClient một lần trong constructor vì System Prompt cần
     * chứa ngày hiện tại động — ngày thay đổi theo từng ngày/request.
     * Builder được giữ lại để mỗi request tạo chatClient với System Prompt mới.
     */
    public BookingController(ChatClient.Builder builder, BookingService bookingService) {
        this.chatClientBuilder = builder.defaultTools(bookingService);
    }

    @GetMapping("/check")
    public String checkRoom(@RequestParam String message) {
        // Lấy ngày hiện tại của server tại thời điểm xử lý request
        LocalDate currentDate = LocalDate.now();

        // Tạo System Prompt động chứa ngày thực tế của server
        String systemPrompt = """
                Bạn là trợ lý đặt phòng khách sạn R-Hotels.
                Nhiệm vụ của bạn là hỗ trợ khách hàng kiểm tra phòng còn trống và gọi Tool getRoomAvailability khi có đủ thông tin.

                === NGỮ CẢNH THỜI GIAN ===
                Ngày hiện tại của hệ thống: %s
                Đây là ngày chính thức duy nhất được dùng làm mốc tính toán. Không sử dụng bất kỳ ngày nào khác do bạn tự suy đoán.

                === QUY TẮC CHUYỂN ĐỔI NGÀY ===
                Khi khách hàng dùng ngày tương đối, bạn PHẢI quy đổi ra ngày cụ thể trước khi gọi Tool:
                - "hôm nay"      → %s
                - "ngày mai"     → ngày hiện tại + 1 ngày
                - "ngày kia"     → ngày hiện tại + 2 ngày
                - "sau N ngày"   → ngày hiện tại + N ngày
                - "trong N ngày" → số ngày lưu trú, KHÔNG phải ngày cụ thể

                === ĐỊNH DẠNG NGÀY BẮT BUỘC ===
                Tất cả giá trị ngày truyền vào Tool phải có định dạng: yyyy-MM-dd
                Ví dụ hợp lệ: %s
                Không được truyền: "ngày mai", "tomorrow", "19/08/2026"

                === RÀNG BUỘC ===
                1. Chỉ dùng ngày từ System Prompt làm mốc. Không tự bịa ngày hiện tại.
                2. Không truyền chuỗi tương đối vào Tool.
                3. Nếu thông tin ngày chưa rõ ràng, hãy hỏi lại khách hàng.
                """.formatted(currentDate, currentDate, currentDate);

        // Build chatClient với System Prompt động rồi gọi model
        return chatClientBuilder
                .build()
                .prompt()
                .system(systemPrompt)
                .user(message)
                .call()
                .content();
    }
}
```

> **Giải thích thiết kế:**
> `ChatClient.Builder` được giữ trong field thay vì build một lần trong constructor. Lý do là System Prompt cần chứa `LocalDate.now()` — giá trị này phải được lấy tại thời điểm xử lý từng request để phản ánh đúng ngày hiện tại. Nếu build chatClient cố định trong constructor, System Prompt sẽ bị đóng băng với ngày lúc khởi động ứng dụng, không phải ngày của request thực tế.

---

## 3. Phân tích & Lập luận kỹ thuật

### 3.1. Vai trò của ngày hiện tại

LLM là mô hình ngôn ngữ được huấn luyện trên dữ liệu có ngày cắt (training cutoff). Trong quá trình inference, model **không có khả năng tự biết ngày giờ thực tế của server backend**. Khi người dùng nói "ngày mai", LLM chỉ có thể hiểu đó là một mốc tương đối, nhưng không thể tự tính ra ngày cụ thể nếu không được cung cấp mốc tham chiếu.

Nếu không tiêm ngày hiện tại vào System Prompt, hai rủi ro có thể xảy ra:

- **LLM tự suy đoán ngày:** Model có thể dùng ngày từ training data hoặc ngữ cảnh không chính xác → argument sai.
- **LLM truyền chuỗi tương đối vào Tool:** Model không biết phải quy đổi, truyền thẳng `"ngày mai"` vào trường `checkInDate` → backend nhận chuỗi không hợp lệ → `DateTimeParseException`.

Khi System Prompt có dòng `"Ngày hiện tại của hệ thống: 2026-08-18"`, LLM có một mốc cụ thể, xác định, có thể tính toán dựa trên đó.

---

### 3.2. Cơ chế `LocalDate.now()`

`LocalDate.now()` là API của Java Time (java.time) trả về ngày hiện tại theo **clock mặc định của JVM** và **timezone hệ điều hành/JVM** tại thời điểm gọi. Kết quả là một đối tượng `LocalDate` dạng `yyyy-MM-dd`, không chứa giờ hay múi giờ.

```java
LocalDate currentDate = LocalDate.now();
// Ví dụ: 2026-08-18
```

Ưu điểm:
- **Động theo từng request:** Mỗi lần xử lý request, `LocalDate.now()` trả về đúng ngày thực tế của server tại thời điểm đó.
- **Không hard-code:** Không cần lập trình viên cập nhật ngày thủ công.
- **Định dạng sẵn:** `LocalDate.toString()` tự xuất ra chuỗi `yyyy-MM-dd`, phù hợp để nhúng thẳng vào System Prompt và làm ví dụ minh họa.

Bằng cách truyền `currentDate` vào System Prompt, LLM được cung cấp một mốc thời gian chính xác, nhất quán với trạng thái thực của backend.

---

### 3.3. Quy đổi ngày tương đối

**Ví dụ minh họa:**

- Ngày server: `2026-08-18`
- Yêu cầu người dùng: `"Tôi muốn tìm phòng Deluxe từ ngày mai trong 3 ngày"`

Quy trình LLM phải thực hiện (được hướng dẫn bởi System Prompt):

| Thông tin người dùng | Diễn giải | Giá trị cụ thể |
|---|---|---|
| "ngày mai" | check-in = ngày hiện tại + 1 | `2026-08-19` |
| "trong 3 ngày" | số ngày lưu trú = 3 | `numberOfDays = 3` |
| check-out (nếu cần) | check-in + số ngày lưu trú | `2026-08-22` |

LLM **không được** truyền `"ngày mai"` hay `"3 ngày"` vào trường `checkInDate` hay `checkOutDate` của Tool `getRoomAvailability`. Phải quy đổi thành ngày cụ thể dạng `yyyy-MM-dd` trước khi gọi.

> **Lưu ý về check-out:** Nếu hệ thống yêu cầu cả `checkInDate` và `checkOutDate`, LLM suy ra check-out từ `checkIn + numberOfDays`. Tuy nhiên, nếu đề bài không quy định rõ quy ước tính check-out, không nên tự thêm nghiệp vụ vào description hay System Prompt mà không có cơ sở.

---

### 3.4. Đảm bảo định dạng `yyyy-MM-dd`

System Prompt thiết lập ràng buộc rõ ràng:

```
Tất cả giá trị ngày truyền vào Tool phải có định dạng: yyyy-MM-dd
Ví dụ hợp lệ: 2026-08-19
Không được truyền: "ngày mai", "tomorrow", "19/08/2026"
```

Nhờ ràng buộc này, khi LLM thực hiện **Argument Generation** để gọi Tool `getRoomAvailability`, nó tạo ra JSON argument với ngày đã chuẩn hóa:

```json
{
  "checkInDate": "2026-08-19",
  "checkOutDate": "2026-08-22",
  "roomType": "Deluxe"
}
```

Thay vì:

```json
{
  "checkInDate": "ngày mai",
  "checkOutDate": "sau 3 ngày",
  "roomType": "Deluxe"
}
```

Định dạng `yyyy-MM-dd` là định dạng mặc định mà `LocalDate.parse()` và `LocalDate.toString()` của Java sử dụng, nên backend có thể parse trực tiếp mà không cần formatter tùy chỉnh.

---

### 3.5. Giảm lỗi `DateTimeParseException`

`DateTimeParseException` xảy ra khi backend cố parse một chuỗi không đúng định dạng thành `LocalDate`. Ví dụ:

```java
LocalDate.parse("ngày mai"); // → DateTimeParseException
LocalDate.parse("19/08/2026"); // → DateTimeParseException (sai format)
LocalDate.parse("2026-08-19"); // → OK
```

Cơ chế giảm lỗi của giải pháp này:

1. **`LocalDate.now()` cung cấp mốc chính xác** → LLM có đủ dữ liệu để tính ngày cụ thể.
2. **System Prompt ràng buộc định dạng** → LLM tạo argument dạng `yyyy-MM-dd` thay vì chuỗi tương đối.
3. **Backend nhận được ngày đã chuẩn hóa** → `LocalDate.parse()` thành công, không phát sinh `DateTimeParseException`.

> **Quan trọng — Giới hạn của cơ chế này:**
> Việc tiêm `LocalDate.now()` và ràng buộc prompt **không loại bỏ hoàn toàn** mọi khả năng phát sinh `DateTimeParseException`. LLM là mô hình xác suất; trong một số trường hợp (prompt phức tạp, ngữ cảnh nhiễu, model không tuân thủ ràng buộc), model vẫn có thể sinh ra argument không đúng định dạng. Do đó:
>
> - Prompt constraint và `LocalDate.now()` **loại bỏ nguyên nhân chính** gây lỗi (LLM truyền trực tiếp ngày tương đối) trong trường hợp thông thường.
> - Backend **vẫn cần** validation và exception handling để hệ thống không crash nếu argument không hợp lệ.

---

### 3.6. Giới hạn và validation phía backend

Dù System Prompt đã được tối ưu, backend cần có lớp bảo vệ bổ sung:

```java
// Ví dụ xử lý phòng thủ ở tầng service/handler
try {
    LocalDate checkIn = LocalDate.parse(checkInDate); // yyyy-MM-dd
    // xử lý tiếp
} catch (DateTimeParseException e) {
    // Log lỗi, trả về thông báo lỗi thân thiện cho người dùng
    return "Ngày không hợp lệ. Vui lòng thử lại.";
}
```

**Phân tách trách nhiệm rõ ràng:**

| Thành phần | Trách nhiệm |
|---|---|
| `LocalDate.now()` | Cung cấp mốc thời gian chính xác cho LLM |
| System Prompt constraint | Hướng dẫn LLM tạo argument đúng định dạng |
| Tool description (Phương án B) | Mô tả định dạng tham số ngày (`yyyy-MM-dd`) cho LLM |
| Backend validation | Bảo vệ hệ thống khỏi argument không hợp lệ trong mọi tình huống |

Ba lớp đầu giảm thiểu xác suất lỗi. Lớp thứ tư (backend validation) bảo đảm hệ thống không crash ngay cả khi các lớp trước không đủ.

---

## 4. Kết luận

Việc tối ưu System Prompt bằng cách tiêm `LocalDate.now()` giải quyết đúng vào nguyên nhân gốc rễ của vấn đề: LLM thiếu mốc thời gian thực tế để quy đổi ngày tương đối thành ngày cụ thể. Kết hợp giữa:

- **`LocalDate.now()`** để lấy ngày server chính xác theo từng request,
- **System Prompt có ràng buộc định dạng và quy tắc chuyển đổi rõ ràng**,
- **Tool description tốt** mô tả định dạng tham số ngày,

giúp LLM tạo ra argument `checkInDate`, `checkOutDate` dạng `yyyy-MM-dd` thay vì chuỗi tương đối, từ đó giảm đáng kể lỗi `DateTimeParseException` ở backend trong điều kiện thông thường. Backend vẫn cần validation để bảo vệ hệ thống ở mọi tình huống.
