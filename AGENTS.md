# AGENTS.md

## Project

Ứng dụng Vietnamese Image Captioning sử dụng Python và Streamlit.

## Setup

- Windows PowerShell
- Virtual environment: `myenv`
- Install: `pip install -r requirements.txt`

## Validation

Sau khi sửa code, chạy:

- `python -m pytest`
- `python -m compileall .`
- `streamlit run app.py`

## Repository rules

- Không sửa trực tiếp nhánh `main`.
- Mỗi lỗi phải được sửa trên một nhánh riêng.
- Ưu tiên thay đổi nhỏ, không refactor ngoài phạm vi.
- Thêm regression test khi có thể.
- Không commit API key, `.env`, checkpoint hoặc dữ liệu.
- Trước khi tạo PR, kiểm tra lại toàn bộ diff.

## Pull requests

PR phải ghi rõ:

- Nguyên nhân gốc
- File đã thay đổi
- Cách kiểm thử
- Rủi ro còn lại
