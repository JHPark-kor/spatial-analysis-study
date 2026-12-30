# Spatial Analysis

## 01. Introduction

Python의 Geopandas 패키지 공간 데이터를 다루고, 공간 분석에 필요한 주요 이론적 개념과 분석 알고리즘 학습 · 실습 기록


**학습 목표**
- 거리나 면적을 계산할 때 **좌표계**가 미치는 영향 이해
- 위치를 기준으로 구역별 데이터 집계
- 공간 데이터의 특성에 맞는 분석 기법 선택

## 02. Goals

### 1. 공간 데이터 분석을 위한 주요 개념

- Shapely로 점 사이의 거리, 다각형의 면적 계산
- 분석 목적에 맞는 좌표계로 변환

### 2. 공간 결합, 지도 시각화

- 주소를 좌표로 변환하고 **Spatial Join**으로 각 지점이 속한 구역 확인
- 구역이 겹치는 부분을 추출하고 같은 속성의 영역을 하나로 병합
- 주제도 분류 기준에 따른 공간 분포 비교

### 3. 도로망 분석

- OSMnx로 도로망을 구성하고 두 지점 사이의 **최단 경로** 시각화

### 4. 래스터 처리

- 여러 래스터를 한 장으로 병합하는 모자이크 실습

## 03. Study Topics

| 주제 | 내용 | 실습 |
| --- | --- | --- |
| 01. **공간 데이터 기초** | GeoDataFrame, CRS, Buffer | [`geospatial_analysis_01.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_01.ipynb) |
| 02. **공간 객체** | Point, LineString, Polygon | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |
| 03. **공간 조인** | Geocoding, Spatial Join, Within | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |
| 04. **공간 연산** | Overlay, Clip, Dissolve | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |
| 05. **지도 시각화** | Quantiles, Natural Breaks, Folium | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |
| 06. **도로망 분석** | OSMnx, NetworkX, Shortest Path | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |
| 07. **래스터 처리** | Rasterio, rioxarray, Mosaic | [`geospatial_analysis_02.ipynb`](%EC%8B%A4%EC%8A%B5/codes/geospatial_analysis_02.ipynb) |

[공간분석 실습 노트북](실습/codes/)

실습에 사용한 원자료와 강의 배포 파일은 포함하지 않습니다. 원본 교재와 예제 데이터는 아래 강의 페이지에서 확인할 수 있습니다.

## 04. References

### Course

- [헬싱키대학교(University of Helsinki) Digital Geography Lab](https://www.helsinki.fi/en/researchgroups/digital-geography-lab/teaching) — [Automating GIS Processes](https://autogis-site.readthedocs.io/en/latest/index.html) (GEOG-329-2)
- [2025년 강의 자료 이용 조건](https://autogis-site.readthedocs.io/en/latest/course-info/license.html) · 두 번째 노트북에 반영한 강의 설명과 수정본은 [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), 강의 예제 코드와 수정본은 [GNU GPLv3](실습/codes/COPYING-GPL-3.0.txt)를 따릅니다.

### Documentation

- [QGIS · A Gentle Introduction to GIS](https://docs.qgis.org/latest/en/docs/gentle_gis_introduction/index.html) — 공간 데이터의 기본 구조, 좌표계, 보간법
- [GeoPandas · Set Operations with Overlay](https://geopandas.org/en/stable/docs/user_guide/set_operations.html) — 공간 객체의 교집합, 합집합, 차집합
- [GeoDa · Local Spatial Autocorrelation](https://geodacenter.github.io/workbook/6a_local_auto/lab6a.html) — 국지적 공간 자기상관 분석

### Research Papers

**공간 접근성**

- Luo, W. & Wang, F. (2003). [Measures of Spatial Accessibility to Health Care in a GIS Environment](https://journals.sagepub.com/doi/abs/10.1068/b29120) — 의료시설 접근성 측정, 2SFCA
- Luo, W. & Qi, Y. (2009). [An Enhanced Two-Step Floating Catchment Area (E2SFCA) Method](https://pubmed.ncbi.nlm.nih.gov/19576837/) — 거리별 가중치를 적용한 접근성 측정
