# BÀI 5: Sáng tạo (Thiết kế Quy trình & Prompt cho Bộ Giới hạn Tần suất - Rate Limiter)

## 1. Mô tả ý đồ thiết kế quy trình 3 bước tương tác với AI

Quy trình 3 bước tương tác được thiết kế dựa trên phương pháp **Tư duy Kiến trúc Hệ thống thực tế (System Design Thinking)**. Ý đồ thiết kế của từng bước như sau:

- **Bước 1: Làm rõ giải thuật và So sánh Trade-offs:** Tránh việc lập trình vội vã. Trước tiên, ta cần AI tư vấn và phân tích sâu sắc các lựa chọn thuật toán (Token Bucket, Fixed Window, Sliding Window). Điều này giúp kỹ sư hiểu rõ ràng ưu/nhược điểm về hiệu năng, bộ nhớ và độ chính xác của từng thuật toán để đưa ra quyết định phù hợp nhất với SafePay.
- **Bước 2: Giải quyết bài toán mở rộng (Distributed Scalability):** Hệ thống thực tế không chạy trên một máy đơn lẻ mà chạy trên một cụm (Cluster). Bước này đẩy AI vào việc giải quyết bài toán đồng bộ trạng thái (State Synchronization) giữa 3 node máy chủ. Yêu cầu AI đề xuất Redis và chỉ ra giải pháp tránh lỗi Race Condition (đặc biệt là vấn đề Read-Modify-Write) thông qua các cấu trúc dữ liệu của Redis hoặc Redis Lua Script.
- **Bước 3: Hiện thực hóa mã nguồn an toàn (Production-Ready Code):** Yêu cầu AI đóng vai Senior Developer viết code Java hoàn chỉnh. Trong bước này, ta đặt ra một tình huống thực tế cực kỳ quan trọng đối với các dịch vụ tài chính: **Redis bị sập (Single Point of Failure)**. Code sinh ra bắt buộc phải có cơ chế **Fallback (Fail-Open / Fail-Closed)** bảo vệ hệ thống không bị sụp đổ dây chuyền (Resilience Pattern) và ghi log chuyên nghiệp.

---

## 2. Nội dung 3 Prompt thiết kế và Chat Log thực tế với AI

Dưới đây là chi tiết toàn bộ cuộc hội thoại 3 lượt tương tác trực tiếp với AI để triển khai hệ thống Rate Limiter cho SafePay.

---

### LƯỢT CHAT 1: TƯ VẤN VÀ LỰA CHỌN THUẬT TOÁN (STEP 1)

#### **[User Prompt 1]**
> "Chào bạn, tôi là Kỹ sư hệ thống tại SafePay. Tôi đang thiết kế tính năng giới hạn tần suất truy cập (Rate Limiting) cho API Gateway của hệ thống. Quy tắc nghiệp vụ là: Mỗi API Key chỉ được phép gửi tối đa 100 requests trong vòng 1 phút. Nếu vượt quá, hệ thống sẽ trả về mã lỗi HTTP 429.
>
> Hãy đề xuất cho tôi ít nhất 2 thuật toán giới hạn tần suất phổ biến (như Token Bucket, Fixed Window, Sliding Window...) và lập bảng so sánh chi tiết ưu/nhược điểm của chúng về mặt: Độ chính xác (tránh lỗi Spike ở ranh giới thời gian), Hiệu năng tính toán, Tiêu tốn bộ nhớ RAM, và mức độ phù hợp khi áp dụng vào ngôn ngữ Java."

---

#### **[AI Response 1]**
Chào bạn, là một kỹ sư hệ thống của SafePay, việc lựa chọn thuật toán Rate Limiter phù hợp là tối quan trọng để bảo vệ API Gateway trước nguy cơ DDoS và lạm dụng API mà vẫn đảm bảo trải nghiệm khách hàng. Tôi xin đề xuất và so sánh 2 thuật toán phổ biến nhất: **Fixed Window Counter** và **Token Bucket** (kèm theo biến thể **Sliding Window Log** để đối chiếu).

