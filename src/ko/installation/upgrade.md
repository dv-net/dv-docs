# dv-signer로 업그레이드

버전 0.10부터 `dv-processing`은 `dv-signer`를 통해서만 트랜잭션에 서명하며, 그것 없이는 시작되지 않습니다. 기존 설치는 설치할 때와 같은 스크립트로 업그레이드합니다:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

진행 순서와 업그레이드 후 할 일은 아래에 설명되어 있습니다.

::: warning yum/apt나 관리 패널로 dv-processing을 0.10으로 업데이트하지 마세요
그러면 `dv-processing`이 `dv-signer` 없이 업데이트되어 시작되지 않습니다. 스크립트로만 업그레이드하세요. 스크립트는 먼저 `dv-signer`를 설치하고 백업을 만든 다음 `dv-processing`을 업데이트합니다.

스크립트는 0.10으로 전환할 때만 필요합니다. 이후 버전의 `dv-processing`과 `dv-merchant`는 평소처럼 관리 패널에서 업데이트합니다([이후 업데이트](#later-updates) 참조).
:::

## 업그레이드 전

- 이 서버에 `dv-processing`이 설치되어 있는지 확인하세요: `/home/dv/processing/dv-processing`와 `/home/dv/processing/config.yaml` 파일이 있어야 합니다. 이 파일들이 없으면 스크립트는 업그레이드가 아니라 **새 설치**를 시작합니다.
- `dv-signer` 마스터 비밀번호를 보관할 안전한 곳을 준비하세요. 비밀번호는 어디에도 저장되지 않으며 복구할 수 없습니다.
- 키가 `dv-signer`로 옮겨지는 동안 출금은 대기합니다. 부하가 적은 시간을 고르세요.

## 업그레이드

`dv-processing` 서버에서 실행하세요:

```bash
sudo bash -c "$(curl -fsSL https://dv.net/install.sh)"
```

`dv-signer`를 별도 서버에서 운영하려면 먼저 그 서버에 설치하고([별도 서버의 dv-signer](./installation.md#separate-signer) 참조), `dv-processing` 서버에서 `DV_SIGNER_JOIN=<코드>`가 포함된 출력 명령을 실행하세요.

스크립트는 계획을 보여 주고 `Continue? [y/N]`라고 묻습니다. 답하기 전에는 아무것도 바뀌지 않습니다. 그다음 스크립트는:

1. `dv-signer`를 설치하고 마스터 비밀번호를 만들라고 요청합니다. `dv-signer`가 준비될 때까지 `dv-processing`은 이전처럼 동작합니다;
2. `dv-processing`을 중지하고 데이터베이스, 구성, 실행 파일을 `/root/dv-upgrade-<날짜>`에 백업합니다;
3. `dv-processing`을 업데이트하고 `dv-signer`에 연결합니다;
4. 모든 소유자의 키가 `dv-signer`로 옮겨질 때까지 기다립니다. 이때 `dv-processing`에서는 아무것도 삭제되지 않습니다;
5. `dv-merchant`와 `dv-updater`를 업데이트합니다;
6. `dv-signer`를 백업합니다.

`dv-processing`과 `dv-merchant`의 구성은 덮어쓰지 않습니다. `/home/dv/processing/config.yaml`에는 `signer:` 섹션만 추가됩니다.

문제가 생기면 원인을 해결하고 스크립트를 다시 실행하세요. 멈춘 곳에서 이어서 진행합니다.

## 업그레이드 후

스크립트는 마지막에 이 단계들을 출력합니다. `/root/dv-upgrade-<날짜>/README.txt`에도 저장됩니다.

### 1. 머천트 확인

관리 패널에서 다음을 확인하세요:

- 상점의 잔액과 지갑이 업그레이드 전과 같은지;
- 고객에게 새 지갑이 발급되는지;
- 그 지갑으로의 결제가 입금 처리되는지;
- 출금(이체)이 완료되는지.

처리 지갑에서 지급을 한다면 `dv-signer` 구성에서 이를 켜세요: [처리 지갑에서의 지급](./installation.md#processing-payout) 참조.

### 2. dv-processing의 비밀 정보 삭제

소유자의 니모닉, 패스프레이즈, 2FA 비밀은 이제 `dv-signer`에 있지만 `dv-processing` 데이터베이스에 사본이 남아 있습니다. 이를 삭제하세요. `dv-signer`는 실행 중이고 잠금 해제되어 있어야 합니다(`sudo dv-signer admin status`).

먼저 확인합니다. 아무것도 바꾸지 않으며, 모든 소유자가 `ok`여야 합니다:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml'
```

그다음 삭제합니다:

```bash
sudo -u dv sh -c 'cd /home/dv/processing && ./dv-processing signer wipe-secrets -c config.yaml --confirm'
```

::: danger 삭제는 되돌릴 수 없습니다
삭제 후 니모닉은 `dv-signer`와 그 백업에만 남으며, 이는 마스터 비밀번호로만 열 수 있습니다. 삭제 전에 `dv-signer` 백업이 있는지(`/var/lib/dv-signer/backup`), 마스터 비밀번호를 기록해 두었는지 확인하세요.
:::

확인을 통과하지 못한 소유자는 삭제되지 않고 그대로 남습니다.

### 3. 업그레이드 백업 삭제

`/root/dv-upgrade-<날짜>`에는 모든 소유자의 니모닉이 **평문으로** 들어 있습니다. 모든 확인이 끝나면 삭제하세요:

```bash
sudo rm -rf /root/dv-upgrade-<날짜>
```

삭제하기 전까지 root는 로그인할 때마다 알림을 봅니다. `/root/dv-upgrade-*` 폴더를 모두 삭제하면 알림은 스스로 제거됩니다.

## 이후 업데이트 {#later-updates}

0.10으로 전환한 후에는 `dv-processing`과 `dv-merchant`를 이전처럼 관리 패널에서 업데이트합니다. 업데이트해도 `dv-signer`와의 연결은 유지됩니다.

`dv-signer`는 관리 패널에서 업데이트되지 않습니다. `dv-signer` 서버에서 패키지 관리자로 업데이트하세요:

```bash
sudo yum install dv-signer      # CentOS / RHEL
sudo apt install dv-signer      # Debian / Ubuntu
```

업데이트하면 `dv-signer`가 다시 시작되고 보관소가 잠깁니다. 업데이트 직후 잠금 해제하세요. 그렇지 않으면 출금이 대기합니다:

```bash
sudo dv-signer admin unlock
```
