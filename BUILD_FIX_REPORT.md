# systemd 244 GBS 빌드 실패 분석 및 해결 리포트

- 대상: **systemd 244** (Tizen, armv7l, GBS local build)
- 관련 패키지: **systemd**, **cryptsetup**, **device-mapper**
- 로그 위치: `~/GBS-ROOT/local/repos/tizen/armv7l/logs/fail/systemd-244-0/log.txt`

## 1. 요약

systemd를 `-Dlibcryptsetup=true`로 빌드하는 과정에서 연쇄적으로 6개의 문제가 드러났다.
근본 원인은 크게 세 가지다.

1. **systemd ↔ device-mapper 순환 빌드 의존성** — `libudev`를 제공하는 패키지가 systemd 자신인데,
   systemd 빌드에 필요한 `libcryptsetup → libdevmapper`가 `libudev`를 요구한다.
2. **pkg-config 모듈명 불일치** — Tizen은 openssl을 `openssl3.pc`로 제공하는데
   cryptsetup이 `.pc`에 `openssl`이라고 기록한다.
3. **`%files` 누락 / 조건부 생성 파일** — libcryptsetup 활성화로 새로 생기는 generator,
   그리고 환경에 따라 생성 여부가 갈리는 `cryptsetup.conf`.

각 단계는 앞 단계를 고쳐야 비로소 다음 에러가 드러나는 형태로, 아래 연대기 순서대로 해결했다.

---

## 2. 에러 연대기와 해결

### (1) `libudev` pkg-config 해석 실패 — device-mapper

**증상**
```
meson.build:1009: ERROR: Dependency lookup for libcryptsetup with method 'pkgconfig' failed:
  Package 'libudev', required by 'devmapper', not found
```

**원인**
- systemd `meson.build`가 `pkg-config`로 `libcryptsetup`을 조회 → pkg-config는 `Requires.private`를 재귀 해석한다.
- 체인: `libcryptsetup.pc (Requires.private: ... devmapper ...)` → `devmapper.pc` → `libudev.pc`
- `device-mapper`가 `--enable-udev_sync`로 빌드되면 `configure.ac`의 `UDEV_PC="libudev"`가
  `libdevmapper.pc.in`의 `Requires.private: @SELINUX_PC@ @UDEV_PC@`에 박힌다.
- 그런데 `libudev`를 제공하는 패키지가 **systemd 자신**이라, systemd 빌드 루트에는 `libudev.pc`가 없다 → 실패.

**해결** — 이 문제는 (3)의 링크 에러와 **동일한 뿌리**(libdevmapper의 udev 의존)이며,
최종적으로 `--disable-udev_sync` 한 변경으로 함께 해소된다(아래 (3) 참조). udev_sync를 끄면
`configure.ac`의 `UDEV_PC`가 빈 값이 되어 `devmapper.pc`의 `Requires.private`에서 `libudev`가 사라진다.

> 참고: udev_sync를 **유지한 채** 이 pkg-config 단계만 통과시키려면, `libdevmapper.pc.in`에서 모듈명
> `@UDEV_PC@`를 `Requires.private`에서 빼고 링커 플래그 `@UDEV_STATIC_LIBS@`를 `Libs.private`로 옮기는
> 방법도 있다. 하지만 본 건은 (3)에서 udev_sync 자체를 끄므로 `.pc.in` 수정은 **불필요**하다(채택하지 않음).

### (2) `openssl` pkg-config 해석 실패 — cryptsetup

**증상**
```
meson.build:1009: ERROR: ... Package 'openssl', required by 'libcryptsetup', not found
```

**원인** — cryptsetup `configure.ac` 내부의 모듈명 불일치
- 빌드 검사(맞음): `configure.ac:313` `PKG_CHECK_MODULES([OPENSSL], [openssl3 >= 3.0.9])` — Tizen은 `openssl3.pc` 제공.
- `.pc`에 기록(틀림): `configure.ac:638` `openssl) PKGMODULES+=" openssl"` — `libcryptsetup.pc`의
  `Requires.private`에 존재하지 않는 `openssl`을 기록.
