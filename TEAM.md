# LAB 21 · Nhóm

Tên nhóm: Cá nhân (Trần Đức Mạnh) · Lớp: L3A · Repo: K5-L3A-Track3-Day21-TranDucManh-2A202603615-LoRASFT

| STT | Họ và tên | MSSV | Vai trò | Đã nộp link LMS |
|---|---|---|---|---|
| 1 | Trần Đức Mạnh (trưởng nhóm) | 2A202603615 | Cá nhân (thực hiện toàn bộ CP1–CP4 + Bonus) | có |

# Cá nhân

## TranDucManh-2A202603615

- Checkpoint đã làm: CP1, CP2, CP3, CP4 và Bonus (export `--no-template-kwargs`, so sánh `--target q_proj,v_proj` vs `all-linear`)
- Đã làm gì: Thiết lập môi trường Google Colab T4 GPU, kiểm tra loss mask và prompt alignment ở CP1, huấn luyện adapter LoRA `n21-lora` (và bản bonus `n21-lora-qv`) ở CP2, chạy đánh giá live trên toàn bộ 60 dev tasks cho cả hai contract tool và SQL (regression) ở CP3, và thực hiện round-trip export GGUF (`f16`, `Q8_0`, `Q4_K_M`) kèm kiểm chứng `--no-template-kwargs` ở CP4. Tổng hợp số liệu từ `results/`, đối chiếu bằng `verify.py` và hoàn thiện báo cáo.
- Đóng góp: 100%
