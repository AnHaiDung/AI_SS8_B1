PHẦN 1: PHÂN TÍCH CÁC TRƯỜNG HỢP BIÊN 

Khi đọc chuỗi JSON từ hệ thống cũ, các trường hợp lỗi biên có thể xảy ra gồm:
1. Trường ID: Bị rỗng, chứa khoảng trắng hoặc giá trị null.
2. Trường Amount: Giá trị âm, bằng 0, chứa ký tự chữ như abc, hoặc sai định dạng số.
3. Trường Status: Sai chính tả như SUCCES, viết thường, hoặc chứa các giá trị lạ ngoài SUCCESS và FAILED.
4. Trường TransactionDate: Sai định dạng ISO-8601, lỗi múi giờ, hoặc chuỗi ngày tháng không hợp lệ.
5. Cấu trúc JSON: Chuỗi JSON bị vỡ cấu trúc, thiếu ngoặc, hoặc một số object trong mảng bị thiếu hoàn toàn các trường bắt buộc.


PHẦN 2: NỘI DUNG PROMPT TỐI ƯU CHO AI

Hãy đóng vai trò là một Senior Java Developer. Hãy viết mã nguồn cho class TransactionParser và TransactionDTO record dựa trên các yêu cầu sau:

1. Đầu vào (Input): Một chuỗi JSON thô đại diện cho danh sách giao dịch. Chuỗi này chứa các trường: id (String), amount (String/Number), status (String), transactionDate (String). Dữ liệu đầu vào có cài cắm các lỗi biên như thiếu id, amount là chữ abc hoặc số âm, status không hợp lệ, ngày tháng sai định dạng.

2. Đầu ra (Output): Trả về List<TransactionDTO>. Trong đó, TransactionDTO là một Java 17 record gồm các trường: id (String), amount (BigDecimal), status (String), localDateTime (LocalDateTime).

3. Ràng buộc kỹ thuật:
- Sử dụng thư viện Jackson ObjectMapper của Spring Boot để parse JSON.
- Sử dụng Java 17.
- Kiểm duyệt dữ liệu biên: amount phải lớn hơn 0, status chỉ nhận SUCCESS hoặc FAILED.
- Nếu một dòng giao dịch không hợp lệ hoặc lỗi parse, phải bỏ qua dòng đó, ghi log lỗi dùng SLF4J và tiếp tục xử lý các dòng tiếp theo mà không làm sập toàn bộ tiến trình.

4. Yêu cầu Dry-run CoT: Trước khi viết code, hãy trình bày luồng suy luận từng bước (Chain of Thought) và phác thảo thuật toán xử lý chuỗi JSON lỗi này.


PHẦN 3: MINH CHỨNG CHẠY THỰC TẾ 

LUỒNG SUY LUẬN (DRY-RUN COT) VÀ PHÁC THẢO THUẬT TOÁN

Bước 1: Phân tích cấu trúc đầu vào. Vì chuỗi JSON chứa các dòng lỗi biên nghiêm trọng về kiểu dữ liệu như amount là abc, nếu parse thẳng toàn bộ chuỗi thành List<TransactionDTO> bằng ObjectMapper, một dòng lỗi sẽ làm sập toàn bộ tiến trình và bắn ra JsonMappingException.
Bước 2: Giải pháp là parse chuỗi JSON thô thành một JsonNode dạng mảng. Sau đó, duyệt qua từng phần tử trong mảng JsonNode này. Việc này giúp cô lập lỗi của từng dòng.
Bước 3: Với mỗi JsonNode đại diện cho một giao dịch:
- Dùng cú pháp try-catch để bọc toàn bộ quá trình xử lý của dòng đó.
- Kiểm tra trường id: Nếu null hoặc rỗng thì log lỗi và skip.
- Kiểm tra trường amount: Đọc dưới dạng chuỗi, thử convert sang BigDecimal. Nếu lỗi format hoặc giá trị nhỏ hơn hoặc bằng 0 thì log lỗi và skip.
- Kiểm tra trường status: Chuyển về chữ hoa, nếu không thuộc SUCCESS hoặc FAILED thì log lỗi và skip.
- Kiểm tra trường transactionDate: Thử parse sang LocalDateTime bằng DateTimeFormatter ISO_LOCAL_DATE_TIME hoặc format tương ứng. Nếu lỗi thì log lỗi và skip.
Bước 4: Nếu tất cả các bước kiểm tra hợp lệ, tạo đối tượng TransactionDTO và thêm vào danh sách kết quả.

