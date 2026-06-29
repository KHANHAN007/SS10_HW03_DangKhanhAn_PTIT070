# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## 1. Prompt đưa vào Antigravity

```text
Bạn là System Analyst kiêm Java Code Reviewer cho dự án Guai-api.

Hệ thống đã index toàn bộ source code, trong đó có module Cart và file CartService.java.

Hãy phân tích luồng xử lý thêm sản phẩm vào giỏ hàng trong method:

addToCart(Long userId, Long productId, int quantity)

Code hiện tại:

@Service
public class CartService {

    @Autowired
    private CartRepository cartRepository;

    @Autowired
    private ProductRepository productRepository;

    public void addToCart(Long userId, Long productId, int quantity) {
        Product product = productRepository.findById(productId)
            .orElseThrow(() -> new ResourceNotFoundException("Product not found"));

        CartItem item = cartRepository.findByUserIdAndProductId(userId, productId);

        if (item != null) {
            item.setQuantity(item.getQuantity() + quantity);
        } else {
            item = new CartItem(userId, productId, quantity);
        }

        cartRepository.save(item);
    }
}

Yêu cầu thực hiện đồng thời 2 nhiệm vụ:

1. Đọc hiểu code và chỉ ra các lỗ hổng logic hiện tại trong method addToCart.
   Tập trung vào các rủi ro:
   - quantity bị âm.
   - quantity bằng 0.
   - quantity vượt quá số lượng tồn kho Inventory/stock của sản phẩm.
   - Khi sản phẩm đã có trong giỏ, tổng quantity sau khi cộng dồn có thể vượt tồn kho.
   - userId hoặc productId null.
   - Sản phẩm không tồn tại.
   - Sản phẩm ngừng bán hoặc không active nếu hệ thống có trường trạng thái sản phẩm.

2. Từ các lỗi logic trên, hãy cập nhật lại tài liệu SRS bằng danh sách Business Rules cho chức năng Add To Cart.

Định dạng đầu ra bắt buộc:

# Phân tích lỗ hổng logic

- Mô tả lỗi
- Nguyên nhân
- Rủi ro nghiệp vụ
- Gợi ý hướng vá

# Business Rules - Add To Cart

Viết theo bảng Markdown gồm các cột:

| Rule ID | Tên quy tắc | Mô tả nghiệp vụ | Điều kiện kiểm tra | Hành vi hệ thống khi vi phạm | Mức ưu tiên |

Ràng buộc:
- Không viết code Java.
- Không suy diễn quá xa ngoài module Cart/Product.
- Business Rules phải đủ rõ để Dev có thể triển khai bản vá.
- Các rule phải bao phủ đầy đủ quantity âm, quantity bằng 0, vượt tồn kho, cộng dồn vượt tồn kho, product không tồn tại và product inactive.
```

---

## 2. Business Rules do AI trả về

# Phân tích lỗ hổng logic

## Lỗ hổng 1: Không kiểm tra quantity âm

* **Mô tả lỗi:**
  Method `addToCart` nhận trực tiếp biến `quantity` nhưng không kiểm tra giá trị này có nhỏ hơn 0 hay không.

* **Nguyên nhân:**
  Code hiện tại chỉ lấy sản phẩm và cộng quantity vào giỏ hàng.

* **Rủi ro nghiệp vụ:**
  Người dùng có thể gửi `quantity = -5`, làm giảm số lượng sản phẩm trong giỏ hàng. Điều này có thể gây sai lệch dữ liệu đơn hàng hoặc tổng tiền thanh toán.

* **Gợi ý hướng vá:**
  Trước khi thêm vào giỏ hàng, hệ thống phải kiểm tra `quantity > 0`.

---

## Lỗ hổng 2: Không kiểm tra quantity bằng 0

* **Mô tả lỗi:**
  Hệ thống cho phép thêm sản phẩm với `quantity = 0`.

* **Nguyên nhân:**
  Chưa có validation đầu vào cho quantity.

* **Rủi ro nghiệp vụ:**
  Giỏ hàng có thể chứa item không có ý nghĩa, gây lỗi khi tính tổng tiền hoặc checkout.

* **Gợi ý hướng vá:**
  Nếu `quantity <= 0`, hệ thống phải từ chối request.

---

## Lỗ hổng 3: Không kiểm tra tồn kho sản phẩm

* **Mô tả lỗi:**
  Method có lấy `Product product`, nhưng không sử dụng product để kiểm tra tồn kho.

* **Nguyên nhân:**
  Code chỉ kiểm tra sản phẩm có tồn tại, chưa kiểm tra `product.stock` hoặc `product.inventory`.

* **Rủi ro nghiệp vụ:**
  Người dùng có thể thêm số lượng lớn hơn số lượng còn trong kho.

* **Gợi ý hướng vá:**
  So sánh `quantity` yêu cầu với số lượng tồn kho hiện tại.

---

## Lỗ hổng 4: Không kiểm tra tổng quantity sau khi cộng dồn

* **Mô tả lỗi:**
  Nếu sản phẩm đã có trong giỏ, hệ thống cộng thêm quantity mới vào quantity cũ nhưng không kiểm tra tổng số lượng sau cộng dồn.

* **Nguyên nhân:**

```java
item.setQuantity(item.getQuantity() + quantity);
```

