
# HỆ THỐNG PUSH NOTIFICATION 
Dưới đây là **luồng hoạt động cuối cùng đã được chốt lại**, tích hợp đầy đủ các thành phần (bao gồm cả Strapi) và áp dụng **phương pháp Hybrid (kết hợp)** để đảm bảo độ tin cậy và trải nghiệm người dùng tốt nhất.

### Luồng Hoạt Động Cuối Cùng

Chúng ta vẫn có 2 luồng chính, nhưng luồng gửi voucher sẽ được tối ưu hóa để xử lý mọi tình huống.

#### Luồng 1: Chuẩn bị & Báo cáo Trạng thái (Không đổi)

Luồng này giữ nguyên vì nó đã rất tối ưu. Mục tiêu là để Backend luôn biết trạng thái online/offline của người dùng một cách real-time.

1.  **Đăng ký thiết bị**: Mini App khởi động, lấy `device_token` và gọi API `POST /api/devices` để Backend lưu cặp `(user_id, device_token)` vào **PostgreSQL**. (Thực hiện theo logic "upsert" - cập nhật nếu đã có).
2.  **Xác thực**: Mini App gọi API `POST /api/auth` để lấy JWT ngắn hạn.
3.  **Kết nối MQTT**: Mini App dùng `user_id` và `JWT` để kết nối vào **EMQX Broker**.
4.  **Báo cáo trạng thái**:
    *   EMQX xác thực JWT thành công.
    *   Ngay lập tức, EMQX gọi Webhook `client.connected` đến **Voucher Handler Service**.
    *   Voucher Handler cập nhật trạng thái vào Redis: `SET presence:{user_id} "online"`.
    *   (Khi người dùng ngắt kết nối, webhook `client.disconnected` sẽ được gọi để cập nhật trạng thái "offline").

---

#### Luồng 2: Gửi Voucher từ Strapi (Luồng Tối Ưu Hóa)

Đây là luồng chính đã được cải tiến để loại bỏ "race condition" và đảm bảo voucher được giao trong mọi trường hợp.

1.  **Kích hoạt từ CMS**: Admin vào **Strapi**, chọn chiến dịch/voucher, chọn danh sách người dùng và nhấn nút "Gửi".
2.  **Gọi Backend**: Một custom controller/plugin trong Strapi sẽ được kích hoạt. Nó thu thập thông tin (`voucher_details`, `user_ids`) và gọi một API chuyên dụng trên Backend, ví dụ: `POST /api/vouchers/distribute`.
3.  **Xử lý phân phối (Voucher Handler Service)**: Backend nhận yêu cầu và lặp qua từng `user_id` trong danh sách.
4.  **Kiểm tra trạng thái**: Với mỗi `user_id`, Backend truy vấn nhanh vào **Redis** (`GET presence:{user_id}`).
5.  **Rẽ nhánh & Phân phối (Logic Hybrid):**

    *   **Trường hợp A: Người dùng ONLINE**
        *   **Hành động**: Backend publish trực tiếp payload voucher đầy đủ vào topic MQTT của người dùng (`users/{user_id}/vouchers`) với **QoS=1** (đảm bảo tin nhắn đến ít nhất một lần).
        *   **Kết quả**: EMQX đẩy tin nhắn ngay lập tức đến Mini App đang mở. Người dùng nhận được voucher real-time.

    *   **Trường hợp B: Người dùng OFFLINE**
        *   **Hành động 1 (MQTT Retain)**: Backend vẫn publish payload voucher đầy đủ vào topic MQTT (`users/{user_id}/vouchers`) nhưng với 2 cờ quan trọng: **QoS=1** và **`retain=true`**.
            *   *Ý nghĩa*: EMQX sẽ lưu lại tin nhắn này. Bất cứ khi nào người dùng này kết nối lại trong tương lai, họ sẽ **ngay lập tức** nhận được tin nhắn này.
        *   **Hành động 2 (Push Notification)**:
            *   Backend gọi **Push Gateway Service**.
            *   Push Gateway truy vấn `device_token` từ **PostgreSQL**.
            *   Push Gateway tạo payload thông báo ngắn gọn (vd: "Bạn có voucher mới từ Viettel Money!") và gọi **API Push của Viettel Money**.
            *   Người dùng nhận được push notification trên thiết bị.

