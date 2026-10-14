---
title: 릴리스 정보
description: 각 릴리스의 새로운 기능, 개선 사항 및 버그 수정 사항을 포함하여 Adobe Brand Visibility에 대한 릴리스 정보를 검토하십시오.
autotag-review: '2026-09-04T18:57:21.759Z'
TQID: 'https://experienceleague.adobe.com/Is6-9GeRsgT-OURiwEVBQw7dktz0DpBGgs4OIrWbUKc'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: c898dfb2-0885-42fb-b2af-b2d756752646
    internal-label: Best practices
  - id: ce425a62-d677-4226-bccd-fea5dcf04388
    internal-label: Prompt management
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
topic_v2:
  - id: c2be0313-b3ae-45e0-b454-d20bf54b23f2
    internal-label: Measurement
  - id: cc72dcf1-72e1-48cc-b434-e7c27d62d67c
    internal-label: Accessibility
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: f8667931-f646-4dd3-af2a-b9d0cb8098ad
    internal-label: Taxonomy
source-git-commit: 949dd9469d14fc81a231996fbec702a42bca5a18
workflow-type: tm+mt
source-wordcount: '3369'
ht-degree: 95%
---

# 릴리스 정보

Adobe Brand Visibility은 새로운 기능, 개선 사항 및 버그 수정으로 정기적으로 업데이트됩니다. 아래 릴리스 노트를 검토하여 각 릴리스에서 변경된 사항을 알아보십시오.

## 2026-10-09

**새로운 기능:**

* **브랜드 클레임**
  * **모든 클레임에서 검색** - Brand Claims에서는 모든 클레임 목록에서 클레임 텍스트를 검색하고, 개수, 필터 및 페이지 매김이 동기화되어 있으므로 특정 클레임으로 바로 이동할 수 있습니다.
* **AI 가시성**
  * **추적하기 전에 프롬프트 선택** - AI Visibility에서 주제를 추적할 때 이제 모든 프롬프트를 자동으로 추가하는 대신 추가할 개별 프롬프트를 선택할 수 있으므로 추적은 원하는 프롬프트만 포함합니다.
* **프롬프트 전략**
  * **보다 안전한 제안 작업** - [프롬프트 전략] 제안 카드에서 [모두 추적]이 [취소] 앞에 표시되므로 실수로 제안을 취소할 가능성이 줄어듭니다.
* **프롬프트 라이브러리**
  * **더 명확한 백그라운드 진행 상황** - 작업이 백그라운드에서 계속 진행되는 동안 프롬프트 가져오기, 쓰기 및 삭제에 더 안정적인 상태가 표시되므로 변경 내용이 아직 처리 중인지 또는 완료되었는지 여부를 알 수 있습니다.
  * **보다 안전한 프롬프트 삭제** - 이제 삭제 확인 시 내역 데이터가 영구적으로 제거된다는 경고가 표시되며, 다시 디자인된 피드백 카드를 통해 삭제 이유를 선택적으로 설명할 수 있습니다. 그러면 확인하기 전에 포기하는 내용을 알 수 있습니다


## 2026-10-03

**새로운 기능:**

* **AI 가시성**
  * **명시적 월별 스냅샷** - 자동으로 이동하는 날짜 범위 대신 월 선택기가 도입되었습니다. 전월 대비 KPI 비교와 현재 월의 &#39;데이터 집계 기준일&#39; 표시기가 제공되므로 선택한 기간과 실제 데이터 산출 기준이 일치합니다.
* **에이전틱 트래픽 및 참조 트래픽**
  * **사용자 지정 날짜 범위 유지** - 일주일 중 일부 날짜만 선택한 경우에도 사용자 지정 주간 날짜 범위가 새로 고침 및 공유 URL에서 그대로 유지되므로 공유 링크를 열면 선택한 날짜가 정확하게 표시됩니다.
* **기회 및 기회 작업 영역**
  * **더 명확해진 최적화 확인** - 실험의 URL 목록에서 최적화된 페이지에는 녹색 확인 표시가 나타나고, 최적화 여부가 확인되지 않은 페이지에는 HTTP 상태 코드와 함께 주황색 경고가 표시되므로 추가 조치가 필요한 페이지를 확인할 수 있습니다.

### 버그 수정

* 삭제된 경쟁사가 AI 가시성에 계속 표시되던 문제를 수정했습니다. 이제 지표를 새로 고치는 동안 로딩 오버레이가 표시되며, 삭제된 경쟁사는 시장 비교 및 과거 비교에서 즉시 사라집니다.
* 에이전틱 트래픽 및 참조 트래픽 대시보드에서 현재 사용 가능한 데이터 대신 오래된 주간 데이터로 되돌아가거나 예기치 않게 사용자 지정 주를 선택하던 문제를 수정했습니다.
* 경쟁사 도메인이 누락되면 프롬프트 전략 기능이 완전히 중단되던 문제를 수정했습니다.
* 오래된 다운로드 링크로 인해 기회 작업 영역에서 콘텐츠 차이 미리보기가 실패하던 문제를 수정했습니다. 이제 원본 파일이 누락된 경우 이를 알려 줍니다.
* 원본 콘텐츠가 변경되거나 Last-Modified 헤더가 누락되면 배포된 최적화 항목이 &quot;최적화되지 않음&quot;으로 표시되던 문제를 수정했습니다. 이제 설명이 포함된 경고와 함께 &quot;최적화됨&quot; 상태가 유지됩니다.
* 여러 현지화 문제를 수정했습니다.

