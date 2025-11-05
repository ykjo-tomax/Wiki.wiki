<h1 align="center">🚀 Salesforce Internal Wiki</h1>
<p align="center">Error Handling • Debugging • Release Notes • Reference Docs</p>

---

## ⚠️ Troubleshooting (문제 해결 사례)

---

### ❌ Trigger 실행 시 Permission Error 발생
**원인:** 특정 사용자 프로파일에서 Object 접근 권한 미설정  
**해결:** 관련 Object의 Read/Write 권한을 Profile 또는 Permission Set에서 추가  
🔗 [Permission Setup 문서 보기](Permission-Setup)

---

### ⚡ API 연동 시 Token Expired 오류
**원인:** 외부 서버와의 세션 만료 시간 불일치  
**해결:** Token Refresh Logic 개선 및 일정 주기 재발급 로직 추가  
🔗 [API Integration 문서 보기](API-Integration)

---

### 🕒 SOQL Timeout 발생
**원인:** 비선택적 필터로 인해 인덱스 미사용  
**해결:** 조건절 인덱싱 필드로 제한하거나 Query Plan Tool로 점검  
🔗 [SOQL Timeout Issues 문서 보기](SOQL-Timeout-Issues)

---

### 🧩 Trigger 중복 실행 문제
**원인:** after update trigger 내에서 재귀 호출 발생  
**해결:** static 변수 사용 또는 Trigger Framework 패턴 적용  
🔗 [Trigger Troubleshooting 보기](Trigger-Issues)

---

## 🧠 Debug & Logs

- [Apex Debugging Guide](Apex-Debugging) — Apex 코드 실행 추적 및 로깅 전략  
- [Debug Log Analysis](Debug-Tips) — 로그 필터링 및 주요 Exception 확인법  
- [Integration Log Tracking](Integration-Logs) — 외부 연동 로그 모니터링 가이드  

---

## 📦 Release & Update Notes

---

### 2025 Mar Release
**주요 변경 사항:** Lightning Page 성능 개선, Validation Rule 보강  
🔗 [Release Notes 보기](Release-2025-Mar)

---

### 2025 Feb Release
**주요 변경 사항:** Permission 모델 리팩터링, File Sync 안정화  
🔗 [Release Notes 보기](Release-2025-Feb)

---

### Patch Updates
**주요 변경 사항:** Hotfix / 긴급 패치 내역 집계  
🔗 [Patch Updates 보기](Patch-Updates)

---

## 📚 Reference Docs

---

### 📘 API Integration
내부·외부 API 연동 규칙, 인증 토큰 관리, 요청/응답 샘플  
🔗 [문서 보기](API-Integration)

---

### 🔐 Permission Setup
Profile 및 Permission Set 구조, Role Hierarchy 설계 원칙  
🔗 [문서 보기](Permission-Setup)

---

### 🔑 SSO Troubleshooting
Okta / Salesforce 인증 구성 및 인증서 갱신 절차  
🔗 [문서 보기](SSO-Troubleshooting)

---

<p align="center">
  <sub>Maintained by YOUR_TEAM • Last Updated: 2025-11</sub>
</p>
