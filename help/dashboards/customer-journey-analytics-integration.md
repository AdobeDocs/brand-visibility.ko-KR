---
title: Customer Journey Analytics 통합
description: CJA(Customer Journey Analytics)를 Adobe Brand Visibility와 연결하여 참조 트래픽 대시보드에서 AI 기반 검색, 사이트 참여 및 비즈니스 결과를 측정하는 방법에 대해 알아봅니다.
feature: Referral Traffic
source-git-commit: 5fbf99d1003739eb239cd7ad725c858ba5d7c853
workflow-type: tm+mt
source-wordcount: '1534'
ht-degree: 100%
---

# Customer Journey Analytics 통합

CJA(Customer Journey Analytics) 통합은 Adobe Brand Visibility를 조직의 CJA 데이터와 연결하므로 AI 기반 검색이 실제 웹 사이트 참여, 대화 및 비즈니스 성과로 해석되는 방식을 측정할 수 있습니다. 통합이 구성되면 **비즈니스 영향** 탭 아래의 **참조 트래픽** 대시보드에서 데이터를 사용할 수 있습니다.

CJA를 연결하여 다음을 파악할 수 있습니다.

* AI 플랫폼에서 유입된 페이지 참여도
* AI 참조와 연결된 트래픽 및 전환 트렌드
* 매출 및 상거래 결과(선택한 데이터 보기에서 해당 필드를 사용할 수 있는 경우)
* GEO 및 AI 가시성 최적화 작업의 다운스트림 영향

## 가용성 {#availability}

CJA 통합은 조직에 활성화된 후에 사용할 수 있습니다. 사용 가능한 경우 **Customer Journey Analytics**&#x200B;가 **브랜드 관리 > Analytics** 아래의 분석 공급자 선택기에 Adobe Analytics 및 GA4와 함께 나타납니다.

CJA 액세스는 Adobe Brand Visibility 액세스와 별개입니다. 로그인한 Adobe 사용자에게는 선택한 Adobe Brand Visibility 사이트와 동일한 IMS 조직의 활성 CJA 권한과 필수 데이터 보기에 대한 액세스 권한이 있어야 합니다.

## 시작하기에 앞서 {#before-you-begin}

연결을 완료하려면 다음이 필요합니다.

* 활성 Customer Journey Analytics 액세스 권한이 있는 Adobe ID
* 연결하려는 CJA 데이터 보기에 대한 액세스 권한
* 선택한 Adobe Brand Visibility 사이트와 동일한 IMS 조직에서 액세스
* Adobe Brand Visibility에서 구성을 관리할 수 있는 권한(권한이 없을 경우 구성은 표시되지만 작업은 비활성화됨)

Adobe Developer Console 프로젝트를 만들거나 서버 간 자격 증명을 구성하거나 기술 계정을 제공하거나 클라이언트 ID 또는 클라이언트 암호를 입력할 필요가 **없습니다**. Adobe Brand Visibility는 이미 액세스 권한이 있는 CJA 데이터 보기를 검색하는 데 기존 Adobe 로그인을 사용하므로 별도의 OAuth 창이나 동의를 오가는 과정이 필요하지 않습니다.

## Customer Journey Analytics를 참조 트래픽 대시보드에 연결 {#connect}

연결 흐름은 [참조 트래픽](/help/dashboards/referral-traffic.md) 대시보드에서 다음과 같이 시작됩니다.

1. Adobe Brand Visibility에서 **참조 트래픽**&#x200B;을 엽니다. 기본 보기는 **트래픽 인사이트**&#x200B;입니다.

1. **비즈니스 영향** 탭을 선택합니다. 연결된 분석 공급자가 없으면 **Analytics에 연결** 옵션과 함께 **비즈니스 영향을 보려면 연결** 배너가 표시됩니다.

   ![참조 트래픽, 비즈니스 영향을 보려면 연결 배너가 있는 비즈니스 영향 탭](/help/dashboards/assets/referral-traffic-business-impact-connect.png)

