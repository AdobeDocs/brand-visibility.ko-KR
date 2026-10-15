---
title: Optimize at Edge - Akamai(BYOCDN)
description: Adobe Brand Visibility의 Optimize at Edge를 위해 Akamai BYOCDN을 구성하는 방법에 대해 알아봅니다.
feature: Opportunities
autotag-review: '2026-07-15T17:40:02.356Z'
TQID: 'https://experienceleague.adobe.com/XlHpXbtxqPl-XQQKWeQc3rbsizCT7U0TF1bQkyv0iM8'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Brand Visibility
feature_v2:
  - id: d1956731-2adb-4bb7-8301-2b239254ac72
    internal-label: Administration
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
  - id: ef4e63f5-cb4d-462d-bf9a-1f617edf2a3a
    internal-label: Optimize at edge
  - id: e0828736-236a-487b-a478-5a635455eadc
    internal-label: Traffic analytics
subfeature_v2:
  - id: d23587d6-14d6-4e3f-9ee1-cc18623832e1
    internal-label: CDN log forwarding
  - id: e06fae5f-830b-4222-a469-b5e148d36465
    internal-label: Agentic traffic
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 0ddc796d1683e40259ac967afd6ea53969eb3faa
workflow-type: tm+mt
source-wordcount: '1252'
ht-degree: 100%
---

# Akamai(BYOCDN)

이 구성은 에이전틱 트래픽(AI 봇 및 LLM 사용자 에이전트의 요청)을 Edge Optimize 백엔드 서비스(`live.edgeoptimize.net`)로 라우팅합니다. 사람 방문자와 SEO 봇은 기존과 동일하게 사용자의 원본 서버에서 계속 제공됩니다. 구성을 테스트하려면 설정이 완료된 후 응답에서 헤더 `x-edgeoptimize-request-id`를 찾습니다.

**사전 요구 사항**

Akamai Property Manager 규칙을 설정하기 전에 다음을 확인하십시오.

