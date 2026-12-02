---
title: Adobe Commerce 통합
description: Adobe Commerce Cloud 또는 온-프레미스, [!DNL Adobe Commerce as a Cloud Service], Adobe Commerce Optimizer 또는 서드파티 카탈로그를 [!DNL Adobe Brand Visibility]에 연결하는 방법에 대해 알아봅니다.
role: Admin, User
recommendations: noCatalog
source-git-commit: d30d8e3a0003dfea811590b3e56868a2b3f1a6cb
workflow-type: tm+mt
source-wordcount: '952'
ht-degree: 2%
---

# 상거래 카탈로그를 [!DNL Adobe Brand Visibility]에 연결합니다.

카탈로그 기회를 검토하고 승인된 최적화를 관리할 수 있도록 상거래 카탈로그를 [!DNL Adobe Brand Visibility]에 연결하십시오. 연결 단계는 카탈로그가 관리되는 위치에 따라 다릅니다.

## 연결 경로 선택

카탈로그 소스와 일치하는 작업 사용:

[!DNL Adobe Commerce Optimizer]에 수집된 클라우드 인프라 또는 온-프레미스 카탈로그, [!DNL Adobe Commerce Optimizer] 카탈로그 또는 타사 카탈로그의 [!DNL Adobe Commerce]

