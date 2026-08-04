---
title: 브랜드 관리
description: 브랜드 관리를 사용하여 브랜드를 만들고, 시장을 구성하고, URL 및 연결을 관리하고, 프롬프트를 구성하는 방법에 대해 알아봅니다.
source-git-commit: 298beffb28570abcd06cc760fa624826d8a6809d
workflow-type: tm+mt
source-wordcount: '1121'
ht-degree: 2%

---


# 브랜드 관리

브랜드 관리는 Adobe Brand Visibility에서 모니터링하는 브랜드를 구성 및 관리하는 중앙 위치입니다. 여기에서 브랜드를 만들고, 브랜드를 모니터링하는 시장을 구성하고, 웹 사이트 및 별칭을 관리하고, 프롬프트를 구성하고, 시장에서 다른 브랜드를 추적할 수 있습니다.

Adobe Brand Visibility의 모든 브랜드 존재감, 프롬프트 전략, 프롬프트 라이브러리 및 영업 기회는 브랜드와 연결되어 있습니다.

![활성 브랜드 및 보류 중인 브랜드를 나열하는 브랜드 관리 페이지](/help/dashboards/assets/brands-management-overview.png)

## 브랜드 만들기 {#create-a-brand}

브랜드는 AI가 생성한 응답에서 모니터링하려는 비즈니스, 제품 또는 조직을 나타냅니다.

체험판 환경에서는 온보딩의 일부로 단일 브랜드를 만듭니다. 향상된 버전은 브랜드 관리에서 여러 브랜드를 만들고 관리할 수 있도록 지원합니다.

브랜드를 만들려면:

1. **구성** > **브랜드 관리**&#x200B;로 이동합니다.
1. **브랜드 만들기**&#x200B;를 선택합니다.
1. 브랜드 이름을 입력합니다.
1. 필요한 경우 설명을 제공합니다.
1. 산업을 선택합니다.
1. 브랜드를 웹 사이트와 연결합니다.
1. **만들기**&#x200B;를 선택합니다.

추가 검토가 필요한 경우 활성화하기 전에 브랜드를 **보류 중**(으)로 저장할 수도 있습니다.

![브랜드 이름, 설명 및 산업을 포함한 기본 단계를 표시하는 브랜드 마법사 추가](/help/dashboards/assets/brands-management-create-brand.png)

## 시장 구성 {#configure-markets}

시장은 Adobe Brand Visibility이 브랜드 존재감을 측정하는 위치를 정의합니다.

각 시장에는 다음이 포함됩니다.

* 국가 또는 지역
* 언어
* 웹 사이트

각 브랜드에 대해 여러 시장을 구성하여 브랜드가 다양한 지역 및 언어에서 어떻게 표시되는지 모니터링할 수 있습니다.

또한 향상된 에디션을 사용하면 시장을 생성할 때 Semrush에서 제공하는 시작 프롬프트 세트를 선택적으로 추가할 수 있습니다.

![국가, 언어, 시장 사이트 및 Semrush 기반 추천 프롬프트를 추가하는 옵션이 있는 시장 대화 상자 추가](/help/dashboards/assets/brands-management-configure-markets.png)

## 브랜드 URL 관리 {#manage-brand-urls}

**URL** 탭을 사용하여 브랜드와 연결된 웹 사이트를 관리합니다.

브랜드 URL은 브랜드 존재감을 모니터링하고 통찰력을 생성할 때 Adobe Brand Visibility이 브랜드와 연결하는 웹 사이트를 결정합니다.

각 URL의 상태는 다음 중 하나입니다.

| 상태 | 설명 |
|---|---|
| **온보딩** | 도메인이 Adobe Brand Visibility에 등록되었습니다. Adobe Brand Visibility은 사이트의 콘텐츠를 분석하고 온사이트 최적화 기회를 생성하며 에이전트 트래픽 및 참조 트래픽과 같은 CDN 기반 기능을 연결할 수 있습니다. |
| **사이트가 등록되지 않음** | URL은 인용 추적에 대해서만 브랜드와 연결됩니다. Adobe Brand Visibility은 도메인이 온보딩될 때까지 사이트의 콘텐츠를 분석하거나 온사이트 기회를 생성하지 않습니다. |

