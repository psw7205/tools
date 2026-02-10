# 3D Viewer

브라우저에서 로컬 폴더의 GLB/glTF 3D 모델을 탐색하고 미리보는 뷰어.

## Features

- 로컬 폴더 선택 후 3D 파일(`.glb`, `.gltf`) 자동 스캔
- 디렉토리 트리 사이드바에서 파일 탐색
- Google `<model-viewer>` 기반 3D 렌더링 (회전, 줌, 자동 회전)
- IndexedDB를 통한 마지막 폴더 자동 복원
- 외부 서버 업로드 없이 브라우저 로컬에서만 동작 — 파일이 기기 밖으로 전송되지 않음
- 단일 HTML 파일 — 빌드 불필요

## Demo

https://psw7205.github.io/3d-viewer/

## Browser Support

[File System Access API](https://developer.mozilla.org/en-US/docs/Web/API/Window/showDirectoryPicker)를 사용하므로 **Chromium 계열 브라우저**(Chrome, Edge, Arc 등)에서만 동작합니다.