- 결과적으로 `libcryptsetup.pc`가 `Requires.private: ... openssl`가 되어 systemd 빌드에서 해석 실패.

**해결** — `cryptsetup/configure.ac:638`
```diff
-	openssl) PKGMODULES+=" openssl" ;;
+	openssl) PKGMODULES+=" openssl3" ;;
```
> `cryptsetup.spec`은 `%build`에서 `./autogen.sh`로 `configure`를 재생성하므로 `configure.ac` 변경이 반영된다.

### (3) 링크 타임 `libudev` 미해결 — 순환 의존성의 실체

**증상**
```
ld: warning: libudev.so.1, needed by //usr/lib/libdevmapper.so.1.02, not found
ld: //usr/lib/libdevmapper.so.1.02: undefined reference to `udev_unref@LIBUDEV_183'
...
collect2: error: ld returned 1 exit status   (ata_id, cdrom_id 링크 중)
```

**원인**
- pkg-config 메타데이터 문제((1))를 정리하더라도, `libdevmapper.so.1.02` **바이너리 자체**가
  `--enable-udev_sync` 때문에 `libudev.so.1`에 동적 링크(`DT_NEEDED`)되어 있다.
- systemd 바이너리가 (libcryptsetup→libdevmapper 경유로) 이 `.so`를 끌어오면 링커가 `--no-undefined` 하에서
  `libudev.so.1`을 찾아야 하는데, 빌드 루트에 `libudev.so.1`이 없다(= systemd가 제공) → 링크 실패.
- 즉 systemd ↔ device-mapper **순환 빌드 의존성**이 링크 레이어에서 표출된 것.

**해결 (선택 A: 순환을 근본적으로 끊음 — (1)·(3)을 한 번에 해소)** — `device-mapper/packaging/device-mapper.spec:56`
```diff
-           --enable-udev_sync
+           --disable-udev_sync
```
- udev_sync를 끄면 `configure.ac`의 udev 분기가 통째로 빠진다. 결과적으로
  (a) `devmapper.pc`의 `Requires.private`에서 `libudev` 제거(→ (1) 해소),
  (b) `libdevmapper.so`의 `DT_NEEDED libudev.so.1` 제거(→ (3) 해소)가 **동시에** 이뤄진다.
  따라서 device-mapper 측 변경은 이 spec 한 줄로 충분하다(별도 `.pc.in` 수정 불필요).
- 트레이드오프: dm↔udev 쿠키 기반 동기화 비활성화(부록 참조). 대안 B는 libudev 부트스트랩(절차 복잡)이라 A를 채택.

> **빌드 환경 주의**: GBS는 기본적으로 git **커밋된 트리**에서 빌드한다. 워킹트리의 미커밋 수정은
> `gbs build --include-all` 또는 커밋 후 빌드해야 반영된다. (이 함정으로 `--disable-udev_sync` 적용 전
> 옛 바이너리가 재사용되어 같은 링크 에러가 한 번 더 났었다.)

### (4) unpackaged 파일 — systemd `%files` 누락

**증상**
```
error: Installed (but unpackaged) file(s) found:
   /usr/lib/systemd/system-generators/systemd-cryptsetup-generator
   /usr/lib/systemd/system-generators/systemd-veritysetup-generator
   (+ 각 .debug)
```

**원인**
- `-Dlibcryptsetup=true`로 빌드되면서 두 generator가 `/usr/lib/systemd/system-generators/`에 새로 설치된다.
- 기존 `%files`의 `%{_prefix}/lib/systemd/systemd-*` 와일드카드는 `/usr/lib/systemd/` **바로 아래**만 잡고
  하위 디렉토리 `system-generators/`는 못 잡아 두 파일이 unpackaged로 남는다.

**해결** — `systemd/packaging/systemd.spec` (`%files`, 690행 부근)
```diff
 %{_prefix}/lib/systemd/system-generators/systemd-system-update-generator
+%{_prefix}/lib/systemd/system-generators/systemd-cryptsetup-generator
+%{_prefix}/lib/systemd/system-generators/systemd-veritysetup-generator
 %{_prefix}/lib/tmpfiles.d/home.conf
