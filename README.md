# dx12-practice

DirectX 12로 렌더링 파이프라인을 처음부터 만들어 보는 학습 프로젝트.

## 요구 사항

- Windows 10/11
- Visual Studio 2022 ("C++를 사용한 데스크톱 개발" 워크로드, Windows SDK 포함)
- CMake 3.21 이상

## 빌드

Visual Studio에서 이 폴더를 열면 `CMakePresets.json`을 읽어 바로 빌드할 수 있다. 명령줄에서는 다음과 같다.

```powershell
cmake --preset windows
cmake --build --preset debug
```

실행 파일은 `build/bin/Debug/dx12_practice.exe`에 생긴다.

## CI

`main`에 푸시하거나 PR을 열면 GitHub Actions가 Debug·Release를 빌드한다(경고는 오류로 처리).
`v`로 시작하는 태그를 푸시하면 Release 빌드가 GitHub Release에 zip으로 올라간다.

```powershell
git tag v0.1-clear-screen
git push origin v0.1-clear-screen
```

## 진행 단계

| 단계 | 내용 | 상태 |
| --- | --- | --- |
| 0 | CMake 프로젝트, Win32 창, 메시지 루프 | 진행 중 |
| 1 | 화면을 단색으로 지우기 | |
| 2 | 삼각형 | |
| 3 | 회전하는 큐브와 카메라 | |