- [[!DNL Adobe Commerce Cloud] 또는 온-프레미스 배포 또는 [!DNL Adobe Commerce as a Cloud Service]](#connect-your-adobe-commerce-cloud-or-on-premises-catalog)
- [[!DNL Adobe Commerce Optimizer]](#connect-your-adobe-commerce-optimizer-or-third-party-commerce-catalog)
- [서드파티 상거래 플랫폼](https://experienceleague.adobe.com/en/docs/commerce/abv-integration/third-party-commerce/third-party-commerce)

## 일반 사전 요구 사항

카탈로그를 연결하기 전에 다음을 확인하십시오.

- 조직에 [!DNL Adobe Brand Visibility]이(가) 프로비전되었습니다.
- 상점 URL을 포함하여 연결할 브랜드 및 상점 보기를 알고 있습니다.
- 카탈로그 및 상점 데이터는 선택한 상거래 아키텍처를 통해 액세스할 수 있습니다.
- 샌드박스를 구성하는지 프로덕션 환경을 구성하는지 알 수 있으며, 카탈로그 및 [!DNL Adobe Brand Visibility]이(가) 의도한 환경을 사용합니다.
- Commerce 관리자는 아키텍처별 액세스 세부 사항을 제공할 수 있습니다. [!DNL Adobe Commerce Optimizer]의 경우 기술 계정 관리자에게 문의하여 테넌트 연결을 완료하십시오.

## Adobe Commerce Cloud, 온-프레미스 또는 [!DNL Adobe Commerce as a Cloud Service] 카탈로그 연결 {#connect-your-adobe-commerce-cloud-or-on-premises-catalog}

[!DNL Adobe Brand Visibility]이(가) [!DNL Adobe Commerce] 카탈로그에 액세스할 수 있도록 저장소 보기 연결을 구성하십시오. 스토어 보기 URL, 환경 ID, 웹 사이트 코드, 스토어 코드 및 스토어 보기 코드가 준비됩니다.

1. [!DNL Adobe Brand Visibility]의 왼쪽 레일에서 **[!UICONTROL 구성]** > **[!UICONTROL 브랜드 관리]**&#x200B;로 이동합니다.
1. 구성할 브랜드를 찾은 다음 해당 연필 아이콘을 클릭합니다.

   ![연필 편집 아이콘이 강조 표시된 브랜드 관리의 브랜드 카드](assets/brand-management-edit-icon.png)

1. **[!UICONTROL 연결 관리]**&#x200B;를 클릭합니다.
1. **[!UICONTROL Commerce]** 탭을 선택한 다음 **[!UICONTROL 스토어 보기 추가]**&#x200B;를 클릭합니다.

   ![저장소 보기 URL, 환경 ID, 웹 사이트 코드, 저장소 코드 및 저장소 보기 코드 필드가 있는 Commerce 구성 양식](assets/abv-commerce-paas-config.png)

1. 필요한 **[!UICONTROL 보기 URL 저장]**&#x200B;을(를) 입력하십시오.

   스토어 보기에 URL을 사용합니다. `https://brand.example.com/fr/`과(와) 같은 로케일 또는 경로 접두사를 포함합니다.

1. [!DNL Adobe Brand Visibility]이(가) 연결되는 [!DNL Adobe Commerce] 환경을 식별하는 필수 **[!UICONTROL 환경 ID]**&#x200B;을(를) 입력하십시오.

1. 필요한 **[!UICONTROL 웹 사이트 코드]**, **[!UICONTROL 스토어 코드]** 및 **[!UICONTROL 스토어 보기 코드]**&#x200B;를 입력하십시오.

   연결할 웹 사이트, 스토어 및 스토어 보기에 대한 코드를 사용합니다.

1. 필요한 경우 [!DNL Adobe Commerce] 인스턴스에 대해 **[!UICONTROL 호스트 이름]**&#x200B;을(를) 입력하십시오.

1. 필요한 경우 [!DNL Adobe Commerce] 인스턴스의 URL인 **[!UICONTROL Adobe Commerce 끝점]**&#x200B;을 입력하십시오.

1. [!DNL Adobe Commerce] API에 대한 요청을 인증하는 데 사용되는 **[!UICONTROL API 키]**&#x200B;를 입력하십시오.

   키를 복사하려면 **[!UICONTROL 복사]**&#x200B;를 클릭하세요.

1. **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

### 필드 설명 {#commerce-connection-fields}

| 필드 | 설명 |
| --- | --- |
| [!UICONTROL 보기 URL 저장] | 필수 여부. 로케일 또는 경로 접두사를 포함하여 저장소 보기에 해당하는 URL입니다. |
| [!UICONTROL 환경 ID] | 필수 여부. 연결에 액세스하는 [!DNL Adobe Commerce] 환경에 대한 고유 식별자입니다. |
| [!UICONTROL 웹 사이트 코드] | 필수 여부. [!DNL Adobe Commerce] 웹 사이트에 대한 코드입니다. |
| [!UICONTROL 스토어 코드] | 필수 여부. [!DNL Adobe Commerce] 저장소에 대한 코드입니다. |
| [!UICONTROL 보기 코드 저장] | 필수 여부. [!DNL Adobe Commerce] 스토어 보기에 대한 코드입니다. |
| [!UICONTROL 호스트 이름] | [!DNL Adobe Commerce] 인스턴스의 호스트 이름입니다. |
| [!UICONTROL Adobe Commerce 끝점] | [!DNL Adobe Commerce] 인스턴스의 URL. |
| [!UICONTROL API 키] | [!DNL Adobe Commerce] API에 액세스하는 데 사용되는 인증 키입니다. |

저장소 보기 구성을 제거하려면 해당 항목을 열고 **[!UICONTROL 삭제]**&#x200B;를 클릭하세요.

### 임차인 및 환경 준비 확인

- 의도적으로 그렇게 하지 않는 한 연결된 **샌드박스** 프로젝트가 **프로덕션** Commerce 데이터와 혼합되지 않았는지 확인하십시오.
- 배포 작업을 승인하는 사람이 양쪽에서 올바른 권한을 가질 수 있도록 Experience Cloud와 Commerce에서 **사용자 역할**&#x200B;을 맞춥니다.

승인된 카탈로그 보강이 [!DNL Adobe Commerce] 카탈로그에 직접 적용됩니다. Optimize at Edge은 상점의 AI 에이전트에게 PDP 최적화 기능을 제공합니다.

## Adobe Commerce Optimizer 또는 서드파티 상거래 카탈로그 연결

먼저 Commerce 구성을 열고 스토어 보기를 추가합니다. 그런 다음 카탈로그 소스와 일치하는 탭을 따르십시오. 서드파티 상거래의 경우 서드파티 플랫폼은 신뢰할 수 있는 소스로 남아 있으며 [!DNL Adobe Commerce Optimizer]은(는) [!DNL Adobe Brand Visibility]에서 사용하는 중간 카탈로그를 제공합니다.

## Commerce 구성 열기 {#open-commerce-configuration}

[!DNL Adobe Commerce Optimizer]에 대해 다음 단계를 사용하십시오.

1. [!DNL Adobe Brand Visibility]의 왼쪽 레일에서 **[!UICONTROL 구성]** > **[!UICONTROL 브랜드 관리]**&#x200B;로 이동합니다.
1. 구성할 브랜드를 찾은 다음 해당 연필 아이콘을 클릭합니다.

   ![연필 편집 아이콘이 강조 표시된 브랜드 관리의 브랜드 카드](assets/brand-management-edit-icon.png)

1. **[!UICONTROL 연결 관리]**&#x200B;를 클릭합니다.
1. **[!UICONTROL Commerce]** 탭을 선택한 다음 **[!UICONTROL 스토어 보기 추가]**&#x200B;를 클릭합니다.

   ![Commerce 구성](assets/abv-commerce-config.png)

1. **[!UICONTROL 보기 URL 저장]**&#x200B;을(를) 입력하십시오(필수).

   로케일이나 경로 접두사를 포함하여 해당 스토어 보기에 대한 상점 URL을 사용하십시오(예: `https://brand.example.com/` 또는 `https://brand.example.com/fr/`).

1. [!DNL Adobe Brand Visibility]이(가) 연결해야 하는 [!DNL Adobe Commerce Optimizer] 환경을 식별하는 **[!UICONTROL 환경 ID]**(필수)를 입력하십시오.
1. 선택 사항: **[!UICONTROL 제품 이름의 최대 문자 수 제한]** 및 **[!UICONTROL 제품 설명의 최대 문자 수 제한]** 중 하나 또는 둘 다를 선택한 다음 제한을 입력하여 제품 이름 또는 설명의 최대 문자 수를 설정합니다.

1. 구성을 저장하려면 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

저장한 후 해당 저장소 보기에 대한 카탈로그 또는 감사 결과를 신뢰하기 전에 **초기 동기화** 또는 유효성 검사 작업이 완료될 때까지 기다리십시오.

저장소 보기 구성을 제거하려면 해당 항목을 열고 **[!UICONTROL 삭제]**&#x200B;를 클릭하십시오.

### 필드 설명

| 필드 | 설명 |
| --- | --- |
| [!UICONTROL 보기 URL 저장] | 스토어 보기 [!DNL Adobe Brand Visibility]의 공개 URL은 카탈로그 및 감사 워크플로우의 범위에서 로 처리되어야 합니다. |
| [!UICONTROL 환경 ID] | 연결에 액세스하는 [!DNL Adobe Commerce] 환경에 대한 고유 식별자입니다. |
| 제품 이름 문자 제한 | 생성된 제품 이름 제안에 대한 선택적 최대 문자 수입니다. |
| 제품 설명 문자 제한 | 생성된 제품 설명 제안에 대한 선택적 최대 문자 수입니다. |

### 임차인 및 환경 준비 확인

- 의도적으로 그렇게 하지 않는 한 연결된 **샌드박스** 프로젝트가 **프로덕션** Commerce 데이터와 혼합되지 않았는지 확인하십시오.
- 배포 작업을 승인하는 사람이 양쪽에서 올바른 권한을 가질 수 있도록 Experience Cloud와 Commerce에서 **사용자 역할**&#x200B;을 맞춥니다.

1. [!DNL Adobe Commerce Optimizer]에서 카탈로그를 사용할 수 있고 동기화되었는지 확인하십시오.
1. 상점용 **[!UICONTROL 스토어 보기 URL]**&#x200B;을(를) 입력하고 **[!UICONTROL 저장]**&#x200B;을(를) 클릭합니다.
1. 기술 계정 관리자와 함께 [!DNL Adobe Commerce Optimizer] 카탈로그를 [!DNL Adobe Brand Visibility] 테넌트에 연결한 다음 카탈로그 및 상점 데이터를 사용할 수 있는지 확인하십시오.

승인된 카탈로그 보강이 [!DNL Adobe Commerce Optimizer]에 레이어로 저장됩니다. Optimize at Edge은 상점의 AI 에이전트에게 PDP 최적화 기능을 제공합니다.

## 다음 단계

클라우드 또는 온-프레미스, [!DNL Adobe Commerce as a Cloud Service], [!DNL Adobe Commerce Optimizer] 또는 타사 카탈로그를 [!DNL Adobe Brand Visibility]에 연결한 후 카탈로그 및 제품 페이지 목록 기회를 잠금 해제할 수 있습니다.[!DNL Adobe Commerce]

- [카탈로그 강화 기회](./opportunities/enrich-product-catalog.md)
- [제품 세부 사항 페이지 영업 기회](./opportunities/enrich-product-detail-pages.md)
