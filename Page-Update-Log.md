### 🤗 Page Update Log (2021-01-03 ~ 2021-02-14)
#### ✔ **기본 틀 제작 및 HTML 학습** *(2022-01-03 ~ 2022-01-04)*   
  + **HTML, CSS, JS**를 다시 복습하는 동안 *React, Bootstrap, SASS(SCSS)* 개념을 공부했다. 👀    
<br>

#### ✔ **`React 환경`에서 사이트 제작** *(2022-01-05 ~ 2022-01-18)*  
   > React 환경 제작 (create-react-app 이용)  
   > SCSS 이용 (npm install node-sass 설치)  
   > git 연결 (gh-pages 패키지 설치)   
   >
   > > 🔸 **세부사항**   
   > > `npm install gh-pages --save-dev`  
   > > homepage 및 script( `package.json` )에 `deploy 명령어` 추가    
   > > `npm run deploy`를 통해 배포
   <br>

   + 이 **3단계**를 통해 최종적으로 **React 환경 내 Github 연결**을 완료하였다.    
   + 이 과정을 거치는 동안 *'branch', 'local'와 'remote' repository 개념을 여러 번 학습하였다. (⊙ˍ⊙)    
<br>

+ **상태 관리 라이브러리 `'Recoil'`** 설치   
   > `'npm install recoil'` 이용  
   
   + Header, Content, Footer가 Level에 따라 변화하기 위해선 하나의 전역 변수가 필요한데 이를 `'Recoil'`통해 구현하였다.  
   + 대부분 변수 및 데이터를 **`state.jsx`** 안에 넣어놓았다.    
<br>   

+ **임시 아이콘 `'React-icon'`** 이용
   > `'npm install react-icons'` 이용    
   
   + React-icon을 이용해 간단한 아이콘들을 임시로 사용한다.    
   + 차후에 마음 생기면 아이콘도 디자인할 계획!    
<br>

+ `Typescript` 처럼 **Type을 검사**해주는 **`'PropType'`** 사용    
   > `'npm i prop-types'` 이용    

   + 나중에 Type이 뒤죽박죽 되는 부분을 방지하기 위해!    
<br>

+ **`styled-component`** 를 사용하여 **CSS-in-JS 라이브러리**를 사용    
   > `'npm i styled-components'` 이용

   + 요즘 트렌드인 선 Component 분류, 후 한 곳에 섞기를 해보려고 한다.    
   + **전역적인 CSS**를 사용하지 않으려면 이 방법을 사용하면 좋을 듯하다.    
<br>

+ **레이아웃 전면 수정** *(2022-01-12 ~ 13)*     
   + 너무 무턱대고 맨 땅에 헤딩을 하면서 코드를 짜다 보니 **디자인 방향성**이 중구난방이었다.    
   + *(색상, 사이드바 위치, 버튼 디자인 등 난잡 그자체)*    
   + 그래서 디자인 요소를 전부다 수정하기로 결정했다. (다시 처음부터..?)    
   + `100% 꽉채우는 반응형 웹 + 메인 컬러만 설정`해서 간단하게 짰다.    
   + 사이드바는 *초기엔 좌측에서 팝업 느낌*으로 나오게끔 하였으나 너무 부산스러웠다.    
   + 또한, 메인 내용을 가려버리는 인터페이스 디자인이라 그냥    
   + 맨 처음 계획이었던 게시물과 **flex 형태 레이아웃 및 버튼**에 따라 나오게 했다.    
<br>

+ **아이콘 svg 제작 및 분석** *(2022-01-13)*    
   + 아이콘이 CSS에 따라 색을 바꾸기 위해 벡터 기반의 이미지인 **'svg' 파일**을 사용했다.    
   + svg 안에는 이미지 정보, 속성값, `path`값으로 이루어져 있는데 **path값**을 통해 디자인한다.    
   + 일러스트레이터로 svg 파일을 저장해야 `path` 값을 알 수 있다.    
   + 처음에는 `png`을 `svg`로 변환했으나 `path`값이 나오지는 않았다. *(일러 ai 파일 필요)*   
<br>

