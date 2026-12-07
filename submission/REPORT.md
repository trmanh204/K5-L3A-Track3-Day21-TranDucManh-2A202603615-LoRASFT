# LAB 21 · Báo cáo (1 trang)

Nhóm: Trần Đức Mạnh (2A202603615 · Cá nhân) · Máy: Google Colab Tesla T4 (15 GB VRAM, fp16) · Adapter: live do cá nhân tự train
Đường: LogiX (mặc định) · Model: `Qwen/Qwen3-0.6B`
Repo: `K5-L3A-Track3-Day21-TranDucManh-2A202603615-LoRASFT` · Thành viên và đóng góp: xem `TEAM.md`
Link adapter / GGUF: https://drive.google.com/drive/folders/1HxtVd5jWT7GdOSl1Dyp-Kk_go6szxOuG?usp=sharing · Công cụ AI đã dùng: Antigravity (Gemini) để hỗ trợ đọc hiểu codebase, soạn script chạy Colab và kiểm tra tính nhất quán số liệu; mọi số liệu chạy thực tế từ `results/`.

## 1 · Mask audit
Trên mẫu `A-0002` (decision 3/4), chỉ quyết định cuối `<tool_call>...</tool_call><|im_end|>` được tính loss (**37 / 1,194 token**, chiếm **3.1%**; so với `all-assistant` = 106 và `everything` = 1,194). Toàn bộ system prompt, câu hỏi người dùng, các lượt trước và đặc biệt là `<tool_response>` bị loại khỏi loss (`tool_results_supervised = False`) vì tool result là dữ liệu từ môi trường — tính loss lên đó sẽ dạy model tự bịa observation. Việc tách mỗi quyết định thành 1 dòng đảm bảo `prompt_alignment_ok = True`, khắc phục tình trạng chỉ 1/4 lượt khớp prefix khi render cả trajectory do Qwen3 chỉ chèn `<think>\n\n</think>\n\n` ở lượt cuối.

## 2 · Train
Config: contract `tool`, LoRA `r=16`, `α=32`, `dropout=0.05`, `target_modules=all-linear`, `lr=2e-4`, `epochs=1.0`, `effective_batch=8`, `seed=21` (`10,092,544` trainable params / 1.67%) · rows: **1,040** (từ 1,058 trajectory → 782 PASS → 727 sau khử trùng; tách theo `task_id`, `assert_no_leak` đảm bảo 0 task dev lọt vào train; tỷ lệ token tính loss 3.08%) · thời gian: **11.8 phút** (`710.6s`, 130 steps trên T4 fp16).
Training loss giảm nhanh từ `0.6450` (step 5) xuống `0.0045` (step 130), nhưng không dùng loss để kết luận vì loss chỉ phản ánh độ khớp token trên tập train và vẫn có thể đẹp ngay cả khi model quá khớp hoặc lệch prompt template — chỉ điểm chấm end-state SQLite trên tập dev ở bước 3 mới trả lời được chất lượng thực.

## 3 · Base vs adapted trên cùng dev task / benchmark item IDs (k = 3, 60 dev tasks/contract, tất cả run `live`)

| | prompt | pass^1 | pass^k | format | tokens / solved |
|---|---|---|---|---|---|
| base (`tool`, zero-shot) | zero | 0.10 | 0.08 | 1.00 | 17,684 |
| base (prompt tốt nhất) | few | 0.28 | 0.27 | 1.00 | 13,929 |
| adapted (`n21-lora`) | zero | 0.94 | 0.87 | 1.00 | 3,525 |
| regression: contract `sql` | base → adapted (`few`) | 0.30 → 0.36 | 0.18 → 0.20 | 0.65 → 0.87 | 1,682 → 1,416 |

Kết luận: Fine-tune LoRA thắng áp đảo prompt mạnh nhất (`few-shot`) của model base trên contract `tool`: `pass^3` tăng từ **0.27** (`0.2667`) lên **0.87** (`0.8667`), đồng thời giảm chi phí token cho mỗi lượt giải đúng gần **4 lần** (`13,929 → 3,525` tokens/solved) do bỏ được 4 ví dụ khỏi prompt (1,917 → 1,052 prompt tok/call) và giảm mạnh số lượt hỏng. Đổi lại, kiểm tra regression trên contract `sql` không được train cho thấy **không bị suy giảm** (`pass^3`: `0.18 → 0.20`, `delta = +0.0167`, `format` còn cải thiện từ `0.65 → 0.87`), chỉ tốn thêm ~11.8 phút train và dung lượng lưu adapter (~40 MB).

## 4 · Export (30 dev tasks đầu, k = 3, cùng task IDs, `llama.cpp b12977`)