#### 1. Nguyên lý hoạt động
- **Fixed Window Counter (Cửa sổ cố định):** Chia thời gian thành các khoảng cố định (ví dụ: 1 phút từ 10:00 - 10:01). Mỗi API Key có một bộ đếm (counter). Bộ đếm tăng dần và reset về 0 khi bước sang cửa sổ mới.
- **Token Bucket (Thùng thẻ bài):** Một chiếc thùng chứa tối đa $N$ token. Token được bơm vào thùng đều đặn với tốc độ $R$ token/giây. Mỗi request đến sẽ tiêu thụ 1 token. Nếu thùng hết token, request bị từ chối.

#### 2. Bảng so sánh Trade-offs của các thuật toán

| Tiêu chí | Fixed Window Counter | Token Bucket | Sliding Window Log (Cửa sổ trượt) |
| :--- | :--- | :--- | :--- |
| **Độ chính xác (Tránh Spike ở ranh giới)** | **Kém.** Có thể bị lọt gấp đôi số lượng request ở ranh giới (ví dụ: 100 req ở giây 59 và 100 req ở giây 61, thực chất là 200 req trong 2 giây). | **Tốt.** Nhờ cơ chế phục hồi token tuyến tính, kiểm soát lưu lượng mượt mà hơn. | **Hoàn hảo.** Ghi nhận chính xác dòng thời gian của từng request, loại bỏ hoàn toàn hiện tượng Spike. |
| **Hiệu năng tính toán** | **Cực nhanh.** Chỉ gồm 1 phép toán tăng giá trị (`INCR`) và đọc giá trị. | **Nhanh.** Cần tính toán lượng token được hồi dựa trên khoảng thời gian chênh lệch ($t_{\text{now}} - t_{\text{last}}$). | **Chậm.** Cần xóa các request cũ ngoài cửa sổ và đếm lại số lượng phần tử trong Set. |
| **Tiêu tốn bộ nhớ RAM** | **Rất thấp.** Chỉ cần lưu trữ 1 cặp Key-Value (`API_Key -> Counter`) dạng số nguyên. | **Thấp.** Lưu trữ 2 giá trị (`tokens_count` và `last_updated_timestamp`). | **Rất cao.** Lưu trữ timestamp của tất cả request thành công trong cửa sổ thời gian (ví dụ 100 timestamps/user). |
| **Độ phức tạp cài đặt trong Java** | **Rất đơn giản.** Có thể dùng `AtomicInteger` hoặc `ConcurrentHashMap`. | **Trung bình.** Cần tính toán thời gian trôi qua để hồi token một cách chính xác. | **Phức tạp.** Đòi hỏi cấu trúc dữ liệu lưu danh sách như Sorted Set. |

#### Khuyến nghị cho SafePay:
- Nếu hệ thống API Gateway của bạn ưu tiên **hiệu năng tối đa và tiết kiệm tài nguyên bộ nhớ**, thuật toán **Token Bucket** là sự lựa chọn tối ưu nhất. Nó khắc phục được nhược điểm Spike của Fixed Window mà không tốn tài nguyên khổng lồ như Sliding Window Log.

---

### LƯỢT CHAT 2: PHÂN TÍCH KỊCH BẢN PHÂN TÁN (STEP 2)

#### **[User Prompt 2]**
> "Cảm ơn bạn. Tôi quyết định chọn hướng tiếp cận nâng cao hơn là thuật toán Sliding Window Counter hoặc Token Bucket. Tuy nhiên, hệ thống Gateway SafePay của chúng tôi hiện đang chạy trên cụm 3 máy chủ (Distributed System).
>
> Nếu lưu trữ biến đếm hoặc trạng thái token trong bộ nhớ cục bộ (Local RAM) của mỗi máy chủ, việc giới hạn sẽ bị sai lệch nghiêm trọng do Client được điều hướng ngẫu nhiên qua Load Balancer (ví dụ: người dùng có thể gửi 300 requests/phút nếu chia đều sang 3 máy chủ).
>
> Hãy đề xuất giải pháp thiết kế sử dụng Redis làm kho lưu trữ tập trung. Giải pháp này cần giải quyết vấn đề Race Condition khi nhiều luồng từ các máy chủ khác nhau cùng đọc/ghi trạng thái Rate Limit của cùng một API Key tại một thời điểm."

---

