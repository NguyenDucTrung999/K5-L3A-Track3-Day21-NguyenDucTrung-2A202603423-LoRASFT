# LAB 21 · Báo cáo (1 trang)

Nhóm: Nguyen Duc Trung (2A202603423) · Máy: GPU (NVIDIA GeForce RTX 4070 12GB, bf16) · Adapter: live do cá nhân train
Đường: LogiX · Model: Qwen/Qwen3-0.6B
Repo: K5-L3A-Track3-Day21-NguyenDucTrung-2A202603423-LoRASFT · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1_yBXg2HlpPEAgkA1lRA0mUlY-Y8F0reF?usp=sharing · Công cụ AI đã dùng: Antigravity

## 1 · Mask audit
Ở mode `decision`, chỉ có **37 / 1194 token (3.1%)** thuộc quyết định cuối cùng của assistant (`<tool_call>...</tool_call><|im_end|>`) được tính loss (`results/mask_audit.json`). Toàn bộ system prompt, user prompt, các lượt lịch sử trước, phần prefix `<think>\n\n</think>\n\n` và kết quả tool (`<tool_response>`) đều bị mask `-100`. Tool result tuyệt đối không được tính loss vì đó là phản hồi từ môi trường/database; train lên nó sẽ dạy model tự bịa observation thay vì gọi tool thật.

## 2 · Train
Config: `r=16`, `α=32`, `target_modules=all-linear`, `lr=2e-4`, `1.0 epoch` (contract `tool`, tách theo `task_id`) · rows: 1040 (từ 1058 trajectory → 782 qua checker → 727 sau khử trùng; 34,400 / 1,118,648 token supervised = 3.08%; 10,092,544 / 606,142,464 tham số trainable = 1.67%) · thời gian: 8.0 phút (`wall_s=478.6`).
Training loss giảm từ `0.6812` (step 5) xuống `0.0080` (step 130, `train_loss=0.06427`), nhưng loss giảm chỉ cho thấy model khớp token trên tập train chứ chưa chứng minh được khả năng thực thi đúng task nhiều bước trên dev (cần Bước 3 kiểm chứng).

## 3 · Base vs adapted trên cùng dev task IDs (k = 3)

| | prompt | pass^k | tokens / solved |
|---|---|---|---|
| base (prompt tốt nhất) | few | 0.27 (`0.2667`) | 13,660 |
| adapted | zero | 0.95 (`0.9500`) | 3,482 |
| regression: contract còn lại (`sql`, `few`) | base → adapted | 0.15 (`0.1500`) → 0.27 (`0.2667`) | 1,781 → 1,502 |

Kết luận: LoRA SFT thắng vượt trội so với prompt tốt nhất của base (`few`-shot) trên contract `tool`, nâng `pass^k` từ **0.27** lên **0.95** (đồng thời giảm chi phí token mỗi task giải được gần **4 lần**, từ 13,660 xuống 3,482 token). Trên contract không được train (`sql`, `few`-shot), adapted không bị suy giảm mà còn tăng từ **0.15** lên **0.27** (`delta = +0.1167`, tỷ lệ đúng format tăng từ `0.71` lên `0.97`).

## 4 · Export
| file | MB | pass^k |
|---|---|---|
| trước export (HF) | — | 0.95 (`0.9500`) |
| `n21-f16.gguf` | 1198.2 | 0.92 (`0.9167`) |
| `n21-Q8_0.gguf` | 639.4 | 0.92 (`0.9167`) |
| `n21-Q4_K_M.gguf` | 396.7 | 0.90 (`0.9000`) |

Export sang GGUF có giảm nhẹ `pass^k` từ 0.95 xuống 0.92 (`f16`/`Q8_0`) và 0.90 (`Q4_K_M`, giảm ~3 lần dung lượng so với `f16`) do sai số lượng tử hoá và khác biệt runtime giữa HF và `llama.cpp`, nhưng vẫn giữ `format = 1.00`. Chat template (`4168` ký tự) được nhúng trực tiếp trong GGUF (`template_in_gguf = true`) và `llama-server --jinja` áp dụng đúng khi truyền `enable_thinking=false`.

## 5 · Điều chúng tôi chưa chắc
Phép đo hiện tại chỉ chạy trên một tập dev cố định của LogiX với `k = 3`, một seed train (`seed=21`) và một cấu hình nhiệt độ sinh (`temperature=0.7`). Trên `Qwen3-0.6B`, hành vi phụ thuộc rất mạnh vào chat template kwargs (`enable_thinking=false`), và chưa kiểm tra độ bền trên các prompt/schema ngoài phân phối của LogiX.

## 6 · Thí nghiệm Bonus (+10)
1. **Export với `--no-template-kwargs` (+2đ)** (`results/bonus_no_template_kwargs.json`): Khi không gửi `enable_thinking=false` tới `llama-server` trên `n21-Q4_K_M.gguf`, `pass^k` tụt mạnh từ **0.9000** xuống **0.1833** (`format = 0.8895`, `tokens/solved = 7,983`). Lý do: chat template mặc định của Qwen3 bật chế độ `<think>...</think>`, làm lệch prefix so với lúc train (`enable_thinking=false`) và tiêu tốn budget token vào suy nghĩ tự do thay vì gọi `<tool_call>` ngay.
2. **So sánh `--target q_proj,v_proj` (`r=64, α=128`) vs `all-linear` (`r=16, α=32`) ở số tham số tương đương (+3đ)** (`results/bonus_qv.json`):
   - `q_proj,v_proj` (`r=64`, 9,175,040 params = 1.52%): `tool/zero` đạt `pass^k = 0.9833` (`3,407` tok/solved), nhưng regression `sql/few` tụt từ `0.1500` xuống **`0.0667`** (`format = 0.7833`).
   - `all-linear` (`r=16`, 10,092,544 params = 1.67%): `tool/zero` đạt `0.9500`, còn `sql/few` tăng lên **`0.2667`** (`format = 0.97`). Đúng như nhận định của *"LoRA Without Regret"*: phân bổ LoRA lên tất cả các lớp linear (attention + MLP) giúp bảo toàn năng lực ngoài miền tốt hơn nhiều so với dồn rank cao vào chỉ `q_proj,v_proj`.
3. **Train cả hai contract `--contracts tool sql` (+5đ)** (`results/bonus_both_contracts.json`):
   - `1407` dòng train (9.2 phút), kết quả dev: `tool/zero` đạt `pass^k = 0.8833` (`3,740` tok/solved), `sql/zero` đạt **`0.9667`** (`300` tok/solved), `sql/few` đạt `0.7500` (`670` tok/solved — thấp hơn `sql/zero` vì lúc train dùng prompt `zero`-shot).
   - **Đo regression bằng gì khi train cả hai contract?** Vì không còn contract nào của LogiX bị giữ lại làm đối chứng chưa train, muốn đo regression (catastrophic forgetting) phải dùng **benchmark ngoài miền** không nằm trong dữ liệu train (ví dụ: bộ instruction-following tổng quát, GSM8K/MMLU, hoặc một contract/tool thứ ba hoàn toàn mới).
