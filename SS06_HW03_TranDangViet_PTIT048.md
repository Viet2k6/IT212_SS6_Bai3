# BÀI 3: Thực hành Refactor & Nâng cấp Giao dịch (Refinement Process - Robustness & Logging)

## 1. Phân tích các lỗ hổng nghiêm trọng của mã nguồn ban đầu

### 1.1. Không kiểm tra dữ liệu đầu vào

Đoạn code không kiểm tra:

- `order` có bị null hay không.
- Danh sách sản phẩm có rỗng hay không.
- Số lượng sản phẩm có hợp lệ hay không.

Điều này có thể dẫn đến lỗi `NullPointerException` hoặc xử lý dữ liệu không hợp lệ.

### 1.2. Không kiểm tra tồn kho

Đoạn code trừ kho trực tiếp mà không kiểm tra:

- Sản phẩm có tồn tại hay không.
- Số lượng tồn kho có đủ đáp ứng đơn hàng hay không.

Nếu tồn kho không đủ, hệ thống vẫn thực hiện trừ kho dẫn tới dữ liệu sai lệch.

### 1.3. Không xử lý lỗi thanh toán

Lệnh gọi Payment Gateway:

```java
paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
```

không được đặt trong cơ chế xử lý ngoại lệ.

Nếu cổng thanh toán thất bại:

- Hệ thống có thể bị dừng đột ngột.
- Không có thông báo lỗi rõ ràng.
- Không có cơ chế rollback dữ liệu.

### 1.4. Thiếu Transaction

Đây là lỗi nghiêm trọng nhất.

Ví dụ:

1. Trừ kho thành công.
2. Thanh toán thất bại.

Kết quả:

- Hàng hóa đã bị trừ kho.
- Đơn hàng chưa được tạo.

Hệ thống rơi vào trạng thái dữ liệu không nhất quán.

### 1.5. Không có Logging

Không ghi log:

- Bắt đầu đặt hàng.
- Trừ kho.
- Thanh toán.
- Lưu đơn hàng.
- Lỗi phát sinh.

Điều này gây khó khăn cho việc giám sát và điều tra sự cố trong môi trường Production.

### 1.6. Không có đối tượng kết quả chuẩn

Phương thức:

```java
void placeOrder(Order order)
```

không trả về:

- Trạng thái xử lý.
- Mã đơn hàng.
- Thông điệp kết quả.

Điều này làm giảm khả năng mở rộng của hệ thống.

---

## 2. Thiết kế chuỗi Prompt Cải tiến đầu ra

### Vòng 1 - Robustness

#### Prompt

```text
Bạn là Senior Java Developer.

Hãy refactor đoạn code OrderPlacementService dưới đây theo hướng tăng độ an toàn dữ liệu.
public class OrderPlacementService {

    private InventoryRepository inventoryRepository;

    private PaymentGateway paymentGateway;

    private OrderRepository orderRepository;



    public void placeOrder(Order order) {

        // Trừ kho

        for (OrderItem item : order.getItems()) {

            Product product = inventoryRepository.findById(item.getProductId()).orElse(null);

            product.setStock(product.getStock() - item.getQuantity());

            inventoryRepository.save(product);

        }

        // Thanh toán qua Gateway

        paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());

        // Lưu đơn hàng

        orderRepository.save(order);

    }

}

Yêu cầu:

1. Kiểm tra order không được null.
2. Kiểm tra danh sách sản phẩm không được rỗng.
3. Kiểm tra sản phẩm tồn tại trong kho.
4. Kiểm tra số lượng mua không vượt quá số lượng tồn kho.
5. Nếu hết hàng hoặc không đủ hàng thì ném OutOfStockException.
6. Bắt lỗi phát sinh từ Payment Gateway.
7. Nếu thanh toán thất bại thì ném PaymentFailedException.
8. Sử dụng Custom Exception rõ ràng.
9. Giải thích ngắn gọn các thay đổi trước khi viết code.

Sau đó sinh mã nguồn Java hoàn chỉnh.
```

