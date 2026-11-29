<div align="center">

<img src="./assets/banner.svg" alt="Senty — 트윗의 감성으로 기업을 읽습니다" width="100%"/>

<br/><br/>

<a href="https://senty-phi.vercel.app"><img src="./assets/cta.svg" alt="데모 바로 가기" width="420"/></a>

<br/><br/>

**사람들의 말은 주가보다 먼저 움직일까요?**

<br/>

<img src="https://img.shields.io/badge/Korea%20University-%EC%A7%80%EB%8A%A5%EC%A0%95%EB%B3%B4%20SW%20%EC%95%84%EC%B9%B4%EB%8D%B0%EB%AF%B8%208%EA%B8%B0-8b0029?style=for-the-badge&labelColor=0d1117" alt="Korea University 지능정보 SW 아카데미 8기"/>
<img src="https://img.shields.io/badge/Period-2023.03%20~%202023.06-34a58a?style=for-the-badge&labelColor=0d1117" alt="Period 2023.03 ~ 2023.06"/>

<br/><br/>

<a href="https://senty-phi.vercel.app"><img src="./assets/demo.png" alt="데모 화면 미리보기. 누르면 데모로 이동합니다" width="88%"/></a>

<sub>화면을 누르면 데모로 이동합니다</sub>

</div>

<br/>

## About

**Senty**는 트위터에서 모은 IT 기업 관련 트윗의 감성을 분석하고, 그 결과가 주가 지수와 어떤 상관관계를 갖는지 살펴보는 프로젝트입니다.
고려대학교 지능정보 SW 아카데미 8기 팀 프로젝트로, 데이터 수집부터 모델링, 통계 검증, 대시보드까지 한 흐름으로 만들었습니다.

<br/>

## How it works

<table>
<tr>
<td width="50%" valign="top">
<h3><img src="./assets/icon-chat.svg" width="32" height="32" align="absmiddle" alt=""/>&nbsp;&nbsp;트윗 수집</h3>
IT 기업 관련 트윗을 수집하고 전처리해 데이터베이스에 쌓습니다.
</td>
<td width="50%" valign="top">
<h3><img src="./assets/icon-db.svg" width="32" height="32" align="absmiddle" alt=""/>&nbsp;&nbsp;토픽 모델링</h3>
LDA로 트윗 속 주요 토픽을 뽑아 무엇에 대한 이야기인지 나눕니다.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><img src="./assets/icon-chip.svg" width="32" height="32" align="absmiddle" alt=""/>&nbsp;&nbsp;감성 분류</h3>
RoBERTa 기반 모델로 트윗을 긍정, 부정, 중립으로 분류합니다.
</td>
<td width="50%" valign="top">
<h3><img src="./assets/icon-chart.svg" width="32" height="32" align="absmiddle" alt=""/>&nbsp;&nbsp;상관관계 분석</h3>
감성 점수와 S&P500, NASDAQ100 지수 사이의 Pearson 상관관계를 봅니다.
</td>
</tr>
</table>

<br/>

## Repositories

| 레포 | 설명 | 기술 |
|---|---|---|
| [senty](https://github.com/inisw-8/senty) | 프로젝트 소개와 전체 구조 | Jupyter Notebook |
| [ai-modeling](https://github.com/inisw-8/ai-modeling) | LDA 토픽 모델링, RoBERTa 감성 분석 | PyTorch, Gensim, Transformers |
| [data-gathering](https://github.com/inisw-8/data-gathering) | 트윗 수집과 전처리 | snscrape, SQLAlchemy |
| [web-server](https://github.com/inisw-8/web-server) | REST API 백엔드 | FastAPI, Uvicorn |
| [frontend](https://github.com/inisw-8/frontend) | React 대시보드 원본 | React, Vite, Tailwind |
| [senty-frontend](https://github.com/inisw-8/senty-frontend) | 배포용 프론트엔드 · [데모](https://senty-phi.vercel.app) | React, Recharts |
| [our-efforts](https://github.com/inisw-8/our-efforts) | R&D 실험 기록 | Jupyter Notebook |

<br/>

## Milestones

| 날짜 | 내용 |
|---|---|
| 2023.06.21 | **장려상** · 고려대학교 지능정보 SW 아카데미 |

<br/>

<div align="center">

<img src="./assets/divider.svg" width="100%" alt=""/>

<sub>Team Senty · Korea University INISW Academy 8th</sub>

</div>