### URL 추가 {#add-a-url}

추가 웹 사이트를 브랜드와 연결하려면 URL을 추가하십시오.

URL을 추가하면 Adobe Brand Visibility에서 해당 웹 사이트에 대한 인용 및 언급을 브랜드 존재감의 일부로 인식할 수 있습니다. 그러나 URL만 추가하면 콘텐츠 분석을 위해 도메인을 **온보딩하지** 않습니다.

해당 예는 다음과 같습니다.

* 지역 웹 사이트
* 제품 웹 사이트
* 마이크로사이트
* 소셜 프로필
* 획득한 콘텐츠 소스

### 도메인 온보드 {#onboard-a-domain}

도메인을 온보딩하면 콘텐츠 분석 및 최적화를 위해 Adobe Brand Visibility에 등록됩니다.

도메인이 온보딩되면 Adobe Brand Visibility은 다음과 같은 작업을 수행할 수 있습니다.

* 웹 사이트 콘텐츠 분석
* 온사이트 최적화 기회 생성.
* CDN 로그 전달에 연결합니다.
* 에이전트 트래픽 및 참조 트래픽 통찰력을 표시합니다.
* 배포된 최적화의 영향을 측정합니다.

**평가판**&#x200B;에서 평가판 활성화 및 온보딩 프로세스의 일부로 **하나의 도메인**&#x200B;을 온보딩합니다. 이 도메인은 평가판 전체에서 콘텐츠 분석에 사용되는 기본 웹 사이트가 됩니다.

**향상된 경험**&#x200B;에서 **URL** 탭에서 추가 도메인을 온보딩할 수 있습니다. URL에 **등록되지 않은 사이트**&#x200B;가 표시되는 경우 온사이트 분석 및 최적화 기능을 잠금 해제하려면 도메인을 온보딩해야 합니다.

>[!NOTE]
>
>URL은 온보딩되지 않고 브랜드와 연결할 수 있습니다. 이 상태에서 Adobe Brand Visibility은 인용 추적에 URL을 사용하지만 도메인이 온보딩될 때까지 온사이트 분석, 최적화 기회 및 CDN 기반 기능을 사용할 수 없습니다.

## 연결 관리 {#manage-connections}

도메인이 온보딩되면 해당 URL에 대한 추가 연결을 구성할 수 있습니다.

연결을 관리하려면:

1. **구성** > **브랜드 관리**&#x200B;로 이동합니다.
1. 브랜드를 선택하십시오.
1. **URL** 탭을 엽니다.
1. 온보딩된 URL을 선택합니다.
1. **연결 관리**&#x200B;를 클릭합니다.

사용 가능한 연결은 선택한 URL에 따라 다릅니다.

연결 관리 단추가 강조 표시된 ![온보딩된 URL 행](/help/dashboards/assets/brands-management-manage-connections-button.png)

![CDN 구성, Google 검색 콘솔 및 Analytics 탭이 있는 연결 관리 대화 상자](/help/dashboards/assets/brands-management-manage-connections-modal.png)

### CDN 구성 {#cdn-configuration}

웹 사이트 분석 및 AI 트래픽 기능을 활성화하도록 CDN을 구성합니다.

CDN 구성 탭에서 다음을 수행할 수 있습니다.

* Adobe Brand Visibility이 공개 페이지에 액세스할 수 있는지 확인합니다.
* CDN 로그 전달을 구성하여 에이전트 트래픽 및 참조 트래픽 통찰력을 활성화합니다.
* 에지 기반 최적화 배포를 지원하도록 라우팅을 구성합니다. 자세한 내용은 [Edge에서 최적화](/help/dashboards/optimize-at-edge/overview.md)를 참조하십시오.

각 기능에 대한 연결 상태 및 설정 진행률이 표시됩니다. 자세한 내용은 [BYOCDN 로그 전달](/help/overview/log-forwarding/log-forwarding-overview.md)을 참조하세요.

### Google Search Console {#google-search-console}

Google 검색 콘솔을 연결하여 검색 성능 데이터를 통해 Adobe Brand Visibility을 보강합니다.