#### AI Response

```text
Chào bạn, với tư cách là một Senior Java Developer, tôi sẽ phân tích các điểm yếu trong đoạn code ban đầu và giải thích những thay đổi cần thiết để tăng cường độ an toàn dữ liệu, khả năng xử lý lỗi và tính bền vững của hệ thống.

Giải thích các thay đổi (Refactoring Explaination)
Kiểm tra tính hợp lệ của đầu vào (Fail-fast):
Bổ sung kiểm tra order != null và order.getItems() không rỗng ở ngay đầu hàm. Việc kiểm tra sớm (fail-fast) giúp tránh các lỗi NullPointerException (NPE) không đáng có ở các bước xử lý sâu hơn.
Xử lý an toàn với dữ liệu Kho (Inventory):
Đoạn code cũ gán product = ...orElse(null) sau đó lập tức gọi product.getStock(). Điều này cực kỳ nguy hiểm và sẽ ném ra NPE nếu sản phẩm không tồn tại.
Cách khắc phục: Sử dụng orElseThrow() để ném ngay OutOfStockException nếu không tìm thấy ID sản phẩm.
Thêm điều kiện kiểm tra số lượng mua so với tồn kho thực tế, nếu vượt quá sẽ ném OutOfStockException.
Quản lý rủi ro Thanh toán (Payment Gateway Handling):
Các hệ thống bên ngoài (như cổng thanh toán) luôn có rủi ro timeout hoặc bị lỗi. Bọc lệnh paymentGateway.charge() trong khối try-catch.
Nếu có exception xảy ra, ta bọc nó lại và ném ra Custom Exception của riêng domain chúng ta là PaymentFailedException. Việc này giúp che giấu chi tiết thư viện (encapsulation) và dễ dàng cho lớp gọi (controller) xử lý lỗi một cách nhất quán.
Đảm bảo tính nhất quán dữ liệu (Transaction Management):
(Best Practice) Mặc dù đề bài không yêu cầu cứng, nhưng với nghiệp vụ Đặt hàng (Trừ kho -> Thanh toán -> Lưu db), nếu Thanh toán thất bại mà ta đã Trừ kho thành công thì sẽ gây sai lệch dữ liệu. Do đó, tôi bổ sung thêm Annotation @Transactional (của Spring) để hệ thống tự động rollback lại số lượng kho nếu có bất kỳ Exception nào (như PaymentFailedException) văng ra.
Mã nguồn hoàn chỉnh (Java Code)
Dưới đây là các Custom Exception và Service đã được refactor lại:

java
// 1. Custom Exceptions
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
// 2. Order Placement Service
import org.springframework.transaction.annotation.Transactional;
public class OrderPlacementService {
    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;
    // Khuyến nghị: Sử dụng Constructor Injection thay vì Field Injection
    public OrderPlacementService(InventoryRepository inventoryRepository,
                                 PaymentGateway paymentGateway,
                                 OrderRepository orderRepository) {
        this.inventoryRepository = inventoryRepository;
        this.paymentGateway = paymentGateway;
        this.orderRepository = orderRepository;
    }
    @Transactional // Đảm bảo rollback trừ kho nếu có Exception văng ra ở bước thanh toán hoặc lưu DB
    public void placeOrder(Order order) {

        // 1 & 2: Kiểm tra order không null và có ít nhất 1 sản phẩm
        if (order == null) {
            throw new IllegalArgumentException("Order cannot be null.");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order must contain at least one item.");
        }
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            // 3: Kiểm tra sản phẩm tồn tại
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> new OutOfStockException("Product not found with ID: " + item.getProductId()));
            // 4 & 5: Kiểm tra số lượng tồn kho có đủ đáp ứng
            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Insufficient stock for product ID: " + item.getProductId() +
                                              ". Available: " + product.getStock() +
                                              ", Requested: " + item.getQuantity());
            }
            // Cập nhật lại số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        // 6 & 7: Thanh toán qua Gateway và bắt lỗi
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            // Bắt mọi lỗi xảy ra từ Payment Gateway và ném ra Exception chuyên biệt
            throw new PaymentFailedException("Payment processing failed for order total: " + order.getTotalAmount(), ex);
        }
        // Lưu đơn hàng
        orderRepository.save(order);
    }
}
```

