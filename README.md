# 카페인·수면 기록 및 분석 앱

## 실행
```bash
pip install -r requirements.txt
streamlit run caffeine_app.py
```

## Streamlit Community Cloud 배포
GitHub 저장소의 `caffeine_app.py`, `requirements.txt`, `README.md`를 최신 파일로 교체한 뒤 커밋·푸시하고 Streamlit 앱을 재배포하세요.

## 이번 수정
- 음료 종류를 바꾸거나 새 행을 추가했을 때 기본 카페인 함량을 자동으로 채웁니다.
- 콜라 기본값은 355 mL당 34 mg입니다.
- 기본 함량이 비어 있어도 합계 및 3단계 분석에서 음료별 기본값을 적용합니다.
- 편집기 위젯 키를 변경해 이전 배포의 저장된 편집 상태가 섞이지 않게 했습니다.

확인 예시: 에너지음료 5캔(80 mg/캔) + 콜라 5캔(34 mg/캔) = 총 570 mg.
