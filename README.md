# 박진우 | AI Developer

부동산 임장 앱 **싸방팔방**에서 AI 파트를 맡고 있습니다. 현장에서 찍은 사진과 녹음을 받아 얼굴과 번호판을 가리고, 체크리스트와 리포트로 정리하는 기능을 만듭니다. 6명이 한 팀으로 정식 출시를 준비하고 있습니다.

경영정보학을 전공했고, SSAFY에서는 AI 개발과 함께 기획·PM도 맡았습니다. 모델은 직접 비교해 보고 고릅니다. 집현전을 만들 때는 음성 인식 모델 6종을 같은 강의 녹음으로 시험했습니다.

<p>
  <a href="https://parkjinwoo-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-2563EB?style=for-the-badge&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:suhoo1018@naver.com"><img src="https://img.shields.io/badge/Email-03C75A?style=for-the-badge&logo=naver&logoColor=white" alt="Email" /></a>
</p>

## Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://parkjinwoo-portfolio.vercel.app/projects/ssabang"><img src="./assets/ssabangpalbang.jpg" alt="싸방팔방 화면" width="100%" /></a>
      <h3>싸방팔방</h3>
      <p>부동산 현장 답사(임장)를 준비부터 기록, 리포트까지 돕는 모바일 AI 스터디 플랫폼</p>
      <p><b>AI 파트 전담 · 6인 팀</b><br />🚀 모두의 창업 2라운드 통과</p>
      <ul>
        <li>사진 속 얼굴·번호판을 먼저 가린 뒤 분석하는 비식별화 파이프라인</li>
        <li>VLM 체크리스트 추천, 건물 데이터 RAG 챗봇, STT 메모, AI 리포트</li>
        <li>VLM을 BF16에서 FP8로 경량화해 생성 속도 <b>41 → 65 토큰/초</b>, 메모리 <b>17 → 10GB</b></li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" alt="vLLM" />
        <img src="https://img.shields.io/badge/Qwen3_VL-615CED?style=flat-square" alt="Qwen3 VL" />
        <img src="https://img.shields.io/badge/Whisper-412991?style=flat-square" alt="Whisper" />
        <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
      </p>
      <p><a href="https://parkjinwoo-portfolio.vercel.app/projects/ssabang">자세히 보기</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://parkjinwoo-portfolio.vercel.app/projects/jiphyeonjeon"><img src="./assets/jiphyeonjeon.jpg" alt="집현전 화면" width="100%" /></a>
      <h3>집현전</h3>
      <p>실시간 강의 음성을 받아 적어 주제별 노트로 정리하고, 강의 내용에 답하는 AI 강의 노트</p>
      <p><b>AI 파트 담당 · AI 2인</b><br />🏆 SSAFY 공통 프로젝트 우수상</p>
      <ul>
        <li>STT 모델 <b>6종</b>을 같은 강의 음성으로 비교해 선정</li>
        <li>경계 후보에서만 LLM을 불러 90분 강의 호출을 <b>40~80회</b>로 제한</li>
        <li>Redis Streams로 워커가 멈춰도 다시 처리되는 구조 설계</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/BGE_M3-FF9D00?style=flat-square&logo=huggingface&logoColor=white" alt="BGE M3" />
        <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
        <img src="https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis Streams" />
      </p>
      <p><a href="https://parkjinwoo-portfolio.vercel.app/projects/jiphyeonjeon">자세히 보기</a> · <a href="https://github.com/Jirunu/jiphyeonjeon">코드</a></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://parkjinwoo-portfolio.vercel.app/projects/playball"><img src="./assets/playball.jpg" alt="Playball 화면" width="100%" /></a>
      <h3>Playball</h3>
      <p>KBO 경기를 무료로 예측하고, 보상 추첨을 블록체인으로 투명하게 운영하는 야구 팬 플랫폼</p>
      <p><b>기획·PM · AI 개발 리드 · 6인 팀</b></p>
      <ul>
        <li><b>20년 치</b> 시즌 기록은 RAG로, 당일 경기는 프롬프트로 넣는 챗봇</li>
        <li>승패 예측·추천 문장을 막는 <b>2단계 가드레일</b></li>
        <li>AI 서버를 FastAPI 독립 서비스로 분리하고 응답을 <b>7초 이내</b>로 제한</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
        <img src="https://img.shields.io/badge/RAG-6E56CF?style=flat-square" alt="RAG" />
        <img src="https://img.shields.io/badge/Chainlink_VRF-375BD2?style=flat-square&logo=chainlink&logoColor=white" alt="Chainlink VRF" />
      </p>
      <p><a href="https://parkjinwoo-portfolio.vercel.app/projects/playball">자세히 보기</a> · <a href="https://github.com/Jirunu/playball">코드</a></p>
    </td>
    <td width="50%" valign="top">
      <a href="https://parkjinwoo-portfolio.vercel.app/projects/kulture-route"><img src="./assets/kulture-route.jpg" alt="Kulture-Route 화면" width="100%" /></a>
      <h3>Kulture-Route</h3>
      <p>날씨와 위치, 취향에 맞는 문화유산 하루 코스를 짜 주는 AI 여행 서비스</p>
      <p><b>팀장 · 기획 · 백엔드 · AI · 배포</b><br />🏆 SSAFY 1학기 관통 프로젝트 최우수상</p>
      <ul>
        <li>공공데이터, 날씨, 지도 API와 생성형 AI를 엮은 경로 추천</li>
        <li>설문 기반 추천과 AI 해설사 프롬프트 설계</li>
        <li>PythonAnywhere <b>실서버 배포</b>까지 담당</li>
      </ul>
      <p>
        <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
        <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" />
        <img src="https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white" alt="Gemini" />
        <img src="https://img.shields.io/badge/Kakao_Map-FFCD00?style=flat-square&logo=kakao&logoColor=black" alt="Kakao Map" />
      </p>
      <p><a href="https://parkjinwoo-portfolio.vercel.app/projects/kulture-route">자세히 보기</a> · <a href="https://github.com/Jirunu/kulture_route">코드</a></p>
    </td>
  </tr>
