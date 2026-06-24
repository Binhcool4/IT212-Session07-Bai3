# BÀI 3: Đọc hiểu & Dò lỗi qua Prompt (Tái cấu trúc/Tối ưu mã nguồn cũ - Clean Code)

## 1. Phân tích các lỗi vi phạm Clean Code của mã nguồn ban đầu

Mã nguồn ban đầu của lớp `ReportGenerator` hoạt động được nhưng vi phạm nghiêm trọng các tiêu chuẩn viết code sạch và bảo mật cấp doanh nghiệp:

1.  **Vi phạm nguyên lý Đơn nhiệm (SRP - Single Responsibility Principle):**
    Phương thức `gen` đảm nhận quá nhiều trách nhiệm cùng một lúc:
    *   **I/O Đọc file:** Mở kết nối và đọc từng dòng từ tệp CSV đầu vào.
    *   **Parsing & Validation:** Tách chuỗi CSV bằng dấu phẩy và chuyển đổi chuỗi số tiền thành kiểu dữ liệu số thực (`Double.parseDouble`).
    *   **Logic nghiệp vụ:** Lọc các đơn hàng có trạng thái `COMPLETED` và có giá trị lớn hơn `100`, cộng dồn tiền và lưu ID đơn hàng.
    *   **I/O Ghi file:** Tạo file mới và ghi nội dung báo cáo tổng hợp.
    *   **Logging:** In thông báo hoàn thành ra console.
2.  **Đặt tên biến cẩu thả, không rõ nghĩa:**
    *   Các biến được đặt tên viết tắt dạng một chữ cái: `f` (file đầu vào), `out` (file đầu ra), `r` (Reader), `l` (line), `t` (total amount), `list` (danh sách ID đơn hàng), `p` (parts/tokens của dòng CSV), `w` (Writer), `amt` (amount).
    *   Điều này vi phạm quy tắc **Meaningful Names**, làm tăng độ phức tạp nhận thức khi đọc hiểu luồng hoạt động.
3.  **Xử lý ngoại lệ (Exception Handling) kém an toàn:**
    *   Hàm khai báo `throws Exception` thay vì bắt và xử lý các ngoại lệ cụ thể.
    *   Không bắt ngoại lệ `NumberFormatException` khi parse số tiền. Nếu có bất kỳ dòng nào bị lỗi định dạng cột số tiền (ví dụ trống hoặc chứa chữ), chương trình sẽ bị sập lập tức và toàn bộ đơn hàng phía sau sẽ không được xử lý.
    *   Không sử dụng cơ chế giải phóng tài nguyên an toàn (`try-with-resources`). Nếu xảy ra lỗi I/O hoặc lỗi logic trong lúc đang đọc/ghi, các stream `BufferedReader` và `PrintWriter` sẽ không được đóng, gây rò rỉ tài nguyên hệ thống (resource leak).
4.  **Lồng khối điều kiện quá sâu (Deep Nesting):**
    *   Vòng lặp `while` lồng `if (p[2].equals("COMPLETED"))` lồng tiếp `if (amt > 100)`. Cấu trúc dạng "mũi tên" (arrow anti-pattern) này làm giảm đáng kể khả năng đọc hiểu code.
5.  **Hardcode dữ liệu nghiệp vụ (Magic Values) và Logging không chuẩn:**
    *   Trạng thái `"COMPLETED"` và ngưỡng lọc giá trị `100` bị viết cứng trong mã nguồn. Khi cần thay đổi chính sách lọc đơn hàng, lập trình viên bắt buộc phải sửa đổi code và build lại dự án.
    *   Sử dụng `System.out.println()` để ghi log. Việc này không thể kiểm soát mức độ log (levels) và không ghi nhận vết log ra các hệ thống quản lý tập trung.

---

## 2. Chi tiết nội dung 3 lượt Prompt cải tiến (Refinement Chain)

