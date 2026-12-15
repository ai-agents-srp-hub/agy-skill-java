---
name: java-package-info-generator
description: JSpecify의 @NullMarked 어노테이션 기반 package-info.java 파일을 일괄 생성 및 관리합니다. 사용자가 "nullmarked 적용", "package-info 생성", JSpecify 널 안정성 정책 적용을 요청하거나, Java 소스 트리(/src/main/java/) 대상 package-info 자동 생성을 문의할 때 이 스킬을 활성화하십시오.
version: 1.1.0
author: parkjunhong77@gmail.com
tags: [java, jspecify, null-safety, code-generator]
---

# Java Package-Info Generator

## 1. 개요 (Summary)
Java 소스 코드 디렉토리 구조를 분석하여 유효한 소스 패키지를 선별하고, `templates/package-info-template.java` 템플릿을 기반으로 JSpecify 규격의 `@NullMarked` 정책이 선언된 `package-info.java` 파일을 일괄 생성·동기화하는 워크플로우를 제공합니다.

## 2. 사용 시점 (When to Use)
- 사용자가 "nullmarked 적용", "package-info 생성"을 명시적으로 요청할 때
- 신규 프로젝트 또는 기존 모듈 전반에 JSpecify 널 안정성 정책(`@NullMarked`)을 도입할 때
- `/src/main/java/` 소스 트리 내 신규 패키지 추가 후 `package-info.java` 누락분을 자동 감지하여 일괄 생성할 때
- *비대상*: 테스트 코드 경로(`/src/test/java/`) 또는 어노테이션 프로세서 자동 생성 코드(`target/generated-sources/`)는 기본 처리 대상에서 제외합니다.

## 3. 사전 요구사항 (Prerequisites)
- **소스 루트 경로**: 프로젝트 기준 `/src/main/java/` 디렉토리 존재 확인
- **보조 리소스 확인**: 스킬 디렉토리 내 `templates/package-info-template.java` 파일이 정상 존재하는지 확인
- **프로젝트 식별자**: 사용자 지정 프로젝트명이 없을 경우 기본값으로 `"My Project"` 적용
- **의존성 충족**: 프로젝트 `pom.xml` 또는 `build.gradle`에 `org.jspecify:jspecify` 의존성 포함 여부 확인 (JDK 25 및 JSpecify 표준 지원)

## 4. 참조 리소스 (Auxiliary Resources)
- **템플릿 파일**: `templates/package-info-template.java`
- **치환 파라미터**:
  - `{projectName}`: 대상 프로젝트 식별자 명칭 (기본값: `"My Project"`)
  - `{packageName}`: 경로 분석을 통해 도출된 Java 정규 패키지 선언문

## 5. 실행 워크플로우 (Execution Steps)

1. **템플릿 로드**
   - 스킬 내 `templates/package-info-template.java` 파일을 읽어 원본 템플릿 내용을 메모리에 적재하십시오.
   - 템플릿 파일이 누락되었거나 읽을 수 없는 경우 에러를 반환하고 즉시 중단하십시오.

2. **소스 트리 스캔 및 유효 패키지 판별**
   - 소스 루트(`/src/main/java/`) 하위 디렉토리를 재귀적으로 탐색하십시오.
   - 해당 디렉토리에 직접 포함된 `.java` 소스 파일(하위 디렉토리 제외)이 1개 이상 존재하는 디렉토리만 유효 패키지로 수집하십시오.
   - 소스 파일이 존재하지 않는 단순 네임스페이스 경로(Empty Package)는 생성 대상에서 제외하십시오.

3. **패키지 명칭 도출 및 정규화**
   - 소스 루트 기준 상대 경로를 추출하고, 경로 구분자(`/` 또는 `\`)를 온점(`.`)으로 치환하여 Java 정규 패키지명을 도출하십시오.
   - *예시*: `src/main/java/com/example/app/auth` &rarr; `com.example.app.auth`

4. **기존 파일 점검 및 필터링**
   - 대상 디렉토리 내 `package-info.java` 파일 존재 여부를 확인하십시오.
   - 이미 존재하는 경우:
     - `@org.jspecify.annotations.NullMarked` 선언 누락 시에만 현행화 업데이트를 제안하십시오.
     - 이미 동일한 정책이 적용되어 있다면 건너뛰고(Skip) 처리 대상에서 제외하십시오.

5. **템플릿 치환 및 파일 생성**
   - 적재한 템플릿 내 `{projectName}` 및 `{packageName}`을 각 패키지에 맞게 치환하십시오.
   - 대상 패키지 디렉토리에 UTF-8 인코딩으로 `package-info.java`를 저장하십시오.

## 6. 검증 기준 (Verification)
- 대상 패키지 디렉토리에 `package-info.java` 파일이 정상 생성되었는지 경로 및 파일 목록을 확인하십시오.
- 생성된 파일의 `package {packageName};` 선언문이 실제 디렉토리 경로와 정확히 일치하는지 정합성을 검증하십시오.
- 소스 컴파일 명령어를 수행하여 문법 오류나 어노테이션 해석 문제가 없는지 확인하십시오.
  ```bash
  # Maven 기준 검증
  mvn clean compile -DskipTests
  ```

## 7. 주의사항 (Gotchas)
- **템플릿 변경 격리**: 패키지 인포 서식이나 주석 정책이 변경될 경우 `SKILL.md` 수정 없이 `templates/package-info-template.java` 파일만 갱신하여 유지보수성을 유지하십시오.
- **주석 인코딩**: Javadoc 주석 내 한글이 깨지지 않도록 반드시 `UTF-8` 인코딩을 적용하십시오.
- **모듈 정보 충돌**: `module-info.java`가 존재하는 Java 9+ 모듈 프로젝트 환경에서는 모듈 패키지 export/open 가시성 설정과 충돌하지 않는지 점검하십시오.