* **Rủi ro nghiệp vụ:**
  Người dùng có thể thêm nhiều lần để vượt tồn kho dù mỗi lần thêm riêng lẻ không vượt tồn kho.

* **Gợi ý hướng vá:**
  Tính `newQuantity = item.getQuantity() + quantity`, sau đó kiểm tra `newQuantity <= product.stock`.

---

## Lỗ hổng 5: Chưa kiểm tra userId hoặc productId null

* **Mô tả lỗi:**
  Method không kiểm tra `userId` và `productId` trước khi gọi repository.

* **Nguyên nhân:**
  Thiếu validation đầu vào.

* **Rủi ro nghiệp vụ:**
  Có thể phát sinh lỗi runtime hoặc truy vấn không hợp lệ.

* **Gợi ý hướng vá:**
  Nếu `userId == null` hoặc `productId == null`, hệ thống phải từ chối request.

---

## Lỗ hổng 6: Chưa kiểm tra trạng thái sản phẩm

* **Mô tả lỗi:**
  Code chỉ kiểm tra sản phẩm có tồn tại, nhưng không kiểm tra sản phẩm có đang được bán hay không.

* **Nguyên nhân:**
  Thiếu điều kiện kiểm tra trạng thái sản phẩm.

* **Rủi ro nghiệp vụ:**
  Người dùng có thể thêm sản phẩm đã ngừng bán hoặc bị ẩn khỏi hệ thống.

* **Gợi ý hướng vá:**
  Nếu sản phẩm ở trạng thái inactive, discontinued hoặc out of sale, hệ thống không cho phép thêm vào giỏ.

---

# Business Rules - Add To Cart

| Rule ID    | Tên quy tắc                                        | Mô tả nghiệp vụ                                                                   | Điều kiện kiểm tra                               | Hành vi hệ thống khi vi phạm                                             | Mức ưu tiên |
| ---------- | -------------------------------------------------- | --------------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------ | ----------- |
| BR-CART-01 | Kiểm tra userId bắt buộc                           | Người dùng phải được xác định trước khi thêm sản phẩm vào giỏ hàng                | `userId == null`                                 | Từ chối request và trả lỗi `User id is required`                         | High        |
| BR-CART-02 | Kiểm tra productId bắt buộc                        | Sản phẩm cần thêm vào giỏ phải có mã định danh hợp lệ                             | `productId == null`                              | Từ chối request và trả lỗi `Product id is required`                      | High        |
| BR-CART-03 | Sản phẩm phải tồn tại                              | Chỉ cho phép thêm sản phẩm có tồn tại trong hệ thống                              | Không tìm thấy product theo `productId`          | Trả lỗi `Product not found`                                              | High        |
| BR-CART-04 | Sản phẩm phải đang hoạt động                       | Không cho phép thêm sản phẩm đã ngừng bán hoặc inactive                           | `product.status != ACTIVE`                       | Từ chối request và trả lỗi `Product is not available`                    | High        |
| BR-CART-05 | Quantity phải lớn hơn 0                            | Số lượng sản phẩm thêm vào giỏ phải là số dương                                   | `quantity <= 0`                                  | Từ chối request và trả lỗi `Quantity must be greater than 0`             | High        |
| BR-CART-06 | Quantity không được vượt tồn kho                   | Số lượng thêm mới không được vượt quá tồn kho hiện tại                            | `quantity > product.stock`                       | Từ chối request và trả lỗi `Quantity exceeds available stock`            | High        |
| BR-CART-07 | Tổng quantity sau cộng dồn không được vượt tồn kho | Nếu sản phẩm đã có trong giỏ, tổng quantity mới phải nhỏ hơn hoặc bằng tồn kho    | `currentCartQuantity + quantity > product.stock` | Từ chối request và trả lỗi `Total cart quantity exceeds available stock` | High        |
| BR-CART-08 | Cập nhật quantity khi item đã tồn tại              | Nếu sản phẩm đã có trong giỏ, hệ thống cộng dồn quantity hợp lệ vào item hiện tại | `CartItem != null` và tổng quantity hợp lệ       | Cập nhật quantity mới và lưu lại CartItem                                | Medium      |
| BR-CART-09 | Tạo CartItem mới khi chưa tồn tại                  | Nếu sản phẩm chưa có trong giỏ, hệ thống tạo CartItem mới với quantity hợp lệ     | `CartItem == null` và quantity hợp lệ            | Tạo mới CartItem và lưu vào giỏ hàng                                     | Medium      |
| BR-CART-10 | Không lưu dữ liệu giỏ hàng không hợp lệ            | Repository chỉ được gọi save sau khi tất cả validation nghiệp vụ đã đạt           | Bất kỳ rule High nào bị vi phạm                  | Không gọi `cartRepository.save(item)`                                    | High        |

## Kết luận

Method `addToCart` hiện tại chỉ kiểm tra sản phẩm có tồn tại, nhưng chưa kiểm soát quantity và tồn kho. Đây là lỗ hổng logic nghiêm trọng vì có thể làm sai dữ liệu giỏ hàng, sai tổng tiền thanh toán hoặc cho phép người dùng đặt vượt số lượng hàng trong kho.

Các Business Rules trên cần được bổ sung vào SRS để đội Dev có căn cứ triển khai bản vá và đội QA có cơ sở viết test case.
