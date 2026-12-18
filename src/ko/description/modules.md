# 애플리케이션 모듈

## 주요 모듈

애플리케이션은 네 개의 모듈로 구성됩니다:

- `dv-merchant` — 웹 서버, 결제 양식과 관리 패널, 거래소 연동 및 모든 비즈니스 로직: 프로젝트, 고객 지갑, 상점으로의 웹훅 전송, 수신한 암호화폐의 전달 규칙.
- `dv-processing` — 블록체인 작업: 지갑 주소를 생성하고, 입금을 추적하며, `dv-merchant`의 요청에 따라 트랜잭션을 만들어 전송합니다. 버전 0.10부터는 키를 보관하지 않으며 모든 트랜잭션은 `dv-signer`를 통해 서명됩니다.
- `dv-signer` — 키 보관소. 소유자의 니모닉을 암호화하여 보관하고 `dv-processing`의 요청에 따라 트랜잭션에 서명합니다. 키는 어디에도 저장되지 않는 마스터 비밀번호로 암호화되어 있어, 재시작할 때마다 보관소를 잠금 해제해야 합니다(`sudo dv-signer admin unlock`). 임의 주소로의 출금과 콜드 지갑 목록 변경은 `dv-signer`가 직접 확인하는 2FA 코드로 승인됩니다.
- `dv-updater` — `dv-merchant`와 `dv-processing`의 자동 업데이트. `dv-merchant`에서 관리합니다.

`dv-signer`는 다른 모듈과 같은 서버에 설치하거나 별도 서버에 설치할 수 있습니다. 같은 서버에서는 `127.0.0.1`에서만 수신합니다. 별도 서버에서는 상호 검증된 인증서로 `dv-processing`만 연결합니다([설치](../installation/installation.md) 참조).

## 추가 패키지

생태계에는 보조 서비스(PostgreSQL, Redis 등)를 설치하고 구성하는 데 사용할 수 있는 추가 패키지와 도구가 제공됩니다. 구성과 설치 방법은 운영 체제와 애플리케이션의 구체적인 빌드에 따라 다를 수 있습니다.

## 애플리케이션 배치 및 사용자 권한

`dv-merchant`, `dv-processing`, `dv-updater`는 `/home/dv` 디렉터리에 설치됩니다. 이를 위해 시스템 사용자 `dv:dv`가 자동으로 생성되며, 이 사용자가 서비스를 실행하고 구성 파일을 소유합니다.

`dv-signer`는 별도의 시스템 사용자 `dv-signer`로 실행되며 시스템 디렉터리에 위치합니다:

| 경로 | 용도 |
|---|---|
| `/usr/bin/dv-signer` | 실행 파일 |
| `/etc/dv-signer/config.yaml` | 구성 |
| `/etc/dv-signer/tls/` | 서버 인증서와 키 |
| `/var/lib/dv-signer/db` | 암호화된 키 보관소 |
| `/var/lib/dv-signer/backup` | 암호화된 백업 |
| `/run/dv-signer/admin.sock` | `dv-signer admin` 명령용 소켓; root와 `dv-signer-admin` 그룹이 접근 가능 |

PostgreSQL, Redis 같은 서비스는 운영 체제의 표준 도구 또는 애플리케이션과 함께 제공되는 자동화 도구로 설치됩니다. 일반 시스템 계정과 표준 포트를 사용합니다(구성에서 다른 포트를 지정하지 않은 경우).
서비스 자동 시작은 `systemd`로 처리됩니다.
