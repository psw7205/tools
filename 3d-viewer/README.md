# 3D Viewer

브라우저에서 로컬 폴더의 GLB/glTF/FBX 3D 모델을 탐색하고 미리보는 뷰어.

## Features

- 로컬 폴더 선택 후 3D 파일(`.glb`, `.gltf`, `.fbx`) 자동 스캔
- 디렉토리 트리 사이드바에서 파일 탐색
- three.js 기반 3D 렌더링 (회전, 줌, 자동 회전) — 모델 크기에 맞춰 카메라 자동 프레이밍
- 모델이 외부 파일로 참조하는 텍스처를 폴더 안에서 파일명으로 찾아 연결. Unity에서 내보낸 FBX처럼
  저작 PC의 절대 경로(`C:\...\tex.png`)가 박혀 있어도 붙으며, 못 찾은 텍스처는 상태바에 표시
- 애니메이션 클립이 있으면 재생 토글과 클립 선택 노출 (기본 정지)
- IndexedDB를 통한 마지막 폴더 자동 복원
- 외부 서버 업로드 없이 브라우저 로컬에서만 동작 — 파일이 기기 밖으로 전송되지 않음
- 단일 HTML 파일 — 빌드 불필요

## Demo

https://sangwoo-kr.github.io/tools/3d-viewer/

## Browser Support

[File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker)를 사용하므로 **Chromium 계열 브라우저**(Chrome, Edge, Arc 등)에서만 동작합니다.