* 도메인에 대한 Akamai Property Manager 액세스
* Adobe Brand Visibility UI에서 가져온 Edge Optimize API 키 단계는 [API 키 검색](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#production-api-key)을 참조하십시오.
* (선택 사항) 스테이징 라우팅을 테스트하려면 [스테이징 API 키](/help/dashboards/optimize-at-edge/retrieve-api-keys.md#staging-api-key-optional)를 참조하십시오.

## 설정 옵션

Optimize at Edge를 위해 Akamai를 구성하는 방법은 두 가지입니다.

* [**옵션 1: Adobe Brand Visibility의 가이드 설정(권장)**](#option-1-guided-setup-in-adobe-brand-visibility) - Adobe Brand Visibility를 사용하여 라우팅 구성을 배포합니다.
* [**옵션 2: 수동 설정**](#option-2-manual-setup) — Akamai Property Manager에서 라우팅을 구성합니다.

## 옵션 1: Adobe Brand Visibility의 가이드 설정

>[!VIDEO](https://video.tv.adobe.com/v/3497592/?captions=kor&quality=12&learn=on){transcript=true}

가이드 설정을 진행하려면 사용자의 Akamai 계정에 대상 속성의 그룹 및 계약에 대한 **PAPI(속성 관리자) — 읽기-쓰기** 액세스와 Akamai Staging 및 프로덕션에서 속성 버전을 활성화할 수 있는 권한을 가진 Akamai EdgeGrid API 클라이언트가 필요합니다. Adobe Brand Visibility는 이러한 자격 증명을 설정 시에만 사용하며 저장하지 않습니다.

### Akamai EdgeGrid API 클라이언트 준비

적합한 API 클라이언트가 없는 경우 Akamai Control Center에서 만듭니다.

1. **관리 > ID 및 액세스**&#x200B;를 엽니다.
2. **사용자 및 API 클라이언트**&#x200B;에서 **API 클라이언트 만들기**&#x200B;를 선택합니다.
3. **자신**&#x200B;을 선택한 다음, **고급**&#x200B;을 선택합니다. 클라이언트를 **PAPI(속성 관리자) — 읽기-쓰기**&#x200B;로 제한하고, 대상 그룹 및 계약만 유지한 후 스테이징 및 프로덕션에서 활성화 권한을 확인합니다.
4. 클라이언트를 만든 다음, 즉시 자격 증명 파일을 다운로드하거나 복사합니다. 클라이언트 암호, API 호스트, 액세스 토큰 및 클라이언트 토큰이 필요합니다. 클라이언트 암호는 한 번만 표시됩니다.

![Akamai ID 및 액세스 관리에서 API 클라이언트 만들기](/help/assets/optimize-at-edge/akamai-iam-create-api-client.png)

![API 클라이언트를 PAPI(속성 관리자) 읽기-쓰기로 제한](/help/assets/optimize-at-edge/akamai-iam-advanced-papi.png)

>[!NOTE]
>
>조직에서 승인한 암호 관리자에 자격 증명 파일을 저장하십시오. Adobe Brand Visibility는 해당 자격 증명을 저장하지 않으므로 브라우저 세션에 남아 있다 배포 대시보드를 닫으면 삭제됩니다.

### 라우팅 구성 배포

1. 구성하려는 URL에 대한 **CDN 구성**&#x200B;을 엽니다.
2. **AI 에이전트에 최적화 배포**&#x200B;에서 필요한 경우 **활성화**&#x200B;를 선택합니다.
3. **Akamai(Beta)에서 라우팅 배포**&#x200B;를 선택합니다.
4. EdgeGrid 자격 증명 파일을 붙여 넣거나 클라이언트 암호, API 호스트, 액세스 토큰 및 클라이언트 토큰을 개별적으로 입력한 후 연결합니다.
5. Akamai 속성을 선택하고 제안된 변경 사항을 검토한 다음, 가이드 단계에 따라 배포합니다. 새 속성 버전을 활성화하기 전에 승인을 받으십시오.

![Adobe Brand Visibility에서 Akamai에 라우팅 배포](/help/assets/optimize-at-edge/akamai-llmo-ui-deploy-via-automation.png)

>[!NOTE]
>
>가이드 설정은 적격한 계정을 위한 조기 액세스 기능으로 제공됩니다. 온보딩 지원을 받으려면 Adobe 계정 팀에 문의하거나 [abv-at-edge@adobe.com](mailto:abv-at-edge@adobe.com)으로 이메일을 보내십시오.

## 옵션 2: 수동 설정

Akamai Property Manager 규칙을 수동으로 구성하려면 다음 단계를 따르십시오.

**구성**

다음 Akamai Property Manager 규칙은 에이전틱 HTML 페이지 트래픽을 Edge Optimize로 라우팅합니다. 구성에는 다음 단계가 포함됩니다.

### &#x200B;1. 라우팅 기준 설정(사용자 에이전트 및 HTML 트래픽 일치)

다음 사용자 에이전트에 대한 라우팅을 설정합니다.

```
 *AdobeEdgeOptimize-AI*
 *ChatGPT-User*
 *GPTBot*
 *OAI-SearchBot*
 *PerplexityBot*
 *Perplexity-User*
 *ClaudeBot*
 *Claude-User*
 *Claude-SearchBot*
```

>[!NOTE]
>
>Optimize at Edge 라우팅 규칙을 에이전틱 HTML 페이지 트래픽에만 적용합니다. 일반적인 설정은 확장자가 없는 페이지 URL에 대해 `html` 및 `EMPTY_STRING`을 일치시키기 위해 **파일 확장자**&#x200B;와 같은 요청 측 기준을 사용하는 것입니다. 사이트가 다른 URL 패턴에서 HTML을 제공하거나 API 엔드포인트와 같이 확장자 없는 비페이지 경로를 포함하는 경우, 추가 경로 기반 기준으로 규칙을 세분화합니다.

![라우팅 기준 설정](/help/assets/optimize-at-edge/akamai-step1-routing.png)

### &#x200B;2. 원본 및 SSL 동작 설정

원본을 `live.edgeoptimize.net`으로 설정하고 SAN을 `*.edgeoptimize.net`으로 일치시킵니다.

>[!NOTE]
>
>Edge에서 최적화 규칙을 추가한 후 속성 활성화에 실패하는 경우, 규칙이 기본 규칙과 다른 원본 서버 SSL 확인 모드를 사용하는지 여부를 확인하십시오. 이 경우 기본 규칙과 일치하도록 Edge에서 최적화 규칙을 업데이트해야 합니다. 예를 들어 기본 규칙에서 **플랫폼 설정**&#x200B;을 사용한다면 여기에서도 **플랫폼 설정**&#x200B;을 사용하십시오. 필요한 설정을 사용할 수 없다면 Akamai 지원 센터에 문의하십시오.

![원본 및 SSL 동작 설정](/help/assets/optimize-at-edge/akamai-step2-origin.png)

### &#x200B;3. 캐시 키 변수 설정

캐시 키 변수 `PMUSER_EDGE_OPTIMIZE_CACHE_KEY`를 `LLMCLIENT=TRUE;X_FORWARDED_HOST={{builtin.AK_HOST}}`로 설정합니다.

![캐시 키 변수 설정](/help/assets/optimize-at-edge/akamai-step3-cachekey.png)

### &#x200B;4. 캐싱 규칙

![캐싱 규칙](/help/assets/optimize-at-edge/akamai-step4-rules.png)

### &#x200B;5. 수신 요청 헤더 수정

다음 수신 요청 헤더를 설정합니다.
`x-edgeoptimize-api-key`를 Adobe Brand Visibility에서 가져온 API 키로 설정합니다.
`x-edgeoptimize-config`를 `LLMCLIENT=TRUE;`로 설정하며, 
`x-edgeoptimize-url`을 `{{builtin.AK_URL}}`로 설정합니다.

![수신 요청 헤더 수정](/help/assets/optimize-at-edge/akamai-step5-request.png)

### 방화벽 규칙을 통해 Optimize at Edge 허용(선택 사항)

{{waf-allowlist-setup}}

![속성 관리자에서 x-edgeoptimize-fetcher-key 헤더 설정](/help/assets/optimize-at-edge/akamai-step10-fetcher-key.png)

>[!NOTE]
>
>Akamai Bot Manager의 `*AdobeEdgeOptimize/1.0*` 사용자 에이전트와 `x-edgeoptimize-fetcher-key` 헤더도 허용 목록에 추가합니다.

### &#x200B;6. 수신 응답 헤더 수정

![수신 응답 헤더 수정](/help/assets/optimize-at-edge/akamai-step6-response.png)

### &#x200B;7. 캐시 ID 수정

![캐시 ID 수정](/help/assets/optimize-at-edge/akamai-step7-cacheid.png)

### &#x200B;8. 발신 요청 헤더 수정

`x-forwarded-host` 헤더를 `{{builtin.AK_HOST}}`로 설정합니다.

![발신 요청 헤더 수정](/help/assets/optimize-at-edge/akamai-step8-outgoing-request.png)

### &#x200B;9. 사이트 장애 조치(Failover)

사이트 장애 조치(Failover) 구성에는 장애 조치 비헤이비어(기본 optimize-at-edge 라우팅 규칙 내에서 구성됨)과 별도의 장애 조치 테스트 헤더 규칙이 있습니다.

#### 9a. 사이트 장애 조치(Failover) 비헤이비어(기본 optimize-at-edge 라우팅 규칙 내)

기본 Optimize at Edge 라우팅 규칙 내부에 **사이트 장애 조치 비헤이비어**&#x200B;라는 하위 규칙을 생성합니다. **모두 일치**&#x200B;로 설정하고 다음 기준을 추가하십시오.

* **응답 상태 코드**&#x200B;의 범위는 `400`에서 `599`까지입니다.
* **원본 시간 제한**&#x200B;은 `Yes`입니다.

사이트 장애 조치(Failover) 비헤이비어와 고급 XML 스니펫을 해당 하위 규칙에 추가합니다.

>[!IMPORTANT]
>
>이 단계의 XML 스니펫에는 **고급** 비헤이비어가 필요합니다. 일부 Akamai 환경에서는 이 비헤이비어를 셀프서비스 편집에서 사용할 수 없습니다. **고급** 옵션이 표시되지 않는 경우에는 Akamai 계정 팀이나 Akamai 지원 센터에 연락하여 필요한 구성을 활성화하십시오.

![사이트 장애 조치(Failover)](/help/assets/optimize-at-edge/akamai-step9-failover.png)

고급 XML을 통해 값이 `fo`인 요청 헤더 `x-edgeoptimize-request`를 추가합니다.

```
<forward:availability.fail-action2>
<add-header>
<status>on</status>
<name>x-edgeoptimize-request</name>
<value>fo</value>
</add-header>
</forward:availability.fail-action2>
```

![장애 조치(Failover) 동작](/help/assets/optimize-at-edge/akamai-step9-failover-behaviors.png)

#### 9b. 장애 조치(Failover) 테스트 헤더 규칙(형제 규칙)

>[!IMPORTANT]
>
>라우팅 규칙의 **형제**(동일한 수준)로서 **EdgeOptimize 장애 조치(Failover) - 테스트 헤더** 규칙을 만듭니다. 이 규칙들은 중첩되지 **않습니다**. Akamai Property Manager 규칙 트리에서 계층은 다음과 같아야 합니다.
>
>```
>▼ Optimize at Edge                          ← parent rule
>   ▼ Optimize at Edge Routing                ← routing rule
>           Site Failover Behavior                ← child of the routing rule
>   EdgeOptimize Failover - Test Header       ← sibling of the routing rule
>```
>
>이렇게 하면 장애 조치 테스트 헤더 규칙이 하나의 라우팅 규칙뿐만 아니라 **모든** 라우팅 규칙에 대해 평가됩니다.
>
>또한 동일한 요청에 대해 원본, 캐싱 비헤이비어 또는 캐시 ID를 변경하는 향후 매칭 규칙에 의해 **Edge 라우팅에서 최적화** 규칙이 재정의되지 않도록 하십시오. 다른 매칭 규칙이 이들 비헤이비어를 재설정하면 Edge 라우팅 또는 캐싱에서 최적화가 예상대로 작동하지 않을 수 있습니다.

요청 헤더 `x-edgeoptimize-request` 값이 `fo`인 경우, 발신 응답 헤더 `x-edgeoptimize-fo`를 `true`로 설정합니다.

![장애 조치(Failover) 규칙](/help/assets/optimize-at-edge/akamai-step9-failover-rules.png)

사이트 장애 조치(Failover)는 Edge Optimize가 `4XX` 또는 `5XX` 오류를 반환하는 경우, 요청이 자동으로 기본 원본으로 라우팅되어 최종 사용자가 응답을 계속 받게 됩니다.

| 시나리오 | 비헤이비어 |
| --- | --- |
| Edge Optimize는 `2XX`를 반환합니다. | 최적화된 응답을 클라이언트에 제공합니다. |
| Edge Optimize는 `4XX` 또는 `5XX`를 반환합니다. | 요청은 기본 원본으로 다시 라우팅됩니다. |

## 설정 확인

설정을 완료한 후 봇 트래픽이 Edge Optimize로 라우팅되고 있으며 사람 트래픽이 영향을 받지 않는지 확인합니다.

**1. 봇 트래픽 테스트(최적화해야 함)**

에이전틱 사용자 에이전트를 사용하여 AI 봇 요청을 시뮬레이션합니다.

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: chatgpt-user"
```

성공적인 응답에는 요청이 Edge Optimize를 통해 라우팅되었음을 확인하는 `x-edgeoptimize-request-id` 헤더가 포함됩니다.

```
< HTTP/2 200
< x-edgeoptimize-request-id: 50fce12d-0519-4fc6-af78-d928785c1b85
```

**2. 사람 트래픽 테스트(영향을 받지 않아야 함)**

일반 사람 브라우저 요청을 시뮬레이션합니다.

```
curl -svo /dev/null https://www.example.com/page.html \
  --header "user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36"
```

응답에는 `x-edgeoptimize-request-id` 헤더가 **없어야** 합니다. 페이지 콘텐츠와 응답 시간은 Optimize at Edge를 활성화하기 전과 동일하게 유지되어야 합니다.

**3. 두 시나리오를 구분하는 방법**

| 헤더 | 봇 트래픽(최적화됨) | 사람 트래픽(영향을 받지 않음) |
|---|---|---|
| `x-edgeoptimize-request-id` | 있음 - 고유한 요청 ID가 포함되어 있습니다. | 없음 |
| `x-edgeoptimize-fo` | 장애 조치가 발생한 경우에만 표시됩니다(값: `true`). | 없음 |

Adobe Brand Visibility UI에서 트래픽 라우팅 상태를 확인할 수도 있습니다. **고객 구성**&#x200B;으로 이동하여 **CDN 구성** 탭을 선택합니다.

![AI 에이전트에 최적화 배포 — 완료됨](/help/assets/optimize-at-edge/byocdn-CDN-traffic-routed-tick-akamai.png)

{{return-to-overview}}