## 2026-09-26

**새로운 기능:**

* **브랜드 클레임**

  * 보고서 수준 피드백 – 이제 브랜드 클레임 보고서, 클레임 클러스터 또는 상위 클레임/모든 클레임 목록의 인라인에서 특정 클레임에 대해 &#39;좋아요&#39;/&#39;싫어요&#39;를 표시하고 댓글을 달아 평가할 수 있으므로 노출되는 클레임이 시간이 지남에 따라 더 정확하게 표현됩니다.

* **AI 가시성**

  * 지속적인 모델 선택 – 이제 선택한 AI 모델이 AI 가시성, 프롬프트 연구, 경쟁 업체 연구 탭에 그대로 적용되므로 보기를 전환할 때마다 해당 모델을 다시 선택하지 않아도 됩니다.

  * 루트 도메인 데이터 표시기 – AI 가시성 및 월별 대상자 수에서 하위 도메인 또는 하위 폴더를 선택하면 &#39;루트 도메인 데이터&#39; 배지가 표시되므로 루트 수준 수치를 선택 항목으로 범위가 지정된 데이터로 오해할 일이 없습니다.

* **URL 관리자**

  * 다중 모델 플랫폼 필터 – 이제 플랫폼 필터가 &#39;모든 모델&#39; 보기와 함께 다중 선택을 지원하므로 모델 간 인용 동작을 비교할 수 있습니다.

  * 인용 세부 정보의 플랫폼 로고 – 인용 세부 사항 보기에는 코드 목록 대신 각 AI 플랫폼의 로고가 표시되므로 인용 소스를 한눈에 파악할 수 있습니다.

  * 인용된 URL의 오프사이트 기회 – 이제 URL 관리자의 인용 목록에 표시된, AI 플랫폼에서 인용한 제3자 URL에 일치하는 오프사이트 기회에 연결되는 최적화 배지가 표시되므로 격차를 개별적으로 찾아내는 대신 격차를 기반으로 직접 조치를 취할 수 있습니다.

* **에이전틱 트래픽**

  * Meta AI 및 GitHub Copilot 플랫폼 – 이제 에이전틱 트래픽 플랫폼 필터에서 두 플랫폼을 모두 선택할 수 있으므로 해당 트래픽이 &#39;기타&#39; 버킷에 포함되는 대신 올바르게 귀속됩니다.

* **프롬프트 전략**

  * 선택 사항 무시 이유 – 이제 프롬프트 제안에서 제안된 프롬프트를 무시할 때 그 이유를 입력할 수 있으므로 거부된 것과 동일한 프롬프트를 반복해서 제안하는 대신 향후 제안을 더 정확하게 보정합니다.

  * 온디맨드 Search Console 새로 고침 – 일정을 기다리지 않고 프롬프트 제안에서 온디맨드로 새로운 GSC 데이터 세트를 가져오고 하드코딩된 &#39;10분&#39; 대신 정확한 쿨다운 타이머를 제공합니다.

* **프롬프트 라이브러리**

  * 무제한 태그 중첩 – 이제 프롬프트 라이브러리의 태그 필터 및 선택기(CSV 태그 가져오기/내보내기 포함)에서 사용자 정의 태그가 임의의 깊은 중첩을 지원하므로 도구 구조로 인해 분류법이 제한되지 않습니다.

* **기회 및 기회 작업 영역**

  * 라이브러리에 실험 프롬프트 추가 – 실험 성과 보고서에서 인용률 상승도가 검증된 프롬프트를 프롬프트 라이브러리로 즉시 승격하므로 우수성이 검증된 프롬프트가 일회성 보고서에 매몰되지 않고 재사용됩니다.

  * 진행 중인 최적화 취소 – 실행 중인 GEO 실험을 도중에 취소할 수 있으며 이때 롤백되는 항목을 보여 주는 확인 대화 상자가 표시됩니다. 따라서 잘못된 실험을 중단하기 위해 끝까지 실행하지 않아도 됩니다.

  * 콘텐츠 기회 CSV 내보내기 – 이제 FAQ, 가독성, 요약, TOC 기회 섹션에서 제안 수준의 CSV를 내보내므로 앱 외부에서 권장 사항을 분석하거나 공유할 수 있습니다.

**버그 수정:**

* 조직을 전환할 때 잘못된 조직의 데이터가 일시적으로 나타날 수 있는 사례를 수정했습니다.

* 높이가 낮은 창이나 모바일 환경에 최적화된 높이의 창에서 필터 팝오버 적용 버튼이 화면 밖에서 렌더링되는 문제를 수정했습니다.