+ **다크모드 토글 스위치 제작** *(2022-01-13 ~ 14)*    
   + 처음에는 recoil를 활용해 전역 변수로 dark, light로 상황을 구분시킨 후, 그에 따라 `styled-component`를 이용하여 스타일을 주려고 했다.    
   + `'span'`를 이용해 바 모양, 스위치 모양 두 가지 모양을 만들고 디자인을 하는 게 초기 구상이었다.    
   + 그런데 찾아보니 놀라운 방법이 있었다. 바로 **`'input'`** 과 **`'before'`** 를 활용해서 **전역 변수 없이도 css만으로 구현이 가능**했던 것! 😮    
   + **`input`** 은 check 확인용으로 사용하고, **`before`** 를 활용해 bar 앞에 디자인을 하나 더 넣는 작업을 거치는 방법이다.    
   + 초기 구상은 워낙 간단한 방법이라 이 페이지에는 css 만으로 구상해보기로 했다.    
   <br>
   
+ **사이드바 디자인 완성, 검색바 디자인 완료, 게시물 기본 태그 추가"** *(2021-01-17)*    
   + **사이드바 디자인을 완성**하였습니다. **다크모드**에 맞게 2가지 테마의 색을 이용하였습니다.    
   + `wrap`은 `scss 파일`에 디자인 했고, Component로 독단적으로 나뉘었을 때 `styled-component`를 이용하였습니다.    
   + 검색바는 게시물 위에 자동으로 뜨게 하여 게시물 영역을 검색할 땐 검색 목록으로 이용하려고 합니다.    
   + 프로필은 **'제페토' 프로필**을 이용하였습니다.    
   + 사이드바 **좌측 영역에 추가 메뉴(뮤직 플레이어 등)** 을(를) 넣을 생각입니다.    
   + 게시물 기본 태그를 추가했습니다. (`날짜`, `카테고리`, `태그`)    
   + 이번 일주일 간은 **CRUD 구현을 완료** 하는 것을 목표로 잡았습니다.
   + **`react-router`** 를 통해 페이지 구분을 테스트하였습니다.    
   		> `npm install --save react-router-dom`
   
   <br>

#### ✔ **`NextJS`를 이용하여 **`SSR 환경`** 구현** *(2022-01-18 ~ )*    
   > 기존에 설치된 **`react-scripts`** 와 **`react-router-dom`** 을 제거    
   > `npm uninstall --save react-scripts react-router-dom`    
   > Next 설치    
   > `npm install --save next`    
   > Next 설치 도중 node-sass 버젼 호환 문제로 `node-sass` 제거    
   > `npm uninstall --save node-sass`    

   + React를 이용하여 깃허브에 배포 및 기초 디자인과 메인 레이아웃을 완성하였습니다.    
   + 초기 구상은 `React-router` 를 이용하여 **SPA 형식** 의 블로그를 꾸미려 했습니다.    
   + 그런데 **CSR** 과 **SSR** 를 공부하던 중 **SEO 대응 능력** 이 CSR이 SSR보다 낮아 SSR 기반인 **`NextJS`** 를 사용하기로 결정했습니다.    
   <br>

+ **`Typescript` 설치** (2022-01-18)
   + JS 환경에서 작업하다 `Typescript`로 전환하려고 합니다.    
   + 방대한 데이터를 처리하지 않는 **블로그 형태** 의 홈페이지이므로 **굳이** `TS`를 고를 필요는 없습니다.    
   + 하지만 간혹 `boolean`을 이용한 상태에 따른 환경 처리나 동적 타입 할당으로 인한 `undefined` 경우가 가끔씩 생겨 향후엔 절대적으로 필요했습니다.    
   + 내친 김에 `NextJS` 환경 구현과 동시에 `Typescript`로 전환하려고 합니다.    
   + 생각보다 `Next` 구현 환경에 손 봐야 되는 구석이 많고 모든 `.js` 파일을 바꾸려다보니 시간이 많이 소요될 듯 합니다.     
   		> `npm install --save-dev typescript @types/react @types/node`    

   <br>

+ **`Next` 환경 전환** (2022-01-18 ~ 2022-01-19)    
   + `Next.JS` 환경으로 전환하였습니다.    
   + 기존 `create-react-app`을 통해 **React 환경** 에서 구현했을 때 `index.js`에서 `ReactDOM`을 통해 `App` Component를 추출하여 그에 따른 props Components들을 렌더링하였습니다.    
   + `Next`는 `Pages` 폴더 기반으로 **Routing** 을 해주는 기능이 내장되어 있어 기존 `react-router`를 이용할 필요 없이 폴더 내 **파일명** 으로 쉽게 구분이 가능했습니다.    
   + `_app`은 기존 `ReactDOM`과 유사한 기능을 함과 동시에 개별 페이지마다 **공통된 Component** 를 줄 수 있다는 점과 `index`는 **맨 첫 페이지** 라는 사소한 차이가 있었습니다.    
   + `Next` 자체에서 `styled-component`가 적용이 안됩니다. 해결방안으로 `_document`와 `babelrc`를 추가하였습니다. (무슨 내용인지 추후에 자세하게 개발일지에 풀어내보겠습니다.)    
   		> `npm i -D babel-plugin-styled-components`    

   <br>

