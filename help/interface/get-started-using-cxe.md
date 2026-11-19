---
title: CX Enterprise 사용 시작하기
description: CX Enterprise에 로그인하고, 애플리케이션을 시작하고, 통합 헤더에 익숙해지는 방법을 알아봅니다. 다음 단계를 사용하여 빠르게 시작하고 실행합니다.
solution: CX Enterprise
feature: Central Interface Components
topic: Administration
role: Admin, User
level: Beginner
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: ecde38a8abc308acc666c6a0cb321c716921d2da
workflow-type: tm+mt
source-wordcount: '560'
ht-degree: 33%
---
# CX Enterprise 사용 시작하기 {#get-started}

[Adobe CX Enterprise](https://experience.adobe.com)에 로그인하여 응용 프로그램을 시작한 다음 통합 헤더를 사용하여 프로필을 관리하고 알림을 확인하며 도움말을 찾습니다.

## 시작하기에 앞서 {#before-you-begin}

조직의 CX Enterprise 제품에 대해 프로비저닝된 Adobe ID이 필요합니다. 로그인할 수 없거나 예상한 응용 프로그램이 없으면 [!UICONTROL CX Enterprise] [관리자](administration/admin-console.md)에게 문의하세요.

## CX Enterprise에 로그인 {#sign-in}

로그인한 다음 올바른 [조직](administration/organizations.md)에 속해 있는지 확인하십시오.

1. [Adobe CX Enterprise](https://experience.adobe.com)&#x200B;(으)로 이동합니다.
1. Adobe 이메일 주소를 입력한 다음 **[!UICONTROL 계속]**&#x200B;을 클릭합니다.
1. 계정을 클릭합니다.
1. 암호를 입력합니다.
1. 올바른 조직에 속해 있는지 확인합니다.

   ![올바른 조직에 속해 있는지 확인합니다](assets/organizations-menu.png)

   **조직 확인**

   [조직](administration/organizations.md)은 인터페이스 헤더에 표시됩니다.

   조직이 Federated ID를 사용하는 경우 CX Enterprise을 통해 이메일 주소와 암호를 입력할 필요 없이 조직의 SSO(Single Sign-On)로 로그인할 수 있습니다. 이 작업을 수행하려면 `#/sso:@domain`을(를) CX Enterprise URL(`https://experience.adobe.com`)에 추가하십시오.

   예를 들어 조직에 Federated ID와 도메인 `example.com`가 있는 경우 URL 링크를 `https://experience.adobe.com/#/sso:@example.com`로 설정합니다. 애플리케이션 경로가 추가된 이 URL을 책갈피로 지정하여 바로 특정 애플리케이션으로 이동할 수도 있습니다. (예: Adobe Analytics의 경우 `https://experience.adobe.com/#/sso:@example.com/analytics`.)

   **참고:** 조직의 관리자가 IP 주소별로 Adobe 제품에 대한 액세스를 제한할 수 있습니다. 이 경우 CX Enterprise에 로그인하거나 이 기능이 활성화된 조직으로 전환하면 오류가 발생할 수 있습니다. 자세한 내용은 [IP 주소로 제품 액세스 제한](https://helpx.adobe.com/kr/enterprise/using/ip-based-access.html)을 참조하세요.

## CX Enterprise 애플리케이션 액세스 {#applications}

CX Enterprise에 로그인한 후 통합 헤더에서 모든 애플리케이션, 서비스 및 조직에 빠르게 액세스할 수 있습니다.

조직의 CX Enterprise 응용 프로그램 및 서비스에 액세스하려면 응용 프로그램 선택기 ![메뉴](assets/apps-icon.png)(으)로 이동하십시오.

![CX Enterprise 응용 프로그램에 액세스](assets/application-menu.png)

## 사용자 프로필 관리 {#profile}

[!UICONTROL 프로필] 메뉴에서 다음 작업을 수행할 수 있습니다.

* 어두운 테마 지정 (일부 애플리케이션에서는 이 테마를 지원하지 않음)
* CX Enterprise [환경 설정](features/account-preferences.md) 관리
* [조직](administration/organizations.md) 선택 또는 검색
* [!UICONTROL 법적 고지 사항] 보기
* 로그아웃
* 계정 환경 설정, 알림 및 구독 구성

## 제품 내 알림 및 공지 사항 보기 {#notifications}

알림 및 공지 사항을 보려면 종 모양 아이콘을 클릭하십시오. 공지 사항은 제품 릴리스, 유지 관리 알림, 공유 항목 및 승인 요청을 포함한 관련성 있고 실행 가능한 업데이트일 수 있습니다.

![알림 및 공지](assets/notifications-menu-small.png)

알림 및 알림을 관리하려면 [계정 환경 설정 및 알림](features/account-preferences.md)을 참조하세요.

## 도움말 및 지원 요청 {#help}

헤더의 **[!UICONTROL 도움말 센터]**(![에셋](assets/help-icon.png))를 사용하여 [Experience League](https://experienceleague.adobe.com/ko#home)의 도움말 콘텐츠(설명서, 튜토리얼 및 교육 과정)와 개별 애플리케이션의 추가 리소스가 포함된 학습 및 도움말을 이용하십시오. 자유 형식의 피드백을 제출하고 우선순위가 지정된 지원 티켓을 만들 수도 있습니다.

![도움말 및 지원 요청](assets/search-menu.png)

[!UICONTROL 도움말] 메뉴로 다음에 액세스할 수도 있습니다.

* **[!UICONTROL 지원]:** 지원 티켓을 만들거나 Twitter를 사용하여 [!UICONTROL 지원]에 문의하세요.
* **[!UICONTROL 피드백]:** CX Enterprise 경험에 대한 피드백을 공유합니다. 피드백은 Adobe의 제품 및 서비스를 개선하는 데 사용됩니다.
* **[!UICONTROL 상태]:** `https://status.adobe.com/ko-kr/experience_cloud`(으)로 이동하여 제품 작동 상태 및 [!UICONTROL 구독 관리]를 확인하세요.
* **[!UICONTROL Developer Connection]:** `adobe.io`(으)로 이동하여 개발자 설명서를 찾습니다.

## 이 항목에 대한 추가 도움말 {#more-help}

* [Admin Console의 사용자 및 제품 관리](administration/admin-console.md)
* [People 서비스 시작](services/getting-started.md)
* [계정 환경 설정 및 알림](features/account-preferences.md)