#### **[AI Response 2]**
Chào bạn, khi chuyển sang cụm 3 máy chủ phân tán, bộ nhớ cục bộ (Local RAM) sẽ mất tính đồng nhất. Sử dụng **Redis** làm kho lưu trữ tập trung là một mô hình kiến trúc hoàn hảo nhờ tốc độ đọc/ghi cực nhanh trên RAM và hỗ trợ các cấu trúc dữ liệu mạnh mẽ.

Để giải quyết vấn đề **Race Condition** (Tranh chấp dữ liệu giữa các luồng từ các máy chủ khác nhau khi thực hiện chuỗi thao tác: Đọc trạng thái cũ -> Tính toán -> Ghi trạng thái mới), chúng ta có 3 giải pháp chính trong Redis:

#### Giải pháp 1: Sử dụng Redis Lock (Redisson Distributed Lock)
- **Cơ chế:** Dùng Lock phân tán để khóa API Key lại trước khi xử lý Rate Limit.
- **Nhược điểm:** Làm giảm đáng kể hiệu năng của API Gateway do các request của cùng một người dùng phải chờ đợi nhau (Serialized execution).

#### Giải pháp 2: Sử dụng Redis Sorted Set (ZSET) triển khai Sliding Window
- **Cơ chế:** Mỗi API Key là một Key trong Redis dạng ZSET. Value là timestamp của request, Score cũng là timestamp.
- Dùng cơ chế Transaction (`MULTI`/`EXEC`) của Redis để chạy các lệnh:
  1. `ZREMRANGEBYSCORE key 0 (now - 60000)` (Xóa các log quá 1 phút).
  2. `ZCARD key` (Đếm số lượng request còn lại).
  3. Nếu số lượng < 100, chạy `ZADD key now now` và `EXPIRE key 60`.

#### Giải pháp 3 (Khuyên dùng): Sử dụng Redis Lua Script
- **Cơ chế:** Gói gọn toàn bộ logic kiểm tra và cập nhật Rate Limit vào một đoạn mã script viết bằng ngôn ngữ Lua và gửi lên chạy trực tiếp trên Redis Server.
- **Tại sao tối ưu?**
  1. **Tính nguyên tử (Atomicity):** Redis chạy đơn luồng (single-threaded) khi thực thi Lua Script. Không có bất kỳ lệnh nào từ máy chủ khác có thể chen vào giữa quá trình script đang chạy. Điều này **triệt tiêu hoàn toàn Race Condition** mà không cần dùng khóa Lock.
  2. **Tiết kiệm Network Round Trip (RTT):** Thay vì gửi nhiều request mạng từ App đến Redis (Đọc, xóa, đếm, ghi), Gateway chỉ gửi 1 request duy nhất chứa Script, giảm độ trễ (latency) của API Gateway xuống mức tối thiểu (< 2ms).

Tôi khuyến nghị SafePay sử dụng **Giải pháp 3 (Lua Script)** kết hợp thuật toán **Sliding Window Counter** hoặc **Token Bucket** để đạt độ chính xác tuyệt đối và hiệu năng tối đa.

---

### LƯỢT CHAT 3: SINH MÃ NGUỒN HOÀN CHỈNH (STEP 3)

#### **[User Prompt 3]**
> "Tuyệt vời. Hãy đóng vai là một Senior Developer tại SafePay. Bạn hãy viết mã nguồn Java Spring Boot hoàn chỉnh sử dụng Spring Data Redis để triển khai giải pháp giới hạn tần suất phân tán (Distributed Rate Limiter) dùng Redis Lua Script dựa trên thuật toán Sliding Window Counter.
>
> **Yêu cầu đặc biệt về tính ổn định hệ thống (Resilience):**
> Dịch vụ tài chính SafePay đòi hỏi tính sẵn sàng cực cao. Nếu Redis đột ngột sập (crash/mất kết nối), hệ thống Gateway không được phép dừng hoạt động hoặc ném lỗi 500 cho khách hàng. Hãy xây dựng cơ chế **Fallback (Fail-Open)**: khi Redis sập, hãy cho phép request đi qua nhưng ghi nhận log lỗi cảnh báo mức SEVERE/ERROR bằng @Slf4j để hệ thống giám sát cảnh báo ngay lập tức.
>
> Hãy áp dụng kỹ thuật suy luận từng bước (Chain-of-thought) để phân tích giải pháp trước khi sinh code."