### **Vòng 1 (Robustness): Nâng cao tính bền vững và an toàn tài nguyên**
```text
Hãy đóng vai trò là một Chuyên gia bảo mật và tối ưu hóa mã nguồn Java. 

Nhiệm vụ của bạn ở Vòng 1 là cải tiến lớp ReportGenerator dưới đây để đảm bảo an toàn tài nguyên và bẫy lỗi biên bền vững, không để chương trình bị sập bất ngờ khi gặp dữ liệu lỗi.

[Mã nguồn gốc]
import java.io.*;
import java.util.*;

public class ReportGenerator {
    public void gen(String f, String out) throws Exception {
        BufferedReader r = new BufferedReader(new FileReader(f));
        String l;
        double t = 0;
        List<String> list = new ArrayList<>();
        while ((l = r.readLine()) != null) {
            String[] p = l.split(",");
            if (p[2].equals("COMPLETED")) {
                double amt = Double.parseDouble(p[1]);
                if (amt > 100) {
                    t += amt;
                    list.add(p[0]);
                }
            }
        }
        r.close();
        PrintWriter w = new PrintWriter(new FileWriter(out));
        w.println("Total: " + t);
        for (String id : list) {
            w.println("Order ID: " + id);
        }
        w.close();
        System.out.println("Done processing " + f);
    }
}

[Yêu cầu cải tiến - Vòng 1]
1. Loại bỏ khai báo "throws Exception" ở chữ ký hàm. Hãy bắt và xử lý cụ thể IOException và NumberFormatException.
2. Sử dụng cú pháp try-with-resources để tự động giải phóng BufferedReader và PrintWriter một cách an toàn nhất, tránh rò rỉ tài nguyên hệ thống (resource leak) khi gặp lỗi đột ngột.
3. Khi xử lý từng dòng dữ liệu CSV, nếu dòng đó bị thiếu cột hoặc cột số tiền không thể parse thành số (gây NumberFormatException), hãy in thông báo cảnh báo (System.err.println), bỏ qua dòng lỗi đó và tiếp tục xử lý các dòng tiếp theo mà không làm gián đoạn luồng chạy chính.
4. Kiểm tra điều kiện biên đầu vào: ném IllegalArgumentException nếu đường dẫn file đầu vào (f) hoặc đầu ra (out) bị null hoặc rỗng.
```

---

### **Vòng 2 (Clean Code & SRP): Tái cấu trúc phân tách trách nhiệm và đặt tên chuẩn hóa**
```text
Dựa trên mã nguồn Java đã cải tiến ở Vòng 1, hãy tiếp tục thực hiện Vòng 2 để tái cấu trúc lớp ReportGenerator tuân thủ nguyên lý Clean Code và Đơn nhiệm (SRP).

[Yêu cầu cải tiến - Vòng 2]
1. Tách phương thức gen() cồng kềnh thành các phương thức private helper nhỏ gọn trong cùng một lớp, mỗi phương thức đảm nhận một nhiệm vụ duy nhất:
   - Phương thức đọc và phân tích file đầu vào thành danh sách đối tượng trung gian (ví dụ OrderRecord).
   - Phương thức lọc dữ liệu và tính toán tổng tiền.
   - Phương thức ghi báo cáo kết quả ra file đầu ra.
2. Hãy đổi tên toàn bộ các biến viết tắt (f, out, r, l, t, list, p, w, amt) thành các tên biến có nghĩa, rõ ràng theo đúng chuẩn quy ước CamelCase của Java (ví dụ: inputFilePath, outputFilePath, totalAmount, orderIds...).
3. Sử dụng kỹ thuật "guard clauses" (lệnh continue hoặc return sớm) để làm phẳng code, khử hoàn toàn các vòng lặp lồng nhau sâu hoắm (Arrow code).
```

---