</table>

## Skills

| Category | Stack |
| --- | --- |
| **AI** | <img src="https://img.shields.io/badge/LLM-6E56CF?style=flat-square" alt="LLM" /> <img src="https://img.shields.io/badge/RAG-6E56CF?style=flat-square" alt="RAG" /> <img src="https://img.shields.io/badge/VLM-6E56CF?style=flat-square" alt="VLM" /> <img src="https://img.shields.io/badge/STT-6E56CF?style=flat-square" alt="STT" /> <img src="https://img.shields.io/badge/vLLM-30A2FF?style=flat-square" alt="vLLM" /> |
| **Backend** | <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" /> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" /> <img src="https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white" alt="Django" /> |
| **Data** | <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" /> <img src="https://img.shields.io/badge/pgvector-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" /> <img src="https://img.shields.io/badge/Redis_Streams-DC382D?style=flat-square&logo=redis&logoColor=white" alt="Redis Streams" /> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL" /> |
| **Tools** | <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git" /> <img src="https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab" /> <img src="https://img.shields.io/badge/Jira-0052CC?style=flat-square&logo=jira&logoColor=white" alt="Jira" /> <img src="https://img.shields.io/badge/Notion-000000?style=flat-square&logo=notion&logoColor=white" alt="Notion" /> |

## Certificates

| Date | Certificate | Issuer |
| --- | --- | --- |
| 2026.12 | 정보처리기사 | 한국산업인력공단 |
| 2025.10 | 투자자산운용사 | 금융투자협회 |
| 2025.06 | SQLD | 한국데이터산업진흥원 |
| 2025.03 | ADsP | 한국데이터산업진흥원 |

## Awards

| Date | Award | Project |
| --- | --- | --- |
| 2026.12 | 모두의 창업 2라운드 통과 | 싸방팔방 |
| 2026.08 | SSAFY 15기 공통 웹기술 프로젝트 우수상 | 집현전 |
| 2026.06 | SSAFY 15기 1학기 관통 프로젝트 최우수상 | Kulture-Route |

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Jirunu/Jirunu/output/snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/Jirunu/Jirunu/output/snake.svg" alt="GitHub 커밋 기록" width="100%" />
  </picture>
</div>
