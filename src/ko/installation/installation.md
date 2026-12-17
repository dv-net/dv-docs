# 설치

스크립트는 PostgreSQL, Redis, `dv-signer`, `dv-processing`, `dv-merchant`, `dv-updater`를 설치합니다.

서버에 `dv-processing`이 이미 설치되어 있으면 스크립트는 다시 설치하지 않고 업그레이드합니다: [dv-signer로 업그레이드](./upgrade.md)를 참조하세요.

## 한 서버에 설치

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer`는 소유자의 키를 보관하고 트랜잭션에 서명합니다. `dv-processing`과 같은 서버에서는 `127.0.0.1`에서만 수신하며 외부에서 접근할 수 없습니다.

설치 중에 스크립트는 **`dv-signer` 마스터 비밀번호**(12자 이상)를 만들라고 요청합니다. 소유자의 모든 키가 이 비밀번호로 암호화됩니다.

::: danger 마스터 비밀번호는 어디에도 저장되지 않으며 복구할 수 없습니다
안전한 곳에 보관하세요. 이 비밀번호가 없으면 `dv-signer`와 그 백업에 있는 키를 열 수 없습니다.
:::

방화벽이 켜져 있으면 포트 80과 443을 여세요.

## 별도 서버의 dv-signer {#separate-signer}

키는 `dv-processing`만 연결하는 별도 서버에 보관할 수 있습니다.

1. `dv-signer`용 서버에서 아래 명령을 실행하세요. `DV_SIGNER_HOST`에는 `dv-processing`이 연결할 주소를 지정합니다. 기본값은 서버의 첫 번째 IP입니다.

   ```bash
   sudo DV_SIGNER_ONLY=1 DV_SIGNER_HOST=signer.example.com bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

   스크립트는 `dv-signer`를 설치하고 마스터 비밀번호를 묻고, 일회용 연결 코드(`dvs1-…`)가 포함된 두 번째 서버용 명령을 출력합니다. 코드는 2시간 동안 유효합니다.

2. `dv-processing`과 `dv-merchant`용 서버에서 출력된 명령을 실행하세요:

   ```bash
   sudo DV_SIGNER_JOIN=<코드> bash -c "$(curl -fsSL https://dv.net/install.sh)"
   ```

코드에는 `dv-signer`의 주소, 인증서 지문, 일회용 비밀이 들어 있습니다. 서버 간에 키나 인증서를 복사하지 않습니다.

방화벽에서 `dv-signer` 포트(기본 9443)는 **`dv-processing` 서버에만** 여세요. 포트는 `DV_SIGNER_PORT`로 바꿀 수 있습니다.

코드가 만료되었으면 `dv-signer` 서버에서 새 코드를 만드세요:

```bash
sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
```

## dv-processing을 dv-signer에 수동으로 연결 {#manual-join}

버전 0.10부터 `dv-processing`은 `dv-signer` 없이 시작되지 않습니다. `dv-processing`과 `dv-merchant` 패키지는 먼저 설치할 수 있지만, `dv-processing`은 설치되고 잠금 해제된 `dv-signer`에 연결된 후에야 동작합니다. `dv-merchant`는 `dv-processing`을 통해 지갑을 발급하고 출금을 하므로 마찬가지로 그 이후에야 동작합니다.

보통은 스크립트가 `dv-processing`을 직접 연결합니다. 스크립트가 다음 메시지로 끝나면 수동으로 연결해야 합니다:

```
Installation completed, but dv-processing is not connected to dv-signer yet
```

예를 들어 스크립트가 터미널 없이 실행되어 마스터 비밀번호를 물을 수 없었거나, 연결 코드가 만료된 경우입니다.

1. `dv-signer`를 준비하세요. 새 서버에서는 보관소를 만들고(마스터 비밀번호를 묻습니다), 기존 서버에서는 잠금 해제합니다:

   ```bash
   sudo dv-signer admin init      # 새 보관소
   sudo dv-signer admin unlock    # 기존 보관소
   ```

2. `dv-signer` 서버에서 연결 코드를 만드세요. `--addr`에는 `dv-processing`이 연결하는 주소를 지정합니다:

   ```bash
   # 같은 서버의 dv-signer
   sudo dv-signer admin join-token --addr 127.0.0.1:9443 --replace

   # 별도 서버의 dv-signer
   sudo dv-signer admin join-token --addr signer.example.com:9443 --replace
   ```

   명령은 일회용 코드 `dvs1-…`를 출력합니다.

3. `dv-processing` 서버에서 연결하고 다시 시작하세요:

   ```bash
   cd /home/dv/processing && sudo ./dv-processing signer join -c config.yaml <코드>
   sudo chown -R dv:dv /home/dv/processing/signer
   sudo systemctl restart dv-processing
   ```

`signer join`은 코드에 있는 인증서 지문으로 `dv-signer`를 확인하고, 그곳에 `dv-processing`을 등록하며, `config.yaml`에 `signer:` 섹션을 추가합니다. 나머지 구성은 바뀌지 않습니다.

## 설치 후

브라우저에서 `http://<서버 IP>` 또는 이 IP에 연결된 도메인을 열고 설정을 마치세요. 도메인 연결 방법: [도메인 연결](./domain-linking.md).

## 재시작 후 dv-signer 잠금 해제

`dv-signer` 또는 서버를 재시작할 때마다 키 보관소가 잠깁니다. 잠겨 있는 동안 `dv-processing`은 트랜잭션에 서명할 수 없고 출금은 대기합니다. 마스터 비밀번호로 잠금 해제하세요:

```bash
sudo dv-signer admin unlock
```

보관소 상태:

```bash
sudo dv-signer admin status
```

## dv-signer 백업

```bash
sudo dv-signer admin backup
```

백업은 마스터 비밀번호로 암호화되어 `/var/lib/dv-signer/backup`에 저장됩니다. 백업을 정기적으로 다른 서버나 저장 매체로 복사하세요.

## 스크립트 매개변수

매개변수는 `bash -c` 앞에 환경 변수로 지정합니다:

| 변수 | 의미 |
|---|---|
| `DV_SIGNER_ONLY=1` | `dv-signer`만 설치 |
| `DV_SIGNER_HOST=<호스트>` | `dv-signer` 서버의 DNS 이름 또는 IP, `DV_SIGNER_ONLY`와 함께 사용 |
| `DV_SIGNER_PORT=<포트>` | `dv-signer` 포트, 기본값 9443 |
| `DV_SIGNER_JOIN=<코드>` | 다른 서버의 `dv-signer`에 연결 |
| `DV_UPGRADE=1` | 확인 질문 없이 업그레이드 |

터미널 없이(예: 자동화 시스템에서) 실행하면 스크립트가 마스터 비밀번호를 물을 수 없습니다. 이 경우 보관소는 초기화되지 않은 상태로 남고, 스크립트는 수동으로 실행할 명령을 출력합니다.