1. **Analytics에 연결**&#x200B;을 선택하면 **브랜드 관리 > Analytics**&#x200B;로 자동 라우팅됩니다. 분석 공급자 선택기에서 **Customer Journey Analytics 연결**&#x200B;을 선택합니다.

   ![브랜드 관리에 있는 분석 공급자 선택기: Adobe Analytics, Google Analytics 4 및 Customer Journey Analytics 포함](/help/dashboards/assets/brands-management-analytics-provider-picker.png)

1. 메시지가 표시되면 **로그인**&#x200B;을 선택하고 사이트의 IMS 조직에서 CJA 액세스 권한이 있는 Adobe ID으로 인증한 다음, **연결**&#x200B;을 선택합니다. Adobe Brand Visibility는 기존 Adobe 액세스를 통해 사용할 수 있는 CJA 데이터 보기를 검색하고 해당 정보를 사용할 수 있을 때 CJA 연결별로 그룹화합니다.

   ![연결 버튼이 있는 Customer Journey Analytics 연결 단계](/help/dashboards/assets/brands-management-cja-connect.png)

1. 제안된 **데이터 보기**&#x200B;를 검토합니다. 가능한 경우 Adobe Brand Visibility가 권장하는 데이터 보기를 미리 선택하지만 다른 데이터 보기를 선택할 수 있습니다.

   ![CJA 연결에 따라 그룹화된 데이터 보기 선택기](/help/dashboards/assets/brands-management-cja-select-data-view.png)

1. 제안된 **필드 매핑**&#x200B;을 검토합니다. CJA 구성 요소 ID는 데이터 보기에 따라 다르므로 Adobe Brand Visibility는 선택한 데이터 보기의 차원 및 지표를 비즈니스 영향에 사용되는 필드에 매핑합니다. 필요한 모든 매핑 확인:

   * 필요한 차원: **페이지 URL**, **참조 도메인**, **국가** 및 **디바이스 유형**
   * 필요한 지표: **페이지 조회수**, **방문 수** 및 **방문자 수**
   * 데이터 보기에 사용할 수 있는 추가 필드(매출, 주문, 판매량, 장바구니, 체크아웃, 사용 시간, 시작, 종료, 바운스 등)를 선택 사항으로 포함할 수 있습니다.

   ![비즈니스 영향 필드와 CJA 구성 요소 간의 필수 필드 매핑](/help/dashboards/assets/brands-management-cja-review-required-mapping.png)

1. **저장 및 활성화**&#x200B;를 선택합니다. 저장하고 나면 구성에 상태가 **연결됨**&#x200B;으로 표시됩니다. **추천 트래픽 대시보드로 이동**&#x200B;을 선택하면 **추천 트래픽 > 비즈니스 영향**&#x200B;으로 돌아갑니다.

   ![Customer Journey Analytics에 연결되었음을 보여주는 Adobe Brand Visibility 구성](/help/dashboards/assets/brands-management-cja-connected.png)

>[!NOTE]
>
>제안된 데이터 보기 및 필드 매핑은 참고용입니다. 데이터 보기에서 사용자 정의 XDM 구성 요소 이름을 사용하는 경우 특히 검토한 후 저장하십시오.

### 연결 후 {#after-connect}

* 처음 활성화 시 Adobe Brand Visibility가 **최근 4주** 및 **현재 주의 전날**&#x200B;까지를 채웁니다.
* 데이터를 채운 후 **전일 전체 데이터**&#x200B;를 끌어와 **매일** 데이터를 업데이트합니다.
* 기존 CJA 구성이 업데이트되면(예: 데이터 보기를 변경하는 경우) Adobe Brand Visibility에서 이전에 로드된 내역 주를 유지하면서 현재 주를 새로 고칩니다.

