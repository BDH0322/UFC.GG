# 🥊 UFC.GG — UFC 선수 데이터 통계 및 경기 예측 플랫폼
 
> UFC 선수 전적·랭킹 조회, 트렌드 통계, 커뮤니티, 딥러닝 기반 경기 예측 기능을 제공하는 웹 서비스입니다.
 
* **개발 기간:** 2025.10 ~ 2026.01
* **팀 구성:** 2인 (조장 원지헌, 팀원 백동현)
* **저장소:** [GitHub – UFC.GG](https://github.com/BDH0322/UFC.GG)
 
---
 
## 📌 프로젝트 소개
 
UFC.GG는 국내에서 상대적으로 접근성이 낮은 UFC 데이터를 게임 전적 사이트처럼 직관적으로 탐색할 수 있도록 만든 종합 통계·커뮤니티 플랫폼입니다.
선수 데이터를 직접 수집·정제해 DB로 체계화하고, 전적 조회부터 여론 기반 랭킹, 사용자 참여형 AI 가상매치, 커뮤니티까지 한곳에서 제공합니다.
 
---
 
## 🎬 프로젝트 시연 영상
 
[![UFC.GG 시연 영상](https://img.youtube.com/vi/_SOCpCNQSe8/0.jpg)](https://youtu.be/_SOCpCNQSe8)
 
프로젝트 시연 영상입니다. 사진 클릭 시 외부 유튜브 링크로 이동됩니다.
 
---
 
## 🖼️ 화면
 
| 메인 | 통합 검색 |
| :---: | :---: |
| <img alt="UFC.GG 메인" src="https://github.com/user-attachments/assets/cfd79270-e61e-4e78-b817-234615a742cb" /> | <img alt="UFC.GG 통합검색" src="https://github.com/user-attachments/assets/ffafe5f5-96c5-4bbd-a39a-29d3cd8975a1" /> |
 
| 커뮤니티 | 트렌드 |
| :---: | :---: |
| <img alt="UFC.GG 커뮤니티" src="https://github.com/user-attachments/assets/af6cd737-51d1-4deb-84a2-945ed2336bd6" /> | <img alt="UFC.GG 트렌드" src="https://github.com/user-attachments/assets/f53d32bd-95f6-4cf3-8da9-8d7ecbbfa891" /> |

 
| 딥러닝 가상매치 | 승자 예측 투표 |
| :---: | :---: |
| <img alt="UFC.GG 딥러닝" src="https://github.com/user-attachments/assets/ac0dcb66-51f6-4ecc-a29d-616e2f447bae" /> | <img alt="UFC.GG 가상매치" src="https://github.com/user-attachments/assets/a8030ecb-eeee-4c88-832c-a0277d52aebb" /> |
 
---
 
## 🛠️ 기술 스택
 
| 구분 | 기술 / 도구 |
| :--- | :--- |
| **Backend** | Java 17, Spring Boot, JPA |
| **Data / AI** | Python 3.12, Pandas, SQLAlchemy, KoELECTRA (Hugging Face Transformers), FastAPI |
| **Database** | Oracle 19c, SQL Developer |
| **Frontend** | HTML, CSS, JavaScript, Thymeleaf |
| **Tools** | Git, GitHub |
 
---
 
## ✨ 주요 기능
 
* **통합 검색:** 검색어 하나로 선수·게시글·댓글·투표·회원 결과를 한 번에 조회하고, 대상별 페이지로 이동
* **메인 콘텐츠:** 감성 분석(KoELECTRA)과 좋아요 수를 합산한 주간 인기 게시글 TOP 10, HOT 게시글 등
* **커뮤니티:** 게시글 CRUD(이미지 첨부), 좋아요·싫어요, 계층형 대댓글, 카테고리·조건 필터, 관리자 숨김·작성 제한(BAN)
* **트렌드:** 지표 기반 "지금 핫한 선수", 통계, 디깅 카드 (Java ↔ Python 연동)
* **딥러닝 가상매치 / 승자 예측 투표:** 선수 스탯으로 학습한 모델의 승률에 사용자 투표 비율을 결합해 최종 예측 제공
* **순위 게시판 / 선수 상세:** 체급별 랭킹, 스탯 시각화, 글로벌 평균 비교
* **회원 / 관리자:** 로그인·회원가입, 관리자 구분 컬럼 기반 권한 분리
 
---
<summary><b>🧩 아키텍처 (트렌드 페이지)</b></summary>

 <details> 
```mermaid
flowchart LR
    A["Java 서비스 계층<br/>DB 조회 · JSON 직렬화"] -->|"JSON 1회 전달 (stdin)"| B["Python 스크립트<br/>pandas로 3개 지표 동시 계산<br/>랜덤 3명 샘플링"]
    B -->|"결과 JSON 1개 (stdout)"| C["Java Controller<br/>키별로 Model에 담아 Thymeleaf 렌더링"]
    B -.->|"시간 측정 로그 (stderr)"| A
```
 </details>
---
 
 <summary><b>🗂️ ERD</b></summary>
 
<details>
 [<img width="100%" alt="UFC.GG ERD" src="https://github.com/user-attachments/assets/419189d9-b850-4ffd-bee1-29ad5126c3b2" />](https://github.com/user-attachments/assets/419189d9-b850-4ffd-bee1-29ad5126c3b2)
 </details>
 
---
 
## 👥 팀원 및 역할
 
| 이름 | 역할 | 연락처 / 링크 |
| :--- | :--- | :--- |
| **원지헌** (조장) | 프로젝트 총괄, 딥러닝 경기 예측, 승자 예측 투표, 순위 게시판·선수 상세, 회원가입·로그인 | [chdh1313@gmail.com](mailto:chdh1313@gmail.com) · [GitHub](https://github.com/wonjiheon) |
| **백동현** | 커뮤니티 백엔드, 통합 검색, 감성 분석(KoELECTRA) 기반 주간 TOP 10, 관리자 기능, 트렌드 통계, Python 프로세스 연동 및 성능 개선 | [ehdtjr1578@gmail.com](mailto:ehdtjr1578@gmail.com) · [GitHub](https://github.com/BDH0322) |
 
※ 기획, 주제 선정, 크롤링, DB(ERD) 설계는 공동으로 진행했고, 개발은 위 담당자 기준입니다.
 
---
 
## 🔧 트러블슈팅 및 성능 개선
 
### 1. 트렌드 페이지 성능 개선 (백동현)
 
| 항목 | 내용 |
| :--- | :--- |
| **문제** | 트렌드 페이지 진입이 느림 (체감 최대 약 5초). Java가 hot·star·alert 지표마다 Python 프로세스를 따로 실행 |
| **원인 분석** | Java 구간별 시간 로그와 Python 타이머로 측정 → 직렬화는 수 ms, 연산 10~33ms, pandas 로딩은 호출당 평균 약 1초. 호출이 3번이라 로딩이 3번 반복 |
| **해결** | ① JSON 1회 전달, Python 내부에서 3개 지표 동시 계산 및 샘플링 → 호출 3회를 1회로 통합 ② stdout/stderr 분리 및 동시 읽기, 타임아웃 처리로 파이프 버퍼 데드락 해소 |
| **결과** | 총 실행시간 평균 **3,713ms → 1,305ms (약 65% 단축, 약 2.8배)** (선수 66명, 3회 측정 평균) |
| **다음 단계** | 배치로 미리 계산 및 캐싱, 상주 서버 방식(FastAPI 등) 검토 |

<summary><b>2. 커뮤니티 조회수 2씩 증가 (백동현)</b></summary>

<details> 
| 항목 | 내용 |
| :--- | :--- |
| **문제** | 게시글 조회수가 한 번에 2씩 오르는 경우 발생 |
| **원인 분석** | 서버 로그에서 같은 세션·글번호로 컨트롤러가 2회 호출됨을 확인. 서버의 증가 로직은 한 곳뿐이었고, 목록 화면에서 "행 여백 클릭으로도 진입"시키는 JS 로직이 제목 링크 클릭과 중첩되어 이벤트가 2번 발생 |
| **해결** | 클릭 대상이 링크·버튼이면 행 클릭 로직이 동작하지 않도록 조건 추가. 이후 머지 과정에서 누락된 해당 수정을 찾아 복구 |
</details>
 
### 3. 데이터 수집 한계 (공동)
 <details>
| 항목 | 내용 |
| :--- | :--- |
| **문제** | 연승 수, 최신 경기 일정 등 일부 데이터가 크롤링으로 계속 수집되지 않음 |
| **대응** | 수집 가능/불가능 데이터를 구분하고 우회·정제 기준 수립, 실시간 갱신은 포기하고 확보한 데이터를 기준으로 동결, 수집 구조에 맞춰 ERD 수정 |
| **얻은 점** | 검색 로그 등 서비스 내부 데이터를 미리 쌓아 두면 "주간 인기 검색 선수" 같은 콘텐츠로 활용 가능 |
 </details>
---
<summary><b>⚠️ 한계 및 향후 계획</b></summary>
 <details> 
* 실시간 갱신 미지원 (수집 데이터를 동결하여 사용)
* 트렌드 페이지: 배치로 사전 계산 및 캐싱 도입, Python 상주 서버 분리 검토
* 감성 분석 모델의 정확도는 별도로 검증하지 않았으며, 트래픽 중심 보조 지표로 가중치를 낮게 반영
 </details>
---
<summary><b>🚀 실행 방법</b></summary>
 <details> 
**환경:** Java 17, Spring Boot, Oracle 19c, Python 3.12
 
1. 저장소 클론
   ```bash
   git clone https://github.com/BDH0322/UFC.GG.git
   ```
2. Python 환경: pip install -r requirements.txt

3. Oracle 설정: `src/main/resources/application.properties`를 따라주세요.
```properties
   spring.datasource.driver-class-name=oracle.jdbc.OracleDriver
   spring.datasource.url=jdbc:oracle:thin:@localhost:1521/orclpdb
   spring.datasource.username=project
   spring.datasource.password=1234
   ```
**최초 1회는 `ddl-auto=update`로 실행하면 테이블이 생성됩니다.**

4. 선수 데이터 적재 (각 1회)
   - `savedb.py` 실행 → 엑셀의 선수 정보가 테이블에 저장
   - <img width="1349" height="837" alt="파일목록(2)" src="https://github.com/user-attachments/assets/97041397-af3c-42eb-b016-c8173236f7f0" />
   - <img width="591" height="596" alt="DB엑셀삽입" src="https://github.com/user-attachments/assets/03075501-34ef-43e6-95fd-fd7fbb563a09" />
   - `UPDATE FIGHTER` SQL 실행 → 선수 이미지 저장
   - <img width="1232" height="729" alt="DB사진삽입" src="https://github.com/user-attachments/assets/5e344d95-e571-4118-b6f9-fcd79a050394" />
5. 모델 파일 위치: C:\project
6. 애플리케이션 실행: 빌드도구는 Gradle로 맞춰주시고 주소는 http://localhost:1009 접속
7. 딥러닝 예측 (선택): `ufc_data_springboot` 실행 상태에서 `totalPredict`를 실행하면 투표 + 딥러닝 예측 결과를 볼 수 있습니다.
   ※ 모델 파일 위치는 `C:\project`이며, 다른 경로를 쓰면 코드에서 수정해 주세요.
 </details>
---
<summary><b>📄 알림</b></summary>
 <details> 
* 본 프로젝트는 UFC와 무관한 **비공식 학습·포트폴리오용** 프로젝트입니다.
* 선수 정보는 공개된 웹 자료(UFC 공식 랭킹, UFC Stats 등)를 참고해 학습 목적으로 수집·가공했습니다.
</details> 