---

### Vòng 2 - Maintainability & Clean Code

#### Prompt

```text
Tiếp tục cải tiến đoạn code dưới đây:
// 1. Custom Exceptions
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

// 2. Order Placement Service
import org.springframework.transaction.annotation.Transactional;

public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    // Khuyến nghị: Sử dụng Constructor Injection thay vì Field Injection
    public OrderPlacementService(InventoryRepository inventoryRepository,
                                 PaymentGateway paymentGateway,
                                 OrderRepository orderRepository) {
        this.inventoryRepository = inventoryRepository;
        this.paymentGateway = paymentGateway;
        this.orderRepository = orderRepository;
    }

    @Transactional // Đảm bảo rollback trừ kho nếu có Exception văng ra ở bước thanh toán hoặc lưu DB
    public void placeOrder(Order order) {

        // 1 & 2: Kiểm tra order không null và có ít nhất 1 sản phẩm
        if (order == null) {
            throw new IllegalArgumentException("Order cannot be null.");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            throw new IllegalArgumentException("Order must contain at least one item.");
        }

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            // 3: Kiểm tra sản phẩm tồn tại
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> new OutOfStockException("Product not found with ID: " + item.getProductId()));

            // 4 & 5: Kiểm tra số lượng tồn kho có đủ đáp ứng
            if (product.getStock() < item.getQuantity()) {
                throw new OutOfStockException("Insufficient stock for product ID: " + item.getProductId() +
                                              ". Available: " + product.getStock() +
                                              ", Requested: " + item.getQuantity());
            }

            // Cập nhật lại số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }

        // 6 & 7: Thanh toán qua Gateway và bắt lỗi
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            // Bắt mọi lỗi xảy ra từ Payment Gateway và ném ra Exception chuyên biệt
            throw new PaymentFailedException("Payment processing failed for order total: " + order.getTotalAmount(), ex);
        }

        // Lưu đơn hàng
        orderRepository.save(order);
    }
}

Yêu cầu:

1. Thêm @Transactional.
2. Đảm bảo rollback khi thanh toán lỗi.
3. Sử dụng Lombok.
4. Sử dụng @Slf4j.
5. Ghi log INFO và ERROR.
6. Giải thích cách hoạt động của Transaction.

Sau đó sinh lại mã nguồn hoàn chỉnh.
```

#### AI Response