* 여러 지역화 수정 사항입니다.

* 체험판 제한 기회 카드가 잠금 상태로 표시되는 대신 완전히 흐리게 표시되는 문제를 수정했습니다. 따라서 체험판 고객은 업그레이드하기 전에 잠금 해제할 수 있는 기능을 확인할 수 있습니다.

* 태그 생성, 이름 변경, 삭제 작업 시 서버에 일시적인 문제가 발생할 경우 이제 사용자가 수동으로 재시도해야 하는 오류 메시지를 표시하는 대신 해당 작업이 자동으로 재시도됩니다.

* 적용 범위 격차 프롬프트 권장 사항이 잘못된 데이터 소스에서 로드되고 빈 항목으로 표시되는 문제를 수정했습니다.

* 하위 폴더를 기반으로 추적되는 브랜드의 범위를 상위 도메인의 데이터까지 포함하도록 잘못 지정하여 제품군별 브랜드의 가시성을 과장하거나 잘못 귀속시키는 문제를 수정했습니다.

## 2026-09-19

**새로운 기능:**

* **유료 고객을 위한 얼리 액세스의 사용자 정의 태그** – 대량 작업 기반의 사용자 정의 태그를 통해 유료 고객은 도구의 기본 카테고리 대신 자체 분류법에 따라 대규모의 프롬프트 라이브러리를 구성할 수 있습니다.
* **에이전틱 및 참조 트래픽의 다중 선택 플랫폼 필터** – 두 대시보드에서 한 번에 두 개 이상의 플랫폼별로 필터링합니다.

**버그 수정:**

* 브랜드 클레임 지역화 문제를 수정했습니다.

## 2026-09-12

**새로운 기능:**

* **체험판 고객을 위한 온디맨드 브랜드 클레임** – 체험판 고객이 브랜드 클레임 실행을 직접 트리거할 수 있습니다.
* **프롬프트 라이브러리 CSV 내보내기의 소스 열** – 이제 프롬프트 내보내기에 기본 소스 값이 직접 포함되므로 다운스트림 분석을 수행하는 고객은 앱을 상호 참조하지 않고도 프롬프트의 출처를 확인할 수 있습니다.
* **확장된 에이전틱 봇 분류** – 이제 새로 식별된 여러 봇이 분류되고 &#39;연구&#39;가 &#39;챗봇&#39;으로 병합되므로 에이전틱 트래픽 보고가 방문 횟수를 포괄적인 버킷에 일괄적으로 포함시키는 대신 올바르게 귀속시킵니다.

**버그 수정:**

* 시장 비교 &#39;언급됨&#39; 열에 실제로 언급된 브랜드 대신 항상 정적 횟수가 표시되어 고객이 잘못된 경쟁 업체 데이터를 보게 되는 문제를 수정했습니다.
* 개요 감정 차트가 언급 횟수 대신 프롬프트 횟수로 플로팅되는 문제를 수정했습니다.
* 분류법 마이그레이션 후 GSC 프롬프트 카드가 자동으로 누락되어 일부 고객이 이유도 모른 채 프롬프트가 누락되는 현상을 겪는 문제를 수정했습니다.
* 오류 페이지 국가 필터에서 전체 국가 이름 대신 원시 코드가 표시되는 문제를 수정했습니다.
* 하위 경로 사이트가 도메인 루트에서 CDN/Analytics 설정을 상속받는 대신 해당 설정을 완료하라는 메시지를 표시하는 문제와 이와 관련 있는 고착된 스피너 버그를 수정했습니다.
* 브랜드 존재감 인용 KPI가 유효한 기본 인용이 있음에도 불구하고 0으로 표시되어 고객이 자체 콘텐츠가 전혀 인용되지 않고 있다고 생각할 수 있는 문제를 수정했습니다.

* 상위 URL 성과자 설명에 실수 대신 항상 10이라는 하드코딩된 숫자로 표시되는 문제를 수정했습니다.

## 2026-09-02

**새로운 기능:**

* **브랜드 클레임** – 브랜드가 AI 생성 응답에 노출되는지 여부를 파악하는 것에서 나아가 AI 시스템이 실제로 브랜드에 대해 어떻게 말하고 있는지 파악합니다. 브랜드 클레임은 브랜드를 중심으로 형성되고 있는 인식을 보여 주고 가장 중요한 인식을 강조하며 이러한 인식에 영향을 미치고 있는 소스를 표시합니다. 이를 기반으로 내러티브를 주도하는 요인을 이해하고 이러한 인사이트를 전략과 기회로 전환하여 브랜드가 AI 경험에서 표현되는 방식을 강화할 수 있습니다.

## 2026-08-20

**새로운 기능:**

* **결제 고객에 대한 단순화된 언급 및 인용 지표** - 지표 **언급이 있는 응답** 및 **인용이 있는 응답**&#x200B;의 이름이 **언급** 및 **인용**&#x200B;으로 변경됩니다. 개별 발생 카운트는 보다 간단한 응답 기반 카운트를 위해 제거됩니다.