---

#### **[AI Response 3]**
Chào bạn, tôi sẽ hướng dẫn triển khai giải pháp này từng bước. Dưới đây là phân tích suy luận theo quy trình CoT trước khi đi vào mã nguồn chi tiết.

### Phân tích suy luận từng bước (Chain-of-thought)

1. **Lựa chọn thuật toán & Cấu trúc dữ liệu:**
   - Chúng ta dùng **Sliding Window Counter** bằng Redis Sorted Set (ZSET).
   - Key của Redis: `rate_limit:{apiKey}`.
   - Mỗi request mới sẽ lưu một phần tử vào ZSET với value là chuỗi ngẫu nhiên (UUID) hoặc chính timestamp và score chính là timestamp hiện tại (epoch millisecond).
2. **Thiết kế Lua Script nguyên tử:**
   - Đầu vào: `Key` (API Key), `current_time` (timestamp hiện tại), `window_size` (60000ms), `limit` (100).
   - Bước 1: Xóa các phần tử có score nhỏ hơn `current_time - window_size`.
   - Bước 2: Lấy số lượng phần tử hiện tại trong ZSET (`ZCARD`).
   - Bước 3: Nếu số lượng nhỏ hơn `limit`:
     - Thêm phần tử mới (`ZADD`).
     - Đặt thời gian hết hạn (`EXPIRE`) cho Key bằng `window_size / 1000` giây để dọn dẹp bộ nhớ tự động.
     - Trả về `1` (Cho phép truy cập).
   - Bước 4: Ngược lại, trả về `0` (Bị chặn).
3. **Xử lý kịch bản Fallback (Fail-Open):**
   - Khi gọi lệnh Redis thông qua `redisTemplate.execute()`, ta bao bọc trong khối `try-catch` bắt `RedisConnectionFailureException` hoặc `QueryTimeoutException`.
   - Trong khối `catch`, ta log lỗi chi tiết kèm từ khóa `[CRITICAL_REDIS_DOWN]` và trả về giá trị `true` (cho phép request đi qua - Fail-Open). Điều này đảm bảo trải nghiệm khách hàng SafePay không bị gián đoạn khi hạ tầng gặp sự cố.

---

### MÃ NGUỒN JAVA SPRING BOOT HOÀN CHỈNH

#### 1. Redis Configuration & Lua Script Loader (RateLimiterConfig.java)
```java
package com.safepay.gateway.config;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

import java.util.List;

@Configuration
public class RateLimiterConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);
        template.setKeySerializer(new StringRedisSerializer());
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        return template;
    }

    @Bean
    @SuppressWarnings("unchecked")
    public RedisScript<Long> rateLimitLuaScript() {
        DefaultRedisScript<Long> script = new DefaultRedisScript<>();
        // Load file script Lua từ thư mục resources
        script.setLocation(new ClassPathResource("scripts/sliding_window_rate_limiter.lua"));
        script.setResultType(Long.class);
        return script;
    }
}
```

#### 2. Redis Lua Script (src/main/resources/scripts/sliding_window_rate_limiter.lua)
```lua
-- KEYS[1]: rate_limit:{apiKey}
-- ARGV[1]: current_time (epoch milliseconds)
-- ARGV[2]: window_size (milliseconds, ví dụ 60000)
-- ARGV[3]: limit (số lượng request tối đa, ví dụ 100)
-- ARGV[4]: member_id (UUID duy nhất đại diện cho request này để tránh trùng lặp)

local key = KEYS[1]
local now = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit = tonumber(ARGV[3])
local member = ARGV[4]

local clear_before = now - window

-- 1. Dọn dẹp: Xóa toàn bộ phần tử có timestamp cũ hơn khoảng cửa sổ trượt
redis.call('zremrangebyscore', key, 0, clear_before)

-- 2. Đếm số lượng request hiện tại trong cửa sổ trượt
local current_requests = redis.call('zcard', key)

-- 3. Kiểm tra xem có vượt quá giới hạn cho phép không
if current_requests < limit then
    -- Thêm request hiện tại vào ZSET
    redis.call('zadd', key, now, member)
    -- Thiết lập TTL tự động dọn dẹp Key nếu không có request mới (TTL = kích thước cửa sổ trượt + 2s dự phòng)
    redis.call('expire', key, math.ceil(window / 1000) + 2)
    return 1 -- Thống nhất trả về 1 tương đương với ALLOWED
else
    return 0 -- Trả về 0 tương đương với BLOCKED
end
```

