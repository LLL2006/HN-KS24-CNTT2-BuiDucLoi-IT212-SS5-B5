Mô tả ngắn gọn ý đồ thiết kế quy trình 3 bước

Quy trình được chia thành 3 giai đoạn để tránh lỗi phổ biến là yêu cầu AI viết code ngay từ đầu.

Bước 1 — Multiple Options & Trade-offs: trước tiên yêu cầu AI phân tích nhiều thuật toán Rate Limiting để chọn giải pháp phù hợp thay vì mặc định một cách làm duy nhất.
Bước 2 — What-if Distributed Scenario: đưa thêm tình huống hệ thống chạy nhiều node để kiểm tra tính thực tế của thiết kế.
Bước 3 — CoT Code Generation: sau khi chốt kiến trúc mới yêu cầu AI sinh mã nguồn theo tư duy từng bước (Chain-of-Thought định hướng), kèm xử lý lỗi thực tế như Redis bị sập.
BƯỚC 1 — Prompt tư vấn thuật toán (Multiple Options + Trade-offs)

Bạn hãy đóng vai trò System Architect và Java Backend Engineer.

Bối cảnh:

Tôi đang xây dựng API Gateway cho ứng dụng tài chính "SafePay".

Yêu cầu nghiệp vụ:

Mỗi API Key chỉ được gửi tối đa:
100 requests
trong 1 phút
Nếu vượt quá giới hạn:
trả về HTTP 429 (Too Many Requests)

Nhiệm vụ:

Đề xuất ít nhất 2 thuật toán Rate Limiting phổ biến trong Java, ví dụ:

Token Bucket
Fixed Window
Sliding Window
Leaky Bucket

Yêu cầu phân tích:

Giải thích nguyên lý hoạt động từng thuật toán.
Lập bảng Trade-offs theo các tiêu chí:
Độ phức tạp triển khai
Hiệu năng
Độ chính xác
Memory usage
Khả năng burst traffic
Khả năng dùng trong Distributed System
Trường hợp sử dụng phù hợp
Đề xuất thuật toán phù hợp nhất cho SafePay và giải thích lý do.

Định dạng đầu ra:

Phần 1: Giải thích thuật toán

Phần 2: Bảng Trade-offs

Phần 3: Khuyến nghị cuối cùng

BƯỚC 2 — Prompt What-if Distributed Scenario

Bạn hãy đóng vai trò Distributed System Architect.

Bối cảnh:

Hiện tại Rate Limiter đang lưu biến đếm trong Local Memory:

Map<String,Integer> requestCounter

Tình huống giả định:

Hệ thống được triển khai trên:

3 application servers

Ví dụ:

Server A
Server B
Server C

Người dùng gửi liên tục:

request 1 → Server A
request 2 → Server B
request 3 → Server C

Nhiệm vụ:

Phân tích vì sao lưu biến đếm trong local memory gây sai lệch.
Giải thích các rủi ro:
giới hạn bị vượt
dữ liệu không đồng bộ
restart làm mất dữ liệu
scale ngang thất bại
Đề xuất kiến trúc dùng Redis làm bộ lưu trữ tập trung.
Mô tả luồng:

Client
→ API Gateway
→ Redis
→ Business Service

Giải thích cách dùng:
INCR
EXPIRE
TTL
Trình bày sơ đồ kiến trúc ASCII.
BƯỚC 3 — Prompt sinh mã nguồn CoT

Bạn hãy đóng vai trò Senior Java Developer.

Nhiệm vụ:

Viết mã Java Spring Boot triển khai Distributed Rate Limiter sử dụng Spring Data Redis.

Đừng viết code ngay.

Trước tiên hãy phân tích từng bước:

Bước 1:
Mô tả luồng xử lý request.

Bước 2:
Mô tả cách Redis lưu:

apiKey + timestamp

Bước 3:
Giải thích cơ chế:

INCR
EXPIRE

Bước 4:
Phân tích trường hợp Redis bị lỗi hoặc sập.

Phân tích các chiến lược Fallback:

fail-open
fail-close
local in-memory cache
temporary degradation mode