+ **`Github Commit`정리** (2022-01-19)    
   + `Github Commit`를 정리하였습니다. `Next`환경 이전 Commit은 다른 **branch** 로 옮겨놓았습니다. `main` **branch** 는 *Next 환경 전환 시점* 부터 이어나갈 계획입니다.    
   + `Commit`을 일관성 있게 **소제목** 을 붙여 정리해보았습니다. 해당 키워드만 보아 쉽게 어떠한 내용을 변경하였는지 유추하도록 하였습니다.   
   <br>

+ **DarkMode 기능 `Contex API`로 재구현** (2022-01-20)
   + 기존에 `DarkMode` 기능을 `recoil` 상태 관리 라이브러리를 통해 구현하였습니다. 하지만 `Next` 환경에서는 `RecoilRoot`로 인해 `_app.tsx`안에서 사용하지 못하는 번거로움이 존재합니다. (`Layout` **Component** 로 따로 뺄 수도 없는 상황)
   + `Header`와 `Footer`가 고정되어 있는 블로그 형식이라 `Page Component`를 가운데에다 배치해야 하는 구성입니다. 이에 따라 **모든 Component** 에 `Darkmode`를 구현하려면 `recoilRoot`에 방해받지 않는 `Context API`를 사용하려고 합니다.    
   + 하지만, 본질적인 해결방안은 아닙니다. `React Hook`은 최상단에 변수를 줄 수 없는 환경입니다. `RecoilRoot` 아래 단계에 그리고 `body` 윗 단계에서 `className`을 변경하는 방법을 생각해보았습니다.
   + `Provider.tsx`라는 파일을 하나 더 생성하여 `{children}`을 불러와 그 속에 `<div>` 태그를 적용하여 다시 `return`하는 방식을 차용했습니다. 이 단계에서 `{children}`은 `body` 영역에 해당한다고 보시면 됩니다. 
   <br>

+ **TypeScript** 전환 (2022-01-20)
   + `.jsx` 파일을 `.tsx`로 전환하였습니다.
   + 복잡한 type은 `any` type을 사용하였기 때문에 기능이 다 구현된 후 type을 좀 더 세밀하게 잡아볼 예정입니다.
<br>

+ **_document**에 `<meta>` 태그 추가 (2022-01-21)
   + 공통 및 세부 `<meta>` 태그 Template를 제작했습니다. 좀 더 검색과 크롤링이 용이하게 하기 위함입니다.    
<br>

