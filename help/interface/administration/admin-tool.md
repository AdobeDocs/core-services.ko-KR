---
title: 사용자 및 사용자 세부 정보 보기
description: CX Enterprise의 관리 도구에 대해 알아봅니다. 모든 CX Enterprise 사용자 및 정책의 정렬 및 필터링 가능한 목록을 봅니다.
index: true
feature: Admin Console
topic: Administration
role: Admin
level: Experienced
exl-id: 127eecdd-3862-48ba-8cf6-a8082d2b7bae
autotag-review: '2026-05-12T21:20:07.920Z'
TQID: 'https://experienceleague.adobe.com/UF7Yw3I7-TeV5zCGajQwMDyc57ousR8aRomOigntA68'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: f7bdf6be-dd3b-4d2d-ac52-0e62ed0d3102
    internal-label: Admin Console
feature_v2:
  - id: fdbb8fc9-ffa3-4b86-88fe-aa4c5a3e1bc6
    internal-label: Administration
subfeature_v2:
  - id: eb7e29b9-c5e9-4ed0-8e4b-6465dabb3cb1
    internal-label: Admin tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: bce87dde-a4ab-44c9-8a18-ad66e4ddb377
    internal-label: Customer experience
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fd34ce3c983478c3efe2358b6fc90b30574936ce
workflow-type: tm+mt
source-wordcount: '945'
ht-degree: 11%
---
# CX Enterprise 사용자 및 정책 보기 {#view-cx-enterprise-users-and-policies}

[!UICONTROL 관리 도구]은(는) CX Enterprise 조직의 사용자 및 제품 프로필을 정렬 및 필터링 가능한 보기로 제공합니다. 사용자 액세스, 관리자 역할 및 로그인 활동을 검토하거나 제품 프로필과 연결된 사용자, 그룹, 개발자, 통합 및 관리자를 검사하는 데 사용합니다.

## 시작하기에 앞서 {#before-you-begin}

CX Enterprise에 대한 관리 액세스 권한이 있어야 합니다.

## 관리 도구 액세스 {#access-the-admin-tool}

