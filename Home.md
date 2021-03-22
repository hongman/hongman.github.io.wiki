패치 관련 사항

보안 프로그램 정책 페이지 노출 순서 변경

기존 : 보안 프로그램 설치 페이지 -> Workspace One 로그인 페이지 -> Workspace One 카탈로그 접근
변경 : Workspace One 로그인 페이지 -> 보안 프로그램 설치 페이지 -> Workspace One 카탈로그 접근
 
특정 사용자에 대해 보안 프로그램 설치 페이지 예외 정책 설정

기존 : 모든 사용자가 보안 프로그램 설치 페이지에서 확인을 받아야 Workspace One 접근 가능
변경 : 정책이 설정 된 특정 사용자는 보안 프로그램 설치 페이지 bypass

보안 프로그램 설치 페이지에 등록된 프로그램들의 버전 관리 및 필수/선택 여부 제어

기존 : SmartAPM 서버 내에 모든 정보가 기록되어있어, 보안 프로그램 등 변경 시 패치가 반드시 이루어 져야 했음
변경 : SmartAPM 패치를 위해 중단하지 않아도, 필수/선택 프로그램 선택 및 버전 변경 가능

ex. Horizon Client 보안 취약점이 등장하여, 버전 5.5.0.14558 -> 상위 버전으로 가야함(필수), 그 동안 T-Cube는 선택적으로 설치하게 정책 변경

통합 설치 패키지 구성 변경 => 이번 패치 부터는 패치 시 마다 통합 패키지를 다 받아서 설치 할 필요가 X, SmartAPM 단일 패키지만 패치 시 사용 가능

기존 : 통합 설치 패키지 내 SmartAPM 모듈 + VMware Horizon Client + T-Cube + Airwatch 가 존재 => SmartAPM 모듈을 업그레이드 하기 위해선 통합패키지를 매번 설치해야 했던 불편함 존재
변경 : 통합 설치 패키지 내 SmartAPM 패키지 + 이하가 존재 

SmartAPM 데이터베이스에 진단 로그 등을 작성하여, 장애 상황 시 참고 가능(dbo.Audit) => 장애 상황 시 Properties 내용을 보고 진단 가능

Image


SmartAPM 데이터베이스 內 사외 접속 사용자들의 Login 이력 적재 시작(dbo.WS1Aceess_Login) => 패치 후 보안 감사 팀에 전달 가능

Image


IsVIP : 2번 내용과 연결
LoginSuccess 는 로그인 성공 여부
NULL 인 항목은 SmartAPM Agent가 패치 되면서 적용 될 내용

SmartAPM의 프레임워크 변경 및 개선 -> 현재 버전 대비 30% 속도 향상

보안 감사 관련 사항
 
SmartAPM 모듈 난독화 적용 -> 테스트 완료