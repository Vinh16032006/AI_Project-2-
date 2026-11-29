# AI-Project 2 — Griductive: giải đố suy diễn logic bằng SAT/DPLL

Ứng dụng game giải đố **Griductive** trên lưới `N x N` nhân vật. Mỗi nhân vật là **CRIMINAL** (tội phạm) hoặc **INNOCENT** (vô tội). Người chơi dùng các manh mối để kết luận (verdict) từng nhân vật; mỗi verdict đúng sẽ lật thẻ và lộ thêm manh mối mới.

Điểm đặc biệt: dự án có một **agent suy diễn (DeductiveAgent)** tự giải puzzle bằng cách mã hoá manh mối thành **CNF** và dùng bộ giải **DPLL tự cài đặt** để kiểm tra hệ quả logic (KB ⊨ α). Agent chỉ nộp verdict khi nó **bị ép buộc về mặt logic** — không đoán mò.

## Tính năng

- Giao diện đồ hoạ **Tkinter**: bảng nhân vật, danh sách manh mối, lịch sử, vết suy diễn (trace), thống kê solver.
- Chơi thủ công, xin **gợi ý (Hint)**, hoặc để **Auto-solve** tự giải từng bước.
- **10 level** có sẵn (3x3, 4x4, 5x5) ở thư mục `levels/`; có thể nạp file puzzle `.json` bất kỳ.
- Bộ giải **DPLL**: unit propagation, chọn biến tất định, quay lui, hỗ trợ assumptions, tuỳ chọn **pure literal elimination**, timeout, thống kê (decisions / propagations / backtracks).
- Kiểm tra **tính duy nhất nghiệm** của bộ manh mối.
- Xuất **vết suy diễn** từ giao diện và **script thí nghiệm** xuất kết quả ra CSV/Markdown.
- Bộ test `pytest` cho DPLL, encoder, game engine và agent.

## Yêu cầu

- **Python 3.9+** (khuyến nghị 3.10 trở lên).
- **Tkinter** (đi kèm Python trên Windows/macOS; Linux: `sudo apt install python3-tk`).
- Không cần thư viện ngoài để chạy game. `pytest` chỉ cần khi chạy test.

## Cài đặt

```bash
# (Tuỳ chọn) tạo môi trường ảo
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

## Chạy ứng dụng

```bash
python main.py
```

### Phím tắt

| Phím | Chức năng |
| --- | --- |
| `←` `↑` `→` `↓` | Di chuyển ô đang chọn |
| `C` | Kết luận nhân vật đang chọn là **Criminal** |
| `I` | Kết luận nhân vật đang chọn là **Innocent** |
| `H` | Gợi ý (Hint) |
| `A` | Bật/tắt Auto-solve |
| `R` | Chơi lại (Restart) |
| `Esc` | Bỏ chọn ô |

Phản hồi sau mỗi verdict: *Ruling accepted* (đúng, được chấp nhận), *Not provable yet* (chưa thể suy ra từ manh mối hiện có), *Contradicted* (mâu thuẫn), *Already ruled*, *Invalid move*, *Inconsistent knowledge base*.

## Chạy thí nghiệm

`experiments.py` chạy agent trên cả thư mục puzzle với nhiều cấu hình solver (DPLL thuần và DPLL + pure-literal), ghi lại số biến, số mệnh đề, số lần gọi SAT, decisions/propagations/backtracks, số bước, số đợt (wave) và thời gian chạy. Ca thất bại (STUCK, TIMEOUT, ERROR…) vẫn được ghi lại.

```bash
python experiments.py --puzzles levels --out results --timeout 30 --repeats 3
```

| Tham số | Mặc định | Ý nghĩa |
| --- | --- | --- |
| `--puzzles` | `puzzles` | Thư mục chứa các file `*.json` (dùng `levels` cho bộ có sẵn) |
| `--out` | `results` | Tiền tố file xuất → `results.csv` và `results.md` |
| `--timeout` | `30.0` | Timeout SAT cho mỗi ca (giây) |
| `--repeats` | `1` | Số lần chạy để lấy trung vị thời gian |

## Chạy kiểm thử

```bash
pytest -v
```

## Cấu trúc thư mục

```
Project 2/
├── main.py              # Điểm vào ứng dụng
├── experiments.py       # Script thí nghiệm / đánh giá hệ thống
├── requirements.txt
├── README.md
├── Source/              # Logic cốt lõi (không phụ thuộc giao diện)
│   ├── dpll.py          # Bộ giải DPLL, SATOracle, kiểm tra entailment/uniqueness
│   ├── encoder.py       # Mã hoá trạng thái game & manh mối -> CNF, KnowledgeBase
│   ├── game_engine.py   # GameEngine / GameState: luật chơi, verdict, hint, load puzzle
│   └── agent.py         # BaseAgent, HumanAgent, RandomAgent, DeductiveAgent
├── UI/                  # Giao diện Tkinter
│   ├── main_window.py   # Cửa sổ chính GriductiveApp
│   └── components.py    # Các widget: BoardPanel, CluePanel, TracePanel, ...
├── levels/              # level_01.json ... level_10.json
└── tests/               # test_dpll, test_encoder, test_game_engine, test_agent
```

## Cách hoạt động

1. **Game engine** nạp puzzle, giữ đáp án bí mật và chỉ công khai thông tin của các ô đã lật.
2. **Encoder** gán mỗi nhân vật một biến mệnh đề (đúng = Criminal) và chuyển từng manh mối đã lộ thành các mệnh đề CNF (có thể kèm biến phụ cho các ràng buộc đếm).
3. Với mỗi ô chưa lật, **DeductiveAgent** hỏi bộ giải SAT hai câu: "có thể là Criminal không?" và "có thể là Innocent không?". Nếu chỉ một đáp án khả thi thì verdict đó **bị ép buộc**.
4. Agent nộp toàn bộ verdict bị ép buộc trong một **đợt (wave)**, các thẻ được lật sẽ lộ manh mối mới, rồi lặp lại.
5. Kết thúc với một trong các trạng thái: `SOLVED`, `STUCK` (không còn verdict nào suy ra được), `INCONSISTENT`, `REJECTED`, `TIMEOUT`.

## Định dạng file puzzle (JSON)

```json
{
  "size": 3,
  "cells": [
    {
      "id": "A1",
      "name": "Yara",
      "profession": "Writer",
      "status": "CRIMINAL",
      "is_revealed": false,
      "clue": {
        "type": "EXACTLY",
        "count": 1,
        "region": { "type": "ROW", "params": 2 },
        "text": "Exactly 1 person in Row 2 is a Criminal."
      }
    }
  ],
  "meta": { "seed": 5027, "size": 3, "level": 1 }
}
```

- `id`: toạ độ ô (cột chữ + hàng số, ví dụ `A1`, `B2`).
- `status`: đáp án thật (`CRIMINAL` / `INNOCENT`); `is_revealed`: ô đã lật sẵn từ đầu hay chưa.
- `clue.type` hỗ trợ: `EXACTLY`, `AT_LEAST`, `AT_MOST` (đếm số tội phạm trong một vùng), `SAME` / `DIFFERENT` (so sánh hai nhân vật), `FACT`.
- `region.type` hỗ trợ: `ROW`, `COL`, `NEIGHBORS`.
- `meta` (tuỳ chọn): `expected` (kết quả mong đợi, mặc định `SOLVED`) và `timeout` (timeout riêng cho ca đó, dùng trong `experiments.py`).

## Ghi chú
- Dự án nên chạy từ **thư mục gốc** (`python main.py`) để import `Source` và `UI` hoạt động đúng.