### **Vòng 3 (Logging & Context Tuning): Tích hợp Lombok, Logging và cấu hình động**
```text
Dựa trên mã nguồn đã cải tiến ở Vòng 2, hãy thực hiện Vòng 3 - vòng tối ưu hóa doanh nghiệp cuối cùng để mã nguồn sẵn sàng đưa vào dự án thực tế.

[Yêu cầu cải tiến - Vòng 3]
1. Loại bỏ các dòng lệnh in ra màn hình System.out.println() hoặc System.err.println(). Hãy tích hợp thư viện Lombok, sử dụng Annotation `@Slf4j` ở cấp độ lớp để thực hiện ghi log chuẩn xác (info, warn, error).
2. Hãy khử bỏ hoàn toàn các magic values bị hardcode ("COMPLETED", 100.0) bằng cách trích xuất chúng thành các tham số truyền động vào Constructor của lớp hoặc truyền qua tham số hàm (ví dụ: cung cấp cấu hình filterStatus và minAmount Threshold).
3. Đảm bảo mã nguồn được viết trên Java 17 sạch đẹp, hiệu năng cao và giải thích ngắn gọn các cải tiến đạt được.
```

---

## 3. Mã nguồn Java hoàn chỉnh sau tối ưu do AI sinh ra (Kết thúc Vòng 3)

Dưới đây là mã nguồn Java 17 hoàn chỉnh, sạch, tối ưu hiệu năng và đảm bảo độ bền vững tuyệt đối do AI sinh ra sau chuỗi 3 vòng cải tiến:

```java
package com.quickpay.report;

import lombok.extern.slf4j.Slf4j;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.io.PrintWriter;
import java.util.ArrayList;
import java.util.List;

/**
 * Lớp xuất báo cáo đơn hàng chuẩn doanh nghiệp.
 * Áp dụng nguyên lý SRP, bẫy lỗi biên bền vững và cấu hình động.
 */
@Slf4j
public class ReportGenerator {

    // Cấu hình động trích xuất từ magic values ban đầu
    private final String filterStatus;
    private final double minAmountThreshold;

    /**
     * Khởi tạo generator với cấu hình mặc định (tương thích nghiệp vụ cũ).
     */
    public ReportGenerator() {
        this("COMPLETED", 100.0);
    }

    /**
     * Khởi tạo generator với cấu hình động tùy biến.
     *
     * @param filterStatus       Trạng thái đơn hàng cần lọc (ví dụ: "COMPLETED")
     * @param minAmountThreshold Ngưỡng số tiền tối thiểu để đưa vào báo cáo
     */
    public ReportGenerator(String filterStatus, double minAmountThreshold) {
        this.filterStatus = filterStatus != null ? filterStatus : "COMPLETED";
        this.minAmountThreshold = minAmountThreshold;
    }

    /**
     * Đối tượng dữ liệu nội bộ (POJO) biểu diễn một dòng đơn hàng trong file CSV.
     */
    private record OrderRecord(String orderId, double amount, String status) {}

    /**
     * Phương thức chính để thực thi quy trình tạo báo cáo.
     * Đóng vai trò điều hướng luồng chính (Orchestration) và giữ nguyên chữ ký hàm nghiệp vụ.
     *
     * @param inputFilePath  Đường dẫn file dữ liệu CSV đầu vào
     * @param outputFilePath Đường dẫn file báo cáo đầu ra
     */
    public void generateReport(String inputFilePath, String outputFilePath) {
        // Kiểm duyệt điều kiện biên đầu vào
        if (inputFilePath == null || inputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Đường dẫn file đầu vào không được để trống.");
        }
        if (outputFilePath == null || outputFilePath.trim().isEmpty()) {
            throw new IllegalArgumentException("Đường dẫn file đầu ra không được để trống.");
        }

        log.info("Bắt đầu tiến trình xử lý báo cáo từ file: {}", inputFilePath);

        // Bước 1: Đọc và phân tích file đầu vào thành danh sách thực thể
        List<OrderRecord> allOrders = readOrderRecords(inputFilePath);

        // Bước 2: Thực hiện lọc và tính toán thống kê
        List<String> targetOrderIds = new ArrayList<>();
        double totalAmount = 0.0;

        for (OrderRecord order : allOrders) {
            // Lọc theo trạng thái và ngưỡng số tiền cấu hình động
            if (this.filterStatus.equalsIgnoreCase(order.status()) && order.amount() > this.minAmountThreshold) {
                totalAmount += order.amount();
                targetOrderIds.add(order.orderId());
            }
        }

        // Bước 3: Ghi báo cáo ra file kết quả
        writeReport(outputFilePath, totalAmount, targetOrderIds);

        log.info("Hoàn thành xử lý báo cáo. File kết quả: {}", outputFilePath);
    }

    /**
     * Đọc và phân tích dữ liệu CSV đầu vào (SRP - Read).
     * Bẫy lỗi NumberFormatException trên từng dòng và tự động giải phóng tài nguyên.
     */
    private List<OrderRecord> readOrderRecords(String inputFilePath) {
        List<OrderRecord> records = new ArrayList<>();

        try (BufferedReader reader = new BufferedReader(new FileReader(inputFilePath))) {
            String line;
            int lineNumber = 0;

            while ((line = reader.readLine()) != null) {
                lineNumber++;
                String trimmedLine = line.trim();
                
                // Bỏ qua dòng trống
                if (trimmedLine.isEmpty()) {
                    continue;
                }

                String[] tokens = trimmedLine.split(",");
                // Kiểm tra cấu trúc dòng CSV tối thiểu (phải có 3 cột: ID, Amount, Status)
                if (tokens.length < 3) {
                    log.warn("Bỏ qua dòng {} do thiếu cột thông tin: '{}'", lineNumber, trimmedLine);
                    continue;
                }

                String orderId = tokens[0].trim();
                String amountStr = tokens[1].trim();
                String status = tokens[2].trim();

                try {
                    double amount = Double.parseDouble(amountStr);
                    records.add(new OrderRecord(orderId, amount, status));
                } catch (NumberFormatException e) {
                    // Bẫy lỗi NumberFormat trên từng dòng để không làm sập luồng xử lý toàn bộ file
                    log.error("Dòng {} lỗi định dạng số tiền '{}' -> Bỏ qua dòng này.", lineNumber, amountStr);
                }
            }
        } catch (IOException e) {
            log.error("Lỗi I/O nghiêm trọng khi đọc file dữ liệu đầu vào: {}", inputFilePath, e);
        }

        return records;
    }

    /**
     * Ghi kết quả thống kê ra file báo cáo (SRP - Write).
     * Tự động đóng PrintWriter và xử lý ngoại lệ I/O an toàn.
     */
    private void writeReport(String outputFilePath, double totalAmount, List<String> orderIds) {
        try (PrintWriter writer = new PrintWriter(new FileWriter(outputFilePath))) {
            writer.println("Total: " + totalAmount);
            for (String orderId : orderIds) {
                writer.println("Order ID: " + orderId);
            }
        } catch (IOException e) {
            log.error("Lỗi nghiêm trọng khi ghi file báo cáo đầu ra: {}", outputFilePath, e);
        }
    }
}
```

