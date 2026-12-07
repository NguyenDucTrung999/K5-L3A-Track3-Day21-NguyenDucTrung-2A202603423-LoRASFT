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

Ở mode `decision`, chỉ có **37 / 1194 token (3.1%)** thuộc quyết định cuối cùng của assistant (`<tool_call>...</tool_call><|im_end|>`) được tính loss, còn toàn bộ system prompt, user message, các lượt lịch sử trước đó, `<tool_response>` và phần prefix `<think>\n\n</think>\n\n` đều bị gán mask `-100` để loại khỏi loss. Kết quả từ tool (`<tool_response>`) tuyệt đối không được tính loss vì đó là dữ liệu do môi trường/database trả về chứ không phải đầu ra của model; nếu tính loss lên phần này, model sẽ học cách tự bịa observation thay vì chờ kết quả thật từ tool. Nếu dùng mode `everything` (1194 token), model sẽ phải học tái tạo cả system prompt cố định và tool response, vừa lãng phí dung lượng học của LoRA vừa gây ảo giác tool output. Ngoài ra, khi render cả trajectory chỉ có 1/4 lượt khớp prefix lúc inference do template cắt `<think></think>` ở các lượt cũ, nên việc tách mỗi quyết định thành một dòng riêng giúp đảm bảo `prompt_alignment_ok = True` tuyệt đối cho mọi mẫu train.