```text
Dưới đây là các cải tiến tiếp theo cho đoạn code sử dụng Lombok, SLF4J, bổ sung Logging chi tiết và giải thích cơ chế hoạt động của Transaction.

1. Giải thích cách hoạt động của Transaction trong Spring
Annotation @Transactional của Spring sử dụng cơ chế AOP (Aspect-Oriented Programming). Khi bạn gọi hàm placeOrder, Spring sẽ không gọi trực tiếp vào class của bạn mà gọi qua một Proxy:

Bắt đầu Transaction (Begin): Proxy mở một kết nối (connection) database và thiết lập autocommit = false.
Thực thi nghiệp vụ: Code của bạn bắt đầu chạy (Trừ kho -> Lưu DB). Các lệnh save lúc này chỉ nằm trong bộ đệm của session/transaction hiện tại, chưa thực sự commit (chưa được lưu vĩnh viễn) xuống Database vật lý.
Commit / Rollback:
Nếu toàn bộ hàm chạy thành công và kết thúc, Proxy sẽ gọi connection.commit(). Dữ liệu (số lượng kho mới) chính thức được lưu.
Nếu trong quá trình chạy hàm có bất kỳ RuntimeException hoặc Error nào bị ném ra (ví dụ: PaymentFailedException), Proxy sẽ bắt được lỗi này và gọi connection.rollback(). Toàn bộ các thay đổi trước đó (ví dụ như bước gọi inventoryRepository.save(product)) sẽ bị huỷ bỏ, đưa Database về trạng thái y hệt như trước khi hàm placeOrder được gọi.
Nhờ cơ chế này, chúng ta đảm bảo được tính ACID (đặc biệt là tính Atomicity - Nguyên tử): Hoặc là tất cả đều thành công (trừ kho và thanh toán đều xong), hoặc là không có gì thay đổi cả (tránh tình trạng trừ kho xong nhưng khách thanh toán lỗi, dẫn đến thất thoát hàng hóa ảo).

2. Mã nguồn hoàn chỉnh đã được nâng cấp
java
// 1. Custom Exceptions
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}
public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}
// 2. Order Placement Service
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
@Slf4j
@Service
@RequiredArgsConstructor // Lombok tự động tạo Constructor cho các biến final (Thay thế Constructor thủ công)
public class OrderPlacementService {
    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;
    /**
     * rollbackFor = Exception.class đảm bảo rằng cả Checked và Unchecked Exception
     * đều sẽ trigger quá trình rollback dữ liệu.
     */
    @Transactional(rollbackFor = Exception.class)
    public void placeOrder(Order order) {

        // 1 & 2: Kiểm tra input
        if (order == null) {
            log.error("Failed to place order: Order object is null.");
            throw new IllegalArgumentException("Order cannot be null.");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Failed to place order: Order items are empty.");
            throw new IllegalArgumentException("Order must contain at least one item.");
        }
        log.info("Processing order placement for Customer ID: {}", order.getCustomerId());
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            // 3: Kiểm tra sản phẩm tồn tại
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> {
                    log.error("Inventory check failed: Product not found with ID {}", item.getProductId());
                    return new OutOfStockException("Product not found with ID: " + item.getProductId());
                });
            // 4 & 5: Kiểm tra số lượng tồn kho
            if (product.getStock() < item.getQuantity()) {
                log.error("Inventory check failed: Insufficient stock for Product ID {}. Available: {}, Requested: {}",
                          item.getProductId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Insufficient stock for product ID: " + item.getProductId() +
                                              ". Available: " + product.getStock() +
                                              ", Requested: " + item.getQuantity());
            }
            // Cập nhật lại số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);

            log.info("Successfully deducted {} units for Product ID {}", item.getQuantity(), item.getProductId());
        }
        // 6 & 7: Thanh toán qua Gateway và bắt lỗi
        try {
            log.info("Initiating payment of amount {} for Customer ID: {}", order.getTotalAmount(), order.getCustomerId());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Payment successful for Customer ID: {}", order.getCustomerId());
        } catch (Exception ex) {
            // Khi ném ra Exception này, Spring AOP sẽ tự động rollback bước "trừ kho" ở trên.
            log.error("Payment processing failed for Customer ID {}: {}", order.getCustomerId(), ex.getMessage());
            throw new PaymentFailedException("Payment processing failed for order total: " + order.getTotalAmount(), ex);
        }
        // Lưu đơn hàng
        orderRepository.save(order);
        log.info("Order successfully placed and saved. Order ID: {}", order.getId());
    }
}
Tổng kết các thay đổi:
Lombok @RequiredArgsConstructor: Giúp code gọn gàng hơn, tự động inject (tiêm) các dependencies final mà không cần viết boilerplate constructor.
Lombok @Slf4j: Tự động tạo đối tượng log để ghi nhận các sự kiện hệ thống.
Ghi log chuyên nghiệp:
Dùng log.info để trace dòng chảy chuẩn của ứng dụng (bắt đầu đặt hàng, trừ kho thành công, gọi payment, lưu thành công).
Dùng log.error trước khi ném ra Exception để lại dấu vết trong log file, hỗ trợ fix bug/tracing trên môi trường production.
Bảo mật Transaction: Bổ sung tham số rollbackFor = Exception.class cho annotation @Transactional nhằm đảm bảo hệ thống sẽ rollback đối với tất cả các loại lỗi (cả Checked Exception lẫn Unchecked Exception), tăng độ cứng cáp cho module thanh toán.
```