MÃ NGUỒN JAVA

package com.securebank.parser;

import java.math.BigDecimal;
import java.time.LocalDateTime;

public record TransactionDTO(
    String id,
    BigDecimal amount,
    String status,
    LocalDateTime localDateTime
) {}

package com.securebank.parser;

import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.stereotype.Component;

import java.math.BigDecimal;
import java.time.LocalDateTime;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.List;

@Component
public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final ObjectMapper objectMapper = new ObjectMapper();

    public List<TransactionDTO> parseTransactions(String rawJson) {
        List<TransactionDTO> validTransactions = new ArrayList<>();

        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Dữ liệu JSON đầu vào bị rỗng");
            return validTransactions;
        }

        try {
            JsonNode rootNode = objectMapper.readTree(rawJson);
            if (!rootNode.isArray()) {
                log.error("Dữ liệu JSON không phải là một mảng");
                return validTransactions;
            }

            for (JsonNode node : rootNode) {
                try {
                    TransactionDTO dto = parseSingleNode(node);
                    if (dto != null) {
                        validTransactions.add(dto);
                    }
                } catch (Exception e) {
                    log.error("Lỗi khi phân tích dòng giao dịch: {} - Do luồng: {}", e.getMessage(), node.toString());
                }
            }

        } catch (Exception e) {
            log.error("Không thể parse chuỗi JSON tổng thể: {}", e.getMessage());
        }

        return validTransactions;
    }

    private TransactionDTO parseSingleNode(JsonNode node) {
        JsonNode idNode = node.get("id");
        if (idNode == null || idNode.asText().isBlank()) {
            log.warn("Bỏ qua: ID giao dịch bị rỗng hoặc null");
            return null;
        }
        String id = idNode.asText();

        JsonNode amountNode = node.get("amount");
        if (amountNode == null) {
            log.warn("Bỏ qua giao dịch {}: Thiếu trường amount", id);
            return null;
        }
        BigDecimal amount;
        try {
            amount = new BigDecimal(amountNode.asText());
            if (amount.compareTo(BigDecimal.ZERO) <= 0) {
                log.warn("Bỏ qua giao dịch {}: Số tiền phải lớn hơn 0 (amount = {})", id, amount);
                return null;
            }
        } catch (NumberFormatException e) {
            log.warn("Bỏ qua giao dịch {}: Format số tiền không hợp lệ (amount = {})", id, amountNode.asText());
            return null;
        }

        JsonNode statusNode = node.get("status");
        if (statusNode == null) {
            log.warn("Bỏ qua giao dịch {}: Thiếu trường status", id);
            return null;
        }
        String status = statusNode.asText().toUpperCase();
        if (!"SUCCESS".equals(status) && !"FAILED".equals(status)) {
            log.warn("Bỏ qua giao dịch {}: Status không hợp lệ (status = {})", id, status);
            return null;
        }

        JsonNode dateNode = node.get("transactionDate");
        if (dateNode == null) {
            log.warn("Bỏ qua giao dịch {}: Thiếu trường transactionDate", id);
            return null;
        }
        LocalDateTime localDateTime;
        try {
            localDateTime = LocalDateTime.parse(dateNode.asText(), DateTimeFormatter.ISO_DATE_TIME);
        } catch (Exception e) {
            log.warn("Bỏ qua giao dịch {}: Sai định dạng ngày tháng (date = {})", id, dateNode.asText());
            return null;
        }

        return new TransactionDTO(id, amount, status, localDateTime);
    }
}