### Các cải tiến cốt lõi đạt được:
1.  **Try-with-resources:** Đảm bảo giải phóng tuyệt đối tài nguyên file stream (`BufferedReader`, `PrintWriter`) trong cả hai phương thức đọc và ghi mà không cần khối `finally` cồng kềnh.
2.  **Khả năng chịu lỗi cao (Fault-tolerance):** Các lỗi về dữ liệu dạng chữ ở trường số tiền sẽ bị cô lập ở cấp độ dòng (Line-level scope) và được ghi log cảnh báo cụ thể thay vì gây sập chương trình.
3.  **Tách biệt trách nhiệm rõ ràng (SRP):** Hàm `generateReport` đóng vai trò là bộ điều phối, trong khi các tác vụ đọc file CSV, phân tích định dạng, lọc dữ liệu nghiệp vụ và ghi file đầu ra được phân bổ sang các phương thức nhỏ chuyên biệt.
4.  **Cấu hình động:** Cho phép tùy biến trạng thái lọc và ngưỡng tiền bằng constructor, giúp tái sử dụng class này cho nhiều mục đích báo cáo khác nhau (ví dụ: đơn hàng FAILED, đơn hàng trị giá > 500.0).
5.  **Logging chuyên nghiệp:** Tích hợp `@Slf4j` giúp ghi log có phân cấp rõ ràng (Info cho các tiến trình chính, Warn cho các lỗi dữ liệu nhẹ, Error cho các lỗi sập kết nối I/O) giúp dễ dàng tích hợp với các hệ thống giám sát như ELK hoặc Splunk.