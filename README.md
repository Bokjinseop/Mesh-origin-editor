# Mesh Origin Editor

브라우저에서 바로 실행되는 3D 메시 원점(Origin) 편집 도구입니다.
설치 없이 HTML 파일 하나만으로 동작합니다.

![preview](preview.png)

---

## 지원 포맷

| 포맷 | 읽기 | 쓰기 | 비고 |
|------|:----:|:----:|------|
| PLY | ✅ | ✅ | ASCII / Binary Little‑Endian / Binary Big‑Endian |
| OBJ | ✅ | ✅ | MTL은 좌표에 영향 없으므로 무시 |
| GLB | ✅ | — | 내보내기는 PLY / OBJ로 변환 |
| SOG | ✅ | ✅ | 3D Gaussian Splatting (v2) |

---

## 주요 기능

### 원점 변경
- **바운딩박스 중심** — 메시 전체의 기하학적 중심
- **바닥면 중심 (Z=0)** — XZ 중심 + 최하단 Y 기준
- **무게중심** — 모든 버텍스의 평균 좌표
- **월드 원점 (0, 0, 0)** — 절대 좌표 기준
- **수동 좌표 입력** — X / Y / Z 직접 입력
- **Shift + 클릭** — 뷰어에서 표면을 클릭하면 해당 지점으로 원점 즉시 이동

### 3D 뷰어
- 마우스 드래그: 회전 | 우클릭 드래그: 패닝 | 휠: 줌
- 뷰 프리셋: Persp / Front / Top / Right
- **Mesh / Points** 토글 — face 정보가 있는 포맷은 솔리드 메시로 렌더링
- **Wire** — 와이어프레임 오버레이
- **Grid / Axes** — 그리드 및 XYZ 축 표시 토글
- 원점 위치는 붉은 마커로 항상 표시 (바운딩박스 크기에 비례)

### 내보내기
로드한 포맷에 따라 선택 가능한 내보내기 포맷이 달라집니다.

| 로드 | 내보내기 가능 포맷 |
|------|-------------------|
| SOG  | SOG · PLY |
| PLY  | PLY · OBJ |
| OBJ  | OBJ · PLY |
| GLB  | PLY · OBJ |

파일명은 직접 입력할 수 있으며, 원본 파일명이 기본값으로 채워집니다.

---

## 사용 방법

### 로컬에서 열기

```bash
# 방법 1 — 더블클릭 (Windows / macOS)
mesh_origin_editor.html

# 방법 2 — 로컬 서버 (Ubuntu / Linux 권장)
python3 -m http.server 8000
# 브라우저에서 http://localhost:8000 접속
```

> **Ubuntu Chrome 주의**
> `file://` 프로토콜로 직접 열면 일부 기능(특히 SOG 로딩)이 차단될 수 있습니다.
> `python3 -m http.server` 로 열어주세요.

### 워크플로우

1. HTML 파일을 브라우저에서 엽니다
2. 파일을 드래그&드롭하거나 클릭하여 로드합니다
3. 원점을 변경합니다
   - 프리셋 버튼 클릭 또는
   - 수동 좌표 입력 후 **이 좌표로 원점 이동** 클릭 또는
   - 뷰어에서 **Shift + 클릭**으로 원하는 지점 선택
4. 내보내기 패널에서 포맷과 파일명을 설정하고 다운로드합니다

---

## SOG 포맷 안내

SOG는 [Reall3dViewer](https://github.com/reall3d-com/Reall3dViewer)에서 사용하는
3D Gaussian Splatting 포맷으로, 내부 구조는 ZIP + WebP + JSON입니다.

```
amkor_box.sog
├── means_l.webp   # Gaussian 위치 (16bit 하위)
├── means_u.webp   # Gaussian 위치 (16bit 상위)
├── quats.webp     # 회전 quaternion
├── scales.webp    # 스케일
├── sh0.webp       # 색상 (Spherical Harmonics)
└── meta.json      # 바운딩박스, count 등 메타데이터
```

원점 이동 시 `means_*.webp`를 재인코딩하고 `meta.json`의 `mins`/`maxs`를 갱신합니다.

### 손상된 SOG 파일

ZIP 구조가 깨진 SOG 파일(fn_len 비정상 등)은 로드할 수 없습니다.
정상 파일로 재생성 후 사용해주세요.

---

## 기술 스택

- [Three.js r128](https://threejs.org/) — 3D 렌더링
- [UZIP.js](https://github.com/photopea/UZIP.js) — 순수 JS ZIP 파서 (SOG 로딩)
- 외부 서버 의존 없음 — 모든 처리가 브라우저 내에서 완결

---

## 알려진 제한사항

- PLY face 파싱은 ASCII 포맷만 지원 (Binary PLY는 vertex 좌표만 처리)
- GLB 내보내기 미지원 (PLY / OBJ로 변환 후 다른 도구에서 GLB 변환 가능)
- SOG 내보내기 시 WebP 재인코딩이 불가하여 PNG로 대체 저장됩니다
- MTL 텍스처는 좌표 변환에 영향 없으므로 별도 처리 불필요

---

## License

MIT
