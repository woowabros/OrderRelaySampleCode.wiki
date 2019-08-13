**1.0.0.0**
 - SampleCode Update, Dll, DiagnosysDelivery.exe Update

**1.0.1.0**
 - IsBaeminInstalled, IsBaeminRunning 함수 추가

**1.0.2.0**
 - 서버가 존재하지 않을 때 Error가 500ms 동안 Hang걸리던 문제 수정
 - PC접수가 Process Kill로 종료되었을 때 OnDisconnected Event가 발생하지 않던 버그 수정

**1.0.3.0**
 - PC접수에서 동적으로 할당된 Port를 사용하여 접속할 수 있도록 수정

**1.2.0.0**
 - TOnNewDeliveryFunc에 요청사항 필드 추가
 - UpdateDeliveryStatus 함수 추가
 - OnDisconnected Event이후에 정상적으로 접속이 종료되지 않아 InitializeService함수가 실패하던 버그 수정