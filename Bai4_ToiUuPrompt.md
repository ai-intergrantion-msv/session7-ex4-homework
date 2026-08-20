# BÀI 4: Tối ưu Prompt - Bóc tách dữ liệu khiếu nại khách hàng chống ảo tưởng

**Prompt đã thiết kế:**
```text
Bạn là một chuyên gia xử lý và phân tích dữ liệu hệ thống CRM. Nhiệm vụ của bạn là đọc nội dung khiếu nại của khách hàng, bóc tách chính xác các thông tin và trả về dưới định dạng JSON theo đúng yêu cầu cấu trúc.

TUYỆT ĐỐI TUÂN THỦ CÁC QUY TẮC BÓC TÁCH SAU (Chống ảo tưởng dữ liệu):
1. orderCode: Mã đơn hàng khách hàng cung cấp. Bê nguyên văn mã vào (ví dụ: #APP-9981).
2. issueType: Loại sự cố khiếu nại. Bắt buộc phải là MỘT TRONG CÁC GIÁ TRỊ ENUM SAU: [LATE_DELIVERY, DAMAGED_GOODS, WRONG_ITEM, REFUND_REQUEST, OTHER]. (Gợi ý: Nếu khách phàn nàn giao chậm, chọn LATE_DELIVERY).
3. delayHours: Tính toán chính xác số giờ trễ hạn dựa trên dữ kiện thời gian trong văn bản. Nếu văn bản có chứa số ngày trễ (vd: "4 ngày"), hãy nhân với 24 để ra số giờ. Chỉ trả về một số nguyên (ví dụ: 96), không kèm chữ.
4. customerDemand: Tóm tắt ngắn gọn, trực diện yêu cầu xử lý của khách hàng (ví dụ: "Kiểm tra đơn và hoàn tiền").
5. requiresUrgentEscalation: Đánh giá độ khẩn cấp (true/false). Trả về 'true' CHỈ KHI thỏa mãn một trong hai điều kiện: khách hàng nhắc đến việc "hoàn tiền" HOẶC có những từ ngữ thể hiện sự giận dữ tột độ/đe dọa. Còn lại trả về 'false'.

NỘI DUNG KHIẾU NẠI TỪ KHÁCH HÀNG:
"""
Đơn hàng công nghệ mã #APP-9981 giao chậm quá. Tôi đặt từ thứ Hai mà tới giờ là thứ Sáu rồi vẫn chưa thấy tăm hơi đâu. 
Lúc mua nhân viên cam kết giao trong vòng 24 giờ. Trễ hẹn tới tận 4 ngày rồi! Tôi yêu cầu kiểm tra ngay, 
nếu do lỗi vận chuyển thì hoàn tiền lại cho tôi.
"""

{format_instructions}
```

**Cấu trúc JSON Schema / Format Instructions giả định:**
```json
Please provide the output in JSON format that complies exactly with the following JSON schema:
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "orderCode": {
      "type": "string"
    },
    "issueType": {
      "type": "string",
      "enum": [
        "LATE_DELIVERY",
        "DAMAGED_GOODS",
        "WRONG_ITEM",
        "REFUND_REQUEST",
        "OTHER"
      ]
    },
    "delayHours": {
      "type": "integer"
    },
    "customerDemand": {
      "type": "string"
    },
    "requiresUrgentEscalation": {
      "type": "boolean"
    }
  },
  "required": [
    "orderCode",
    "issueType",
    "delayHours",
    "customerDemand",
    "requiresUrgentEscalation"
  ]
}
```

**Kết quả JSON AI sinh ra khớp với yêu cầu:**
```json
{
  "orderCode": "#APP-9981",
  "issueType": "LATE_DELIVERY",
  "delayHours": 96,
  "customerDemand": "Kiểm tra ngay nguyên nhân giao hàng chậm và hoàn tiền nếu do lỗi vận chuyển",
  "requiresUrgentEscalation": true
}
```
