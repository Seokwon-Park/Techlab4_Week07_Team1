# Techlab4_Week07_Team1 — 라이팅 (Clustered Forward Shading, HDR)

> 크래프톤 정글 게임테크랩 4기 · 7주차 (2026-10-08 ~ 2026-10-14) · 1팀
> 6주차 엔진을 복사해서 시작했습니다 (`Copy Week6`).

## 개요

많은 수의 광원을 다루기 위해 화면을 클러스터로 나누고, 컴퓨트 셰이더로 클러스터마다 영향을 주는 광원을 골라내는 **Clustered Forward Shading**을 구현했습니다.
팀은 Gouraud·Lambert·Blinn-Phong 셰이딩 모델과 HDR·톤 매핑을 붙였습니다.

## 팀

`SeokwonPark`(박석원), `유채영`, `Taehun Kim`, `SeungBeom Kim`

## 주요 기능

- 디렉셔널·포인트·스포트·렉트·스카이 라이트 컴포넌트
- 셰이딩 모델 3종(Gouraud, Lambert, Blinn-Phong)과 UberLit 셰이더
- 컴퓨트 셰이더 기반 포인트 라이트 컬링 (Clustered Forward)
- HDR 렌더 타깃, 톤 매핑과 sRGB 인코딩, 노출 조절
- DDS 로더, 라이트 아이콘·방향 화살표, 뷰 모드

## 내가 맡은 부분

- **라이팅 구조**: 필요한 라이트 클래스를 상속 구조에 맞게 생성, 기본 3종 라이팅, 렌더링 컴포넌트 등록 방식 변경
- **Clustered Forward**: `LightSceneProxy`, `ComputeShader` 클래스, 포인트 라이트 컬링, 2.5D 컬링
- **정리**: `Component` 폴더를 `Components`로 리네임, 멤버명 `m` 접두사 제거와 깨진 한글 주석 복원
- **개발 환경**: ImGui 서브모듈, 솔루션 탐색기에서 `.hlsl`·`.hlsli` 보이게 설정

## 구조

```mermaid
flowchart LR
    L["Light Components<br/>Point · Spot · Directional · Rect · Sky"] --> LP[LightSceneProxy]
    LP --> CS["Compute Shader<br/>클러스터별 광원 컬링"]
    CS --> List["클러스터 광원 목록<br/>(StructuredBuffer)"]
    List --> PS["UberLit 픽셀 셰이더<br/>Gouraud · Lambert · Blinn-Phong"]
    PS --> HDR[HDR 렌더 타깃]
    HDR --> TM["Tone Mapping + sRGB"]
```

## 빌드 및 실행

1. 서브모듈을 받습니다: `git submodule update --init --recursive`
2. `SlnGenerator.bat`으로 `Hitori.slnx`를 생성합니다.
3. Visual Studio 2022에서 `x64`로 빌드하고 에디터를 실행합니다.

## 저장소 이력

이전: [Week06](https://github.com/Seokwon-Park/Techlab4_Week06_Team1) · 다음: [Week08](https://github.com/Seokwon-Park/Techlab4_Week08_Team7)
