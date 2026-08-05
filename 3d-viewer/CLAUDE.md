# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

단일 `index.html` 파일로 구성된 브라우저 기반 3D 모델 뷰어. 빌드 도구, 패키지 매니저, 테스트 프레임워크 없음.

## Development

로컬 서버로 `index.html`을 열면 됨. 예: `npx serve .` 또는 VS Code Live Server.

`showDirectoryPicker`는 브라우저 네이티브 다이얼로그라 자동화가 불가능하다. 렌더링을 자동 검증하려면
파일들을 HTTP로 서빙하고 `showDirectoryPicker`와 `indexedDB.open`을 스텁으로 갈아끼워야 한다
(가짜 디렉토리 핸들은 함수를 포함해 structured clone이 안 되므로 IndexedDB 저장 경로도 함께 막아야 한다).

## Architecture

- **단일 파일 구조**: 모든 HTML, CSS, JS가 `index.html`에 인라인
- **외부 의존성**: three.js (importmap으로 unpkg CDN 고정). 버전은 importmap 한 곳에서만 관리하고,
  DRACO/KTX2 디코더 경로는 `import.meta.resolve("three/addons/")`로 끌어와 중복을 만들지 않는다
- **지원 포맷**: `.glb`, `.gltf`(GLTFLoader + DRACO/KTX2), `.fbx`(FBXLoader)
- **핵심 API**: File System Access API (`showDirectoryPicker`) — Chromium 전용
- **상태 저장**: IndexedDB(`3d-viewer` DB)에 디렉토리 핸들 저장, 재방문 시 자동 복원
- **메모리 관리**: Blob URL 캐시(`blobCache` Map) + `beforeunload`에서 revoke, 모델 교체 시
  geometry/material/texture dispose

## 도메인 함정

- **외부 텍스처 해석**: FBX는 텍스처를 저작 PC의 절대 경로로 참조하고 `.gltf`는 외부 `.bin`/텍스처를
  상대 경로로 참조한다. Blob URL로 열면 둘 다 해석에 실패하므로 `LoadingManager.setURLModifier`에서
  파일명만 떼어 스캔해둔 파일에서 되찾는다. 같은 파일명이 층별 폴더마다 있을 수 있어 모델과 같은
  디렉토리를 우선 매칭한다. 못 찾으면 1x1 흰색 픽셀로 대체하고 상태바에 알린다
- **URLModifier에 들어오는 blob URL 3종**: 성격이 완전히 다른 셋이 섞여 들어오므로 반드시 구분해야
  한다. ① 우리가 만든 모델 URL → 로드 중인 URL과 문자열 일치로 판별, ② 로더가 임베드 리소스(GLB
  내장 텍스처 등)를 `URL.createObjectURL`로 만든 URL → 경로가 UUID라 확장자가 없다, ③ 로더가 모델
  URL을 base로 조합한 외부 참조(`blob:host/tex.png`) → 확장자가 남아 있으며 이것만 치환 대상이다.
  `startsWith("blob:")` 한 줄로 뭉뚱그리면 ③이 전부 빠져나가 매칭이 통째로 죽고(겉보기엔 머티리얼
  색으로 렌더되어 정상처럼 보인다), 반대로 ②를 놓치면 GLB 임베드 텍스처가 흰 픽셀로 날아간다
- **near/far 비율**: depth 정밀도는 far/near 비율에 좌우된다. 비율이 커지면 겹친 면이 카메라 이동에
  따라 번쩍인다(z-fighting). 고정값을 쓰지 말고 프레이밍 거리에서 유도할 것
- **카메라 프레이밍**: 바운딩 스피어로 거리를 잡으면 미니맵처럼 납작하고 넓은 모델에서 과하게 멀어진다.
  박스 코너를 뷰 기저로 투영해 거리를 구한다
- **canvas CSS 크기**: canvas는 replaced element라 `width`가 auto면 `inset:0`을 무시하고 drawing
  buffer 크기를 CSS 크기로 쓴다. `width/height: 100%`를 반드시 명시할 것
- **머티리얼별 조명**: `scene.environment`(IBL)는 Standard/Physical에만 적용된다. FBXLoader가 만드는
  Phong/Lambert는 실광원이 없으면 검게 나오므로 IBL과 hemisphere/directional을 함께 둔다

## Deployment

GitHub Pages에 `main` 브랜치 root를 source로 배포. 정적 파일만 있으므로 빌드 스텝 불필요.