### Sequence Diagram Chi Tiết

Dưới đây là 2 sequence diagram mô tả chi tiết 2 luồng hoạt động trên.

#### Diagram 1: Luồng Chuẩn bị & Báo cáo Trạng thái

```mermaid
sequenceDiagram
    participant Client as Mini App Client
    participant Backend as Backend Services
    participant Postgres as PostgreSQL
    participant EMQX as EMQX Broker
    participant Redis as Redis

    Client->>Backend: 1. POST /api/devices (user_id, device_token)
    Backend->>Postgres: 2. UPSERT vào bảng Devices
    Postgres-->>Backend: OK
    Backend-->>Client: Device Registered

    Client->>Backend: 3. POST /api/auth
    Backend-->>Client: 4. Trả về JWT ngắn hạn

    Client->>EMQX: 5. CONNECT (username=user_id, password=JWT)
    note right of EMQX: EMQX xác thực JWT & phân quyền ACL
    EMQX-->>Client: CONNACK (Kết nối thành công)

    EMQX->>Backend: 6. Webhook: client.connected (user_id)
    Backend->>Redis: 7. SET presence:{user_id} "online"
    Redis-->>Backend: OK

```

#### Diagram 2: Luồng Gửi Voucher từ Strapi (Hybrid Approach)

```mermaid
sequenceDiagram
    participant Admin
    participant Strapi as Strapi CMS
    participant Backend as Voucher Handler
    participant Redis
    participant EMQX as EMQX Broker
    participant Client as Mini App Client
    participant PushGW as Push Gateway
    participant Postgres as PostgreSQL
    participant PushAPI as Viettel Money Push API

    Admin->>Strapi: 1. Nhấn nút "Gửi Voucher"
    Strapi->>Backend: 2. POST /api/vouchers/distribute (voucher_details, user_ids)

    loop Cho mỗi user_id trong danh sách
        Backend->>Redis: 3. GET presence:{user_id}
        Redis-->>Backend: Trả về trạng thái (online/offline)

        alt User is ONLINE
            Backend->>EMQX: 4a. PUBLISH (topic: users/{user_id}/vouchers, payload, QoS=1)
            EMQX->>Client: 5a. Đẩy tin nhắn MQTT
            Client-->>Client: Hiển thị voucher real-time
        else User is OFFLINE
            Backend->>EMQX: 4b. PUBLISH (topic: users/{user_id}/vouchers, payload, QoS=1, retain=true)
            note right of EMQX: Tin nhắn được lưu lại trên topic

            Backend->>PushGW: 5b. Gửi yêu cầu Push (user_id, message)
            PushGW->>Postgres: 6b. Lấy device_token của user_id
            Postgres-->>PushGW: device_token
            PushGW->>PushAPI: 7b. Gọi API gửi Push (device_token, payload ngắn)
            PushAPI-->>PushGW: OK
        end
    end

    par
        note over Client, PushAPI: Sau đó, người dùng offline...
        PushAPI->>Client: 8. Nhận được Push Notification
        Client->>Client: 9. Người dùng bấm vào thông báo, mở Mini App
    and
        Client->>EMQX: 10. Kết nối lại vào EMQX
        EMQX->>Client: 11. **TỰ ĐỘNG** gửi lại tin nhắn voucher đã được `retain`
        Client-->>Client: 12. Hiển thị voucher ngay lập tức
    end


```

### Tổng kết chốt lại:

Luồng hoạt động này là **phương án toàn diện nhất**:

1.  **Tối ưu cho người Online**: Nhận voucher ngay lập tức, trải nghiệm mượt mà.
2.  **Đảm bảo cho người Offline**: Nhận được thông báo qua Push và khi mở app, voucher đã có sẵn ngay lập tức nhờ cờ `retain`, không cần phải chờ app gọi API để tải về.
3.  **Chống lỗi**: Loại bỏ hoàn toàn trường hợp "race condition" khi trạng thái người dùng thay đổi trong tích tắc.
4.  **Rõ ràng**: Vai trò của từng thành phần (Strapi, Backend, EMQX, Redis, Push Gateway) được phân định rõ ràng, giúp dễ dàng triển khai và bảo trì.