| file | MB | pass^1 | pass^k | format |
|---|---|---|---|---|
| trước export (HF · cùng 30 task) | — | 0.96 | 0.87 | 1.00 |
| `n21-f16.gguf` | 1198.2 | 0.98 | 0.93 | 1.00 |
| `n21-Q8_0.gguf` | 639.4 | 0.97 | 0.90 | 1.00 |
| `n21-Q4_K_M.gguf` | 396.7 | 0.93 | 0.83 | 1.00 |

Chat template nằm đầy đủ trong file GGUF (`template_in_gguf = true`, 4,168 ký tự). Export không làm hỏng hợp đồng tool-call (`format = 1.00` ở mọi bản): `f16` (`0.93`) và `Q8_0` (`0.90`) tương đương/nhỉnh nhẹ HF (`0.87`) trong sai số sampling; bản nén `Q4_K_M` giảm dung lượng còn **396.7 MB** (~1/3 `f16`) chỉ giảm nhẹ `pass^3` xuống `0.83` (−0.033 so với HF).

## 5 · Điều chúng tôi chưa chắc
Phép đo chỉ chạy với **1 seed train (`seed=21`)**, `k = 3` ở `temperature = 0.7`, trên **60 dev tasks** (30 task cho phần export GGUF và 10 task cho thí nghiệm `--no-template-kwargs`) trong thế giới synthetic LogiX-VN cố định — nên các chênh lệch nhỏ ±0.03 đến ±0.06 giữa các bản GGUF hoặc giữa `all-linear` và `q_proj,v_proj` có thể đến từ dao động sampling. Chưa chạy `base-tool-many` (`--many`) để đo trần many-shot ICL; ngoài ra, trên phần cứng khác (Ampere `bf16` vs T4 `fp16`/`fp32`) và backend suy luận khác (`HF` vs `llama-server`) có thể có sai khác số học nhỏ.

## 6 · Thí nghiệm Bonus (bằng chứng trong `results/bonus/`)

### Bonus A (+2đ) · Export với `--no-template-kwargs` (`results/bonus/export_no_template_kwargs.json`, 10 dev tasks đầu, k = 3)
| file | `enable_thinking=false` | pass^1 | pass^k | format |
|---|---|---|---|---|
| trước export (HF · cùng 10 task) | gửi (`True`) | 0.93 | 0.80 | 1.00 |
| `n21-f16.gguf` (`--no-template-kwargs`) | không gửi (`False`) | 0.40 | 0.30 | 0.90 |
| `n21-Q4_K_M.gguf` (`--no-template-kwargs`) | không gửi (`False`) | 0.37 | 0.20 | 0.90 |

Khi bỏ `enable_thinking=false`, template trong GGUF mặc định bật chế độ suy nghĩ `<think>...</think>` của Qwen3, làm lệch hoàn toàn prefix so với dữ liệu train (vốn dùng `<think>\n\n</think>\n\n` rỗng) và chiếm ngân sách sinh token/phá cấu trúc tool-call, khiến `pass^3` rơi mạnh từ `0.80` xuống `0.30` (`f16`) và `0.20` (`Q4_K_M`). Điều này chứng minh giữ khớp template kwargs giữa train và phục vụ GGUF là bắt buộc.

### Bonus B (+3đ) · So sánh `--target q_proj,v_proj` vs `all-linear` ở số tham số tương đương (`results/bonus/qv_*.json`, 60 dev tasks, k = 3)
| cấu hình | trainable params | thời gian train | `tool` pass^1 | `tool` pass^3 | `tool` tok/solved | `sql` pass^3 (format) |
|---|---|---|---|---|---|---|
| `all-linear` (`r=16, α=32`) | 10,092,544 (1.67%) | 11.8 phút | 0.94 | 0.87 | 3,525 | 0.20 (0.87) |
| `q_proj,v_proj` (`r=70, α=140`) | 10,035,200 (1.66%) | 9.6 phút | 0.94 | 0.88 | 3,557 | 0.25 (1.00) |

Khi tăng rank lên `r=70, α=140` (giữ nguyên tỷ lệ `α/r = 2`) để cân bằng số tham số (~10.04M vs ~10.09M, lệch < 0.6%), `q_proj,v_proj` đạt điểm `tool` tương đương `all-linear` (`pass^3`: `0.88` vs `0.87`, `pass^1`: `0.94` vs `0.94`), train nhanh hơn ~19% (`9.6` vs `11.8` phút) và giữ `sql` tốt hơn (`pass^3 = 0.25`, `format = 1.00`). Đối chiếu *LoRA Without Regret*: trên bài toán có cấu trúc hẹp với 1,040 dòng và không bị thiếu dung lượng biểu diễn (under-capacity), attention-only ở rank rất cao có thể bắt kịp `all-linear`, nhưng `all-linear` ở rank thấp (`r=16`) vẫn là lựa chọn mặc định an toàn hơn khi bài toán đa dạng hơn và tránh phải nâng rank quá lớn.
