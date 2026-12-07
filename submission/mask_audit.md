# Mask audit · A-0002 · decision 3/4

Người dùng: Lo lx-0260 bi tre, doi sang xe khac phu hop giup toi.

## Phần được tính loss (37 / 1194 token)

```text
<tool_call>
{"name": "assign_vehicle", "arguments": {"shipment_id": "LX-0260", "vehicle_id": "XL-89"}}
</tool_call><|im_end|>
```

## Phần bị loại khỏi loss (trích)

```text
"customer_id": "C-002", "origin_hub": "CT1", "dest_city": "Cần Thơ", "status": "in_transit", "cold_chain": 0, "weight_kg": 1800, "promised_date": "2027-03-13", "vehicle_id": "XL-90"}
</tool_response><|im_end|>
<|im_start|>assistant
<tool_call>
{"name": "find_vehicles", "arguments": {"hub": "CT1", "vehicle_type": "truck", "min_capacity_kg": 1800}}
</tool_call><|im_end|>
<|im_start|>user
<tool_response>
[{"vehicle_id": "XL-89", "type": "truck", "capacity_kg": 3000}, {"vehicle_id": "XL-87", "type": "truck", "capacity_kg": 5000}]
</tool_response><|im_end|>
<|im_start|>assistant
<think>

</think>


```

| Kiểm tra | Kết quả |
|---|---|
| Tool result có bị tính loss không | False |
| Prompt lúc inference là prefix của text training | True |
| Số token supervised theo mode | {'decision': 37, 'all-assistant': 106, 'everything': 1194} |
| Render cả trajectory: số lượt có prefix đúng | 1/4 |

## Nhận xét của bạn

Trong chế độ `decision`, loss chỉ được tính trên đúng quyết định cuối của model là khối `<tool_call>...</tool_call><|im_end|>` (37 / 1,194 token, tương đương 3.1%), còn toàn bộ system prompt, câu hỏi người dùng, các lượt gọi tool trước đó, thẻ `<think>\n\n</think>\n\n` và mọi phản hồi `<tool_response>` đều bị gán `-100` để làm ngữ cảnh. Kết quả từ tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu do môi trường/database trả về chứ không phải đầu ra của model; nếu tính loss lên đó, model sẽ bị dạy cách tự bịa ra observation và dữ liệu giả thay vì đọc kết quả thực tế. Nếu dùng chế độ `everything` (tính loss trên toàn bộ 1,194 token), hơn 96% gradient sẽ bị lãng phí vào việc học thuộc prompt hệ thống, câu hỏi người dùng và dữ liệu tool response thay vì tập trung vào quyết định gọi tool. Ngoài ra, vì chat template của Qwen3 chỉ chèn `<think>\n\n</think>\n\n` ở lượt assistant cuối (khi render cả trajectory chỉ có 1/4 lượt khớp prefix inference), việc tách mỗi quyết định thành một dòng riêng đảm bảo `prompt_alignment_ok = True` giữa lúc train và lúc đánh giá.
