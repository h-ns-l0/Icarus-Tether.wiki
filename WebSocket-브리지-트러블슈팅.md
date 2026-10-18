
운영자 대시보드와 보안 프록시를 연결하는 WebSocket 브리지에서
**장애 전파와 제어 명령의 무단 실행 위험**을 줄이기 위해 적용한 설계를 정리했습니다.

`Node 20+` · `TypeScript` · `ws` · `node:crypto`

---

## 1. WebSocket 브리지 장애 격리

### 문제

WebSocket 브리지는 보안 프록시와 동일한 프로세스에서 실행됩니다.

이 구조에서는 브리지 포트 충돌이나 처리되지 않은 예외가
프록시 전체의 종료로 이어질 위험이 있습니다.

프록시가 중단되면 도구 호출 판정·차단 기능도 함께 중단될 수 있습니다.

### 해결

**핵심 보안 기능과 대시보드의 장애 처리 경계를 분리했습니다.**

- WebSocket 서버의 `error` 이벤트를 별도로 처리
- `EADDRINUSE` 발생 시 오류를 기록하고 프로세스 종료 방지
- 메시지 처리 예외를 개별 WebSocket 핸들러에서 처리
- 연결된 클라이언트가 없더라도 이벤트 방송이 실패하지 않도록 구성

```typescript
server.on("error", (err: NodeJS.ErrnoException) => {
  if (err.code === "EADDRINUSE") {
    console.error("[bridge] 포트 사용 중");
  } else {
    console.error("[bridge] 웹소켓 서버 오류:", err);
  }
  wss = null;
});
```

### 설계 판단

브리지를 별도 프로세스로 분리하는 방법도 고려할 수 있지만,
HITL 승인 상태는 정책 엔진의 프로세스 메모리에서 관리됩니다.

별도 프로세스로 분리하면 상태 변경을 위한 추가적인 IPC 구조가 필요합니다.

따라서 현재 구조를 유지하면서 **브리지의 오류 처리 경계를 강화하는 방식**을 적용했습니다.

**Source**
- [WebSocket 서버 오류 처리](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L442-L493)
- [메시지 처리 예외 격리](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L495-L506)

---

## 2. WebSocket 제어 명령 접근 제한

### 문제

대시보드는 실시간 이벤트를 조회하는 기능뿐 아니라
HITL 승인·거부 및 데이터 정화 명령도 전달합니다.

접근 제어가 없다면 브리지에 연결한 클라이언트가
보안 정책의 처리 결과를 임의로 변경할 위험이 있습니다.

### 해결

**접근 범위를 제한하고, 관측과 제어 명령의 권한을 구분했습니다.**

| 구분 | 적용 방식 |
|:---|:---|
| 네트워크 접근 | `127.0.0.1` 루프백 바인딩 |
| 브라우저 연결 | 허용된 Origin 검사 |
| 관측 기능 | 별도 제어 토큰 없이 이벤트 수신 |
| 상태 변경 | 승인·거부·정화 명령에 제어 토큰 검증 |

프록시가 시작될 때 UUID 기반 제어 토큰을 생성합니다.

상태를 변경하는 명령에는 해당 토큰이 필요하며,
검증에 실패하면 명령을 실행하지 않고 거부 응답을 반환합니다.

```typescript
if (
  msg.type &&
  CONTROL_TYPES.has(msg.type) &&
  !tokenMatches(msg.token)
) {
  socket.send(JSON.stringify({
    type: "control_rejected",
    reason: "제어 토큰이 필요합니다."
  }));
  return;
}
```

토큰 비교에는 `timingSafeEqual()`을 사용하여
값 비교 과정에서 발생할 수 있는 타이밍 차이를 줄였습니다.

**Source**
- [제어 토큰 생성 및 파일 전달](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L450-L463)
- [제어 토큰 검증 및 보관 경로](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L39-L58)
- [제어 명령 접근 제한](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L370-L392)
- [루프백 바인딩 및 Origin 검사](https://github.com/h-ns-l0/Icarus-Tether/blob/main/proxy/src/dashboard-bridge.ts#L464-L476)

---

## 3. 구현 결과 및 한계

| 항목 | 구현 결과 및 한계 |
|:---|:---|
| 장애 격리 | 서버 오류 이벤트와 메시지 처리 예외에 대한 격리 로직 적용 |
| 접근 제한 | 루프백 바인딩으로 외부 네트워크의 직접 접근 제한 |
| 제어 권한 | 상태 변경 명령에 토큰 검증 적용 |
| Origin 검사 | Origin 헤더가 없는 클라이언트는 허용하므로 인증 수단으로는 불충분 |
| 제어 토큰 | 프로세스 실행 중 재사용되며, 토큰 유출 시 제어 명령 실행 가능 |

현재 구현은 **로컬 환경에서 운영되는 보안 게이트웨이**를 전제로 합니다.

브리지의 일반적인 오류와 무단 상태 변경 위험에 대응하지만,
모든 프로세스 장애나 로컬 환경의 공격을 차단하는 구조는 아닙니다.

---

[[Home]] · [[감사 로그 무결성 검증]] · [[인젝션 탐지와 PII 마스킹]] · [[운영자 대시보드]]