계정을 연결한 후 Adobe Brand Visibility은 Google 검색 콘솔 지표를 사용하여 최적화 기회와 검색 성능을 위한 추가 컨텍스트를 제공할 수 있습니다. 자세한 내용은 [Google 검색 콘솔](/help/dashboards/customer-configuration.md#google-console)을 참조하세요.

### Analytics {#analytics}

분석 공급자를 연결하여 AI 기반 트래픽의 비즈니스 영향을 측정합니다.

지원되는 공급자는 다음과 같습니다.

* [Adobe Analytics](/help/dashboards/adobe-analytics-integration.md)
* [Google Analytics 4](/help/dashboards/google-analytics-integration.md)

Analytics 통합을 사용하면 AI 생성 트래픽으로 인한 참조 트래픽, 참여, 전환 및 매출에 대한 보고를 수행할 수 있습니다.

## 별칭 관리 {#manage-aliases}

별칭은 AI가 생성한 응답에 나타날 수 있는 브랜드의 대체 이름을 나타냅니다.

예를 들어 약어, 제품 이름 또는 일반적으로 사용되는 브랜드 변형을 별칭으로 구성할 수 있습니다. 이러한 별칭에 대한 언급은 브랜드 존재감 계산 시 상위 브랜드에 기인합니다.

![구성된 별칭이 없는 브랜드 별칭 탭](/help/dashboards/assets/brands-management-aliases.png)

## 범주 관리 {#manage-categories}

카테고리는 시장 전반에 걸쳐 브랜드에 대한 프롬프트를 구성합니다. 추적되는 마켓에 관계없이 관련 프롬프트를 일관되게 구성, 필터링 및 보고할 수 있는 방법을 제공합니다.

각 카테고리에는 공통 테마로 그룹화된 프롬프트 컬렉션이 포함되어 있습니다.

* **평가판 경험**&#x200B;에서 프롬프트는 **항목** 내에 구성됩니다.
* **향상된 경험**&#x200B;에서 **주제**&#x200B;의 이름이 **하위 범주**(으)로 변경되어 범주에 대한 동일한 관계를 유지하면서 보다 유연한 조직 구조를 제공합니다.

**범주** 탭을 사용하여 다음을 수행할 수 있습니다.

* 범주를 만들고 관리합니다.
* 주제(체험판) 또는 하위 범주(고급)를 만들고 관리합니다.
* 각 범주에 할당된 프롬프트 수를 확인합니다.
* 범주의 프롬프트가 추적되는 시장을 봅니다.

### 범주 만들기 {#create-a-category}

범주를 만들려면 다음 작업을 수행하십시오.

1. **구성** > **브랜드 관리**&#x200B;로 이동합니다.
1. 관리할 브랜드를 선택합니다.
1. **범주** 탭을 엽니다.
1. **범주 추가**&#x200B;를 선택합니다.
1. 범주 이름을 입력합니다.
1. 변경 사항을 저장합니다.

>[!NOTE]
>
>카테고리는 체험판 및 고급 경험 모두에서 사용할 수 있습니다. 향상된 환경에서 **주제**&#x200B;의 이름이 **하위 범주**(으)로 바뀝니다. 기존 주제는 유지되며 업그레이드 후 해당 카테고리 내에 하위 카테고리로 표시됩니다.

![범주, 프롬프트 카운트 및 시장 목록을 사용하여 범주 탭을 관리합니다](/help/dashboards/assets/brands-management-categories.png)

## 다른 브랜드 추적 {#track-other-brands}

브랜드 존재감 컨텍스트를 제공하도록 추가 브랜드를 구성할 수 있습니다.

추적된 각 브랜드에 대해 다음을 지정합니다.

* 브랜드 이름
* 웹 사이트

다른 브랜드를 추적하면 브랜드 존재감이 동일한 시장 내에서 다른 브랜드와 실적을 비교할 수 있습니다.

![CSV를 업로드하거나 다른 브랜드를 추가하는 옵션이 있는 다른 브랜드 추적 탭](/help/dashboards/assets/brands-management-track-other-brands.png)
