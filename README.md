# CV Scorer - Hệ thống chấm điểm CV cho Intern

## Cài đặt

1. Cài đặt dependencies:
```bash
pip install -r requirements.txt
```

2. Tạo file `.env` từ `.env.example` và thêm OpenAI API key:
```
OPENAI_API_KEY=sk-your-key-here
```

## Sử dụng

### 1. Chạy trực tiếp:
```bash
python cv_scorer.py
```

### 2. Chạy API server:
```bash
python app.py
```

### 3. API Endpoints:

**Chấm điểm CV:** `POST http://localhost:5000/score-cv`
```json
{
    "cv_text": "Nội dung CV..."
}
```

**Lọc CV theo tiêu chí:** `POST http://localhost:5000/filter-cv`
```json
{
    "cv_text": "Nội dung CV...",
    "criteria": {
        "min_gpa": 3.2,
        "required_skills": ["Python", "JavaScript"],
        "preferred_location": ["Hà Nội", "Hồ Chí Minh"],
        "required_position": ["intern", "thực tập"]
    }
}
```

**Xử lý hàng loạt CV:** `POST http://localhost:5000/batch-filter`
```json
{
    "cv_list": ["CV 1...", "CV 2...", "CV 3..."],
    "criteria": {
        "min_gpa": 3.2,
        "required_skills": ["Python"],
        "required_position": ["intern"]
    }
}
```

## Logic chấm điểm (100 điểm):

- **Position - Vị trí công việc** (10 điểm):
  - Rõ ràng muốn làm intern/thực tập: 10 điểm
  - Có kinh nghiệm tương tự: 8 điểm
  - Chưa rõ nhưng có tiềm năng: 5 điểm
  - Không phù hợp: 0-3 điểm

- **GPA - Điểm trung bình** (25 điểm):
  - ≥ 3.6: 25 điểm
  - 3.2-3.59: 20 điểm
  - 2.8-3.19: 15 điểm
  - 2.5-2.79: 10 điểm
  - < 2.5/Không có: 5 điểm

- **Address - Vị trí địa lý** (15 điểm):
  - Cùng thành phố lớn: 15 điểm
  - Remote/làm từ xa: 12 điểm
  - Gần/chấp nhận di chuyển: 8 điểm
  - Xa, onsite: 0-5 điểm

- **Level - Trình độ kinh nghiệm** (20 điểm):
  - Có kinh nghiệm thực tế/dự án: 20 điểm
  - Có dự án học tập/cá nhân: 15 điểm
  - Mới bắt đầu nhưng có nền tảng: 10 điểm
  - Chưa có kinh nghiệm: 5 điểm

- **Skill - Kỹ năng liên quan** (30 điểm):
  - Có ≥ 70% kỹ năng yêu cầu: 30 điểm
  - Có 40-69%: 20-25 điểm
  - Có < 40%: 10-15 điểm
  - Không liên quan: 0-8 điểm