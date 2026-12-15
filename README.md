# 태안해안국립공원 바람아래해변(BRARHB) 2026 시계열 0.5m 라이다 · 12.5cm 15밴드 다분광 통합 뷰어 & 보고서

2026년 1월·3월·7월(2일/3일)·11월 5개 시기 Zenmuse L2 항공 라이다(`KGD2002 / EPSG:32652 + KNGeoid24 해발고도`)와 11월 26일 MicaSense RedEdge-P/Green/Blue 15밴드 협대역 다분광 정사영상(`444 ~ 842 nm`) 및 9종 분광지수를 융합한 통합 공유 페이지입니다.

## 바로가기 (GitHub Pages)

- **🗺️ 초정밀 COG 통합 듀얼 스와이프 지도 뷰어 (라이다 0.5m ↔ 다분광 12.5cm/20cm)**: https://wkjd06100.github.io/TAHA_BRARHB/
- **📊 5개 시기 무수역 해안 사구 지형 변화 보고서 (PPT 저장 내장)**: https://wkjd06100.github.io/TAHA_BRARHB/report.html
- **🌿 11월 26일 15밴드 다분광 · 라이다 생태지형 융합 분석 보고서 (클릭 분광기 · PPT 저장 내장)**: https://wkjd06100.github.io/TAHA_BRARHB/ms_report.html
- **📄 정량 통계 CSV**: [사구 침식·퇴적 부피 요약](./data/coastal_dune_volume_summary.csv) / [6대 해안 피복 다분광 통계](./data/ms_class_summary.csv)

## 주요 탑재 데이터

1. **0.50 m 라이다 무수역 COG 20종 (`cog/`)**: 5개 시기 DEM 음영·DSM 음영·무수역 DEM 해발고도 + 5개 핵심 기간 무수역 DoD 변화탐지도 (`168 MB`).
2. **12.5 cm 다분광 합성 COG 3종 (`cog_ms/`)**: `자연색 RGB (668-560-475 nm)`, `근적외선 위색상 CIR (842-668-560 nm)`, `적색경계·연안 합성 (740-705-502 nm)` (`217 MB`).
3. **20 cm 분광지수 9종 COG (`cog_ms/`)**: `NDVI`, `OSAVI`, `NDRE`, `CI_REDEDGE`, `GNDVI`, `PRI`, `NDWI`, `NDCI`, `COASTAL_TURBIDITY` (`int16` 0.0001 정밀도, `192 MB`).
4. **발표용 300-DPI 정적 도면 20장**: 라이다 지형 11장(`figures/`) + 다분광·생태지형 융합 9장(`figures_ms/`).
