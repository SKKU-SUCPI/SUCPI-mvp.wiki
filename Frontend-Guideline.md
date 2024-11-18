# 버전 및 환경 (2024.11.18 기준)

React: 18.3.1

<br>

## 구조

전반적인 구조는 다음과 같습니다.

```
.
├── Dockerfile
├── README.md
├── package-lock.json
├── package.json
├── node_modules
├── public
├── src
│   ├── Admin
│   │   ├── leaderboard
│   │   ├── setting
│   │   ├── statistic
│   │   └── studentProfile
│   ├── App.css
│   ├── Student
│   │   ├── Home.js
│   │   ├── global-challenge
│   │   ├── ict-volunteer
│   │   ├── korea-challenge
│   │   └── profile
│   ├── assets
│   ├── components
│   │   ├── FilterTable
│   │   ├── Graph
│   │   ├── Header
│   │   └── Sidebar
│   └── index.js
└── test.txt
```

<br>
<br>

* `Dockerfile` : 프론트엔드 이미지에 대한 빌드를 진행합니다.
* `package-lock.json` : npm 내에서 node_modules 디렉토리에 설치된 패키지들의 의존성 트리를 기록하는 파일입니다.
* `src` : frontend 관련 코드가 담겨 있는 폴더입니다.

<br>

### `src`

src안의 폴더 구조는 다음과 같습니다.
<br>

```
.
├── src
│   ├── Admin
│   │   ├── leaderboard
│   │   │   ├── Leaderboard.js
│   │   │   ├── Rank.css
│   │   │   └── Rank.js
│   │   ├── setting
│   │   │   ├── CompareGraph.js
│   │   │   ├── DetailSetting.css
│   │   │   ├── DetailSetting.js
│   │   │   ├── QSetting.css
│   │   │   ├── QSetting.js
│   │   │   └── Setting.js
│   │   ├── statistic
│   │   │   ├── Statistic.css
│   │   │   ├── Statistic.js
│   │   │   └── StatisticFilter.js
│   │   └── studentProfile
│   │       ├── AdminCQInfo.js
│   │       ├── AdminLQInfo.js
│   │       ├── AdminPersonal.js
│   │       ├── AdminRQInfo.js
│   │       ├── StudentDetail.js
│   │       └── compareGraph
│   │           ├── CompareDetailSetting.js
│   │           ├── CompareGraph.css
│   │           └── CompareGraph.js
│   ├── App.css
│   ├── Student
│   │   ├── Home.js
│   │   ├── global-challenge
│   │   │   └── GlobalChallenge.js
│   │   ├── ict-volunteer
│   │   │   └── ICTVolunteer.js
│   │   ├── korea-challenge
│   │   │   └── KoreaChallenge.js
│   │   └── profile
│   │       ├── AccordionItem.css
│   │       ├── AccordionItem.js
│   │       ├── CQInfo.js
│   │       ├── LQInfo.js
│   │       ├── PersonalInfo.js
│   │       ├── Profile.css
│   │       ├── Profile.js
│   │       └── RQInfo.js
│   ├── assets
│   │   ├── background.png
│   │   ├── menu.png
│   │   └── sw-sucpi.png
│   ├── components
│   │   ├── FilterTable
│   │   │   ├── FilterTable.css
│   │   │   └── FilterTable.js
│   │   ├── Graph
│   │   │   ├── BarGraph
│   │   │   │   ├── BarChart.js
│   │   │   │   └── data.js
│   │   │   └── PieGraph
│   │   │       ├── AfterGraph.js
│   │   │       ├── BeforeGraph.js
│   │   │       ├── DepartmentChart.js
│   │   │       ├── DonutChart.js
│   │   │       ├── GradeChart.js
│   │   │       └── ThreeQChart.js
│   │   ├── Header
│   │   │   ├── Header.css
│   │   │   └── Header.js
│   │   └── Sidebar
│   │       ├── Sidebar.css
│   │       └── Sidebar.js
│   └── index.js
.
```


## Convention

현재 프론트엔드 관련 구체적인 컨벤션은 없습니다.


<br>
<br>

# 빌드 및 실행 방법

로컬 환경과 온프레미스 환경의 실행 방법이 다르기 때문에 각 환경에 따른 실행 방법을 진행해줘야 합니다.

(정확히는 온프레미스 환경에선 Docker Compose를 통해 npm을 실행하기 때문에 직접적인 명령어를 통해 실행하지 않아도 되는 것입니다.)

물론 해당 레포지토리를 clone한 것을 가정 하에 진행하겠습니다.

<br>


## 환경 세팅 - 로컬 환경


### npm 설치

저희 플랫폼은 npm(Node Package Manager)으로 Node.js 버전을 관리합니다.

<br>

`frontend/sucpi` 디렉토리에서 아래의 명령어를 통해 프로젝트에 필요한 패키지를 설치합니다.

```
npm install
```

<br>

다음 명령어를 통해 리액트를 실행합니다.

```
npm start
```