---

### Vòng 3 - Context-specific Tuning

#### Prompt

```text
Tiếp tục cải tiến đoạn code hiện tại:

// 1. Custom Exceptions
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) {
        super(message);
    }
}

public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) {
        super(message, cause);
    }
}

// 2. Order Placement Service
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Slf4j
@Service
@RequiredArgsConstructor // Lombok tự động tạo Constructor cho các biến final (Thay thế Constructor thủ công)
public class OrderPlacementService {

    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;

    /**
     * rollbackFor = Exception.class đảm bảo rằng cả Checked và Unchecked Exception
     * đều sẽ trigger quá trình rollback dữ liệu.
     */
    @Transactional(rollbackFor = Exception.class)
    public void placeOrder(Order order) {

        // 1 & 2: Kiểm tra input
        if (order == null) {
            log.error("Failed to place order: Order object is null.");
            throw new IllegalArgumentException("Order cannot be null.");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Failed to place order: Order items are empty.");
            throw new IllegalArgumentException("Order must contain at least one item.");
        }

        log.info("Processing order placement for Customer ID: {}", order.getCustomerId());

        // Trừ kho
        for (OrderItem item : order.getItems()) {
            // 3: Kiểm tra sản phẩm tồn tại
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> {
                    log.error("Inventory check failed: Product not found with ID {}", item.getProductId());
                    return new OutOfStockException("Product not found with ID: " + item.getProductId());
                });

            // 4 & 5: Kiểm tra số lượng tồn kho
            if (product.getStock() < item.getQuantity()) {
                log.error("Inventory check failed: Insufficient stock for Product ID {}. Available: {}, Requested: {}",
                          item.getProductId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Insufficient stock for product ID: " + item.getProductId() +
                                              ". Available: " + product.getStock() +
                                              ", Requested: " + item.getQuantity());
            }

            // Cập nhật lại số lượng tồn kho
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);

            log.info("Successfully deducted {} units for Product ID {}", item.getQuantity(), item.getProductId());
        }

        // 6 & 7: Thanh toán qua Gateway và bắt lỗi
        try {
            log.info("Initiating payment of amount {} for Customer ID: {}", order.getTotalAmount(), order.getCustomerId());
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
            log.info("Payment successful for Customer ID: {}", order.getCustomerId());
        } catch (Exception ex) {
            // Khi ném ra Exception này, Spring AOP sẽ tự động rollback bước "trừ kho" ở trên.
            log.error("Payment processing failed for Customer ID {}: {}", order.getCustomerId(), ex.getMessage());
            throw new PaymentFailedException("Payment processing failed for order total: " + order.getTotalAmount(), ex);
        }

        // Lưu đơn hàng
        orderRepository.save(order);
        log.info("Order successfully placed and saved. Order ID: {}", order.getId());
    }
}


Yêu cầu:

1. Trả về OrderPlacementResult.
2. Viết JUnit 5.
3. Sử dụng Mockito.
4. Test case thanh toán thất bại.
5. Kiểm tra exception được ném ra.
6. Kiểm tra orderRepository.save() không được gọi.

Sau đó sinh mã nguồn hoàn chỉnh.
```

#### AI Response

