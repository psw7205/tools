# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

단일 `index.html` 파일로 구성된 브라우저 기반 3D 모델 뷰어. 빌드 도구, 패키지 매니저, 테스트 프레임워크 없음.

## Development

로컬 서버로 `index.html`을 열면 됨. 예: `npx serve .` 또는 VS Code Live Server.

## Architecture

- **단일 파일 구조**: 모든 HTML, CSS, JS가 `index.html`에 인라인
- **외부 의존성**: Google `<model-viewer>` 4.1.0 (CDN via unpkg)
- **핵심 API**: File System Access API (`showDirectoryPicker`) — Chromium 전용
- **상태 저장**: IndexedDB(`3d-viewer` DB)에 디렉토리 핸들 저장, 재방문 시 자동 복원
- **메모리 관리**: Blob URL 캐시(`blobCache` Map) + `beforeunload`에서 revoke

## Deployment

GitHub Pages에 `main` 브랜치 root를 source로 배포. 정적 파일만 있으므로 빌드 스텝 불필요.