```
> 바이너리를 패키징하면 대응 `.debug` 파일은 자동으로 `-debuginfo` 서브패키지로 들어가 4개 항목이 모두 해소된다.

### (5) `cryptsetup.conf` 미생성 — cryptsetup `%files` 제외

**증상** — cryptsetup 패키징 시 `%files`에 명시된 `tmpfiles.d/cryptsetup.conf`가 빌드 루트에 존재하지 않음
(File not found). 이를 피하려 `%files`에서 해당 줄을 제외(주석 처리)해야 했다.

**원인 — `cryptsetup.conf`는 "조건부 생성" 파일이다**
- 설치 조건: `cryptsetup/scripts/Makemodule.am`
  ```makefile
  if CRYPTSETUP_TMPFILE
  tmpfilesd_DATA += scripts/cryptsetup.conf
  endif
  ```
- 그 조건의 정의: `cryptsetup/configure.ac`
  ```
  608: PKG_CHECK_VAR([systemd_tmpfilesdir], [systemd], [tmpfilesdir], [], [systemd_tmpfilesdir=no])
  724: test -z "$with_tmpfilesdir" && with_tmpfilesdir=$systemd_tmpfilesdir
  725: test "x$with_tmpfilesdir" = "xno" || { ... DEFAULT_TMPFILESDIR=$with_tmpfilesdir ... }
  729: AM_CONDITIONAL(CRYPTSETUP_TMPFILE, test -n "$DEFAULT_TMPFILESDIR")
  ```
  → `cryptsetup.conf`는 **`systemd.pc`(systemd-devel)가 빌드 루트에 있고, 그 안의 `tmpfilesdir` 변수를
  읽을 수 있을 때에만** 생성된다. `systemd.pc`가 없으면 `systemd_tmpfilesdir=no` →
  `CRYPTSETUP_TMPFILE`=false → `cryptsetup.conf` 미설치.

**openssl3 변경과의 관계 (정확한 인과)**
- cryptsetup.spec에는 systemd에 대한 **명시적 BuildRequires가 없다**. 따라서 `systemd.pc`는 다른
  BuildRequires를 통해 **간접적으로** 끌려와야만 빌드 루트에 존재한다.
- 그 간접 경로가 `device-mapper-devel`이었다. 본래 `devmapper.pc`의 `Requires.private`에 `libudev`가 있었고,
  RPM의 pkgconfig 의존 생성기가 `device-mapper-devel`에 `Requires: pkgconfig(libudev)`를 자동 부여한다.
  `pkgconfig(libudev)`를 제공하는 패키지가 **systemd-devel**(= `libudev.pc`와 `systemd.pc`를 함께 제공)이므로,
  과거에는 cryptsetup 빌드 루트에 `systemd.pc`가 따라 들어와 `cryptsetup.conf`가 생성되었다.
- 이번에 (1)에서 `devmapper.pc`의 `Requires.private`에서 `libudev`를 제거하자,
  `device-mapper-devel`이 더 이상 `pkgconfig(libudev)`(=systemd-devel)를 요구하지 않게 되었고,
  그 결과 cryptsetup 빌드 루트에 **`systemd.pc`가 더 이상 들어오지 않아** `cryptsetup.conf`가 생성되지 않게 되었다.
- 즉 표면적으로 "openssl3로 바꾼 뒤"에 나타났지만, 직접 트리거는 **device-mapper `.pc`에서 libudev 의존을
  끊은 부수효과**다. `cryptsetup.conf`의 생성 게이트가 처음부터 `systemd.pc` 존재에 묶여 있었던 것이 본질이다.

**동작 영향** — `cryptsetup.conf` 미생성이라도 **LUKS2 잠금은 정상 동작**한다.
`lib/utils_device_locking.c`의 `open_lock_dir()`가 lock 사용 시점에 `/run/cryptsetup`을
없으면 직접 `mkdirat(..., DEFAULT_LUKS2_LOCK_DIR_PERMS=0700)`로 생성한다(부모 `/run`은 항상 존재하는 tmpfs).
즉 tmpfiles는 "부팅 시 선생성" 편의일 뿐, 없으면 "필요 시 lazy 생성"으로 대체되어 기능 결과는 동일하다.

**해결 (채택: 대안 B — systemd.pc 의존 없이 항상 생성)** — `cryptsetup/packaging/cryptsetup.spec`
configure에 tmpfiles 경로를 **명시적으로** 지정한다. 이러면 `with_tmpfilesdir`가 비어 있지 않게 되어
configure.ac 724행의 `$systemd_tmpfilesdir` 폴백을 건너뛴다 → `systemd.pc`(=device-mapper 의존) 유무와
무관하게 `CRYPTSETUP_TMPFILE`=true → `cryptsetup.conf` 항상 생성. 따라서 `%files`의 해당 줄도 그대로 유지한다.
```diff
            --disable-asciidoc \