+ **`NextJS` 환경** 에서 배포 (2022-01-21)
   + React 환경에서 `gh-pages package`를 활용해 배포하였습니다. 하지만, `Next` 환경에선 배포 패키지가 없어 직접 구현해주어야 합니다.
   + `Next` 환경에선 **build** 를 위해 `Eslint`를 설치해주어야 합니다. `Eslint`는 코드 오류를 잡아주는 도구입니다.
        > `npm install --save-dev eslint`
   + `Eslint`의 추가 플러그인을 설치합니다. `TypeScript`도 고려했으며 설정 환경은 다음 ['블로그'](https://velog.io/@devstone/Next.js-Typescript-%EC%B4%88%EA%B8%B0%EC%84%B8%ED%8C%85-%ED%95%98%EA%B8%B0)를 참고했습니다.
        > `npm install --save-dev eslint-plugin-prettier eslint-config-prettier eslint-plugin-import eslint-plugin-react eslint-plugin-react-hooks`
        > `npm install --save-dev @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-react-hooks@next`
   + `prettier`는 `Eslint`와 충돌 오류가 생겨 `Eslint-rule`에서 삭제했습니다.  
   + *The Next.js plugin was not detected in your ESLint configuration.* 라는 오류를 해결하기 위해 `eslint-plugin-next`을 설치합니다.
        > `npm install --save-dev @next/eslint-plugin-next`    
   + *'touch'는 내부 또는 외부 명령, 작동 가능한 프로그램 또는 배치 파일로 인식되지 않습니다* 를 해결하기 위해 **커맨드 라인 인터페이스** 를 설치합니다.
        > `npm install touch-cli -g`
   + 배포 진행 도중 *Failed to load resource: the server responded with a status of 404 (Not Found)* 라는 오류를 발견했습니다.
   + 해결 방법은 사이트의 `fabicon`이 불러오지 못했기 때문입니다. ['사이트'](https://aneok.tistory.com/99)의 도움을 받아 해결했습니다.    
<br>

+ **Next 환경 안정화** #11 (2022-01-24)
   + **Next.JS 환경 안정화**를 진행하였습니다.
   + 우선 `Eslint`와 `prettier`의 설정을 추가하였습니다. 버전이 충돌 되는 사소한 문제가 있어 버전을 다운그레이드 혹은 재설치 하는 등 삽질을 좀 했습니다 :)
   + `cross-env`를 설치하여 `development`와 `production` 환경을 구분할 수 있도록 하였습니다.
      > npm install --save-dev cross-env
      > *`next.config.js` 안에 `assetprefix`를 통해 환경에 따라 경로를 주는 설정을 해놓았습니다.*
      > 이를 통해 **이미지 로딩 불가 현상**을 해결하였습니다.
   + `vscode-styled-components` 확장을 설치하여 좀 더 깔끔하게 볼 수 있도록 하였습니다.
   + *At-rule or selector expectedts styled-plugin(9999)* 라는 오류가 생겨 tsconfig.ts를 수정하여 해결하였습니다.
      > `typescript-styled-plugin` 설치가 필요합니다.
      > `npm install --save-dev typescript-styled-plugin`
<br>

+ **Darkmode 호환** #13 (2022-01-25)
   + 페이지마다 Darkmode 상태가 호환되도록 조치하였습니다. `localStorage`를 이용해 상태를 저장하였습니다.
      > `State`는 페이지가 넘어갈 때 초기화됩니다.
<br>

+ `.md`을 이용한 **Page Dynamic Routing** (2022-01-25~27)
   + `.md` 마크다운 파일을 이용하여 페이지 라우팅을 진행하였습니다. *velog* 와 같은 형태의 게시물 입니다.
   + 설치 모듈은 다음과 같습니다.
      + `gray-matter` : `.md` 파일의 **metadata**를 이용하여 객체 형태의 DB를 받아오는 모듈
      + `remark, remark-html, remark-parse unified` : `.md`파일을 html 형태로 변환해주는 모듈
      + `date-fns` : 날짜 형식 포맷을 바꾸거나 계산해주는 모듈
      > `npm install --save-dev gray-matter remark remark-html remark-parse unified date-fns`
   + **Page 동적 라우팅**을 하기 위해 ['이 사이트'](https://jaeseokim.tistory.com/111)를 참고했습니다.
   + 진행 도중 몇 가지 알 수 없는 문제가 발생했고, 이를 해결해보았습니다.
   + 문제 1 : *Module not found: Can't resolve 'fs'*     
      >  `package.json`에 browser - fs : false만 추가하여 해결했습니다.
   + 문제 2 : *Cannot read properties of undefined (reading 'map')*
      > 1. 데이터가 제대로 넘어오는지(defined) 확인
      > 2. `&&`를 사용하여 조건부로 테스트해보기
   + 문제 3 : *Node Sass does not yet support your current environment: Windows 64-bit with Unsupported runtime*
      > `node-sass`를 재설치하였습니다. (호환에 맞게 버전 6으로 재설치했습니다.)
      > `npm uninstall node-sass`
      > `npm install --save-dev node-sass@6`
<br>

+ `Page Routing` 설정 완료 및 `markdown` 게시물 기초 디자인 완성 (~ 2022-02-03)
   + `Page Routing` 기능을 구현했습니다. 게시물만 `push`하면 자동적으로 게시물이 최신 날짜를 기준으로 뜨도록 카테고리를 제작하였습니다.
   + 게시물 내용을 `markdown` 형태로 구현했습니다. 현재 디자인 작업 중입니다
<br>

+ `.md` 파일 형식인 `GFM` 설치 (2022-02-04)
   + 기본 **마크다운** 형식에 없는 기능인 취소선 등을 추가하기 위해 깃허브용 `.md` 형식을 추가로 설치하였습니다.
      > `npm install --save-dev remark-gfm`
      > `Post` 할 때 `.use(remark-gfm)` 추가
<br>

+ **댓글 기능** 구현 *(`utterance` 이용)* (2022-02-04)
   + `utterance`를 통해 깃허브를 이용한 댓글 상태를 구현하였습니다. 이 기능을 통해 방명록도 구현할 예정입니다.
   + `utterance`에서 제공하는 `<script>`를 직접 복사할 경우 `React` 환경에서는 적용되지 않습니다. 이를 해결하기 위해 따로 `component`를 제작하여 불러와 `setAttribute`를 이용하였습니다.
   + `iframe`형식의 새로운 `html` component를 생성하는 방식이라 `darkmode`가 동적으로 적용되지 않습니다. `iframe`는 `contentWindow`를 이용하여 값을 변경하는 것이 가능합니다. 이를 이용해 `Darkmode 상태`에 따라 테마를 바꾸도록 하였습니다.
   + `light` 모드에서 홈페이지를 불러올 경우 댓글 창이 중복이 되거나 제대로 테마가 바뀌지 않는 버그가 있습니다. 이는 `Recoil`로 인해 `useEffect`를 적용하면서 생기는 현상인데 추후에 수정하겠습니다. <br> #19 
<br>

+ `<code>` highlight 및 폰트 변경 (2022-02-07)
   + `<code>`로 나타낸 코드를 **highlight** 하는 모듈인 `prism`을 사용하였습니다.
   + `prism` 자체 모듈로 사용할 수 있으나 현재 `.md` 파일을 `HTML`로 변환하는 `remark` 형태를 사용하고 있기 때문에 `remark`에 맞는 `prism` 모듈인 `remark-prism`을 설치했습니다.
      > `npm install --save-dev @types/remark-prism remark-prism`
   + *문제 : `<span>`으로 영역은 나눠지나 `class`가 적용되지 않는 오류*
   + ['이슈'](https://github.com/sergioramos/remark-prism/issues/265)를 참고하여 해결하였습니다.
      > `remark-html` 버전 호환 문제, `sanitize : false`
   + 다른 `markdown-it` 등을 사용할 경우 그에 맞는 `markdown-it-prism` 등을 사용하면 됩니다.
   + 폰트의 가독성이 떨어져 **Apple 산돌고딕**을 사용하려고 합니다.
<br>

+ `Index` 페이지 초기 디자인 완성 및 `Swiper.js`를 이용한 **Slide** 및 **타이핑 타이틀** 추가 (2022-02-08)
   + Index 페이지 초기 디자인을 제작하였습니다. 추후에 조금씩 바꿀 예정입니다.
   + 타이핑 타이틀과 카테고리를 슬라이드로 표현한 점이 핵심입니다.
   + 나중엔 카테고리를 **넷플릭스** 테마 처럼 제작해보려고 합니다.
   + **슬라이드**와 **타이틀** 컴포넌트를 제작하는데 이 사이트를 참고하였습니다.
      + ['Progressbar'](https://dev.to/byteslash/how-to-add-router-progress-bar-in-next-js-with-one-line-of-code-8o4)
      + ['Swiper (영상)'](https://youtu.be/kX6MLRc_Qmg)
      + ['Swiper (공식 홈페이지)'](https://swiperjs.com)
      + ['타이핑 효과 (setInterval 용)'](https://wazacs.tistory.com/35)
   + `useRouter`를 이용하여 **로딩 페이지**를 만들려고 했으나 *Progress Component*가 더 깔끔하여 이를 사용하였습니다.
<br>

+ **'반응형 웹'** 제작 완료 (2022-02-09 ~ 2022-02-11)
   + **반응형 웹**을 고려했습니다. **425px, 786px, 1024px (모바일, 태블릿, 노트북)** 기준으로 나누었으며 검색창 디자인을 고정값을 주어 디자인을 바꾸었습니다.
   + `vw,vh,vim,vmax`를 고려하여 디자인했습니다. 처음엔 반응형 웹을 고려하지 않아 계속 다시 수정하는 작업을 거쳤습니다.
<br>

+ **배포 설정** 완료 및 사소한 오류 수정 (2022-02-14)
   + 레이아웃 점검 후 배포 설정을 완료하였습니다. **구글**에 검색하기 위한 `sitemap.xml`과 여러 설정을 진행하였습니다.
   + 추후에 게시물이 등록이 되면 자동으로 사이트맵을 작성하려고 합니다. (`Shell Script` 이용)
   + 이미지 불러오기가 환경에 따라 안되는 버그를 수정하였습니다.
      > 99.99% **PATH 문제** 였으므로 PATH를 유심히 봤습니다...
   +  *`Image Optimization using Next.js' default loader is not compatible with 'next export'.`*
      > `module.export`에 loader를 추가하여 해결하였습니다. ['참고'](https://nextjs.org/docs/api-reference/next/image#built-in-loaders)
```
imges : {
   loader : 'imgix',
   path :  !debug ? 'https://wisesaturn.github.io/' : `https://wisesaturn/github.io/study-blog`,
   // next/image를 사용할 때 미리 붙는 Path입니다.
}
```
<br>

   + 🤔 **혹시?** : 음악 플레이어, CRUD 구현    
   + 😓 **오류!**  : 링크 타고 뒤로가기 했을 때 다크모드 오류 발견    
   + 😎 **FOLLOW THE RULE OF GIT COMMIT LOG**  
   
## 📎 학습자료
<details>
   <summary> 내용 </summary>

+ React SCSS 연동 : https://codingmania.tistory.com/339 [개발자의 개발 블로그]
+ React github 배포 : https://velog.io/@byjihye/react-github-pages
+ 벨로퍼트와 함께하는 모던 리액트 : ['주소'](https://react.vlpt.us/ "벨로퍼트와 함께하는 모던 리액트")
+ React-icons : https://react-icons.github.io/react-icons
+ Prop-types (react) : ['주소'](https://ko.reactjs.org/docs/typechecking-with-proptypes.html "PropTypes와 함께 하는 타입 검사")
+ style-component : https://www.daleseo.com/react-styled-components/
+ Modal 참고 : ['주소'](https://medium.com/@bestseob93/%ED%9A%A8%EC%9C%A8%EC%A0%81%EC%9D%B8-%EB%A6%AC%EC%95%A1%ED%8A%B8-%EB%AA%A8%EB%8B%AC-react-modal-%EB%A7%8C%EB%93%A4%EA%B8%B0-bd003458e9d "효율적인 리액트 모달(react-modal) 만들기")
+ svg 참고 : ['주소'](https://from2020.tistory.com/32#recentEntries "svg Color 동적으로 변경하기"), ['주소2'](https://ossam5.tistory.com/112 "[HTML기초문법] 13강 SVG태그 및 이미지 활용 - OSSAM강좌")
+ 왜 boolean 값을 읽지를 못하는가!? (styled-component) : ['주소'](https://mygumi.tistory.com/382 "Warning Received `true` for non-boolean attribute :: 마이구미")
+ Toggle Switch CSS로 제작 (라이브러리 이용 X) : ['주소'](https://ordinary-code.tistory.com/53 "css로 만드는 체크박스 ON/OFF 스위치 버튼 디자인 예제"), ['주소2'](https://m.blog.naver.com/coding-/221400113716 "CSS 토글 버튼, Toggle Switch 만들기")
+ position 개념 정리 : https://creamilk88.tistory.com/m/197
+ Typescript 설치 (React X) : https://doitnow-man.tistory.com/170?category=760521
+ create-react-app Typescript : https://dev-yakuza.posstree.com/ko/react/create-react-app/typescript/
+ Next.JS로 블로그 만들기 : https://velog.io/@anjoy/Nextjs
+ Next.JS로 블로그 만들기 2 : https://parkjeongwoong.github.io/articles
+ Next.JS로 블로그 만들기 3 : https://code-anthropoid.tistory.com/159?category=926553
+ NextJS로 블로그 만들기 4 : https://jaeseokim.tistory.com/111
+ NextJS 학습 : https://jungyosup.github.io/next/next01/
+ NextJS + Typescript : ['주소'](https://velog.io/@devstone/Next.js-Typescript-%EC%B4%88%EA%B8%B0%EC%84%B8%ED%8C%85-%ED%95%98%EA%B8%B0 "Next.js + Typescript 초기세팅 하기")
+ React Router 설치 : ['주소'](https://velog.io/@jungsw586/React-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85%ED%95%98%EA%B8%B0-2.-React-Router-%EC%84%A4%EC%B9%98 "React-Router-개발환경-세팅")
+ React-Router-DOM 6 버전 업데이트로 인한 변경 사항 : ['주소'](https://velog.io/@kcdoggo/Switch-is-not-exported-from-react-router-dom-%EC%97%90%EB%9F%AC "'Switch' is not exported from 'react-router-dom' 에러"), ['공식문서'](https://reactrouter.com/docs/en/v6/upgrading/v5, "Upgrading from v5")
+ SPA 페이지를 React-Router로 Github Page에 배포 : https://velog.io/@ausg/gh-pages-react-router
+ [Git 경고 메세지] LF will be replaced by CRLF in 해결 방안 : https://dabo-dev.tistory.com/13
+ 왜 'React-router'를 버리고 'NextJS'로 가야 하는가? **(CSR과 SSR의 차이, SEO 대응)** : ['주소'](https://velog.io/@thsoon/next.js%EB%A5%BC-%EB%B0%B0%EC%9A%B0%EA%B8%B0-%EC%A0%84%EC%97%90 "Next.js를 배우기전에...!"), ['주소2'](https://proglish.tistory.com/216 "SSR과 CSR의 차이")
+ Gatsby와 NextJS의 차이 : https://yohanpro.com/posts/ssr 
+ React로 블로그 만들기 (MySql 이용, 데이터 전달까지) : https://blog.naver.com/sejun3278/221569414455
+ Next에서 styled-component 적용하기 : ['주소'](https://velog.io/@ziyoonee/Next.js%EC%97%90%EC%84%9C-styled-components-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0 "Next.js에서 styled-components 사용하기")
+ Next에서 Image Load하기 : ['주소'](https://velog.io/@pyo-sh/React-NextJS-%EC%97%90%EC%84%9C-%EC%9D%B4%EB%AF%B8%EC%A7%80-import-%ED%95%98%EA%B8%B0 "[React] NextJS 에서 이미지 import 하기"), ['TypeError: unsupported file type: undefined'](https://exerror.com/nextjs-typeerror-unsupported-file-type-undefined-after-update-to-v-11/ "[Solved] Nextjs: TypeError: unsupported file type: undefined after update to v.11"), ['Module parse failed: Unexpected character'](https://haerang94.tistory.com/297 "[React, NextJS] Module parse failed: Unexpected character '' (1:0) 에러 수정 및 Next에서 이미지 import 되도록 설정")
+ Typescript 학습 : ['Component Props 전달법'](https://velog.io/@hwang-eunji/styled-component-typescript "Styled-component #3 with typescript"), ['여러가지 고급 타입 및 interface와 type의 차이'](https://velog.io/@zeros0623/TypeScript-%EA%B3%A0%EA%B8%89-%ED%83%80%EC%9E%85 "[TypeScript] Advanced Types(고급 타입)"), ['JSX.Element / ReactNode / ReactElement'](https://velog.io/@winney_77/JSX.Element-ReactNode-ReactElement "JSX.Element / ReactNode / ReactElement")
+ Github Commit Template : ['주소'](https://chanhuiseok.github.io/posts/git-4/ "git commit 템플릿 사용하여 commit message convention 준수하기")
+ Next.JS Loading Page 다루기 : ['주소'](https://saransh.dev/blog/framework/next-js/adding-a-loading-screen-to-next-js "Next Js adding a loading screen — How I ended up not using a library")
+ `<meta>` 태그 : ['Meta Tag , OG(오픈그래프) 사용하기'](https://velog.io/@byeol4001/Meta-Tag-OG%EC%98%A4%ED%94%88%EA%B7%B8%EB%9E%98%ED%94%84-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0 "Meta Tag , OG(오픈그래프) 사용하기"), ['참고'](https://blog.munilive.com/posts/meta-tag-property-and-use-method.html)
+ nextJS를 배포하는 법 : ['주소'](https://taeny.dev/javascript/nextjs-with-deployment-platform/#5--github-page-%EB%B0%B0%ED%8F%AC%ED%95%98%EA%B8%B0)
+ 개발/배포 환경에 따른 변수 설정 (환경변수) : ['주소'](https://velog.io/@kayaleeeee/Next-js-%ED%99%98%EA%B2%BD%ED%8C%8C%EC%9D%BC-%EC%84%A4%EC%A0%95%ED%95%98%EA%B8%B0 "Next js 환경파일 설정하기")
+ `cross-env` : ['주소'](https://velog.io/@cckn/windows%EC%97%90%EC%84%9C-NODEENV%EB%A5%BC-%EB%B0%94%EA%BF%80-%EB%95%8C%EC%97%90%EB%8A%94-cross-env%EB%A5%BC-%EC%82%AC%EC%9A%A9%ED%95%98%EC%9E%90 "windows에서 NODE_ENV를 바꿀 때에는 cross-env를 사용하자")
+ `vscode-styled-components` ERROR : *At-rule or selector expectedts styled-plugin(9999)* : ['주소'](https://velog.io/@heumheum2/vscode%EC%97%90-styled-component-%EB%AC%B8%EB%B2%95-%ED%95%98%EC%9D%B4%EB%9D%BC%EC%9D%B4%ED%8C%85-%ED%95%98%EA%B8%B0 "vscode에 styled-component 문법 하이라이팅 하기"), ['마이크로소프트 Github 해결법'](https://github.com/microsoft/typescript-styled-plugin "https://github.com/microsoft/typescript-styled-plugin")
+ `react-markdown` : ['주소'](https://velog.io/@alskt0419/React-markdown-%EB%A0%8C%EB%8D%94%EB%A7%81-%EC%8B%9C%EC%BC%9C%EB%B3%B4%EA%B8%B0 "React markdown 렌더링 시켜보기!"), ['주소2'](http://geekhmer.github.io/blog/2018/03/29/import-markdown-files-and-serve-its-content-in-next-dot-js/ "Import Markdown Files and Serve Its Content in Next.js")
+ `gray-matter` (md 파일을 객체 데이터로 받아오기) : https://www.npmjs.com/package/gray-matter, ['GitHub'](https://github.com/jonschlinkert/gray-matter)
+ `Dynamic Route` 개념 (CSR, SSR) : https://jaeseokim.tistory.com/112?category=914689
+ `JavaScript`의 `Promise`, `async`, `await` : https://elvanov.com/2597
+ `getStaticPaths`의 `fallback` : https://velog.io/@mskwon/next-js-static-generation-fallback
+ *Module not found: Can't resolve 'fs'* : https://exerror.com/module-not-found-error-cant-resolve-fs-in/
+ *Node Sass does not yet support your current environment: Windows 64-bit with Unsupported runtime* : https://footprint-of-nawin.tistory.com/54
+ *Cannot read properties of undefined (reading 'map')* : https://devbirdfeet.tistory.com/47
+ `remark-gfm` : https://github.com/remarkjs/remark-gfm
+ NextJS 기반에 'utterance' 추가하기 : ['링크'](https://grap3fruit.dev/blog/Next.js%EA%B8%B0%EB%B0%98-blog%EC%97%90-uttarences-%EC%B6%94%EA%B0%80%ED%95%98%EA%B8%B0)
+ 'utterance'에 Darkmode 적용 방법 : ['참고'](https://blog.chayeoi.site/posts/blog-making-note/), ['참고2'](https://www.sungikchoi.com/blog/gatsby-dark-mode/)
+ `utterance` : https://utteranc.es/
+ `remark-prism` : https://github.com/sergioramos/remark-prism#readme
+ `prismJS` : ['참고'](https://frendly.dev/posts/using-prism-js-in-next-js), ['참고2'](https://velog.io/@ptcookie78/Next.js%EC%97%90%EC%84%9C-Prism%EC%9D%84-%EC%82%AC%EC%9A%A9%ED%95%98%EC%97%AC-%EA%B5%AC%EB%AC%B8-%EA%B0%95%EC%A1%B0%ED%95%98%EA%B8%B0)
+ `Swiper.js` : https://swiperjs.com
+ 타이핑 효과 : https://wazacs.tistory.com/35
+ React에서 Next로 넘어와서 생긴 Issue : https://coffeeandcakeandnewjeong.tistory.com/94
+ Loading ProgressBar : https://dev.to/byteslash/how-to-add-router-progress-bar-in-next-js-with-one-line-of-code-8o4
</details>


## 📎 참고
<details>
   <summary> 내용 </summary>

+ 레이아웃 참고 (Flexbox로 만들 수 있는 10가지 레이아웃) : ['주소'](https://d2.naver.com/helloworld/8540176 "flexbox로 만들 수 있는 10가지 레이아웃")
+ MUI (React UI Elements) : https://mui.com/
+ NextJS 공식 사이트 : https://nextjs.org/
</details>
