## 이종열 · AI 서비스 개발자

상담 기록과 주행 영상을 분석해 사용자가 확인할 내용을 짚어 주는 웹 서비스를 만듭니다.

<img src="assets/stack.svg" width="284" alt="Python · FastAPI · React">

<table>
  <tr>
    <td width="50%" align="center" valign="middle">
      <a href="https://github.com/hamhj7694/AIXTeamProject2"><img src="assets/csr-questions.png" width="63%" alt="CSR 발표 당시 화면에서 AI가 송금 요청 이유를 확인할 질문을 추천하는 모습"></a>
    </td>
    <td width="50%" align="center" valign="middle">
      <a href="https://github.com/jongyeol-lee/dashcam-road-anomaly"><img src="assets/road-detection.jpg" width="100%" alt="주행 영상에서 거북등 균열로 의심되는 영역을 노란색 상자로 표시한 탐지 결과"></a>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/hamhj7694/AIXTeamProject2">CSR · 보이스피싱 상담 지원</a></strong> · 팀
      <p>통화 기록을 바탕으로 은행 상담원에게 다음 질문을 추천하는 API를 개발하고 팀장과 함께 개선했습니다.</p>
      <a href="https://github.com/hamhj7694/AIXTeamProject2/pull/59">질문 추천과 상담 화면 연동</a>
    </td>
    <td width="50%" valign="top">
      <strong><a href="https://github.com/jongyeol-lee/dashcam-road-anomaly">블랙박스 도로 파손 탐지</a></strong> · 개인
      <p>YOLO11n으로 파손 의심 구간을 찾고, 대표 장면을 누르면 원본 영상의 해당 시점으로 이동하도록 구현했습니다.</p>
      <a href="https://github.com/jongyeol-lee/dashcam-road-anomaly/blob/main/docs/experiments/part6_service_integration_validation.md">36초 후방 영상 검증 기록</a>
    </td>
  </tr>
</table>

<sub>왼쪽은 CSR 프로젝트 발표 당시 화면입니다. 오른쪽은 도로 파손 탐지 결과입니다.</sub>

**다른 프로젝트**　 [보이스피싱 피해 분석 대시보드](https://github.com/hamhj7694/AIXTeamProject1)　·　[AI Study Assistant · PDF 질의응답](https://github.com/jongyeol-lee/AI-Study-Assistant)

<details>
<summary>프로젝트별 기여와 검증 결과 보기</summary>

- **CSR · 팀** — 팀에서 AI 분석을 담당하는 FastAPI 서버를 처음 구축했습니다. 새 메시지가 도착한 뒤 이전 대화에 대한 AI 답변이 뒤늦게 저장되는 문제를 다뤘습니다. AI가 추출한 정보와 상담원이 확인한 사실을 구분하도록 응답 규칙도 보완했습니다. [수정 내역](https://github.com/hamhj7694/AIXTeamProject2/pull/60)
- **블랙박스 도로 파손 탐지 · 개인** — 같은 유형의 연속 탐지를 묶어 React 화면에서 검토할 수 있게 했습니다. 로컬에서 후방 영상 한 편(36초)을 분석해 탐지 박스 49개를 검토 구간 13개로 정리했습니다. [검증 기록](https://github.com/jongyeol-lee/dashcam-road-anomaly/blob/main/docs/experiments/part6_service_integration_validation.md)
- **보이스피싱 피해 분석 대시보드 · 팀** — 경찰청·우체국 데이터 전처리와 가설검정, Streamlit 대시보드 구현을 맡았습니다. 우체국 피해 사례 106건 중 고액 피해 12건도 실제 사례일 수 있어 분석에 포함하고, 평균 피해액(약 4,557만 원)과 중앙값(900만 원)을 함께 표시했습니다. [이상치 검토 코드](https://github.com/hamhj7694/AIXTeamProject1/commit/c97e1600b28599b6708db51841de8d85ab36257e) · [피해 현황 화면](https://github.com/hamhj7694/AIXTeamProject1/commit/ebc26487898ce6a37ad0149c3b6f128c8ad65156)
- **AI Study Assistant · 개인** — 강의 내용은 PDF에서 찾고 최신 정보가 필요하면 웹을 검색하도록 구현했습니다. 같은 PDF를 다시 올리면 SHA-256으로 파일을 식별해 기존 Chroma 검색 인덱스를 재사용합니다. [검색 방식 선택](https://github.com/jongyeol-lee/AI-Study-Assistant/blob/main/app/router.py) · [문서 캐시 구현](https://github.com/jongyeol-lee/AI-Study-Assistant/blob/main/app/vector_store.py)

</details>
