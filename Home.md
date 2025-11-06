<h1 align="center">🚀 Salesforce Internal Wiki</h1>
<p align="center">Admin Configuration • Developer Debug • Release • API • Security</p>

---

## 📂 Wiki Directory

> Salesforce 운영 및 개발 중 발생한 이슈, 변경사항, 레퍼런스를 체계적으로 분류합니다.  
> 아래 카테고리를 클릭하면 세부 내용을 확인할 수 있습니다.

---

<details open>
  <summary><b>🧭 Admin 관련 (Admin Operations)</b></summary>

<br>  

&nbsp;&nbsp;**🔧 설정 / 권한 이슈**

- [Permission Setup](Permission-Setup) — Profile, Permission Set 접근 권한 구조 정리
- [Record Type Access Error](RecordType-Error) — 사용자별 Record Type 미할당 이슈
- [Validation Rule Conflicts](Validation-Conflict) — 중복 Validation Rule 충돌 사례
- [Sharing Rule Setup](Sharing-Rule) — 레코드 공유 설정 및 예외 케이스 정리

&nbsp;&nbsp;**⚙️ 배포 / 구성 문제**
- [Change Set Deployment Errors](ChangeSet-Errors) — Inbound Change Set 오류 사례 정리
- [Layout Name Conflict](Layout-Conflict) — 중복 이름 오류 및 해결방안
- [Navigation Item Visibility](Navigation-Issue) — App Navigation 메뉴 표시 문제
- [File Count Sync Delay](FileCount-Delay) — 파일 업로드 후 카운트 지연 현상

</details>

---

<details>
  <summary><b>🧩 Developer 관련 (Development Issues)</b></summary>

<br>  

&nbsp;&nbsp;**💻 코드 / 트리거 이슈**
- [Trigger Permission Error](Trigger-Permission-Error) — Object 접근 권한 부족으로 트리거 실패
- [Recursive Trigger Handling](Recursive-Trigger) — after update 중복 호출 방지 로직
- [SOQL Timeout Issues](SOQL-Timeout-Issues) — 비효율 쿼리로 인한 Timeout 사례
- [Bulk DML Optimization](Bulk-DML-Optimization) — 대용량 데이터 처리 최적화 전략

&nbsp;&nbsp;**🧠 Debug / 로그 분석**
- [Debug Log Analysis](Debug-Tips) — 로그 필터링, Exception 추적
- [Apex Error Tracking](Apex-Error-Tracking) — Exception 핸들링 및 로깅 구조
- [Test Class Patterns](Test-Patterns) — Mocking 및 비동기 테스트 패턴

</details>

---

<details>
  <summary><b>📦 Release / Update Notes</b></summary>

<br>  

&nbsp;&nbsp;- [2025 March Release](Release-2025-Mar) — Lightning Page 성능 개선 및 Validation Rule 강화  
&nbsp;&nbsp;- [2025 February Release](Release-2025-Feb) — Permission 구조 리팩터링 및 File Sync 안정화  
&nbsp;&nbsp;- [Patch & Hotfix Updates](Patch-Updates) — 긴급 배포 및 버그 수정 내역  

</details>

---

<details>
  <summary><b>🔌 API 연동 관련 (Integration)</b></summary>

<br>  

&nbsp;&nbsp;- [API Integration Guide](API-Integration) — REST API 구조 및 인증 규칙  
&nbsp;&nbsp;- [Miraesoft Sync Logic](Miraesoft-Sync) — 단방향 데이터 동기화 구조  
&nbsp;&nbsp;- [Token Expiration Issue](Token-Issue) — 외부 서버 인증 만료 사례  
&nbsp;&nbsp;- [Transactional Outbox Pattern](Outbox-Pattern) — Kafka 발행 안정화 아키텍처  

</details>

---

<details>
  <summary><b>🔐 보안 / 인증 관련 (Security & SSO)</b></summary>

<br>  

&nbsp;&nbsp;- [SSO Troubleshooting](SSO-Troubleshooting) — Okta / Salesforce SSO 설정 및 인증서 갱신  
&nbsp;&nbsp;- [Certificate Renewal Policy](Certificate-Guide) — 인증서 만료 대응 절차  
&nbsp;&nbsp;- [User Access Control](Access-Policy) — 사용자 접근 정책 및 로그인 제한  
&nbsp;&nbsp;- [Session Management](Session-Timeout) — 세션 만료 및 자동 로그아웃 정책  

</details>

---

<details>
  <summary><b>📚 Reference & Internal Docs</b></summary>

<br>  

&nbsp;&nbsp;- [Apex Coding Standards](Apex-Standards) — 개발 컨벤션 및 네이밍 규칙  
&nbsp;&nbsp;- [Deployment Process](Deployment-Guide) — Change Set / Metadata 배포 절차  
&nbsp;&nbsp;- [Monitoring Dashboard](Monitoring-Dashboard) — 로그 수집 및 실시간 모니터링 구성  
&nbsp;&nbsp;- [Data Sync Tracking Fields](Data-Sync-Tracking) — 변경 데이터 추적 플래그 관리  

</details>

---

<p align="center">
  <sub>Maintained by Salesforce CSS DevOps Team • Last Updated: 2025-11</sub>
</p>