Bước 5:
Chọn phương án phù hợp cho SafePay và giải thích.

Sau đó mới sinh mã nguồn hoàn chỉnh.

Ràng buộc:

Java 17
Spring Boot
Spring Data Redis
@Slf4j
xử lý exception
HTTP 429
không làm crash hệ thống
log đầy đủ
code theo Clean Code

Định dạng:

Phần 1: Phân tích từng bước

Phần 2: Mã nguồn hoàn chỉnh

Phần 3: Giải thích độ phức tạp

Minh chứng thực tế (Log chat mô phỏng)
Lượt chat 1 — So sánh thuật toán
User:

[Sao chép Prompt Bước 1]

AI:

Thuật toán:

1. Fixed Window

Nguyên lý:

- Đếm số request trong khoảng thời gian cố định
- Reset khi sang cửa sổ mới

Ưu điểm:

- Dễ triển khai
- Memory thấp

Nhược điểm:

- Boundary burst problem

--------------------------------

2. Token Bucket

Nguyên lý:

- Bucket chứa token
- Mỗi request tiêu hao 1 token
- Token tự refill theo thời gian

Ưu điểm:

- Hỗ trợ burst traffic
- Mượt hơn

Nhược điểm:

- Khó triển khai hơn

--------------------------------

Bảng Trade-offs:

+----------------+-------------+----------+-----------+-------------+
| Algorithm      | Performance | Accuracy | Memory    | Distributed |
+----------------+-------------+----------+-----------+-------------+
| Fixed Window   | Cao         | TB       | Thấp      | Tốt         |
| Token Bucket   | Cao         | Cao      | TB        | Tốt         |
| SlidingWindow  | TB          | Rất cao  | Cao       | Tốt         |
+----------------+-------------+----------+-----------+-------------+

Khuyến nghị:

SafePay → Token Bucket
Lượt chat 2 — Thiết kế Distributed + Redis
User:

[Sao chép Prompt Bước 2]

AI:

Phân tích:

Local memory sai vì:

Server A:

API-001=40 requests

Server B:

API-001=30 requests

Server C:

API-001=50 requests

Tổng:

120 requests

Nhưng từng server đều nghĩ:

<100 requests

=> Giới hạn bị vượt.

Redis solution:

Client
   ↓
API Gateway
   ↓
Redis
   ↓
Business Service

Redis commands:

INCR:
Tăng biến đếm

EXPIRE:
Đặt thời gian sống

TTL:
Kiểm tra thời gian còn lại
Lượt chat 3 — Sinh mã nguồn cuối cùng
User:

[Sao chép Prompt Bước 3]

AI:

Phân tích:

1. Request đến Gateway

2. Tạo Redis key:

rate_limit:{apiKey}

3. Redis:

INCR key

Nếu key mới:

EXPIRE 60

4. Nếu count >100:

return HTTP429

5. Nếu Redis lỗi:

Fallback:

- Local ConcurrentHashMap
- log error
- kích hoạt chế độ degraded mode

Mã nguồn:

@Service
@Slf4j
public class RateLimiterService {

    private static final int LIMIT=100;

    @Autowired
    private StringRedisTemplate redisTemplate;

    private final ConcurrentHashMap<String,
            AtomicInteger> fallbackCache=
            new ConcurrentHashMap<>();

    public boolean allowRequest(
            String apiKey){

        try{

            String key=
                    "rate_limit:"+apiKey;

            Long count=
                    redisTemplate.opsForValue()
                    .increment(key);

            if(count==1){

                redisTemplate.expire(
                        key,
                        Duration.ofMinutes(1)
                );
            }

            if(count>LIMIT){

                log.warn(
                        "Rate limit exceeded {}",
                        apiKey
                );

                return false;
            }

            return true;

        }
        catch(Exception e){

            log.error(
                    "Redis unavailable",
                    e
            );

            AtomicInteger counter=
                    fallbackCache.computeIfAbsent(
                            apiKey,
                            k->new AtomicInteger(0)
                    );

            return counter.incrementAndGet()
                    <=LIMIT;
        }
    }
}