```text
Để đáp ứng yêu cầu của bạn, chúng ta sẽ thực hiện 2 việc chính:

Sửa lại Service để trả về object OrderPlacementResult thay vì void nhằm cung cấp thông tin hữu ích sau khi đặt hàng thành công (ví dụ: mã giao dịch, trạng thái đơn...).
Viết class Unit Test bằng JUnit 5 và Mockito để mô phỏng kịch bản thanh toán thất bại, đảm bảo Exception được ném ra chuẩn xác và hàm lưu dữ liệu (orderRepository.save()) tuyệt đối không được gọi.
Dưới đây là mã nguồn hoàn chỉnh:

1. Cập nhật Code Chính (Main Code)
java
// 1. Thêm record/class OrderPlacementResult
import lombok.Builder;
import lombok.Data;
@Data
@Builder
public class OrderPlacementResult {
    private String orderId;
    private String status;
    private String message;
}
// 2. Custom Exceptions (Không đổi)
public class OutOfStockException extends RuntimeException {
    public OutOfStockException(String message) { super(message); }
}
public class PaymentFailedException extends RuntimeException {
    public PaymentFailedException(String message, Throwable cause) { super(message, cause); }
}
// 3. Cập nhật Order Placement Service
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;
@Slf4j
@Service
@RequiredArgsConstructor
public class OrderPlacementService {
    private final InventoryRepository inventoryRepository;
    private final PaymentGateway paymentGateway;
    private final OrderRepository orderRepository;
    @Transactional(rollbackFor = Exception.class)
    public OrderPlacementResult placeOrder(Order order) { // Đổi kiểu trả về

        if (order == null) {
            log.error("Failed to place order: Order object is null.");
            throw new IllegalArgumentException("Order cannot be null.");
        }
        if (order.getItems() == null || order.getItems().isEmpty()) {
            log.error("Failed to place order: Order items are empty.");
            throw new IllegalArgumentException("Order must contain at least one item.");
        }
        log.info("Processing order placement for Customer ID: {}", order.getCustomerId());
        // Trừ kho
        for (OrderItem item : order.getItems()) {
            Product product = inventoryRepository.findById(item.getProductId())
                .orElseThrow(() -> {
                    log.error("Inventory check failed: Product not found with ID {}", item.getProductId());
                    return new OutOfStockException("Product not found with ID: " + item.getProductId());
                });
            if (product.getStock() < item.getQuantity()) {
                log.error("Inventory check failed: Insufficient stock for Product ID {}. Available: {}, Requested: {}",
                          item.getProductId(), product.getStock(), item.getQuantity());
                throw new OutOfStockException("Insufficient stock for product ID: " + item.getProductId());
            }
            product.setStock(product.getStock() - item.getQuantity());
            inventoryRepository.save(product);
        }
        // Thanh toán qua Gateway
        try {
            paymentGateway.charge(order.getCustomerId(), order.getTotalAmount());
        } catch (Exception ex) {
            log.error("Payment processing failed for Customer ID {}: {}", order.getCustomerId(), ex.getMessage());
            throw new PaymentFailedException("Payment processing failed for order total: " + order.getTotalAmount(), ex);
        }
        // Lưu đơn hàng
        orderRepository.save(order);
        log.info("Order successfully placed and saved. Order ID: {}", order.getId());
        // Trả về kết quả
        return OrderPlacementResult.builder()
                .orderId(order.getId())
                .status("SUCCESS")
                .message("Order placed successfully")
                .build();
    }
}
2. Viết Unit Test bằng JUnit 5 & Mockito
Dưới đây là Unit Test tập trung vào kịch bản Thanh toán thất bại. Code sử dụng MockitoExtension của JUnit 5.

java
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;
import java.math.BigDecimal;
import java.util.List;
import java.util.Optional;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.junit.jupiter.api.Assertions.assertTrue;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;
@ExtendWith(MockitoExtension.class)
class OrderPlacementServiceTest {
    @Mock
    private InventoryRepository inventoryRepository;
    @Mock
    private PaymentGateway paymentGateway;
    @Mock
    private OrderRepository orderRepository;
    @InjectMocks
    private OrderPlacementService orderPlacementService;
    @Test
    void placeOrder_ShouldThrowPaymentFailedException_WhenPaymentFails() {
        // --- 1. SETUP (Chuẩn bị dữ liệu mock) ---
        String productId = "PROD-01";
        String customerId = "CUST-01";
        BigDecimal totalAmount = new BigDecimal("100.00");
        // Tạo OrderItem và Order
        OrderItem item = new OrderItem();
        item.setProductId(productId);
        item.setQuantity(2);
        Order order = new Order();
        order.setId("ORDER-123");
        order.setCustomerId(customerId);
        order.setTotalAmount(totalAmount);
        order.setItems(List.of(item));
        // Mock InventoryRepository trả về sản phẩm hợp lệ, đủ tồn kho
        Product product = new Product();
        product.setId(productId);
        product.setStock(10); // Tồn kho đủ lớn
        when(inventoryRepository.findById(productId)).thenReturn(Optional.of(product));
        // Mock PaymentGateway ném ra Exception (giả lập thanh toán lỗi)
        doThrow(new RuntimeException("Gateway Timeout"))
                .when(paymentGateway).charge(customerId, totalAmount);
        // --- 2. EXECUTE & ASSERT EXPECTED EXCEPTION ---
        // Gọi hàm placeOrder và hứng Exception ném ra
        PaymentFailedException exception = assertThrows(PaymentFailedException.class, () -> {
            orderPlacementService.placeOrder(order);
        });
        // Kiểm tra thông báo của Exception
        assertTrue(exception.getMessage().contains("Payment processing failed"));
        // --- 3. VERIFY (Kiểm chứng hành vi) ---
        // Xác nhận inventoryRepository.save() đã được gọi để trừ kho (trước khi lỗi thanh toán xảy ra)
        verify(inventoryRepository, times(1)).save(product);
        // QUAN TRỌNG: Xác nhận orderRepository.save() KHÔNG BAO GIỜ được gọi do exception làm gián đoạn hàm
        verify(orderRepository, never()).save(any(Order.class));
    }
}
Giải thích test case:
Setup: Ta giả lập (mock) rằng kho (InventoryRepository) luôn báo là còn hàng, để đoạn code trừ kho có thể chạy trót lọt qua bước tiếp theo. Ta dùng doThrow ép PaymentGateway phải văng ra lỗi Timeout khi được gọi đến.
Execute & Assert: Sử dụng assertThrows của JUnit 5. Lệnh này kiểm tra nếu bên trong thân nó văng ra đúng loại PaymentFailedException thì test sẽ Pass, ngược lại thì test Fail.
Verify hành vi:
verify(...times(1)).save(product): Check xem bước trừ kho đã thực thi được chưa.
verify(..., never()).save(...): Chốt chặn cuối cùng, bắt buộc phương thức lưu Database không được phép thực thi. Đây là minh chứng rõ nhất cho việc hệ thống đã stop ngay lập tức tại bước thanh toán.
```

