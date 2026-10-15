---
title: Adobe Brand Visibility의 새로운 기능
description: LLM Optimizer가 Adobe 최적화와 Semrush 시장 인텔리전스를 통합하는 Adobe Brand Visibility로 거듭난 방법을 알아보고 새로운 기능과 변경된 이름, 그대로 유지되는 사항을 확인해 보십시오.
feature: Onboarding
jira: KT-22200
autotag-review: '2026-07-30T20:08:00.803Z'
TQID: 'https://experienceleague.adobe.com/6U9z42S6oCyMI3Jg8rgUGmpbTxgaOw10jAe7HyaC9l8'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: "Brand Visibility"
usetq: true
feature_v2:
  - id: a080bb92-ba2a-4e53-ba60-f5184d1a9e9a
    internal-label: Getting started
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
source-git-commit: 996d3f49558b5955667946722be051805039634f
workflow-type: tm+mt
source-wordcount: '459'
ht-degree: 100%
---

# Adobe Brand Visibility의 새로운 기능

LLM Optimizer에서 Adobe의 최적화 기능과 Semrush의 시장 인텔리전스를 단일 워크플로로 결합한 Adobe Brand Visibility로 어떻게 새롭게 거듭났는지 알아봅니다. 고객은 이제 AI 가시성 격차가 어디에 있는지 아는 것에서부터 브랜드 가시성을 개선하는 기회에 우선순위를 지정하고 최적화 배포에 이르기까지 모든 과정을 원활하게 이어 나갈 수 있습니다.

>[!VIDEO](https://video.tv.adobe.com/v/3496520/?captions=kor&learn=on){transcript=true}

## 자주 묻는 질문

다음은 LLM Optimizer에서 Adobe Brand Visibility으로의 전환에 관한 가장 일반적인 질문(예: 로그인하는 곳에서부터 지표가 어떻게 바뀌는지 등)에 대한 빠른 답변입니다.

### Adobe Brand Visibility에는 어디서 로그인합니까?

체험판 또는 유료 계정이 있는 경우 Adobe ID로 abv.adobe.com에 로그인하십시오.

### 계정 없이 Adobe Brand Visibility를 사용해 볼 수 있는 방법이 있습니까?

예 - 로그인이 필요하지 않은 play.bv.now에서 공개 데모를 탐색할 수 있습니다.

### LLM Optimizer에서 추적하던 지표 중 Adobe Brand Visibility에서 변경되는 것이 있습니까?

이름이 변경된 지표 두 개가 있습니다.

이제 가시성 점수를 브랜드 가시성이라고 하며 브랜드가 언급되는 빈도만으로 측정됩니다. 이전에는 점수에 인용, 위치, 감정도 반영되었습니다. 수치가 달라 보일 수 있으나 AI 존재의 변화를 반영하는 것이 아니라 언급 횟수에만 초점을 맞춘 더욱 명확한 지표입니다.

인기도 표시기가 이제 토픽 볼륨으로 개선되었습니다. 높음/중간/낮음과 같은 추정치 대신 실제 검색 수요가 표시됩니다.

### Adobe Brand Visibility에 새로운 지표가 있습니까?

예. 이제 Adobe Brand Visibility는 AI 답변에서 웹 사이트가 소스로 사용되는 빈도를 반영하는 소스 가시성 지표를 추적합니다.

### 내 언급 점유율 수치가 달라 보입니까?

예, 다를 수 있습니다. 이제 언급 점유율은 검색 수요 및 순위 위치로 가중 계산된 가시성을 반영합니다. 즉, 단순한 언급량보다 트래픽 중심으로 측정합니다.

<!--
### Do my mentions or citation counts look different?

No. Your existing Brand Mentions metric is now called Mentions, and your existing Citations metric keeps its name. Both continue to use the same methodology as before - each response is counted once if your brand is mentioned or your website is cited.
-->

### 나의 기존 기회에 변경 사항이 있습니까?

아니요. 현재 LLM Optimizer에서 제공되는 모든 기능은 Adobe Brand Visibility에서도 정확히 동일하게 계속 작동하며, 기회, 식별 및 배포 프로세스도 동일합니다.

### 최적화 측정에는 얼마나 걸립니까?

2주 정도 걸립니다. 시즌은 보고된 결과에 영향을 미치지 않는다는 점에 유의해야 합니다. 이 방법론은 웹 사이트 트래픽이나 페이지 인기도가 아닌 고정된 프롬프트 세트의 성능을 측정합니다. 같은 프롬프트는 배포 전후로 평가됩니다.

### 영향 측정 엔진이 최적화 영향을 측정하는 방법은 무엇입니까?

특정 URL에 대해 콘텐츠 가시성 복구와 같은 지원되는 기회를 배포하면 엔진은 해당 URL에 대한 사용자 정의 측정 프롬프트를 자동으로 생성합니다. 엔진은 이러한 프롬프트를 사용하여 기준을 설정하고 일정 기간에 걸쳐 동일한 프롬프트를 다시 실행하여 AI 응답의 변경 내용을 추적합니다.