#### 3. Dịch vụ Rate Limiting tích hợp Fallback (RateLimiterService.java)
```java
package com.safepay.gateway.service;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.data.redis.RedisSystemException;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.Collections;
import java.util.List;
import java.util.UUID;

@Slf4j
@Service
@RequiredArgsConstructor
public class RateLimiterService {

    private final RedisTemplate<String, Object> redisTemplate;
    private final RedisScript<Long> rateLimitLuaScript;

    private static final long WINDOW_SIZE_MS = 60000; // Cửa sổ trượt 1 phút
    private static final long MAX_LIMIT = 100;        // Tối đa 100 requests

    /**
     * Kiểm tra tần suất API Key gửi yêu cầu.
     *
     * @param apiKey Khóa định danh của Client.
     * @return true nếu được phép đi qua (Allowed), false nếu bị chặn (Rate Limited).
     */
    public boolean isAllowed(String apiKey) {
        String redisKey = "rate_limit:" + apiKey;
        long now = Instant.now().toEpochMilli();
        String memberId = UUID.randomUUID().toString(); // Tránh trùng lặp value trong ZSET

        try {
            // Thực thi Lua script nguyên tử trên Redis
            Long result = redisTemplate.execute(
                rateLimitLuaScript,
                Collections.singletonList(redisKey), // KEYS[1]
                String.valueOf(now),                 // ARGV[1]
                String.valueOf(WINDOW_SIZE_MS),      // ARGV[2]
                String.valueOf(MAX_LIMIT),           // ARGV[3]
                memberId                             // ARGV[4]
            );

            return result != null && result == 1;

        } catch (Exception e) {
            // BẮT ĐẦU CƠ CHẾ FALLBACK (FAIL-OPEN) KHI REDIS CÓ SỰ CỐ
            log.error("[CRITICAL_REDIS_DOWN] Hệ thống Redis gặp sự cố khi xử lý Rate Limiting cho API Key: {}. " +
                      "Error: {}. Kích hoạt cơ chế Fallback: Tự động cho phép request đi qua.", 
                      apiKey, e.getMessage(), e);
            
            // Trả về true để bảo vệ tính sẵn sàng của API Gateway
            return true; 
        }
    }
}
```

#### 4. Gateway Filter / Interceptor sử dụng Rate Limiter (RateLimitFilter.java)
```java
package com.safepay.gateway.filter;

import com.safepay.gateway.service.RateLimiterService;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpStatus;
import org.springframework.stereotype.Component;
import org.springframework.web.filter.OncePerRequestFilter;

import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@Slf4j
@Component
@RequiredArgsConstructor
public class RateLimitFilter extends OncePerRequestFilter {

    private final RateLimiterService rateLimiterService;

    @Override
    protected void doFilterInternal(HttpServletRequest request, 
                                    HttpServletResponse response, 
                                    FilterChain filterChain) throws ServletException, IOException {
        
        // Lấy API Key từ Header của Request
        String apiKey = request.getHeader("X-SafePay-API-Key");

        if (apiKey == null || apiKey.trim().isEmpty()) {
            response.setStatus(HttpStatus.UNAUTHORIZED.value());
            response.getWriter().write("Missing API Key (X-SafePay-API-Key).");
            return;
        }

        // Kiểm tra Rate Limit
        boolean isAllowed = rateLimiterService.isAllowed(apiKey);

        if (!isAllowed) {
            log.warn("API Key: {} bị từ chối do vượt quá giới hạn tần suất (HTTP 429).", apiKey);
            response.setStatus(HttpStatus.TOO_MANY_REQUESTS.value()); // HTTP 429
            response.setContentType("application/json");
            response.getWriter().write("{\"error\": \"Too Many Requests\", \"message\": \"Rate limit exceeded. Maximum 100 requests per minute.\"}");
            return;
        }

        // Cho phép request tiếp tục đi vào hệ thống
        filterChain.doFilter(request, response);
    }
}
```