---

## 3. Minh chứng chạy thực tế

### User Prompt - Vòng 1

```text
TODO: DÁN PROMPT VÒNG 1
```

### AI Response - Vòng 1

```text
TODO: DÁN PHẢN HỒI AI VÒNG 1
```

---

### User Prompt - Vòng 2

```text
TODO: DÁN PROMPT VÒNG 2
```

### AI Response - Vòng 2

```text
TODO: DÁN PHẢN HỒI AI VÒNG 2
```

---

### User Prompt - Vòng 3

```text
TODO: DÁN PROMPT VÒNG 3
```

### AI Response - Vòng 3

```text
TODO: DÁN PHẢN HỒI AI VÒNG 3
```

---

## 4. Kết luận

Thông qua kỹ thuật Refinement Process, đoạn mã ban đầu đã được cải tiến theo từng vòng:

- Vòng 1 tập trung tăng độ an toàn dữ liệu và khả năng xử lý ngoại lệ.
- Vòng 2 bổ sung Transaction, Logging và các nguyên tắc Clean Code để đáp ứng yêu cầu Production.
- Vòng 3 hoàn thiện API bằng cách trả về đối tượng kết quả chuẩn, đồng thời bổ sung JUnit Test và Mockito để đảm bảo khả năng kiểm thử tự động.

Quy trình cải tiến nhiều vòng giúp AI từng bước nâng cấp chất lượng mã nguồn thay vì sinh ra một phiên bản duy nhất ngay từ đầu. Đây là phương pháp đặc biệt phù hợp với các hệ thống thương mại điện tử, tài chính và ngân hàng, nơi yêu cầu cao về tính chính xác, khả năng bảo trì và độ an toàn dữ liệu.
