# 이종열 (Jongyeol Lee) · AI 서비스 개발자

Python과 FastAPI로 AI 분석 결과를 사람이 확인하고 판단할 수 있는 웹 서비스를 만듭니다. 보이스피싱 상담에서는 어떤 정보가 확인된 사실인지, 블랙박스 영상에서는 어느 구간을 다시 봐야 하는지에 집중했습니다.

## 대표 프로젝트

### [CSR · 보이스피싱 대응을 위한 상담 지원 서비스](https://github.com/hamhj7694/AIXTeamProject2) · 팀

은행 담당자가 통화 기록을 바탕으로 다음 질문을 정할 수 있도록 FastAPI 기반 AI API를 초기 구축하고 팀장과 함께 개선했습니다. 새 메시지가 들어온 뒤 이전 대화에 대한 AI 답변이 뒤늦게 저장되는 문제를 다뤘고, AI가 추출한 정보를 확정된 사실과 구분하도록 응답 규칙을 보완했습니다.

[담당자 질문 추천과 상담 화면 연동 PR](https://github.com/hamhj7694/AIXTeamProject2/pull/59) · [이전 응답 저장 방지와 답변 근거 개선 PR](https://github.com/hamhj7694/AIXTeamProject2/pull/60)

### [블랙박스 영상으로 도로 파손 의심 구간 찾기](https://github.com/jongyeol-lee/dashcam-road-anomaly) · 개인

운전자가 파손 지점을 따로 촬영하지 않아도 주행 영상에서 의심 구간을 찾을 수 있도록 YOLO11n을 학습하고 FastAPI와 React로 검토 화면을 구현했습니다. 같은 유형의 연속 탐지를 묶어 대표 장면에서 원본 영상으로 이동할 수 있게 했습니다. 로컬에서 검증한 36초 후방 영상 한 편에서는 탐지 박스 49개가 검토 구간 13개로 정리됐습니다.

[영상 업로드부터 원본 장면 재생까지 검증한 기록](https://github.com/jongyeol-lee/dashcam-road-anomaly/blob/main/docs/experiments/part6_service_integration_validation.md)

### [보이스피싱 피해 데이터 분석과 ML 위험 탐지 대시보드](https://github.com/hamhj7694/AIXTeamProject1) · 팀

경찰청·우체국 데이터 전처리와 가설검정, Streamlit 대시보드 구현을 담당했습니다. 우체국 피해 사례 106건에서 평균 피해액은 약 4,557만 원, 중앙값은 900만 원이었습니다. 고액 피해 12건이 통계상 이상치 후보에 해당했지만 실제 피해일 수 있어 표본에 유지하고, 평균과 중앙값을 함께 표시했습니다.

[분석 대상 선정과 이상치 검토 코드](https://github.com/hamhj7694/AIXTeamProject1/commit/c97e1600b28599b6708db51841de8d85ab36257e) · [피해 현황 화면 구현](https://github.com/hamhj7694/AIXTeamProject1/commit/ebc26487898ce6a37ad0149c3b6f128c8ad65156)

### [AI Study Assistant · PDF 질의응답과 웹 검색](https://github.com/jongyeol-lee/AI-Study-Assistant) · 개인

강의 자료에 관한 질문은 PDF에서 관련 문단을 검색하고 최신 정보가 필요한 질문은 웹 검색으로 연결하는 Streamlit 앱을 구현했습니다. 같은 파일을 다시 올릴 때 임베딩을 반복 생성하지 않도록 SHA-256으로 파일을 식별하고 Chroma 검색 인덱스를 재사용했습니다. 텍스트를 추출할 수 없는 이미지형 PDF에는 지원 범위를 안내합니다.

[질문 분기 코드](https://github.com/jongyeol-lee/AI-Study-Assistant/blob/main/app/router.py) · [문서 캐시 구현](https://github.com/jongyeol-lee/AI-Study-Assistant/blob/main/app/vector_store.py)