>[!NOTE]
>
>첫 채우기 작업은 몇 시간이 소요될 수 있습니다. 비즈니스 영향 대시보드는 데이터가 도착하는 대로 점진적으로 채워지기 시작합니다. 채우기가 실행되는 중에는 어떤 작업도 필요하지 않습니다.

## 작동 방식 {#how-it-works}

### 연결 모델

연결은 기존 Adobe IMS 로그인을 사용하여 선택한 사이트의 IMS 조직에서 활성 CJA 액세스를 확인하고 사용할 수 있는 자격이 있는 데이터 보기를 검색합니다. Adobe 관리 자격 증명은 Adobe Brand Visibility의 백엔드에서 예약된 CJA API 읽기를 수행합니다. 사용자가 자격 증명을 만들거나 제출할 필요가 없으며, Adobe 액세스 토큰은 수집 일정에 유지되지 않습니다. 연결 시 새 CJA 액세스 권한이 부여되지 않으며 이미 사용 가능한 데이터 보기만 표시됩니다.

### 데이터 보기 및 필드 매핑

CJA 데이터 보기는 여러 XDM 구성 요소 ID에서 동일한 비즈니스 개념을 나타낼 수 있으므로 Adobe Brand Visibility는 설정 과정에서 선택한 데이터 보기의 구성 요소에서부터 안정적인 비즈니스 영향 스키마 간의 매핑을 제안합니다. 통합을 활성화하려면 필수 매핑을 확인해야 합니다.

| 비즈니스 영향 필드 | 설정 과정에서 선택한 CJA 구성 요소 |
| --- | --- |
| 페이지 URL | 페이지 URL 또는 페이지 식별자가 포함된 차원 |
| 참조 도메인 | 참조 호스트 또는 도메인이 포함된 차원 |
| 국가 | 방문자 국가가 포함된 차원 |
| 디바이스 유형 | 디바이스 카테고리 또는 유형이 포함된 차원 |
| 페이지 조회수 | 페이지 조회수를 나타내는 지표 |
| 방문 횟수 | 방문 횟수 또는 세션 수를 나타내는 지표 |
| 방문자 | 방문자 수를 나타내는 지표 |

매핑 선택 사항(매출, 주문, 판매량, 장바구니, 체크아웃, 사용 시간, 시작, 종료, 바운스 및 유사한 필드)은 선택한 데이터 보기에서 활성화되어 사용 가능한 경우에만 포함됩니다.

### LLM 트래픽 식별 방법

Adobe Brand Visibility는 매핑된 **참조 도메인** 차원을 사용하여 지원되는 AI 플랫폼의 트래픽을 식별합니다. 이 흐름은 Adobe Analytics 통합과 달리 Adobe Analytics의 레퍼러 유형 분류에 따라 달라지지 않습니다. 지원되는 레퍼러 도메인은 Adobe에서 유지 관리되며 시간이 지남에 따라 확장될 수 있습니다.

### 수집되는 데이터 {#data-ingested}

각 예약된 가져오기는 구성된 필드 매핑에 집계된 CJA 보고서 데이터를 가져옵니다.

**필요한 차원**

* 선택한 페이지 URL 차원
* 참조 도메인
* 국가
* 디바이스 유형

**필요한 지표**

* 페이지 조회수
* 방문 횟수
* 방문자

**매핑 및 활성화된 경우 선택 사항 지표**

* 시작
* 종료
* 바운스 수
* 단일 페이지 방문 횟수
* 체류 시간
* 장바구니
* 장바구니 추가
* 장바구니 제거 수
* 장바구니 보기 수
* 체크아웃
* 주문 수
* 수익
* 판매량

필드 가용성은 선택한 CJA 데이터 보기에 따라 다릅니다. 매핑되지 않은 선택 사항 필드는 CJA에서 요청되지 않습니다.

### Adobe Brand Visibility가 이 데이터를 사용하는 방법

이 데이터 세트는 다음에 대한 비즈니스 영향 인사이트를 강화합니다.

