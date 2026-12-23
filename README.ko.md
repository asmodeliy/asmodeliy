[English](README.md) | [简体中文](README.zh-CN.md) | 한국어

반도체 기능안전과 신뢰성 업무를 하면서 필요한 도구를 직접 만듭니다. 쉬는 시간에는 기타와 운동에 쓰는 앱을 만듭니다.

## 앱

<table>
<tr>
<td width="50%" valign="top">
<a href="https://asmodeliy.github.io/pedalcue/ko/"><img src="images/pedalcue.png" width="100%" alt="PedalCue"></a>

**PedalCue**. Valeton GP-5 기타 이펙터용 안드로이드 무대 컨트롤러. 수정한 오픈 펌웨어도 함께 있습니다. Java, JavaScript, C.

[써 보기](https://asmodeliy.github.io/pedalcue/ko/) · [코드](https://github.com/asmodeliy/pedalcue)
</td>
<td width="50%" valign="top">
<a href="https://asmodeliy.github.io/rackpal/ko/"><img src="images/rackpal.png" width="100%" alt="Rackpal"></a>

**Rackpal**. 오프라인으로 쓰는 안드로이드 운동 기록 앱. 원하면 블루투스로 파트너와 같이 할 수 있습니다. JavaScript, Capacitor.

[써 보기](https://asmodeliy.github.io/rackpal/ko/) · [코드](https://github.com/asmodeliy/rackpal)
</td>
</tr>
</table>

## 하는 일

- **ISO 26262 기능안전**: 차량용 칩과 IP의 Safety Plan, FMEA, FTA, DFA, FMEDA, Safety Case 작성. 절차가 없던 상태에서 ASIL B IP의 체계를 세우고 TÜV SÜD 심사 지적사항을 모두 종결했습니다.
- **신뢰성과 불량 분석**: HTOL, ESD, Latch-up 같은 JEDEC 시험을 진행하고 X-Ray, EMMI, 단면 분석으로 불량 원인을 찾습니다.
- **계측 자동화**: LabVIEW 프로그램 하나로 오실로스코프, FPGA, 전원, 온도조절기를 제어해 전압·온도별 측정 시간을 3분의 1 아래로 줄였습니다.
- **폐쇄망용 도구**: 약 50명이 쓰는 품질관리 시스템, IP 산출물 자동 검사, 로컬 언어 모델을 이용한 문서 검색.

## FuSa Studio

ISO 26262 프로젝트용 오프라인 데스크톱 작업 공간입니다. 요구사항 양방향 추적, FMEDA 지표 계산, FTA와 Safety Case 편집, Word·Excel 내보내기를 지원합니다. Electron, React, TypeScript, Rust, SQLite로 만들었고 자동화 테스트가 1,230건 있습니다. 코드는 공개하지 않습니다.

## 언어와 도구

TypeScript, JavaScript, Rust, Java, Python, C, LabVIEW, SQLite, Podman