## 2026-08-04

**새로운 기능:**

* **이제 Adobe Brand Visibility을 일반적으로 사용할 수 있습니다.** - LLM Optimizer이 통합 엔터프라이즈 워크플로를 통해 Adobe Brand Visibility으로 브랜딩됩니다. [Adobe Brand Visibility의 새로운 기능](/help/overview/whats-new.md)을 참조하십시오.
* **[AI 가시성](/help/dashboards/ai-visibility.md)** - Semrush Enterprise AIO 데이터 기반의 경쟁력 있는 벤치마킹을 활용한 AI 검색 전반에 걸친 실시간 브랜드 존재감입니다.
* **셀프서비스 브랜드 및 도메인 온보딩** - 여러 브랜드를 유료 고객으로 관리하거나 단일 도메인을 체험판 사용자로 관리합니다. [빠른 시작](/help/overview/quick-start.md)을 참조하십시오.
* **프롬프트 전략** - Semrush, Google Search Console, 가상 페르소나 및 인용 시도에서 가져온 영향력이 큰 프롬프트입니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.
* **[브랜드 존재감](/help/dashboards/brand-visibility-overview.md)** - 시장 점유율, 브랜드 가시성 및 소스 가시성 지표를 지속적으로 모니터링합니다.
* **[기회 작업 영역](/help/dashboards/opportunities/opportunity-workspace.md)** - 배포 추적 및 라이프사이클 관리를 통해 최적화 전략을 구성합니다.
* **[영향 측정 엔진](/help/dashboards/opportunities/impact-measurement-engine.md)** - 인용률 변화를 추적하여 콘텐츠 가시성 복구 최적화의 효과를 측정합니다.

## 2026-08-01

**새로운 기능:**

* 업그레이드된 [AI 가시성](/help/dashboards/ai-visibility.md), 프롬프트 전략, 브랜드 존재감 지표 및 [기회 작업 영역](/help/dashboards/opportunities/opportunity-workspace.md) 기능과 함께 8월 3일에 Adobe Brand Visibility 출시를 발표했습니다.

## 2026-06-05

**새로운 기능:**

* **[참조 트래픽](/help/dashboards/referral-traffic.md) 인사이트 개선 사항** - 이제 모델 및 플랫폼 변경 사항이 5월 7일 ChatGPT 연결 업데이트에 대한 마커를 포함하여 세로 마커 및 마우스로 가리키면 툴팁으로 시각화됩니다.
* **[Edge에서 최적화](/help/dashboards/optimize-at-edge/overview.md): 클라우드 지원** - 콘텐츠 최적화 워크플로에서 클라우드 모델을 지원합니다.
* **CDN 온보딩 개선 사항** - WAF로 보호된 도메인이 있는 [AEM Cloud Service 관리 CDN](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md)에 대해 빠른 지원이 확장되었으며 1번의 클릭으로 온보딩할 수 있습니다.

## 2026-05-22

**새로운 기능:**

* **미리 보기 모드 개선 사항** - 잠긴 [기회](/help/dashboards/opportunities-overview.md)는 모든 기회 유형에 대한 경험 미리 보기를 표시합니다.
* **PDF 내보내기 확장** - 이제 [Reddit](/help/dashboards/opportunities/reddit-sentiment-analysis.md), [YouTube](/help/dashboards/opportunities/youtube-sentiment-analysis.md) 및 [인용된 분석](/help/dashboards/opportunities/cited-sentiment-analysis.md) 기회에 PDF 내보내기를 사용할 수 있습니다.
* **프롬프트 전략 체크리스트** - CDN, Google 검색 콘솔, 웹 분석, 수동 프롬프트 업로드 및 프롬프트 제안에 대한 5단계 안내 설정입니다. [빠른 시작](/help/overview/quick-start.md)을 참조하십시오.
* **[고객 구성](/help/dashboards/customer-configuration.md) 개선 사항** - CSV 업로드 중 자동 브랜드 시장 추가, 새 CSV 미리 보기 단계 및 [BYOCDN 로그 전달](/help/overview/log-forwarding/log-forwarding-overview.md)을 위한 AWS 지역 선택입니다.

## 2026-05-09

**새로운 기능:**

* **[Google Analytics 통합](/help/dashboards/google-analytics-integration.md)** - 이제 유료 고객이 [참조 트래픽](/help/dashboards/referral-traffic.md)을 측정할 수 있습니다.
* **[브랜드 존재감](/help/dashboards/brand-visibility-overview.md) 개선 사항** - 이제 감정 이동자에 지역 열이 포함되며, 인사이트 테이블은 지표 값으로 재정렬되며, 시장 경향 범례가 필터링되고, 데이터 중단 기간이 시각화됩니다.
* **[기회](/help/dashboards/opportunities-overview.md): CSV 내보내기** - URL 및 사용자 에이전트별로 그룹화된 4xx/5xx/403 오류 기회 데이터를 내보냅니다.

## 2026-04-25