* 페이지 수준 LLM 참조 성능
* AI 소스 간 레퍼러 성능
* 국가 및 디바이스 트렌드
* 참여 및 상거래 결과(해당 필드가 매핑된 경우)
* 일별 및 주별 트래픽 트렌드

## 자주 묻는 질문 {#faq}

Q: 기술 계정, 클라이언트 ID 또는 클라이언트 암호가 필요합니까?

아니요. 기존 Adobe 로그인을 사용하면 됩니다. Adobe Brand Visibility는 예약된 CJA API 읽기에 사용되는 자격 증명을 관리합니다.

Q: 연결 시 별도의 OAuth 창이 열립니까?

아니요. CJA 온보딩은 Adobe Brand Visibility에서 이미 활성화된 Adobe 세션을 사용합니다.

Q: Customer Journey Analytics이 공급자 선택기에서 누락된 이유는 무엇입니까?

조직에 통합이 활성화되어야 합니다. 사용할 수 있어야 하는데 표시되지 않는 경우 Adobe 담당자 또는 지원 팀에 문의하십시오.

Q: 내 데이터 보기가 누락되는 이유는 무엇입니까?

로그인한 Adobe ID에 활성 CJA 액세스 권한이 있는지, 해당 데이터 보기가 선택한 Adobe Brand Visibility 사이트와 동일한 IMS 조직에 속해 있는지, CJA에서 해당 데이터 보기에 직접 액세스할 수 있는지 확인하십시오. 액세스 권한이 변경되면 로그아웃한 후 필요한 경우 다시 로그인한 다음, **연결**&#x200B;을 다시 선택합니다.

Q: 저장 및 활성화가 비활성화된 이유는 무엇입니까?

모든 필수 차원과 지표에는 매핑이 있어야 하며, Adobe Brand Visibility에서 구성을 관리할 수 있는 권한이 필요합니다.

Q: 제안된 필드 매핑을 변경할 수 있습니까?

예. 제안은 편의상 미리 입력되어 있습니다. 저장하기 전에 어떤 필드에나 호환되는 다른 CJA 구성 요소를 선택하십시오. 필수 필드는 생략할 수 없으며, 선택 사항인 필드는 활성화하거나 비활성화할 수 있습니다.

Q: 어떤 데이터가 수집 또는 저장됩니까?

위의 [수집된 데이터](#data-ingested)를 참조하십시오. Adobe Brand Visibility는 설정하는 동안 선택한 차원과 지표에 대해 집계된 CJA 보고서 결과만 가져오며, 이 통합을 통해 원시 이벤트 수준 행을 요청하지 않습니다.

Q: 사용자 식별자가 수집됩니까?

아니요. Adobe Brand Visibility는 이 통합에서 ECID, IP 주소, 쿠키 ID 또는 디바이스 ID를 요청하지 않습니다.

Q: 전체 URL, 쿼리 문자열 또는 페이지 콘텐츠가 수집됩니까?

선택한 페이지 URL 차원에 대해 반환되는 값은 CJA 데이터 보기가 구성된 방식에 따라 다르므로 전체 URL, 경로, 페이지 이름 또는 기타 페이지 식별자가 포함될 수도 있습니다. 페이지 컨텐츠 자체는 수집되지 않습니다.

Q: 데이터가 얼마나 자주 업데이트됩니까?

데이터는 **매일** 업데이트 됩니다(데이터 채우기 작업 완료 후 전일 전체 데이터).

Q: 내역 데이터가 채워집니까?

예. 최초 설정 시에는 최근 4주 및 현재 주의 전날까지가 채워집니다. [연결 후](#after-connect) 내용을 함께 참조하시기 바랍니다.

Q: 나중에 데이터 보기를 변경할 수 있습니까?

예. 연결된 요약에서 **재구성**&#x200B;을 선택하고 다른 데이터 보기를 선택한 다음, 필드 매핑을 검토하고 다시 저장하십시오.
