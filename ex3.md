# BÀI 3 – CHỐT ĐƠN FLASH SALE (Concurrency & Isolation Level)

# 1. Mục tiêu

## Kiến thức

* Hiểu Concurrency trong Hibernate
* Hiểu vấn đề Over-selling
* Hiểu Optimistic Locking
* Hiểu Isolation Level

## Kỹ năng

* Xử lý tranh chấp dữ liệu
* Chống bán lố sản phẩm
* Bắt lỗi Concurrent Transaction
* Sử dụng `@Version`

---

# 2. Bối cảnh nghiệp vụ

Rikkei Store tổ chức:

```text id="fs3_1"
Flash Sale iPhone 15
```

Số lượng tồn kho:

```text id="fs3_2"
5 sản phẩm
```

---

# 3. Nghiệp vụ hệ thống

Khi khách hàng nhấn:

```text id="fs3_3"
Mua ngay
```

hệ thống phải:

1. Kiểm tra tồn kho
2. Nếu còn:

   * tạo đơn hàng
   * trừ kho
3. Nếu hết:

   * báo:

```text id="fs3_4"
Hết hàng
```

---

# 4. Vấn đề Concurrency

## ❌ Điều gì xảy ra?

Hai người dùng cùng lúc đọc:

```text id="fs3_5"
stock = 1
```

---

## Hai Transaction cùng xử lý

| Thread A      | Thread B      |
| ------------- | ------------- |
| đọc stock = 1 | đọc stock = 1 |
| trừ còn 0     | trừ còn 0     |
| commit        | commit        |

---

# 5. Kết quả thảm họa

## ❌ Bán lố (Over-selling)

| Tồn kho thực | Đơn thành công |
| ------------ | -------------- |
| 1            | 2              |

---

# 6. Input / Output

## ✅ Input

| Dữ liệu    | Ý nghĩa   |
| ---------- | --------- |
| productId  | sản phẩm  |
| customerId | khách mua |

---

## ✅ Output

| Trường hợp | Kết quả              |
| ---------- | -------------------- |
| còn hàng   | tạo order thành công |
| hết hàng   | báo hết hàng         |
| tranh chấp | báo hệ thống bận     |

---

# 7. Giải pháp đề xuất

## ✅ Optimistic Locking với @Version

Sử dụng:

```java id="fs3_6"
@Version
```

để kiểm tra:

```text id="fs3_7"
dữ liệu có bị transaction khác sửa trước đó không
```

---

# 8. Tại sao chọn Optimistic Lock?

## Ưu điểm

| Ưu điểm                | Giải thích              |
| ---------------------- | ----------------------- |
| Không khóa DB liên tục | Hiệu năng cao           |
| Phù hợp Flash Sale     | Nhiều request đồng thời |
| Hibernate hỗ trợ tốt   | Dễ triển khai           |

---

# 9. Cơ chế hoạt động

Ví dụ:

```text id="fs3_8"
stock = 5
version = 1
```

---

## Transaction A update thành công

```text id="fs3_9"
version: 1 → 2
```

---

## Transaction B vẫn giữ version = 1

→ Hibernate phát hiện:

```text id="fs3_10"
version mismatch
```

→ ném:

```text id="fs3_11"
OptimisticLockException
```

---

# 10. Flow xử lý

```text id="fs3_12"
BEGIN TRANSACTION
        ↓
Load Product
        ↓
Kiểm tra stock
        ↓
Trừ stock
        ↓
Tạo Order
        ↓
COMMIT
        ↓
Nếu conflict → rollback
```

---

# 11. Entity Product

## 📄 Product.java

```java id="fs3_13"
package com.rikkeistore.entity;

import jakarta.persistence.*;

@Entity
@Table(name = "products")
public class Product {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private Integer stock;

    @Version
    private Long version;

    public Product() {
    }

    public Long getId() {
        return id;
    }

    public String getName() {
        return name;
    }

    public Integer getStock() {
        return stock;
    }

    public void setStock(Integer stock) {
        this.stock = stock;
    }

    public Long getVersion() {
        return version;
    }
}
```

---

# 12. Service xử lý Flash Sale

## 📄 FlashSaleService.java

```java id="fs3_14"
package com.rikkeistore.service;

import com.rikkeistore.entity.Order;
import com.rikkeistore.entity.Product;
import jakarta.persistence.OptimisticLockException;
import org.hibernate.Session;
import org.hibernate.Transaction;

public class FlashSaleService {

    public void buyNow(
            Long productId,
            Long customerId
    ) {

        Session session =
                HibernateUtils
                        .getSessionFactory()
                        .openSession();

        Transaction tx = null;

        try {

            tx = session.beginTransaction();

            // load product
            Product product =
                    session.get(Product.class, productId);

            // kiểm tra tồn kho
            if (product.getStock() <= 0) {

                throw new RuntimeException(
                        "Sản phẩm đã hết hàng!"
                );
            }

            // trừ kho
            product.setStock(
                    product.getStock() - 1
            );

            session.update(product);

            // tạo order
            Order order = new Order();

            order.setCustomerId(customerId);
            order.setProductId(productId);
            order.setStatus("SUCCESS");

            session.persist(order);

            tx.commit();

            System.out.println(
                    "Đặt hàng thành công!"
            );

        } catch (OptimisticLockException e) {

            if (tx != null) {
                tx.rollback();
            }

            System.out.println(
                    "Hệ thống đang bận, vui lòng thử lại sau!"
            );

        } catch (Exception e) {

            if (tx != null) {
                tx.rollback();
            }

            System.out.println(
                    "Lỗi: " + e.getMessage()
            );

        } finally {
            session.close();
        }
    }
}
```

---

# 13. Exception Handling

## ✅ OptimisticLockException

```java id="fs3_15"
catch (OptimisticLockException e)
```

→ xử lý tranh chấp dữ liệu.

---

## Thông báo thân thiện

```text id="fs3_16"
Hệ thống đang bận, vui lòng thử lại sau!
```

---

# 14. Kết quả đạt được

* Không còn bán lố
* Đồng bộ tồn kho chính xác
* Hệ thống an toàn khi nhiều user truy cập
* Có rollback khi tranh chấp

---

# 15. So sánh trước và sau

| Trước           | Sau                   |
| --------------- | --------------------- |
| Dễ over-selling | Chống bán lố          |
| Không lock      | Có Optimistic Lock    |
| Dữ liệu sai     | Dữ liệu đồng bộ       |
| Dễ crash        | Có Exception Handling |

---

# 16. Kết luận

* Concurrency là vấn đề cực kỳ quan trọng trong Flash Sale
* `@Version` giúp Hibernate kiểm soát tranh chấp dữ liệu
* Optimistic Lock phù hợp hệ thống nhiều người dùng
* Transaction + Locking giúp đảm bảo toàn vẹn dữ liệu

---