1. [Adobe Experience Cloud](https://experience.adobe.com/)에 로그인합니다.

   ![관리 도구에 액세스](../assets/admin-tool.png)

1. **[!UICONTROL 빠른 액세스]**&#x200B;에서 **[!UICONTROL 관리 도구]**&#x200B;를 선택합니다.

   또는 Experience Cloud URL에서 `home`을(를) `admin`(으)로 바꾸십시오.

[!UICONTROL 사용자] 페이지가 열립니다.

## 사용자 보기 및 필터링 {#view-and-filter-users}

[!UICONTROL 사용자] 페이지에는 조직에서 CX Enterprise에 액세스할 수 있는 사용자가 표시됩니다. 이 페이지를 사용하여 애플리케이션 권한 및 최근 로그인 활동을 검토합니다.

![관리 도구 사용자 페이지](../assets/admin-tool-users.png)

| 요소 | 설명 |
| --- | --- |
| [!UICONTROL 이름] | 사용자의 이름과 성입니다. 세부 정보를 보려면 사용자 이름을 선택하십시오. |
| [!UICONTROL 이메일] | 사용자 계정과 연결된 이메일 주소. |
| [!UICONTROL ID 유형] | 사용자 계정의 ID 유형입니다. 자세한 내용은 [Adobe Admin Console의 ID 유형](https://helpx.adobe.com/kr/business/enterprise/identity-sso/set-up-identity/identity-types.html)을 참조하세요. |
| [!UICONTROL 솔루션] | 사용자가 액세스할 수 있는 CX Enterprise 애플리케이션. |
| [!UICONTROL 마지막 로그인] | 사용자가 CX Enterprise에 로그인한 가장 최근 시간 및 날짜입니다. |

사용자 목록을 사용자 정의하려면

* 이름 또는 이메일로 사용자를 검색합니다. 검색 텍스트는 입력한 텍스트와 일치합니다.
* [!UICONTROL 이름], [!UICONTROL 전자 메일] 또는 [!UICONTROL 마지막 로그인]을 오름차순 또는 내림차순으로 정렬합니다.
* 여러 필터를 적용하려면 **[!UICONTROL 필터링 기준]**&#x200B;을 선택하세요.

여러 필터 범주를 적용하면 보기에서 해당 필터 범주를 AND 논리와 결합합니다. 동일한 범주 내의 여러 값은 OR 논리를 사용합니다.

| 요소 | 설명 |
| --- | --- |
| [!UICONTROL 전자 메일 도메인] | 이메일 주소에서 하나 이상의 문자 문자열로 필터링합니다. 각 검색어 뒤에 Enter 키를 눌러 다른 값을 추가합니다. |
| [!UICONTROL ID 유형] | 하나 이상의 ID 유형별로 필터링합니다. |
| [!UICONTROL 솔루션] | 하나 이상의 애플리케이션별로 필터링합니다. |

## 사용자 세부 사항 보기 {#view-user-details}

1. [!UICONTROL 사용자] 페이지에서 사용자의 전자 메일 주소를 선택합니다.

   ![관리 도구에서 사용자 세부 정보 보기](../assets/admin-tool-user-details.png)

세부 보기에는 사용자의 애플리케이션 액세스, 관리 및 제품 역할 및 로그인 정보가 표시됩니다.

### 정보 {#about-user}

**정보** 섹션에는 사용자 계정이 다음과 같이 요약되어 있습니다.

* 사용자 아바타 및 시스템 관리자 배지(해당하는 경우)
* 이름
* 이메일
* 사용자 이름. Federated ID 계정은 이메일 주소와 다른 사용자 이름을 사용할 수 있습니다.
* [ID 유형](https://helpx.adobe.com/kr/business/enterprise/identity-sso/set-up-identity/identity-types.html)
* 국가
* 마지막 로그인

### 솔루션 요약 {#solutions-summary}

**솔루션** 섹션에는 해당되는 경우 제품 관리 역할을 포함하여 사용자가 액세스할 수 있는 CX Enterprise 응용 프로그램이 요약되어 있습니다.

### 제품 액세스 {#product-access}

**자세한 제품 액세스 목록**&#x200B;은 사용자에게 할당된 모든 제품 프로필을 표시합니다.

| 요소 | 설명 |
| --- | --- |
| [!UICONTROL 제품] | 제품 프로필과 연관된 제품입니다. |
| [!UICONTROL 인스턴스] | 제품 및 제품 프로필과 연관된 인스턴스(예: 테넌트 또는 로그인 회사)입니다. |
| [!UICONTROL 제품 프로필] | 제품 프로필의 고유 이름입니다. |
| [!UICONTROL 그룹별로 할당됨] | 사용자를 제품 프로필과 연결하는 사용자 그룹입니다. 빈 값은 제품 프로필이 직접 할당되었음을 의미합니다. |
| [!UICONTROL 제품 역할] | 제품 프로필 내에서 사용자의 역할입니다. 현재 이 정보는 Adobe Target 제품 프로필에만 적용됩니다. |

## 정책 보기 및 필터링 {#view-and-filter-policies}

제품 프로필 페이지라고도 하는 [!UICONTROL 정책] 페이지에는 조직의 CX Enterprise 제품 프로필이 표시됩니다. 제품, 인스턴스, 사용자, 개발자 및 프로필 세부 사항을 검토할 수 있습니다.

![관리 도구의 정책 페이지](../assets/admin-tool-policies.png)

| 요소 | 설명 |
| --- | --- |
| [!UICONTROL 제품 프로필] | 제품 프로필의 이름입니다. |
| [!UICONTROL 제품] | 제품 프로필과 연관된 제품입니다. |
| [!UICONTROL 인스턴스] | 제품 프로필과 연결된 테넌트 또는 로그인 회사입니다. 대시(-)는 제품이 고유한 인스턴스 또는 테넌트를 사용하지 않음을 나타냅니다. |
| [!UICONTROL 사용자 수] | 직접 또는 그룹 할당을 통해 제품 프로필과 연결된 고유 사용자의 수입니다. |
| [!UICONTROL 개발자 수] | 제품 프로필과 연결된 개발자 수입니다. |

정책 목록을 사용자 지정하려면 다음을 수행합니다.

* 이름별로 제품 프로필을 검색합니다.
* [!UICONTROL 제품 프로필], [!UICONTROL 제품], [!UICONTROL 인스턴스], [!UICONTROL 사용자 수] 또는 [!UICONTROL 개발자 수]를 오름차순 또는 내림차순으로 정렬합니다.
* 인스턴스 또는 솔루션에 대한 필터를 적용하려면 **[!UICONTROL 필터링 기준]**&#x200B;을 선택하세요.

| 요소 | 설명 |
| --- | --- |
| [!UICONTROL 인스턴스] | 인스턴스 열에서 하나 이상의 문자 문자열로 필터링합니다. 각 검색어 뒤에 Enter 키를 눌러 다른 값을 추가합니다. |
| [!UICONTROL 솔루션] | 하나 이상의 애플리케이션별로 필터링합니다. |

## 정책 세부 사항 보기 {#view-policy-details}

1. [!UICONTROL 정책] 페이지에서 제품 프로필 이름을 선택합니다.

   ![관리 도구에서 정책 세부 정보 보기](../assets/admin-tool-policy-detail.png)

자세히 보기에는 제품 프로필과 연결된 사용자, 그룹, 개발자, 통합, 관리자, 권한 및 리소스가 표시됩니다.

제품 프로필 세부 사항을 CSV 파일로 내보낼 수 있습니다.

* **제목 세부 정보**: 사용자, 사용자 그룹, 개발자, 통합 및 관리자
* **권한 및 리소스**: 제품 프로필에 포함된 권한 및 리소스

### 요약 {#policy-summary}

**요약** 섹션에 다음이 표시됩니다.

* 제품 프로필 이름
* 사용자 수
* 개발자 수
* 통합 수
* 관련 프로젝트
* 인스턴스

### 주제 {#detailed-subject-list}

**자세한 제목 목록**&#x200B;에는 제품 프로필에 할당된 모든 사용자, 사용자 그룹, 개발자, 통합 및 관리자가 표시됩니다.

| 탭 | 설명 |
| --- | --- |
| [!UICONTROL 사용자] | 제품 프로필에 포함된 사용자. [!UICONTROL 그룹별로 할당됨] 열에 그룹 기반 할당이 표시됩니다. |
| [!UICONTROL 사용자 그룹] | 제품 프로필과 연결된 사용자 그룹. |
| [!UICONTROL 개발자] | 제품 프로필과 연계된 개발자. |
| [!UICONTROL 통합] | 제품 프로필과 연결된 통합. |
| [!UICONTROL 관리자] | 제품 프로필과 연결된 관리자. |

### 권한 및 리소스 {#permissions-and-resources}

**자세한 권한 및 리소스 목록**&#x200B;에는 제품 프로필에 사용할 수 있는 권한 및 리소스가 표시됩니다. 확인 표시(✔)는 항목이 포함되어 있음을 나타냅니다.

탭과 열은 제품 프로필에 적용되는 제품 및 리소스 카테고리에 따라 항목을 그룹화합니다.

## 이 주제에 대한 추가 도움말 {#more-help}

* [Adobe Admin Console에서 사용자 관리](https://helpx.adobe.com/kr/business/enterprise/users/understand-user-management/user-management-overview.html)