-           --disable-ssh-token
+           --disable-ssh-token \
+           --with-tmpfilesdir=%{_prefix}/lib/tmpfiles.d
```
> `%{_tmpfilesdir}` 매크로는 이 환경에 정의돼 있지 않아, `%files`와 일치하는 `%{_prefix}/lib/tmpfiles.d`
> (=`/usr/lib/tmpfiles.d`)를 직접 사용한다.

**다른 대안 (참고)**
- A. `cryptsetup.spec`에 `BuildRequires: pkgconfig(systemd)` 추가 → `systemd.pc` 확보 → 생성. (간접 의존이라 B보다 약함)
- C. `%files`에서 `cryptsetup.conf`를 제외 → 미배포. 위 "동작 영향"대로 기능엔 문제없으나 부팅 시 선생성은 포기.

---

## 3. 변경 파일 / 패치

`patches/` 디렉토리에 디렉토리별 `git diff`를 패치로 저장했다. 다른 git 저장소에는 각 패키지 루트에서
`git apply <patch>` 또는 `patch -p1 < <patch>`로 적용한다.

| 패치 | 대상 파일 | 변경 요지 |
|------|-----------|-----------|
| `patches/device-mapper.patch` | `packaging/device-mapper.spec` | `--enable-udev_sync` → `--disable-udev_sync` (libudev 의존 제거, (1)·(3) 동시 해소) |
| `patches/cryptsetup.patch` | `configure.ac` | `PKGMODULES`의 `openssl` → `openssl3` |
| | `packaging/cryptsetup.spec` | configure에 `--with-tmpfilesdir=%{_prefix}/lib/tmpfiles.d` 추가 (cryptsetup.conf 항상 생성) |
| `patches/systemd.patch` | `packaging/systemd.spec` | `%files`에 cryptsetup/veritysetup generator 추가 |

---

## 4. 빌드 순서

순환 의존성 때문에 **순서가 중요**하다.

1. **device-mapper** 빌드 → 로컬 repo 반영 (udev 의존 없는 `libdevmapper.so`, 정리된 `devmapper.pc`)
2. **cryptsetup** 빌드 → 로컬 repo 반영 (`libcryptsetup.pc`에 `openssl3` 기록)
3. **systemd** 빌드

> 워킹트리 수정 상태로 빌드한다면 각 단계에서 `gbs build --include-all`(또는 커밋 후 빌드)을 사용한다.

---

## 5. 부록 — 트레이드오프

- **udev_sync 비활성화 (device-mapper)**: dm/LVM/dm-crypt 장치 노드 생성 시 udev 완료를 기다리는
  쿠키 기반 동기화가 빠진다. 장치 생성 직후 노드 접근에서 드물게 레이스 가능. 임베디드 환경에서는 통상 감수.
  운영 중 dm 장치 타이밍 문제가 관찰되면 libudev 부트스트랩(선택 B) 방식으로 전환을 검토.
- **cryptsetup.conf 배포 (대안 B 적용)**: `--with-tmpfilesdir`를 명시해 `systemd.pc`(=device-mapper) 의존과
  무관하게 `cryptsetup.conf`를 항상 생성·배포한다. 부팅 시 `/run/cryptsetup`이 선생성되며, 설령 빠지더라도
  cryptsetup이 lock 사용 시점에 동일 권한(0700)으로 직접 만들기 때문에 LUKS2 잠금 동작은 어느 쪽이든 동일하다.
