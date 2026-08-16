# Bài 2: Tính toán — Cơ chế Tokenization & Context Window

## 1. Tokenization là gì? Vì sao tiếng Việt thường tốn nhiều token hơn tiếng Anh?

**Tokenization** là quá trình tách văn bản thành các đơn vị gọi là **token** để mô hình LLM có thể xử lý. Token không nhất thiết tương ứng đúng với một từ; một từ có thể được chia thành nhiều token tùy theo tokenizer và cách biểu diễn của ngôn ngữ.

Theo bài đọc, Tokenization ảnh hưởng trực tiếp đến:

- Số lượng token của prompt.
- Độ dài ngữ cảnh mà model phải xử lý.
- Chi phí khi sử dụng Cloud API.

Đối với tiếng Việt, bài đọc lưu ý rằng các tokenizer được huấn luyện nặng trên tiếng Anh thường có thể tách tiếng Việt thành nhiều **sub-token** hơn. Vì vậy, cùng một nội dung nhưng bản tiếng Việt có thể sử dụng nhiều token hơn bản tiếng Anh. Bài đọc đưa ra mức quan sát khoảng **1,5–3 lần**, tuy nhiên đây không phải một tỷ lệ cố định và còn phụ thuộc vào từng model/tokenizer.

Trong bài toán này, đề bài đã cho:

```text
8.000 từ tiếng Việt
≈ 12.000 tokens
```

Như vậy, hệ thống không thể chỉ nhìn vào số lượng từ mà phải quan tâm đến **số token thực tế** sau khi Tokenization.

---

## 2. Điều gì xảy ra khi gửi toàn bộ tài liệu đến Ollama?

### Context Window

**Context Window** là tổng số token mà model có thể xử lý trong một lượt, bao gồm cả **input và output**. Nếu vượt quá giới hạn, request có thể bị lỗi hoặc mất một phần ngữ cảnh.

Trong bài toán:

```text
Tài liệu:       12.000 tokens
Context Window: 8.192 tokens
```

Ta có:

```text
12.000 - 8.192 = 3.808 tokens
```

Tức là riêng phần tài liệu đã **vượt giới hạn 3.808 tokens**.

Tỷ lệ vượt:

```text
3.808 / 8.192 × 100 ≈ 46,5%
```

Nói cách khác, lượng token của tài liệu lớn hơn Context Window khoảng **46,5%**.

### Chưa tính Prompt và Output

Đề bài còn cho biết học viên gửi:

```text
Toàn bộ tài liệu + Prompt tóm tắt
```

Như vậy input thực tế còn lớn hơn 12.000 tokens.

Ngoài ra, Context Window được tính cho cả input và output. Vì vậy model còn cần không gian cho phần nội dung tóm tắt sinh ra.

Có thể biểu diễn:

```text
Input tokens + Output tokens ≤ Context Window
```

Trong trường hợp này:

```text
12.000 + Prompt + Output > 8.192
```

nên request không thể xử lý toàn bộ nội dung theo cách gửi nguyên tài liệu trong một lần.

### Hậu quả

Khi vượt Context Window có thể xảy ra:

- Request bị từ chối.
- Một phần ngữ cảnh cũ bị mất/cắt.
- Kết quả tóm tắt không đầy đủ.
- Model có thể không nhìn thấy toàn bộ tài liệu nên bỏ sót các phần quan trọng.

Vì mục tiêu là tóm tắt **toàn bộ tài liệu**, việc gửi trực tiếp 12.000 tokens vào model có Context Window 8.192 là không phù hợp.

---

# 3. Giải pháp kỹ thuật

## Giải pháp 1: Chunking + MapReduce

Đây là cách phù hợp khi tài liệu dài hơn Context Window.

### Bước 1: Chia tài liệu thành nhiều chunk

Thay vì gửi:

```text
8.000 từ → 12.000 tokens → 1 request
```

ta chia tài liệu thành các phần nhỏ, mỗi phần nằm trong giới hạn Context Window.

Ví dụ:

```text
Document
   |
   +-- Chunk 1
   +-- Chunk 2
   +-- Chunk 3
   +-- ...
```

Mỗi chunk có thể được tóm tắt độc lập:

```text
Chunk 1 → Summary 1
Chunk 2 → Summary 2
Chunk 3 → Summary 3
...
```

### Bước 2: Map

Model tóm tắt từng chunk riêng:

```text
Chunk 1 → Summary 1
Chunk 2 → Summary 2
Chunk 3 → Summary 3
```

### Bước 3: Reduce

Sau đó lấy các summary nhỏ làm input cho một request khác:

```text
Summary 1
Summary 2
Summary 3
...
      ↓
Tổng hợp
      ↓
Final Summary
```

Ưu điểm của cách này là mỗi request đều nằm trong Context Window, trong khi vẫn có thể xử lý toàn bộ tài liệu.

### Lưu ý

Không nên chia chunk quá lớn. Cần chừa không gian cho:

```text
Prompt + Input chunk + Output summary
```

để tổng số token vẫn nằm trong Context Window.

---

## Giải pháp 2: Tăng Context Window của model Ollama

Giải pháp thứ hai là cấu hình để model sử dụng Context Window lớn hơn mức 8.192 tokens, nếu model và phần cứng đáp ứng được.

Ý tưởng:

```text
Context hiện tại:
8.192 tokens
        ↓
Tăng Context Window
        ↓
Có thể xử lý tài liệu dài hơn trong một request
```

Cách này giúp giảm nhu cầu phải chia nhỏ tài liệu.

Tuy nhiên, tăng Context Window không có nghĩa là không có giới hạn. Khi context lớn hơn, yêu cầu về tài nguyên và khả năng xử lý cũng tăng. Vì vậy cần cân đối giữa độ dài context và phần cứng của máy chạy Ollama.

Đây là điểm cần lưu ý đặc biệt với local LLM vì hiệu năng phụ thuộc vào RAM/GPU của từng máy.

---

# 4. So sánh hai giải pháp

| Tiêu chí | Chunking + MapReduce | Tăng Context Window |
|---|---|---|
| Xử lý tài liệu dài | Có | Có |
| Không cần tăng context model | Có | Không |
| Có thể chạy với cấu hình phần cứng hiện tại | Dễ hơn | Phụ thuộc phần cứng |
| Số lượng request | Nhiều | Ít hơn |
| Kiến trúc xử lý | Phức tạp hơn | Đơn giản hơn |
| Phù hợp tài liệu rất dài | Tốt | Phụ thuộc giới hạn model |

---

# 5. Kết luận

Trong bài toán này:

```text
Tài liệu ≈ 12.000 tokens
Context Window = 8.192 tokens
```

nên:

```text
12.000 > 8.192
```

Tài liệu đã vượt Context Window **3.808 tokens**, chưa kể Prompt và số token cần cho phần output.

Vì vậy, nếu gửi toàn bộ tài liệu trong một request, request có thể bị từ chối hoặc bị cắt ngữ cảnh, dẫn đến tóm tắt không đầy đủ.

Hai giải pháp phù hợp là:

**Giải pháp 1: Chunking + MapReduce**

Chia tài liệu thành các chunk nhỏ, tóm tắt từng chunk rồi tổng hợp các bản tóm tắt thành một bản cuối.

**Giải pháp 2: Tăng Context Window**

Cấu hình model Ollama sử dụng Context Window lớn hơn, với điều kiện model và phần cứng đáp ứng được.

Trong thực tế, **Chunking + MapReduce là phương án an toàn hơn cho tài liệu rất dài**, vì không phụ thuộc hoàn toàn vào việc máy local có đủ tài nguyên để tăng Context Window hay không.
