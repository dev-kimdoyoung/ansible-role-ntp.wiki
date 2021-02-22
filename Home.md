Table of contents
=================
* [Ansible 소개](#Ansible-소개)
    *  [구성](#구성)
       * [본체 (Ansible Core)](#본체-(Ansible-Core))
       * [인벤토리 (Inventory)](#인벤토리-(Inventory))
       * [모듈 (Module)](#모듈-(Module))
       * [플레이북 (Playbook)](#플레이북-(Playbook))
    * [Ansible 작동 원리](#Ansible-작동-원리)
    * [특징](#특징)
       * [Agentless](#Agentless)
       * [Idempotency](#Idempotency)
       * [Reusability](#Reusability)
    * [설정 파일](#설정-파일)
* [플레이북 (Playbook)](#플레이북-(Playbook))
    * [예시 디렉토리 구조](#예시-디렉토리-구조)
       * [site.yml](#site.yml)
       * [실행](#실행)
       * [자주 사용하는 모듈 (Module)](#자주-사용하는-모듈-(Module))
* [인벤토리 (Inventory)](#인벤토리-(Inventory))
    * [특징](#특징)
    * [정적 인벤토리 파일 작성 방법](#정적-인벤토리-파일-작성-방법)
    * [인벤토리 변수를 YAML 파일에 정의](#인벤토리-변수를-YAML-파일에-정의)
       * [예시: Ansible에서 정한 변수를 정의하는 파일 규칙](#예시:-Ansible에서-정한-변수를-정의하는-파일-규칙)
       * [group_vars/app.yml](#group_vars/app.yml)
       * [group_vars/db.yml](#group_vars/db.yml)
       * [host_vars/app1.yml](#host_vars/app1.yml)
       * [기본값을 정의하는 그룹 변수 파일](#기본값을-정의하는-그룹-변수-파일)
* [Variable](#Variable)
   * [변수 이름 작성 규칙](#변수-이름-작성-규칙)
   * [변수를 정의하는 방법](#변수를-정의하는-방법)
   * [Ansible이 실행할 때 변수를 정의하는 옵션](#Ansible이-실행할-때-변수를-정의하는-옵션)
   * [플레이북에서 변수 정의](#플레이북에서-변수-정의)
* [Ansible 실습](#Ansible-실습)
   * [실습 환경](#실습-환경)
   * [환경 구성](#환경-구성)
   * [Ansible Server (Ansible Core) 구성](#Ansible-Server-(Ansible-Core)-구성)
---

# Ansible 소개
## 구성
### 본체 (Ansible Core)
- Ansible 소프트웨어 그 자체
- 한 번 설치하고 필요할 때 명령을 실행
- 즉, 서버-클라이언트 구성 형태가 아니며, 상주 프로세스를 둘 필요가 없음

### 인벤토리 (Inventory)
- **어디에서** Ansible을 실행하는가?
  - Ansible의 작업 대상 머신
- Ansible에서 조작 대상이 되는 서버 접속 정보
- 여러 개의 서버를 그룹화하여 정의 가능
- 각 서버와 그룹에 대해 변수를 사용한 파라미터 설정 가능

### 모듈 (Module)
- **무엇을** Ansible에서 실행하는가?
  - Ansible에서 실행되는 개별 작업의 정의
- Ansible에서 실행할 명령
  - `ansible-doc -l` 명령어로 공식 모듈 확인 가능

### 플레이북 (Playbook)
- **어떻게** Ansible을 실행하는가?
  - 모듈 (Module) 호출의 중심에 있는 Ansible 코드
- Ansible에서 일종의 스크립트 (=코드)

## Ansible 작동 원리
![](https://miro.medium.com/max/1656/1*PPM4yvx7gx1-6yRVss0IPg.png)

## 특징
### Agentless
- Ansible이 설치된 **중앙 머신이 각 실행 대상에게 SSH로 로그인**해서 직접 명령을 실행
  - 즉, 사람이 SSH 로그인할 때와 동일하게 실행 대상 서버에 로그인
  - 이러한 Agentless 모델을 Push Type 아키텍처라고 한다.
- Ansible이 나오기 전에 있던 구성 관리의 Agentless 모델은?
  - Pull Type 아키텍처: 중앙 서버에서 설정을 가져오는 것
  - 작업 대상 머신에 **전용 에이전트가 중앙 서버에 접근해 코드를 취득**한 다음 에이전트가 스스로 해당 머신에 적합한 상태를 설정

### Idempotency
- 멱등성: 어떤 작업을 실행해도 결과가 항상 동일
- 인프라 구성의 최종 형태를 **선언적**으로 다뤄 멱등성이 보장

### Reusability
- 재사용성: 다른 인프라 구성에도 **일부 코드를 가져와 재사용** 가능
  - Ansible을 계속 사용함으로써 구현 등에 따른 시간이 감소
- 모듈 (Module) 이외에도 플레이북 (Playbook) 측에서 재사용을 위한 구성으로 롤 (Role)이 존재

## 설정 파일
- **INI 형식**의 설정 파일로 구성
  - 위에 있을 수록 우선순위 높음
    - ANSIBLE_CONFIG 환경 변수에 지정한 파일
    - 현재 디렉토리에 있는 ansible.cfg 파일
    - 사용자 홈 디렉토리에 위치한 .ansible.cfg 파일
    - /etc/ansible/ansible.cfg 파일

# 플레이북 (Playbook)
## 예시 디렉토리 구조
```
./
 ├── hosts
 └── site.yml 

```
- YAML 형식으로 쓰인 **시스템 정의서**와 같은 것
- name, hosts와 같은 것을 directive 혹은 attribute라고 함
> site.yml이란 이름은 **플레이북 (Playbook)의 파일 이름**을 관례로 사용  
> 해당 출처 저자의 생각: 여러 개의 파일로 구성하는 경우, **거점**이 되는 파일이라는 정도의 의미

### site.yml
```
--- ①
- name: playbook_tutorial ②
  hosts: all ③
  ...
```
- ①: YAML 도큐먼트임을 선언
- ②: 로그에 표시되는 이름
- ③: 배포 대상 호스트 지정
  - all: 인벤토리 (Inventory)로 정의된 모든 호스트를 대상

### 실행
```
$ ansible-playbook -i hosts site.yml
PLAY [playbook-tutorial] ********************
TASK [setup] *************************** ①
ok: [machine]
...
```
> ①: task에 따로 지정하지 않아도 setup 태스크가 실행된 로그
- 플레이북을 실행할 때, 처음에 자동으로 setup 모듈이 실행
- 각 호스트 정보를 수집
  - 수집된 정보를 Facts라고 함
- `ansible all -i hosts -m setup`으로 확인 가능

### 자주 사용하는 모듈 (Module)
- file: 파일과 디렉토리의 상태 작업
- copy: 파일을 작업 대상에게 전송
- lineinfile: 기존 파일을 행 단위로 수정
- command: 임의의 명령 실행
- raw: 파이썬을 거치지 않는 명령을 low level로 실행
  - SSH를 통해서 명령어 실행
  - 가능하면 사용하지 않는 것이 좋음
    > **[해당 모듈을 사용하는 경우]**  
    > Ansible에 대응하는 파이썬을 설치하기 위해 사용  
    > 네트워크 기기 등 파이썬이 내장되지 않은 환경을 조작하기 위해 사용

# 인벤토리 (Inventory)
## 특징
- **정적 인벤토리 파일** 또는 **동적 인벤토리 스크립트**로 정의
  - 인벤토리 파일
    - INI 형식의 파일에 호스트 정보를 간단하게 기술
    - 작업 대상 호스트의 접속 정보를 미리 알고 있음을 전제로 함
  - 동적 인벤토리 스크립트
    - 호스트 정보를 JSON 형식의 표준 출력으로 표시할 스크립트
    - Ansible 명령으로 실행할 때 실시간으로 스크립트가 실행
    - 스크립트 외부 시스템에 접근할 때, 동적으로 호스트 정보를 가져올 수 있음
## 정적 인벤토리 파일 작성 방법
```
[app]
app1 ansible_host=some.app.host
app2 ansible_host=another.app.host

[db]
db1 ansible_host=db.1.host
db2 ansible_host=db.2.host

[app:vars]
admin_username=app_user
admin_uid=1001
admin_has_data=False

[db:vars]
admin_username=app_user
admin_uid=1002
admin_has_data=True

[korea] ④
app1

[usa] ④
app2
```
- ①: [...]으로 구분된 부분을 _섹션_이라고 함 (INI 형식에서 제목 역할)
  - Ansible에서는 [<그룹 이름>] 형식으로 섹션을 지정해 호스트를 특정 그룹에 할당
- ②: [<그룹 이름>:var] 형식으로 _그룹 변수 전용 섹션_으로 사용 가능
- ③: 부울값은 True 또는 False와 같이 _대문자로 시작_해야 함
- ④: 호스트를 여러 그룹에 할당 가능

## 인벤토리 변수를 YAML 파일에 정의
- 인벤토리 변수는 전용 YAML 파일에 정의 가능
- Ansible에서 정한 변수를 정의하는 파일 규칙
  - 호스트 변수를 정의하는 파일: `host_vars/<호스트 이름>.yml`
  - 그룹 변수를 정의하는 파일: `group_vars/<그룹 이름>.yml`
  - `host_vars` 디렉토리와 `group_vars` 디렉토리는 인벤토리 파일 또는 플레이북 파일과 같은 디렉토리에 위치
- 인벤토리 변수 우선순위
  - 플레이북에 있는 변수를 정의한 YAML 파일
  - 인벤토리에 있는 변수를 정의한 YAML 파일
  - 인벤토리 파일에서 정의한 변수

### 예시: Ansible에서 정한 변수를 정의하는 파일 규칙
```
./
├── hosts
├── group_vars
│   ├── app.yml
│   └── db.yml
└── host_vars
    ├── app1.yml
    └── app2.yml
```

### group_vars/app.yml
```
---
admin_username: app_user
admin_uid: 1001
admin_has_data: False
```

### group_vars/db.yml
```
---
admin_username: app_user
admin_uid: 1002
admin_has_data: True
```

### host_vars/app1.yml
```
---
ansible_host: some.app.host
```

### 기본값을 정의하는 그룹 변수 파일
- 기본값을 설정할 때 용이
- `group_vars/all.yml`과 같이 사용 가능
- 우선순위가 가장 낮게 설정
  > all 그룹 변수 < 다른 그룹 변수 < 호스트 변수
- all: 인벤토리 내의 모든 호스트가 할당된 특별한 그룹 이름

# Variable
- 환경에 따라 값을 다르게 사용하는 경우 사용
  - 사람이 정한 **보통 변수**와 호스트 상태에 따라 자동으로 값을 설정하는 **Facts**로 구분
  - 코드를 변경하지 않고 다양한 환경에서 플레이북 사용 가능
    - 플레이북의 범용성 향상
- 반복해서 나오는 값의 정의를 정리하는데 사용
  - 파일 경로가 반복해서 나오는 경우 등에 유용
  - 입력할 때 실수하는 것을 방지하며, 값을 바꿀 때 한 곳만 변경
    - 플레이북의 유지 보수성 향상

## 변수 이름 작성 규칙
- 알파벳 대소문자, 소문자, 언더바 (_) 사용 가능
- 숫자로 시작 불가
- 변수 이름에 하이폰, 공백, 한글 사용 불가
- 변수 이름은 Ansible에서 파이썬의 속성으로 처리됨
  - 파이썬의 예약어 (and, form, to)와 같은 것 사용 불가

## 변수를 정의하는 방법
- Facts: 모듈이 자동으로 정의
- 인벤토리 (그룹/호스트) 레벨에서 정의
- Ansible이 실행될 때 정의
- 플레이북에서 정의

## Ansible이 실행할 때 변수를 정의하는 옵션
- `--extra-vars (-e)` 옵션 사용
- 띄어쓰기로 구별하는 _key=value_ 형식
```
$ ansible-playbook -i hosts -e 'nginx_version=1.10.2 nginx_user=nginx' site.yml ①
$ ansible-playbook -i hosts -e '{"nginx_post": 8080}' site.yml ②
$ ansible-playbook -i hosts -e '@extra-vars.yml' site.yml ③
```
①: `--extra-vars(-e)` 옵션 사용하며, 띄어쓰기로 구별하는 key=value 형식
②: 숫자나 boolean 값 등을 다루기 위해 JSON 형식으로 정의
③: @을 붙이면 YAML 형식으로 변수를 정의한 파일 read 가능

## 플레이북에서 변수 정의
- vars 지시자로 직접 정의
```
vars:
  ngiinx_port: 8080
```
- 외부 파일에서 변수 읽어 들이기
```
vars_files:
  - som_vars.yml
```

# Ansible 실습
## 실습 환경
![실습 환경](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2F7rkW8%2FbtqG2HNtZLs%2FAr31RqSIIdfISltk0TJI00%2Fimg.png)

## 환경 구성
- OS: CentOS 7 Minimal 64 bit
- Virtual Tool: Virtual Box
- 총 4개의 VM 생성
   - 브리지 (Bridge) 네트워크이므로, 수동으로 각 호스트에 대한 네트워크를 설정해야 함
      - 네트워크를 GUI 화면에서 설정: 각 호스트 CLI에서 `$ nmtui` 입력
         - 본 예제에서는 아래 표와 같이 네트워크를 설정함
      - 네트워크 구성 후, network 시스템 재시작: `$ systemctl restart network`
      - 네트워크 구성 확인: `$ ip add`
  
| Hostname | Host IP | Subnet Mask | Gateway |
|:---:|:---:|:---:|:---:|
|Ansible-Server|192.168.0.21|255.255.255.0 (24 bit)|192.168.0.1|
|Ansible-Node01|192.168.0.22|255.255.255.0 (24 bit)|192.168.0.1|
|Ansible-Node02|192.168.0.23|255.255.255.0 (24 bit)|192.168.0.1|
|Ansible-Node03|192.168.0.24|255.255.255.0 (24 bit)|192.168.0.1|
  
## Ansible Server (Ansible Core) 구성
- DNS 서버 IP 설정
   - DNS Resolver 설정: Ansible Server의 CLI에서 `$ vi /etc/resolv.conf` 입력
   - KT의 공개 DNS 서버로 설정: 해당 파일에 _nameserver 168.126.63.1_ 입력
- epel에 대한 패키지 설치
   - `$ yum install epel-release -y`
- Ansible 설치
   - `$ yum install ansible -y`
- Ansible 호스트 등록
   - hosts 파일에서 최하단에 아래와 같이 입력: `$ vi /etc/ansible/hosts`
   ```
   ...
   192.168.0.22
   192.168.0.23
   192.168.0.24
   ```
- Ansible 호스트 통신 여부 확인
   - ansible 명령어를 이용하여 각 호스트에 ping 테스트
      - 최초 ping 테스트 수행: `$ ansible all -m ping` 명령어 수행 후 'yes' 입력
      - 키 교환을 생략하기 위해 다음과 같은 명령어 수행: `$ansible all -m ping -k`

[Reference]
- https://wickso.me/ansible/basic/
- https://jordy-torvalds.tistory.com/83
