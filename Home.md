전제는 LLM이 사내망에서 REST API 형태 혹은 Python 함수로 호출 가능하다고 가정한 형태입니다.

1. 디렉토리 구조 예시
./meeting_notes/
├── week1.txt
├── week2.txt
├── week3.txt
├── week4.txt
└── week5.txt
2. 파이썬 코드
import os
import json
import glob
from datetime import datetime

# LLM 호출 함수 - 사내 환경에 맞게 교체
def summarize_with_llm(text, week):
    prompt = f"""
    다음은 {week} 주차의 회의록입니다. 주요 논의 내용, 결정사항, 후속조치를 요약해 주세요.
    회의록:
    {text}
    
    출력 형식 예시:
    {{
        "week": "{week}",
        "summary": "...",
        "key_decisions": ["..."],
        "action_items": ["..."]
    }}
    """
    # 여기를 실제 LLM 호출 함수로 대체하세요
    # 예: Llama API endpoint 호출 등
    dummy_response = {
        "week": week,
        "summary": f"{week} 요약 내용 (예시)",
        "key_decisions": [f"{week} 결정사항 1", f"{week} 결정사항 2"],
        "action_items": [f"{week} 후속조치 1", f"{week} 후속조치 2"]
    }
    return dummy_response

# 회의록 디렉토리 경로
meeting_dir = "./meeting_notes"
output_path = "./meeting_summary_db.json"

# 주차별 회의록 읽고 요약
summary_db = []

for txt_file in sorted(glob.glob(os.path.join(meeting_dir, "week*.txt"))):
    week_name = os.path.basename(txt_file).replace(".txt", "")
    with open(txt_file, 'r', encoding='utf-8') as f:
        text = f.read()
    
    result = summarize_with_llm(text, week_name)
    summary_db.append(result)

# 요약된 내용 저장
with open(output_path, 'w', encoding='utf-8') as f:
    json.dump(summary_db, f, indent=2, ensure_ascii=False)

print(f"요약 완료! 결과 파일: {output_path}")
3. 출력 예시 (meeting_summary_db.json)
[
  {
    "week": "week1",
    "summary": "week1 요약 내용 (예시)",
    "key_decisions": ["week1 결정사항 1", "week1 결정사항 2"],
    "action_items": ["week1 후속조치 1", "week1 후속조치 2"]
  },
  ...
]
4. 다음 단계
실제 사내망 LLM 호출 부분(summarize_with_llm)을 API 연동 또는 로컬 모델 인터페이스로 바꾸면 실사용 가능
요약 형식(JSON structure)은 필요에 따라 변경 가능
추가로 DB에 저장하고 싶다면 sqlite3, PostgreSQL, 혹은 pandas.to_csv() 등으로 확장 가능
혹시 LLM 호출 방식이 REST API인지, 로컬 CLI 기반인지, 혹은 Python 라이브러리 연동인지 알려주시면 그에 맞게 코드를 수정해드릴 수 있어요.
또한, 요약 형식을 노션/엑셀/HTML 등으로 바꾸는 것도 가능합니다. 원하시면 알려주세요!