**새로운 기능:**

* **브랜드 중심의 환경 개선 사항** - 정렬 가능한 열이 있는 브랜드 목록 보기, 검색 및 인라인 편집이 가능한 카테고리 관리 및 향상된 기본 URL 선택과 온보딩 마법사입니다. [브랜드 중심 환경](/help/overview/quick-start.md#brand-centric-experience)을 참조하십시오.
* **[에이전틱 트래픽](/help/dashboards/agentic-traffic.md) 지원** - OAI-AdsBot 및 Google 액션 에이전트 변형을 포함하도록 봇 분류가 확장되었습니다.
* **Adobe Managed CDN용 Edge에서 최적화** - 이제 UI에서 [AEM Cloud Service Fastly CDN](/help/dashboards/optimize-at-edge/aemcs-managed-cdn.md) 고객을 위해 1번의 클릭 설정을 사용할 수 있습니다.
* **Chrome 확장([Edge에서 최적화](/help/dashboards/optimize-at-edge/overview.md) 유효성 검사기**) - 라우팅 유효성 검사, 장애 조치 헤더 확인 및 사람 트래픽 우회 확인을 위한 확장 기능이 릴리스되었습니다.
* **AI Content Visibility Checker** - 더 명확한 작업 경로, 다음 단계 안내, 다운로드 가능한 보고서 및 공유 가능한 인사이트로 확장 기능이 업데이트되었습니다.
* **[Wikipedia 기회](/help/dashboards/opportunities/wikipedia-analysis.md)** - 성능 벤치마크 및 시각적 표시기를 사용하여 구조화된 PDF로 권장 사항을 내보냅니다.

**버그 수정:**

* [브랜드 존재감](/help/dashboards/brand-visibility-overview.md)에서 자체 소유 인용 개수 중복 제거 및 표시를 수정했습니다.
* [고객 구성](/help/dashboards/customer-configuration.md)에서 브랜드 별칭 및 항목 이름에서 비 ASCII 문자를 처리하는 방법을 수정했습니다.

## 2026-04-03

**새로운 기능:**

* **브랜드 중심 경험 - 이제 일반적으로 사용 가능** - 신규 고객은 기본적으로 온보딩 기반 설정으로 브랜드 우선 UI를 사용합니다. [브랜드 중심 환경](/help/overview/quick-start.md#brand-centric-experience)을 참조하십시오.
* **[Adobe Analytics 통합](/help/dashboards/adobe-analytics-integration.md) - 이제 일반적으로 사용 가능** - 결제 고객은 Adobe Analytics에 연결하여 참조 트래픽 및 비즈니스 영향을 측정할 수 있습니다.
* **체험판 경험이 업데이트됨** - 한 개의 영업 기회 유형에 대해 10개의 URL에 걸쳐 최적화를 배포하기 위한 안내 경로입니다. 유료 고객에게는 다른 영업 기회가 흐리게 표시됩니다. [빠른 시작](/help/overview/quick-start.md)을 참조하십시오.
* **알림** - 인앱 벨 알림은 최적화가 실행되면 알림을 보냅니다.

## 2026-03-14

**새로운 기능:**

* **CDN 구성 재디자인** - 스테이징 및 프로덕션 환경을 지원하는 모듈식 작업 카드 레이아웃입니다. [BYOCDN 로그 전달 개요](/help/overview/log-forwarding/log-forwarding-overview.md)를 참조하십시오.
* **[브랜드 존재감](/help/dashboards/brand-visibility-overview.md) 개선 사항** - 집계된 인사이트, 제어된 사용자 의도 열을 사용한 다중 선택 항목 필터링 및 향상된 언급 점유율 필터링입니다.
* **지역 및 플랫폼 지원** - UAE 및 쿠웨이트 지역 지원이 추가되었습니다.

## 2026-03-06

**새로운 기능:**

* **개요 진행률 배너** - 완료 추적 및 안내 단계 흐름이 있는 5단계 온보딩 배너입니다. [빠른 시작](/help/overview/quick-start.md)을 참조하십시오.
* **Google 검색 콘솔 프롬프트 테이블 다시 디자인** - 일괄 &quot;선택 항목 추가&quot; 및 &quot;선택 항목 무시&quot; 작업을 사용하는 확인란 선택입니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.
* **Adobe Experience Cloud의 LLM Optimizer 아이콘** - 고객의 간편한 액세스를 위해 새로운 아이콘이 추가되었습니다.

## 2026-03-03

**새로운 기능:**

* **시장 확장(홍콩)** - 시장 선택을 위해 국가 코드 맵에 홍콩이 추가되었습니다.
* **통합 인기도 모델 지원** - 이제 AI와 사용자 프롬프트에서 모두 향상된 툴팁과 함께 LLM 기반 인기도 추정을 사용합니다. [추적할 카테고리, 토픽, 프롬프트 및 기타 항목에 대한 모범 사례](/help/overview/best-practices-topics-prompts.md)를 참조하십시오.
* **Markdown 필터 지원** - [URL 검사기](/help/dashboards/url-inspector.md)에서 향상된 URL 확장 검색으로 .md 콘텐츠 형식 필터링을 추가했습니다.
* **툴팁 개선 사항** - 이제 마우스로 가리키면 잘린 이름과 열 머리글에 전체 텍스트가 표시됩니다.

## 2026-02-21

**새로운 기능:**

* **LLMO University** - Adobe Brand Visibility 기능 및 지역 모범 사례를 학습하기 위해 선별된 비디오 라이브러리입니다. [모범 사례](/help/tutorials/best-practices.md)를 참조하십시오.
* **인용 가독성 배너** - 이제 개요 페이지에 [콘텐츠 가시성 복구](/help/dashboards/opportunities/recover-content-visibility.md) 콜 투 액션을 사용하여 AI 모델에 대한 콘텐츠 가독성이 표시됩니다.
* **기회 제안 개선 사항** - 일관된 요약 순서, 선택 가능한 FAQ 제안, 수정된 위키피디아 경고, 인용 가능성 점수를 대체하는 최적화됨 체크 표시입니다. [기회 개요](/help/dashboards/opportunities-overview.md)를 참조하십시오.

**버그 수정:**

* 필터를 적용했을 때  [URL 검사기](/help/dashboards/url-inspector.md) 시장 열이 사라지는 문제를 수정했습니다.
* 브라우저 확대/축소 110%에서  [추천 트래픽](/help/dashboards/referral-traffic.md) 의 무한 새로 고침 루프 문제를 수정했습니다.
* CDN 구성 패널 로딩 중 발생하던 깜빡임 현상을 수정했습니다. [BYOCDN 로그 전달 개요](/help/overview/log-forwarding/log-forwarding-overview.md)를 참조하십시오.

## 2026-02-16

**새로운 기능:**

* **Google 검색 콘솔 연동 - 이제 일반적으로 사용 가능** - 검색어에 기반한 추천 검색어를 제공하기 위해 Google 검색 콘솔과 직접 연동됩니다. [추적할 카테고리, 토픽, 프롬프트 및 기타 항목에 대한 모범 사례](/help/overview/best-practices-topics-prompts.md)를 참조하십시오.
* **Google Search Console에서 제안된 프롬프트 무시** - 작업 영역에 집중하기 위해 Google Search Console에서 제안한 프롬프트를 무시로 표시합니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.
* **글로벌(WW) 지역 지원 업데이트** - 글로벌 지역 구성이 이제 자동으로 미국 지역으로 기본 설정됩니다.
* **CDN 로그 전달을 위한 S3 자격 증명 순환** - Fastly 및 Akamai CDN 사용자는  [고객 구성](/help/dashboards/customer-configuration.md)에서 직접 S3 자격 증명을 순환할 수 있습니다.

**버그 수정:**

* 인용된 도메인 데이터에 대한  [URL 검사기](/help/dashboards/url-inspector.md) 필터 적용이 수정되었습니다.
* 플렉스 컨테이너에서 [브랜드 존재감](/help/dashboards/brand-visibility-overview.md) 배지 잘림 문제를 수정했습니다.
* 대규모 브랜드 존재감 데이터 세트를 사용하는 [개요](/help/dashboards/dashboards-overview.md) 페이지에서 발생하던 스택 오버플로 오류를 해결했습니다.

## 2026-02-07

**새로운 기능:**

* **주요 지표를 포함한 주간 이메일 요약** - Adobe Brand Visibility의 주요 지표를 강조하는 주간 요약(선택 사항)입니다.
* **제품 내 짧은 동영상 튜토리얼** - 빠른 학습을 위해 제품 전반에 걸쳐 상황에 맞는 동영상이 추가되었습니다.
* **UI 용어 업데이트: &quot;지역&quot;을 &quot;시장&quot;으로 변경** - UI 전반에 걸쳐 용어가 업데이트되었습니다.
* **자동 CDN 구성 검사** - 페이지 액세차단을 확인하고, 이에 대한 단계별 권장 사항을 제공합니다. [BYOCDN 로그 전달 개요](/help/overview/log-forwarding/log-forwarding-overview.md)를 참조하십시오.
* **LLM 참조 트래픽을 위한 더 스마트한 디바이스 유형 필터링** - 이제 필터가 사용 가능한 데이터를 기반으로 동적으로 조정됩니다. [참조 트래픽](/help/dashboards/referral-traffic.md)을 참조하십시오.
* **[추천 트래픽](/help/dashboards/referral-traffic.md)**&#x200B;에 대한 상황별 도움말 툴팁 - 빠른 설명을 위해 인라인 도움말 툴팁이 추가되었습니다.
* **새로운 Wikipedia 분석 환경(외부 사이트 최적화)** - 문서 세부 정보, 시장 비교 및 &#x200B;&#x200B;제안 탭을 통해 Wikipedia의 온라인 존재감을 향상시키는 데 특화된 사용자 인터페이스입니다. [Wikipedia 분석](/help/dashboards/opportunities/wikipedia-analysis.md)을 참조하십시오.
* **기본 액세스 제어(유료 고객 전용)** - IMS 사용자 프로필을 사용하는 액세스 제어 기능은 유료 고객의 요청 시 제공됩니다. [액세스 제어](/help/dashboards/access-control.md)를 참조하십시오.

## 2026-01-23

**새로운 기능:**

* **카테고리에서 대만 지역 지원** - 이제 카테고리에서 대만을 선택 가능한 지역으로 지원합니다.
* **LLM 친화적인 요약 작성 기회를 위한 AI 생성 콘텐츠** -  [LLM 친화적인 요약 추가](/help/dashboards/opportunities/add-llm-friendly-summaries.md)  기회에 이제 검토 및 편집을 위한 AI 생성 요약 제안이 포함됩니다.
* **제품 내 “새로운 기능” 대화 상자** - 릴리스 노트가 게시되면 사용자에게 새로운 기능을 알리기 위해 대화 상자가 표시됩니다. [Adobe Brand Visibility의 새로운 기능](/help/overview/whats-new.md)을 참조하십시오.
* **개선된 사용자 지정 주 선택** - 과거 데이터 범위가 확장됨에 따라 날짜 선택이 더 쉬워진 다중 선택기가 추가되었습니다.

## 2026-01-06

**새로운 기능:**

* **프롬프트 라이브러리 지금 다운로드 가능** - 업계 전문가와의 연구 및 6,000명 이상의 고객 분석을 기반으로 한 엄선된 프롬프트 라이브러리를 [고객 구성](/help/dashboards/customer-configuration.md) 페이지에서 다운로드하십시오.
* **URL 수준 최적화 기회** - [URL 검사기](/help/dashboards/url-inspector.md) 의 시각적 표시기는 최적화 기회가 있는 URL을 보여주고, URL 세부 정보 대화 상자는 더 자세한 정보를 제공합니다.
* **향상된 &quot;기타 BYOCDN&quot; 온보딩** - 모든 고객 CDN 구성에 대한 지원이 확장되었습니다. [기타(수동 업로드)](/help/overview/log-forwarding/other.md)를 참조하십시오.
* **URL 세부 정보의 실행 횟수** - [URL 검사기](/help/dashboards/url-inspector.md) URL 세부 정보 대화 상자에서 토픽 및 프롬프트에 대한 실행 횟수를 표시합니다.
* **에이전틱 트래픽의 고유 에이전트[&#128279;](/help/dashboards/agentic-traffic.md) 인사이트** - 새로운 고유 에이전트 열에 팝오버를 통해 에이전트 수와 이름이 표시됩니다.
* **독일의 Google AI 모드 지원** - [브랜드 존재감](/help/dashboards/brand-visibility-overview.md) 추적에 독일의 Google AI 모드 지원이 포함됩니다.
* **향상된 브랜드 존재감 내보내기** - 이제 데이터 인사이트 내보내기에 가시성 점수, 언급 및 자체 소유 인용에 대한 트렌드 데이터가 포함됩니다. [브랜드 가시성 개요](/help/dashboards/brand-visibility-overview.md)를 참조하십시오.
* **토픽 근거 팝오버 추가** - 팝오버는 토픽이 특정 방식으로 인기 있거나 분류되는 이유를 설명합니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.

## 2025-12-15

**새로운 기능:**

* **인용된 도메인 인사이트** - [URL 검사기](/help/dashboards/url-inspector.md)의 새로운 인사이트은 도메인 수준에 대한 인용을 롤업하여 브랜드 설명에 영향을 주는 외부 도메인을 식별합니다.

## 2025-12-03

**새로운 기능:**

* **인용 시도 인사이트** - 소유한 URL에 대해 사용할 수 있으며, LLM이 페이지를 잠재적 소스로 가져오는 경우를 표시하고, 교육 봇 트래픽을 제외합니다. [인용 시도](/help/dashboards/citation-attempt.md)를 참조하십시오.
* **에이전틱 트래픽 필터링** - 이제 [에이전틱 트래픽](/help/dashboards/agentic-traffic.md)에서 미디어 페처 및 액션 에이전트별로 필터링할 수 있습니다. 액션 에이전트 히트는 작업 시도를 나타내며 미디어 페처는 시각적 에셋을 검색합니다.
* **총 프롬프트 실행** - [URL 검사기](/help/dashboards/url-inspector.md) URL 세부 정보 대화 상자에 표시되며, 토픽 수준에서 집계 실행 횟수가 표시됩니다.

## 2025-12-01

**새로운 기능:**

* **[고객 구성](/help/dashboards/customer-configuration.md) 감사 추적** - 모든 항목에 대한 전체 타임스탬프 및 사용자 속성입니다.
* **카테고리 및 브랜드 별칭 편집** - [고객 구성](/help/dashboards/customer-configuration.md)에서 보다 유연하게 기존 카테고리 및 브랜드 별칭을 편집합니다.
* **시각적 변경 표시기** - 파란색 점은 새로 추가되거나 수정된 프롬프트, 카테고리, 브랜드 별칭 및 기타 브랜드를 강조 표시합니다.
* **시장 비교 차트 개선 사항** - 이제 [고객 구성](/help/dashboards/customer-configuration.md)에 구성된 다른 브랜드를 시장 비교 차트에서 선택할 수 있습니다.
* **LLM 가독성 열** - 봇에 대한 페이지 콘텐츠 가시성을 표시하기 위해 [에이전틱 트래픽](/help/dashboards/agentic-traffic.md) 보기의 URL 성능 분석에 추가되었습니다.

## 2025-11-24

**새로운 기능:**

* **[개요](/help/dashboards/dashboards-overview.md) 페이지** - 직접 탐색이 포함된 높은 수준의 인사이트 보기입니다. PDF로 공유 및 내보낼 수 있습니다.
* **[고객 구성](/help/dashboards/customer-configuration.md) 개선 사항** - 모든 프롬프트(사용자 추가 및 자동 생성)를 중앙 집중식 토픽 및 프롬프트 추적으로 표시합니다.
* **집계된 프롬프트 실행** - 자주 실행되는 토픽을 더 명확하게 볼 수 있도록 토픽 수준에 표시됩니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.
* **접근성 개선** - 접근성을 개선하기 위해 여러 가지 기능이 개선되었습니다.

## 2025-11-14

**새로운 기능:**

* **향상된 로그인 환경** - 쉽게 전환할 수 있는 인앱 IMS 조직 선택기입니다.
* **[고객 구성에 대한 자동 새로 고침](/help/dashboards/customer-configuration.md)** - 온보딩 중에 생성된 카테고리를 표시합니다.
* **토픽 및 프롬프트 수** - 데이터 인사이트 테이블의 각 토픽에 대한 토픽 필터 및 프롬프트 수에 추가됩니다. [프롬프트 관리](/help/dashboards/prompt-management.md)를 참조하십시오.
* **[에이전틱 트래픽](/help/dashboards/agentic-traffic.md) 인사이트** - 글로벌 트렌드와 비교하기 위해 에이전틱 트래픽 트렌드 차트에 글로벌 트렌드 보기가 추가되었습니다.
* **사용자 에이전트 필터** - 더 자세한 트래픽 소스 분석을 위해 [에이전틱 트래픽](/help/dashboards/agentic-traffic.md)에 추가되었습니다.
* **내보낸 결과의 고유 에이전트** - [에이전틱 트래픽](/help/dashboards/agentic-traffic.md)에서 각 URL을 연결하는 고유 에이전트에 대한 명확한 인사이트입니다.

**버그 수정:**

* 차트가 사라지는 모바일 렌더링 문제를 수정했습니다.
* 잘못된 실행 데이터를 생성할 수 있는 플랫폼별 쿼리 캐싱을 수정했습니다.

## 2025-10-30

**새로운 기능:**

* **[브랜드 존재감](/help/dashboards/brand-visibility-overview.md)** - 이제 사이트 온보딩 중에 AI 생성 프롬프트를 사용할 수 있고 기존 사이트의 다음 실행 주기 동안 자동 생성됩니다.
* **[에이전틱 트래픽](/help/dashboards/agentic-traffic.md) 인사이트** - 에이전틱 트래픽 트렌드 차트의 전역 트렌드 보기를 통해 브랜드를 전역 트렌드와 비교할 수 있습니다.
* **[고객 구성](/help/dashboards/customer-configuration.md)** - 카테고리를 만들 때 정확한 URL 또는 URL 접두사를 매핑합니다.

**버그 수정:**

* 프롬프트에 대한 CSV 가져오기 및 내보내기의 인코딩 문제를 수정하여 전체 문자가 지원되도록 했습니다.

## 2025-10-14

**일반 가용성:**

* **Adobe LLM Optimizer** - AI 기반 검색의 브랜드 가시성을 이해하고 개선하기 위한 일반 가용성 공지입니다. [Adobe Brand Visibility 개요](/help/overview/overview.md)를 참조하십시오.
* **[브랜드 존재감](/help/dashboards/brand-visibility-overview.md)** - 언급, 인용, 감정 및 언급 점유율 인사이트를 사용하여 LLM에서 브랜드 모양을 추적합니다.
* **[에이전틱](/help/dashboards/agentic-traffic.md) 및 [참조 트래픽](/help/dashboards/referral-traffic.md) 인사이트** - 콘텐츠와의 LLM 상호 작용 및 인용이 방문을 유도하는 방법을 이해합니다.
* **[URL 검사기](/help/dashboards/url-inspector.md)** - AI 기반 검색 및 경쟁 인용 가시성으로 페이지 성능을 분석합니다.
* **[최적화 기회](/help/dashboards/opportunities-overview.md)** - 브랜드 가시성을 높이기 위한 규범적인 권장 사항입니다.
* **[협업](/help/dashboards/collaboration.md)** - 더 자세한 분석을 위해 팀원을 초대하고 인사이트를 CSV로 내보냅니다.
